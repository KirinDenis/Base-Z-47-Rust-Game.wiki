### 1. **Arithmetic Instructions**
   1. 🧮 [***ADD***](AAD-Instruction) (ASCII Adjust AX Before Division)
   2. 🔢 [***AAM***](AAM-Instruction) (ASCII Adjust AX After Multiply)
   3. **ADC** (Add with Carry)
   4. **ADD** (Add)
   5. **CMP** (Compare)
   6. **DAA** (Decimal Adjust AL after Addition)
   7. **DAS** (Decimal Adjust AL after Subtraction)
   8. **DIV** (Unsigned Divide)
   9. **IDIV** (Signed Divide)
  10. **IMUL** (Signed Multiply)
  11. **MUL** (Unsigned Multiply)
  12. **NEG** (Negate)
  13. **SBB** (Subtract with Borrow)
  14. - **SUB** (Subtract)

### 2. **Logical Instructions**
  15.  **AND** (Logical AND)
  16.  **NOT** (Logical NOT)
  17.  **OR** (Logical OR)
  18.  **TEST** (Logical Compare)
  19.  **XOR** (Logical Exclusive OR)

### 3. **Data Transfer Instructions**
  20.  **IN** (Input from Port)
  21.  **INS** (Input String from Port)
  22.  **LAHF** (Load Status Flags into AH Register)
  23.  **LEA** (Load Effective Address)
  24.  **LDS** (Load DS with Far Pointer)
  25.  **LES** (Load ES with Far Pointer)
  27.  📦 [**MOV**](MOV-instruction) (Move Data)
  29.  **OUT** (Output to Port)
  30.  **POP** (Pop from Stack)
  31.  **PUSH** (Push to Stack)
  32.  **STOS** (Store String)
  33.  **XCHG** (Exchange Data)

### 4. **Control Transfer Instructions**
  34.  ☎️ [**CALL**](CALL-Instruction) (Call Procedure)
  35.  **CBW** (Convert Byte to Word)
  41.  **CWD** (Convert Word to Doubleword)
  43.  **JCXZ** (Jump if CX Zero)
  44.  **JMP** (Jump)
  45.  **LOOP** (Loop According to CX)
  46.  **NOP** (No Operation)
  47.  **RET** (Return from Procedure)
  48.  **SCAS** (Scan String)

### 5. **String Manipulation Instructions**
  52.  **CMPS** (Compare String)
  53.  **LODS** (Load String)
  54.  **MOVS** (Move String)
  55.  **SCAS** (Scan String)
  56.  **STOS** (Store String)

### 6. **Shift and Rotate Instructions**
   58. **ROL** (Rotate Left)
   59.  **ROR** (Rotate Right)
   60. **RCL** (Rotate Through Carry Left)
   61. **RCR** (Rotate Through Carry Right)
   62. **SAL/SHL** (Shift Arithmetic/Logical Left)
   63. **SAR** (Shift Arithmetic Right)
   64. **SHR** (Shift Logical Right)

### 7. **Bit Manipulation Instructions**
   65. **BT** (Bit Test)
   66. **BTC** (Bit Test and Complement)
   67. **BTR** (Bit Test and Reset)
   68. **BTS** (Bit Test and Set)

### 8. **Flag Control Instructions**
   69. **CLC** (Clear Carry Flag)
   70. **CLD** (Clear Direction Flag)
    **CLI** (Clear Interrupt Flag)
    **CMC** (Complement Carry Flag)
    **STC** (Set Carry Flag)
    **STD** (Set Direction Flag)
    **STI** (Set Interrupt Flag)

### 9. **Processor Control Instructions**
    **HLT** (Halt)
    **WAIT** (Wait for Test)
    **ESC** (Escape to External Device)
    **LOCK** (Bus Lock Prefix)

The Intel 8086 microprocessor, introduced in 1978, has a set of instructions that can be categorized into several groups. In total, the 8086 instruction set comprises **69 distinct instructions**, but each instruction can have multiple variants based on addressing modes and operand sizes.

Here’s a brief overview of the main categories and some examples:

### 1. **Data Transfer Instructions (e.g., MOV, PUSH, POP)**
   - Used to transfer data between registers, memory, and I/O ports.

### 2. **Arithmetic Instructions (e.g., ADD, SUB, MUL, DIV)**
   - Perform basic arithmetic operations like addition, subtraction, multiplication, and division.

### 3. **Logical Instructions (e.g., AND, OR, XOR, NOT)**
   - Perform bitwise logical operations.

### 4. **Control Flow Instructions (e.g., JMP, CALL, RET, LOOP)**
   - Control the flow of execution within a program by jumping to different locations, calling procedures, or looping.

### 5. **String Instructions (e.g., MOVS, CMPS, SCAS)**
   - Operate on strings of data, such as copying, comparing, and scanning strings.

### 6. **Flag Control Instructions (e.g., CLC, STC, CLI, STI)**
   - Manipulate or control the CPU flags.

### 7. **Interrupt Instructions (e.g., INT, IRET)**
   - Handle interrupts and return from interrupt service routines.

### 8. **Processor Control Instructions (e.g., NOP, HLT, WAIT)**
   - Control the operation of the processor, such as halting or waiting for events.

### 9. **Miscellaneous Instructions (e.g., SAL, SHL, SAR)**
   - Perform various additional operations, like shifting bits.

Each instruction category includes various opcodes and variants, such as different addressing modes and operand sizes (8-bit, 16-bit, etc.). For example, `MOV` has variants for moving data between different registers and memory locations, as well as handling different sizes of data.

### Instruction Set Summary:

- **Data Transfer:** 14 instructions
- **Arithmetic:** 14 instructions
- **Logical:** 8 instructions
- **Control Flow:** 11 instructions
- **String Operations:** 7 instructions
- **Flag Control:** 8 instructions
- **Interrupts:** 2 instructions
- **Processor Control:** 5 instructions
- **Miscellaneous:** 4 instructions

Each of these instructions and their variants contribute to the overall functionality of the 8086 processor, providing a versatile set of tools for assembly language programming and low-level system operations.
