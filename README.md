# Assignment 2 – Register and Memory Operations Analyzer

## 1. Project Overview

I made this program using NASM x86-64 in SASM. My program works with processor registers, memory addresses, processor flags and bitwise operations.

I used different registers, moved values between them, worked with an array and tested different instructions. I also used the SASM debugger to check register and memory values.

## 2. Register Organization

I used general-purpose registers RAX, RBX, RCX and RDX to store and work with values.

I checked the relationship between different register sizes. For example, RAX contains EAX, AX, AH and AL. They are different parts of the same register.

I loaded `0x123456789ABCDEF0` into RAX and changed AL, AX and EAX.

Here are my results:

| Operation | RAX value |
|---|---|
| Initial value | 0x123456789ABCDEF0 |
| `mov al, 0x55` | 0x123456789ABCDE55 |
| `mov ax, 0x1122` | 0x123456789ABC1122 |
| `mov eax, 0xAABBCCDD` | 0x00000000AABBCCDD |

When I changed AL and AX, the other parts of RAX stayed the same. When I changed EAX, the upper 32 bits of RAX became zero.

I also worked with RBX, RCX and RDX and changed their smaller parts using BH, BL, CX, CH, CL, DH and DL.

I checked some special-purpose registers too:

- RIP – shows the address of the next instruction.
- RFLAGS – stores processor flags.
- RSP – points to the top of the stack.
- RBP – used as a base pointer.
- CS – code segment.
- DS – data segment.
- SS – stack segment.
- ES – extra segment.

I used the debugger in SASM to check register values.

### Register Screenshots

Register screenshots are located in the `screenshots` folder.

## 3. Addressing Modes

I used different addressing modes to access values.

**Register Addressing**

I moved a value from RBX to RAX using MOV.

**Immediate Addressing**

I put direct numbers into registers, for example:

`mov rcx, 100`

**Direct Memory Addressing**

I accessed the first element of the array directly using its label.

**Register Indirect Addressing**

I used LEA to load the address of the array into RBX. After that, I accessed the first element using `[rbx]`.

**Based-Indexed Addressing**

I used RBX as the base register and RCX as the index register to access the third element.

**Displacement Addressing**

I used an offset to access different elements of the array.

My array contains five values:

`numbers dq 10, 20, 30, 40, 50`

Each element takes 8 bytes because I used `dq`.

Here are the results stored in memory:

| Variable | Result |
|---|---:|
| direct_result | 10 |
| indirect_result | 10 |
| indexed_result | 30 |
| second_element | 20 |
| third_element | 30 |
| fifth_element | 50 |

I used the base address, index, scale and displacement to calculate the correct memory addresses.

### Memory Screenshots

Memory screenshots are located in the `screenshots` folder.

## 4. Processor Flags

I tested four processor flags: ZF, CF, SF and OF.

- ZF (Zero Flag) – becomes 1 when the result is zero.
- CF (Carry Flag) – shows a carry or borrow in unsigned operations.
- SF (Sign Flag) – shows the sign of the result.
- OF (Overflow Flag) – shows signed arithmetic overflow.

I used three arithmetic operations to check these flags.

### My Results

| Operation | Result | ZF | CF | SF | OF |
|---|---|---:|---:|---:|---:|
| 25 - 25 | 0x0 | 1 | 0 | 0 | 0 |
| 3 - 5 (16-bit) | 0xFFFE | 0 | 1 | 1 | 0 |
| 127 + 1 (8-bit) | 0x80 | 0 | 0 | 1 | 1 |

When I subtracted 25 from 25, the result was zero, so ZF became 1.

When I subtracted 5 from 3, CF became 1 because a borrow happened. SF also became 1 because the highest bit of the result was 1.

When I added 1 to 127 using an 8-bit register, the result became `0x80`. OF became 1 because the signed result was outside the 8-bit signed range.

I checked these values using the SASM debugger.

### Flags Screenshots

Flags screenshots are located in the `screenshots` folder.

## 5. Bitwise Operations

I used four bitwise instructions: AND, OR, XOR and NOT.

I worked with two values:

- `bit_a = 0x3C`
- `bit_b = 0x0F`

### Results

| Operation | Operand A | Operand B | Result |
|---|---|---|---|
| AND | 0x3C | 0x0F | 0x0C |
| OR | 0x3C | 0x0F | 0x3F |
| XOR | 0x3C | 0x0F | 0x33 |
| NOT | 0x3C | — | 0xC3 |

### Binary Representation

| Operation | Operand A | Operand B | Result |
|---|---|---|---|
| AND | 00111100 | 00001111 | 00001100 |
| OR | 00111100 | 00001111 | 00111111 |
| XOR | 00111100 | 00001111 | 00110011 |
| NOT | 00111100 | — | 11000011 |

AND keeps bits that are 1 in both values.

OR gives 1 if at least one bit is 1.

XOR gives 1 when the bits are different.

NOT changes every bit to its opposite. I also checked that NOT does not change processor flags.

I stored all results in memory using separate variables.

### Bitwise Screenshots

Bitwise screenshots are located in the `screenshots` folder.

## 6. Instructions to Compile and Run

I used the following environment:

- NASM x86-64
- SASM
- Windows
- Intel syntax

To run my program:

1. I opened SASM.
2. I opened `register_analyzer.asm`.
3. I selected x64 architecture.
4. I assembled and ran the program.
5. I used the debugger to check registers and memory.
6. I used breakpoints to check values after important instructions.

Source file: `src/register_analyzer.asm`

## 7. Reflection

I worked with different registers and checked how they are connected to each other. I also used different addressing modes to access values from memory. I tried accessing array elements using registers, indexes and offsets.

I tested processor flags after arithmetic operations and checked how AND, OR, XOR and NOT work with bits. Sometimes I had problems understanding register sizes and memory addresses, but I checked everything in SASM and fixed my mistakes. The debugger helped me see the register and memory values while the program was running.
