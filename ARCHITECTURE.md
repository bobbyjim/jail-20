# JAIL Architecture

JAIL is a small Lisp-style scripting language written in Java: roughly 2,000 lines of core code plus about 75 builtin functions. Scripts are parsed into a tree and interpreted directly. There is no compile step.

JAIL was written in **2001**, in the Java 1.3 era, before generics, `java.util.concurrent` and `java.util.regex` were part of Java. That explains much of the code style: `Vector` / `Hashtable` / `Enumeration` instead of typed collections, casts everywhere, `StreamTokenizer` for lexing, and Java serialization as the wire format.

All source lives under [`src/java/tag/util/jail/`](src/java/tag/util/jail/). The symbol table is in [`src/java/tag/util/Librarian.java`](src/java/tag/util/Librarian.java).

## Data model

Every value implements [`Culpable`](src/java/tag/util/jail/fw/Culpable.java), which provides `eval()`, `clone()`, `toString()` and `explain()`. `Culpable` extends `Serializable`, so any value can be written to a socket.

| Type | Java base | Notes |
|---|---|---|
| [`JailAtom`](src/java/tag/util/jail/JailAtom.java) | none | A string plus a cached `double`, so every atom is both a string and a number. |
| [`JailVector`](src/java/tag/util/jail/JailVector.java) | `JailList`, which extends `java.util.Vector` | The list type. The same class represents both code and data. |
| [`JailHash`](src/java/tag/util/jail/JailHash.java) | `Hashtable` | Maps string keys to `Culpable` values. |

Functions are lists too:

- [`JailFunction`](src/java/tag/util/jail/JailFunction.java) extends `JailVector`. It is the abstract base for every builtin in [`builtin/`](src/java/tag/util/jail/builtin/).
- [`JailMacro`](src/java/tag/util/jail/JailMacro.java) is a user-defined function, stored as the list `[name, formals, body, ...args]`.

### Atom evaluation

An atom evaluates to the first match in this order:

1. its binding in the symbol table;
2. its entry in the escape map (`\n`, `\s`);
3. otherwise, itself.

This is why bare words do not need quotes. It also means that defining a variable named `Hello` changes what the bare word `Hello` means everywhere.

## Parser

[`JailParser`](src/java/tag/util/jail/JailParser.java) is built on `java.io.StreamTokenizer`.

- `( ... )` and `{ ... }` both produce a nested `JailVector`.
- `"..."` and `'...'` produce string atoms. Numbers produce numeric atoms.
- `foo[1 2]` is rewritten to `(foo 1 2)`. This form is used for indexing.
- `` `( ... ) `` is rewritten to `(join ...)`.
- Comments can be written with `#`, `//` or `/* ... */`.

## Interpreter

[`JailInterpreter`](src/java/tag/util/jail/JailInterpreter.java) evaluates each top-level form in order. The real dispatch happens in `JailVector.eval()`, which looks up the head of the list in the symbol table:

| Head resolves to | Behavior |
|---|---|
| `JailMacro` (user `define` / `fn`) | Clone the macro, append the call's arguments, bind the parameters, evaluate the body. |
| `JailFunction` (builtin) | Clone the prototype, append the call's arguments, call `eval()`. |
| a defined `JailVector` | Index into it: `(v 2)` returns an element, and a non-numeric index returns the cdr. |
| a defined `JailHash` | Look up a key: `(h key)`. |
| any other defined data | Evaluate each element. |
| unbound | The list evaluates to itself, as literal data. |

### Builtin protocol

`JailFunction.eval()` is a template method that calls three steps in order:

1. `analyzeArguments()` checks argument types against the subclass's `getSyntax()`.
2. `evaluateArguments()` is a pre-evaluation hook.
3. `applyCommand()` does the work.

Arguments reach a builtin **unevaluated**, and each builtin evaluates them as it chooses (usually through `getArg` / `getStringArg` / `getIntArg`). This is how `if`, `foreach`, `while` and `define` act as special forms without any special handling in the core.

Builtins are registered by name in the `Jail` constructor ([`Jail.java`](src/java/tag/util/jail/Jail.java)). To add a builtin, subclass `JailFunction` and add a `register(...)` line there.

## Execution model

- **One global symbol table.** `Librarian` is a singleton `Hashtable` that holds both builtins and user data. User code can redefine or shadow a builtin.
- **Scoping is copy-on-call.** Calling a macro runs `Librarian.push()`, which clones the whole table and saves the old one on a stack. The macro binds its parameters, evaluates its body, and then calls `pop()`. As a result:
  - scoping is **dynamic**: a callee can see its caller's locals;
  - assignments made inside a function are thrown away when it returns;
  - `fn` creates anonymous macros, but they do not capture their environment, so they are not closures;
  - each call costs time proportional to the size of the symbol table.
- **Single-threaded and synchronous.** `tcp.server` and `udp.server` block, handle one request and return. Long-running services wrap them in `forever` or `while`.
- **Errors are not fatal.** Errors go to stderr, and evaluation continues with an error atom in place of the failed result.

## Entry points

- `java tag.util.jail.Jail script.jl [...]` runs each script in order.
- `java tag.util.jail.Jail` with no arguments starts the interactive REPL (`(cli)`).
- From Java, `Jail.getInstance().run(Reader)` evaluates a script inside a host application.

## Intended use

JAIL was written as glue code while a product's configuration schema was changing faster than conventional tools could keep up with. It is closer to a scriptable ETL tool and an operator's console than a general-purpose language. Its builtins match that purpose:

- **Data handling:** `split`, `join`, `grep`, `subst`, `map`, `foreach`, hashes, `file`, and the table helpers in [`db/`](src/java/tag/util/jail/db/).
- **Talking to the application:** `http.*`, `hurl.out`, `tcp.out` and `udp.out`. For an example, see [`scripts/login.jl`](src/java/tag/util/jail/scripts/login.jl).
- **Remote evaluation:** a client serializes an [`fw.Query`](src/java/tag/util/jail/fw/Query.java) (a `JailVector`) and sends it to `tcp.server`. The server `eval()`s the query and sends back the serialized result.
- **Operator UIs:** the `cli` REPL and Swing widgets (`gui.frame`, `gui.panel`, `gui.button`, `gui.field`, `gui.area`, `gui.label`).

## Caveats

- **Remote evaluation is remote code execution.** `tcp.server` deserializes Java objects and evaluates them without any authentication, so anyone who can reach the port can run arbitrary code. Use it only on trusted, isolated networks.
- The design favors flexibility over safety. There is a single global namespace, user code can override builtins, and errors are reported but not raised.

See the [User's Guide](UsersGuide/) and [README](README.md) for the language itself.
