### 1. **Arithmetic Instructions**
   1. [**🧮 AAD**](🧮-AAD-Instruction) (ASCII Adjust AX Before Division)**[CHECKED]**
   2. [**🔢 AAM**](🔢-AAM-Instruction) (ASCII Adjust AX After Multiply)**[CHECKED]**
   3. [**🧮 ADC**](🧮-ADC-Instruction) (Add with Carry)**[CHECKED]**
   4. [**➕ ADD**](➕-ADD-Instruction) (Add)**[CHECKED]**
   5. [**⚖️ CMP**](⚖️-CMP-Instruction) (Compare)
   6. [**🔢 DAA**](🔢-DAA-Instruction) (Decimal Adjust AL after Addition)**[CHECKED]**
   7. [**🔢 DAS**](🔢-DAS-Instruction) (Decimal Adjust AL after Subtraction)**[CHECKED]**
   8. [**➗ DIV**](➗-DIV-Instruction) (Unsigned Divide)
   9. [**🧮IDIV**](🧮-IDIV-Instruction) (Signed Divide)
  10. [**✖️ IMUL**](✖%EF%B8%8FIMUL-Instruction) (Signed Multiply)
  11. [**✖️ MUL**](✖%EF%B8%8F-MUL-Instruction) (Unsigned Multiply)
  12. [**➖ NEG**](➖-NEG-Instruction) (Negate)
  13. [**➖ SBB**](➖-SBB-Instruction) (Subtract with Borrow)
  14. [**➖ SUB**](➖-SUB-Instruction) (Subtract)

### 2. **Logical Instructions**
  15.  [**🔗 AND**](🔗-AND-Instruction) (Logical AND)
  16.  [**🔄 NOT**](🔄-NOT-Instruction) (Logical NOT)
  17.  [**➕ OR**](➕-OR-Instruction) (Logical OR)
  18.  [**✅ TEST**](✅-TEST-Instruction) (Logical Compare)
  19.  [**❌ XOR**](❌-XOR-Instruction) (Logical Exclusive OR)

### 3. **Data Transfer Instructions**
  20.  [**⬇️ IN**](⬇%EF%B8%8F-IN-instruction) (Input from Port)
  21.  [**💾 INS**](💾-INS-Instruction) (Input String from Port)
  22.  [**➡️ LAHF**](➡%EF%B8%8F-LAHF-Instruction) (Load Status Flags into AH Register)
  23.  [**📐 LEA**](📐-LEA-Instruction) (Load Effective Address)
  24.  [**📦 LDS**](📦-LDS-Instruction) (Load DS with Far Pointer)
  25.  [**📦 LES**](📦-LES-Instruction) (Load ES with Far Pointer)
  27.  [**📦 MOV**](📦-MOV-instruction) (Move Data)
  28.  [**➡️ OUT**](➡%EF%B8%8F-OUT-Instruction) (Output to Port)
  29.  [**📤 POP**](📤-POP-Instruction)(Pop from Stack)
  30.  [**📥 PUSH**](📥-PUSH-Instruction) (Push to Stack)
  31.  **STOS** (Store String)
  32.  **XCHG** (Exchange Data)

### 4. **Control Transfer Instructions**
  33.  [**☎️ CALL**](☎️-CALL-Instruction) (Call Procedure)
  34.  **CBW** (Convert Byte to Word)
  35.  **CWD** (Convert Word to Doubleword)
  36.  **JCXZ** (Jump if CX Zero)
  37.  [**🔀 JMP**](🔀-JMP-Instruction) (Jump)
  37.1. [**🏃 Jxx**](🏃-Jxx-Instructions) (Conditional Jumps)
  38.  [**🔄 LOOP**](🔄-LOOP-Instruction) (Loop According to CX)
  39.  **NOP** (No Operation)
  40.  [**🔄 RET**](🔄-RET-Instruction) (Return from Procedure)
  41.  **SCAS** (Scan String)

### 5. **String Manipulation Instructions**
  42.  **CMPS** (Compare String)
  43.  **LODS** (Load String)
  44.  **MOVS** (Move String)
  45.  **SCAS** (Scan String)
  46.  **STOS** (Store String)

### 6. **Shift and Rotate Instructions**
   47. **ROL** (Rotate Left)
   48.  **ROR** (Rotate Right)
   49. **RCL** (Rotate Through Carry Left)
   50. **RCR** (Rotate Through Carry Right)
   51. **SAL/SHL** (Shift Arithmetic/Logical Left)
   52. **SAR** (Shift Arithmetic Right)
   53. **SHR** (Shift Logical Right)

### 7. **Bit Manipulation Instructions**
   54. **BT** (Bit Test)
   55. **BTC** (Bit Test and Complement)
   56. **BTR** (Bit Test and Reset)
   57. **BTS** (Bit Test and Set)

### 8. **Flag Control Instructions**
   58. [**🧹 CLC**](🧹-CLC-Instruction) (Clear Carry Flag)
   59. **CLD** (Clear Direction Flag)
   60. **CLI** (Clear Interrupt Flag)
   61. **CMC** (Complement Carry Flag)
   62. [**🚩 STC**](🚩-STC-Instruction) (Set Carry Flag)
   63. **STD** (Set Direction Flag)
   64. **STI** (Set Interrupt Flag)

### 9. **Processor Control Instructions**
   65. **HLT** (Halt)
   66. **WAIT** (Wait for Test)
   67. **ESC** (Escape to External Device)
   68. **LOCK** (Bus Lock Prefix)

### X. [🕵️‍♂️ Undocumented Instructions in 8086/8088](🕵%EF%B8%8F‍♂%EF%B8%8F-Undocumented-Instructions-in-8086-8088)

The Intel 8086 microprocessor, introduced in 1978, has a set of instructions that can be categorized into several groups. In total, the 8086 instruction set comprises **6х distinct instructions**, but each instruction can have multiple variants based on addressing modes and operand sizes.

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
