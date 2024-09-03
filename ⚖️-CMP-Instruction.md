### ⚖️ CMP Instruction 🛠️

**Purpose**:  
The `CMP` (Compare) instruction is used to compare two operands by subtracting the second operand from the first. The actual result of the subtraction is not stored, but the processor's status flags are updated to reflect the outcome, which can influence the flow of the program.

**Syntax**:  
```asm
CMP destination, source
```

**How it Works**:  
- **🧮 Subtracts** the source operand from the destination operand.
- **📊 Updates flags** (but does not store the result):
  - **ZF** (Zero Flag) 🌑: Set if the result is zero.
  - **SF** (Sign Flag) ➖: Set if the result is negative.
  - **CF** (Carry Flag) ➕: Set if there’s a borrow (i.e., the destination is smaller than the source).
  - **OF** (Overflow Flag) ⚠️: Set if there’s signed overflow.

---

### 🕰️ **Historical Context**

#### **Early Comparisons:**
- The concept of comparing values in computing predates the CMP instruction. Early computers like the **ENIAC** (1945) and **UNIVAC** used basic logic circuits to perform subtraction for comparison, but these were often built into the control flow hardware itself, not as standalone instructions.

#### **IBM 704 (1954):**
- The IBM 704, one of the earliest commercial computers, had an instruction called `TSX` (Test and Set Index Register), which served a similar purpose but was more specialized. Direct comparisons were often done using subtraction and conditional branching.

#### **PDP-11 (1970):**
- The CMP instruction as we know it began appearing in systems like the **PDP-11**, a minicomputer from DEC. The PDP-11 introduced a more general-purpose assembly language with dedicated comparison instructions, laying the groundwork for the CMP instruction in later CPUs.

#### **Intel 8080 and 8086:**
- The Intel 8080 (1974) featured a CMP instruction, allowing for more sophisticated control flows in software. The 8086 (1978) refined this with more complex flag handling, enabling more advanced conditional branching, crucial for the software of the time.

**Example on 8086**:  
```asm
CMP AX, BX
```
- Compares the values in the AX and BX registers.
- If `AX == BX`, the Zero Flag (ZF) is set.
- If `AX > BX`, neither ZF nor CF is set.
- If `AX < BX`, the Carry Flag (CF) is set.

**Usage**:
- Commonly used with conditional jump instructions like `JE`, `JNE`, `JG`, etc.
- Essential for loops, conditionals, and branching logic.

