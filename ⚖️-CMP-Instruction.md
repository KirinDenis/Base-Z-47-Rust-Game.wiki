### ⚖️ CMP Instruction 🛠️

**Purpose**:  
The `CMP` (Compare) instruction compares two operands by subtracting the second operand from the first. Although the result is not stored, the flags in the processor's status register are updated based on the outcome.

**Syntax**:  
```asm
CMP destination, source
```

**How it Works**:  
- **🧮 Subtracts** the source operand from the destination operand.
- **📊 Updates flags** in the status register:
  - **ZF** (Zero Flag) 🌑: Set if the result is zero, meaning the operands are equal.
  - **SF** (Sign Flag) ➖: Set if the result is negative, indicating the destination is less than the source in signed comparison.
  - **CF** (Carry Flag) ➕: Set if a borrow occurs, meaning the destination is less than the source in unsigned comparison.
  - **OF** (Overflow Flag) ⚠️: Set if there is an overflow in signed arithmetic, indicating a wrap-around in the result.

---

### 🕰️ **Historical Context**

#### **Early Comparisons:**
- Early computers like the **ENIAC** (1945) and **UNIVAC** performed comparisons using basic logic circuits integrated into their control hardware, marking the beginning of comparison operations in computing.

#### **IBM 704 (1954):**
- The IBM 704 introduced early comparison instructions, although they were more specialized than the CMP we see today. The CMP instruction evolved from these early forms of comparison logic.

#### **PDP-11 (1970):**
- The **PDP-11** by DEC introduced a more generalized approach to comparison with a dedicated CMP instruction, influencing later designs like the Intel 8080 and 8086.

#### **Intel 8080 and 8086:**
- The CMP instruction in the Intel 8080 (1974) and later in the 8086 (1978) allowed for more sophisticated software control, enabling complex conditional logic in assembly language programs.

---

### 🧩 **Common Usage with [**🏃 Jxx**](🏃-Jxx-Instructions) Instructions**

The CMP instruction is often used in tandem with conditional jump instructions, commonly referred to as **Jxx instructions**. These instructions evaluate the flags set by CMP to decide whether or not to jump to a different part of the code.

#### **Examples of Jxx Instructions:**

- **JE** (Jump if Equal) or **JZ** (Jump if Zero) 🌑:
  - Jumps if the Zero Flag (ZF) is set, meaning the two operands compared by CMP are equal.
  - ```asm
    CMP AX, BX
    JE label
    ```

- **JNE** (Jump if Not Equal) or **JNZ** (Jump if Not Zero) ✖️:
  - Jumps if the Zero Flag (ZF) is not set, meaning the operands are not equal.
  - ```asm
    CMP AX, BX
    JNE label
    ```

- **JG** (Jump if Greater) or **JNLE** (Jump if Not Less or Equal) ➕:
  - Jumps if the destination operand is greater than the source operand in signed comparison (SF == OF and ZF == 0).
  - ```asm
    CMP AX, BX
    JG label
    ```

- **JL** (Jump if Less) or **JNGE** (Jump if Not Greater or Equal) ➖:
  - Jumps if the destination operand is less than the source operand in signed comparison (SF ≠ OF).
  - ```asm
    CMP AX, BX
    JL label
    ```

- **JA** (Jump if Above) or **JNBE** (Jump if Not Below or Equal) ➕:
  - Jumps if the destination operand is greater than the source operand in unsigned comparison (CF == 0 and ZF == 0).
  - ```asm
    CMP AX, BX
    JA label
    ```

- **JB** (Jump if Below) or **JNAE** (Jump if Not Above or Equal) ➖:
  - Jumps if the destination operand is less than the source operand in unsigned comparison (CF == 1).
  - ```asm
    CMP AX, BX
    JB label
    ```

---

### 🎯 **More on Flags**

- **Zero Flag (ZF) 🌑**: 
  - Indicates equality. If CMP finds both operands equal, ZF is set to 1. If they are not equal, ZF is cleared to 0.
  - **Example**: 
    ```asm
    CMP AX, BX  ; if AX == BX, ZF = 1
    JE equal_label
    ```

- **Sign Flag (SF) ➖**: 
  - Reflects the sign of the result after the subtraction. If the result is negative, SF is set to 1.
  - **Example**: 
    ```asm
    CMP AX, BX  ; if AX < BX (in signed terms), SF = 1
    JL less_than_label
    ```

- **Carry Flag (CF) ➕**: 
  - Used mainly for unsigned comparisons. If there’s a borrow, CF is set to 1, indicating that the destination operand is less than the source operand.
  - **Example**: 
    ```asm
    CMP AX, BX  ; if AX < BX (in unsigned terms), CF = 1
    JB below_label
    ```

- **Overflow Flag (OF) ⚠️**: 
  - Set when the signed result is too large to fit in the destination operand’s size, indicating an overflow. This is crucial in signed arithmetic.
  - **Example**: 
    ```asm
    CMP AX, BX  ; if there is a signed overflow, OF = 1
    JO overflow_label
    ```

---

By using CMP together with [**🏃 Jxx**](🏃-Jxx-Instructions) instructions, programmers can create complex decision-making structures, loops, and conditional branches in assembly language. This pairing is fundamental to control flow in low-level programming and has been a staple of assembly languages since its inception.