# Assembly Language

A comprehensive collection of Assembly Language programs demonstrating fundamental concepts of low-level programming and CPU architecture.

## Overview

This repository contains Assembly Language code examples covering basic to intermediate concepts. Assembly Language provides direct access to CPU operations and memory management, making it essential for understanding how computers actually execute code.

## Tech Stack

- **Language**: x86/x86-64 Assembly
- **Assembler**: NASM (Netwide Assembler) or GAS (GNU Assembler)
- **Architecture**: Intel x86 or x86-64
- **Platform**: Linux or Windows (depending on examples)

## Repository Structure

The repository contains assembly language programs organized by topic:

- **Syntax Examples** - Basic assembly syntax and directives
- **Registers and Memory** - Working with CPU registers and memory operations
- **Arithmetic Operations** - Mathematical computations in assembly
- **Loops** - Loop structures and control flow in assembly
- **Procedures** - Function calls and stack management
- **String Operations** - String manipulation and processing
- **Input/Output** - System calls for input and output
- **Data Structures** - Arrays and structured data in assembly

## Topics Covered

### Fundamental Concepts
- **Assembly Syntax**: Instructions, operands, labels, and directives
- **Registers**: General-purpose, special-purpose registers
- **Memory**: Memory addressing modes, stack operations
- **Data Types**: Bytes, words, doublewords, quadwords

### Control Flow
- **Conditional Jumps**: JMP, JE, JNE, JL, JG, JLE, JGE
- **Loops**: LOOP, LOOPNE, LOOPE instructions
- **Procedures**: CALL, RET, parameter passing
- **Stack**: PUSH, POP operations

### Operations
- **Arithmetic**: ADD, SUB, MUL, DIV, INC, DEC
- **Logical**: AND, OR, XOR, NOT
- **Bit Operations**: SHL, SHR, SAL, SAR
- **Comparisons**: CMP, TEST

### System Interaction
- **System Calls**: Using syscalls for OS interaction
- **I/O Operations**: Reading and writing data
- **String Operations**: String comparison, copying, searching

## Prerequisites

### Required Software
- NASM (Netwide Assembler) or GAS
- Linker (ld for Linux)
- Text Editor or IDE

### Installation

#### On Linux (Ubuntu/Debian):
```bash
sudo apt-get install nasm binutils
```

#### On Windows:
- Download NASM from https://www.nasm.us/
- Install MinGW for compilation tools
- Add to PATH

#### On macOS:
```bash
brew install nasm
```

## Assembly Syntax

### NASM Syntax Example
```nasm
section .data
    msg db "Hello", 0

section .text
    global main

main:
    mov eax, 1      ; syscall number for write
    mov edi, 1      ; file descriptor (stdout)
    mov rsi, msg    ; pointer to message
    mov rdx, 5      ; message length
    syscall         ; invoke system call
    
    mov eax, 60     ; syscall number for exit
    mov edi, 0      ; exit code
    syscall
```

## Compilation and Linking

### Assemble
```bash
nasm -f elf64 -o program.o program.asm
```

### Link
```bash
ld -o program program.o
```

### Run
```bash
./program
```

### Combined
```bash
nasm -f elf64 program.asm && ld -o program program.o && ./program
```

## Common Assembly Operations

### Loading Data into Registers
```nasm
mov eax, 5          ; Load immediate value
mov eax, [rsi]      ; Load from memory
mov eax, [rsi + 4]  ; Load with offset
```

### Arithmetic
```nasm
add rax, rbx        ; Addition
sub rax, rbx        ; Subtraction
imul rax, rbx       ; Multiplication
idiv rbx            ; Division (quotient in rax, remainder in rdx)
```

### Control Flow
```nasm
cmp rax, rbx        ; Compare
je label            ; Jump if equal
loop label          ; Decrement rcx and jump if not zero
```

### Stack Operations
```nasm
push rax            ; Push register to stack
pop rax             ; Pop from stack
call function       ; Call subroutine (pushes return address)
ret                 ; Return from subroutine
```

## Key File Categories

### Basic Programs
- Simple variable declarations
- Basic arithmetic operations
- Memory addressing examples

### Intermediate Programs
- Loop implementations
- Conditional logic
- Function calls and returns

### Advanced Programs
- String processing
- I/O operations
- Complex algorithms

## Learning Path

1. **Introduction**: Learn basic syntax and register usage
2. **Memory**: Understand addressing modes and data storage
3. **Arithmetic**: Practice mathematical operations
4. **Control Flow**: Master loops and conditional jumps
5. **Procedures**: Learn function calls and stack management
6. **Advanced**: Tackle string operations and I/O

## Architecture-Specific Notes

### x86 vs x86-64
- x86: 32-bit registers (eax, ebx, ecx, etc.)
- x86-64: 64-bit registers (rax, rbx, rcx, etc.) + 8 additional registers (r8-r15)

### Calling Conventions
- **System V AMD64 ABI** (Linux): First 6 integer arguments in rdi, rsi, rdx, rcx, r8, r9
- **Microsoft x64** (Windows): First 4 arguments in rcx, rdx, r8, r9

## Common Mistakes and Tips

- Remember to align stack to 16 bytes before syscall
- Don't forget to preserve caller-saved registers
- Use appropriate register sizes for operations
- Test with simple examples before complex ones
- Use GDB debugger to step through code

## Debugging

### Using GDB
```bash
gdb ./program
(gdb) run
(gdb) disassemble main
(gdb) register info
(gdb) step
(gdb) continue
```

## Resources

- [NASM Documentation](https://www.nasm.us/doc/)
- [Intel x86-64 Architecture Manual](https://www.intel.com/content/www/us/en/developer/articles/tool/oneapi-standalone-components.html)
- [GAS Assembler Documentation](https://sourceware.org/binutils/docs/as/)
- [System V AMD64 ABI](https://refspecs.linuxbase.org/elf/x86-64-abi-0.99.pdf)

## License

MIT License - See LICENSE file for details

## Author

Fizaan Ali

## Note

Assembly Language is platform and architecture specific. These examples are primarily for x86/x86-64 architecture with NASM syntax. Adaptation may be needed for other platforms or architectures.

