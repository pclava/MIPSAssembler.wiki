# Introduction
The assembler consists of a preprocessor and the actual assembler, which works in two passes.

# Directives
Directives are used by the preprocessor and assembler to structure the program. The supported directives are:
- `.eqv <name> <value>` : defines a symbolic constant, like `#define` in C
- `.data` : puts the following code in the data segment
- `.define <name> <value>` : does the same as `.eqv`
- `.globl <symbol>` : marks the symbol as a global symbol visible to other programs. If not defined in this program, the assembler assumes it will be defined in a different program and resolved by the linker.
- `.kdata` : puts the following code in the kernel data segment
- `.ktext` : puts the following code in the kernel text segment
- `.macro <name> <%arguments>` : defines a function macro. Arguments must begin with %. The following lines until the `.end_macro` directive will be inserted whenever the macro is invoked, with the arguments substituted.
- `.end_macro` : see .macro
- `.text` : puts the following code in the text segment. The assembler assumes code is in this segment unless another directive is provided

The file `pseudo.asm` in the root directory contains examples of how to use the `.define, .eqv, .macro` directives.

Within the data segment, other directives specify how data should be stored:
- `.align <0,1,2,3>` : aligns following data on the given boundary (0 for byte, 1 for halfword, 2 for word, 3 for doubleword)
- `.ascii` : saves the following arguments as non-null-terminated strings (see the section on strings)
- `.asciiz` : saves the following arguments as null-terminated strings (see the section on strings)
- `.byte` : saves the following arguments as bytes (arguments must fit within a byte)
- `.half` : saves the following arguments as halfwords (arguments must fit within two bytes)
- `.space <size>` : reserves a given number of bytes
- `.word` : saves the following arguments as words (arguments must fit within four bytes)

## Example
The following code demonstrates how these directives may be used:
```mips
.eqv newline 0x0a
.macro printchr %imm
    li  $v0, 4
    li  $a0, %imm
    syscall
.end_macro

.data
string: .asciiz "Hello, World!"

.text
# Print the string
la  $a0, string
li  $v0, 4
syscall

# Print a new line, using the symbolic constant and macro
printchr newline

# Exit
li  $v0, 10
syscall
```

# Constants and Identifiers
There are many ways to define constants. Numerical values can be passed in decimal or hexadecimal (with the `0x` prefix). Using double quotes, you can pass a numerical value by its character, such as "H" for the value 72. This also allows for the following escape sequences:
- `\---` for octal numbers (3 digits)
- `\X--` for hexadecimal numbers
- `\a, \b, \f, \n, \r, \t, \", \'`

**Registers** can be referred to by their name or number, but _must_ be preceded by $.

**Symbols** can be preceded by the `%hi` and `%lo` operators. For example, `lui $t0, %hi(str)` loads the high 16 bits of `str` into `$t0`.

The `%hi` and `%lo` operators can similarly be used with **numerical constants**. For example, `addiu $t0, $0, %lo(0x247F8DB1)` adds the low 16 bits (0x8DB1) to `$0` and puts the result in `$t0`.