Sources: `Libs/insane/source/clami/Code.c` (code blocks, threads, compiler driver, 0050db50..00511800),
`clami/Symbol.c` (symbol tables, 00511800..00512f00) and the interpreter (00512f00..0051c12c, the
funcmap files it under FILE/?stdfile.c by mistake; we call it `clami/Exec.c`). Types:
[`src/Libs/insane/source/clami/script.h`](https://github.com/bkacjios/rs3d/blob/main/src/Libs/insane/source/clami/script.h) (mirror of [`types/73_script.h`](https://github.com/bkacjios/rs3d/blob/main/types/73_script.h)). Names are in
[`annotations/functions.tsv`](https://github.com/bkacjios/rs3d/blob/main/annotations/functions.tsv).

## Modules

| Module (LECMODULE) | Interface | Table | Purpose |
|---|---|---|---|
| `insane_clami_script` | `SCRIPT=insane_clami` | 0x632cf0 (`ClamiScriptVtbl`) | code blocks, threads, compiler, interpreter |
| `insane_clami_symtable` | `SYMTABLE=insane_clami` | 0x633610 (`ClamiSymtabVtbl`) | variables (symbol tables) |
| (script module) | `DEBUG=insane_clami_debug` | | debug flags, `Script_DebugDraw` |

Script_Startup acquires MEMORY.workspace, FILE.io, SYMTABLE.variables and VIRTHERC.debug.
`Script_Config` takes a (tag, value) list ending in 0: 1 = max code blocks (default 40), 2 = max threads (40),
3 = `ClamiFunction` table of native functions, 4 = `ClamiConstant` table. `Symtab_Config` tag 1 = max tables (256).
Built in: `sleep()` (`Clami_NativeSleep`, sets `ClamiNativeCtx.yield`) and the constants TRUE and FALSE.

## Language

A small C subset, interpreted directly from the source text (or from a pretokenized copy, see below).

- Keywords (table 0x633b20, token numbers 0..27): `for if while break continue do else goto return static public
  unsigned signed char uchar short ushort long ulong int uint #define string pchar pshort plong pint #proc`.
- Variable types (`ClamiVarType`): char, uchar, short, ushort, long, ulong, int, uint, `#define` constant,
  `string` (a `char *` into a `$STRING_xxxxxxxx` data variable holding {hash, length, chars}), pchar/pshort/plong/pint
  pointers, procedure (`#proc`: function, data = code block index) and raw data.
- Storage: local (default), `static` (per code block table), `public` (global table, index 0).
- Arrays `type name[n]`, initializers, address-of `&var`, pointer indexing, `?:`, all C operators
  (ids: 1 `!` 2 `~` 3 neg 4 `&` 5 `*` 6 `/` 7 `%` 8 `+` 9 `-` 10 `<<` 11 `>>` 12..17 compare 18 `&` 19 `^` 20 `|` 21 `&&`
  22 `||` 23 `:` 24 `?` 25 `=`, compound assignment = 0x1e + operator).
- Native functions come from the host (`ClamiFunction`): cdecl, up to 16 s32 arguments, argc exact or "at least -argc",
  flags 1 = pass `ClamiNativeCtx *` first, 4/8 = sign-extend a 16/8-bit result. A native may set `repeat` to be called
  again next step (polling natives) or `yield` to end the thread's turn.
- Script functions: `#proc name(type a, type b) { ... }`; calls run in a child thread (`ClamiThread.child`) so a callee
  can `sleep()` without blocking the caller's frame in the interpreter.

## Code blocks and threads

`Script_CreateCode(text, symtab, name, size, flags)` allocates a `ClamiCode` (header + text, ids are 1-based) with a static
symbol table whose parent is `symtab`. Flag bit 0 frees it when no thread uses it. `Script_Preprocess` /
`Script_Unpreprocess` strip comments and produce the "compiled" stream appended to the text (`compiledStart/End`);
`Script_Compile` (0x00510534) runs the interpreter in compile mode. `ReadCode`/`WriteCode` and `Save`/`Load` serialise
code blocks, `Symtab_Save/Load` the variables. A code block with `xcodeFile` set loads its text from that file.

Threads: `Script_StartThread(code, owner)` finds a free `ClamiThread` (0x54c4 bytes) and its first function;
`Script_RunThreads(user, group)` steps every thread of the group until it yields, finishes (CLAMI_DONE = -1) or errors
(errors are printed with `Script_ReportError`, which uses `Script_GetLineCol` and the CLAMI_ERR_* texts).
`Script_StopThreads(owner)` kills the threads of one owner.

## Interpreter

State machine over a nesting stack (`ClamiNest`, 50 deep, state values `ClamiState`) with one expression frame per level
(`ClamiExprFrame`: 15 operands, 15 operators, 16 arguments). One `Clami_Execute` call runs steps until the thread
yields. Statement readers return keyword numbers; expression evaluation reduces operators by precedence
(`Clami_ReduceOperators`, `Clami_EvalOperator`). `nest.skip` marks code that is parsed but not executed (false branch,
function body being skipped while compiling).

### Pretokenized stream (written while `g_clamiCompiling`)

Every item starts with `$` and a letter:

| Item | Meaning |
|---|---|
| `$j<b><s32 rel>..` | jump (9 bytes, offset relative to the `$`) |
| `$s<k>\n` | keyword / statement |
| `$y<class><len><name>` | identifier |
| `$d<k>` | declaration end |
| `$f<u16 index>` | native function |
| `$k<s32>..` | constant (8 bytes) |
| `$q<u16 len><chars>\0` | string |
| `$i<k>` | operand prefix |
| `$o<op>` | operator |
| `$t<k>` | terminator |
| `$p\n` | skipped function body |

## Symbol tables

24-byte `ClamiSymTable` (in use, parent, list of variables, most recently used first). Table 0 is global and the
parent of everything; `Find` can be recursive through parents. A `ClamiVariable` is a 0x3c header (node, 40-byte name,
type, count, byteSize) followed by the data and the guard value 0x61626364; API pointers are to the data, the header is at
-0x3c. `Symtab_Resize` reallocates a variable, `Symtab_Rename` moves it, `Symtab_Dump` prints a table to the debug window.

## Status

- Annotated: 83/83 functions. Source: `clami/Symbol.c` (Symtab_*), `clami/Exec.c` (interpreter, compile driver).
- Not yet written: `clami/Code.c` (`Script_*`, 0050db50..00511800). Behaviour above comes from the types and the
  Ghidra output; check offsets in `ClamiCode`/`ClamiThread` against the disassembly before hooking.
