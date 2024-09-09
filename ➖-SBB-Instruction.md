### ➖ **SBB Instruction: Subtraction with Borrow**

The `SBB` (Subtract with Borrow) instruction in the Intel 8086 architecture is used for **subtraction** with an additional borrow flag (CF - Carry Flag), which comes into play during multi-byte or multi-word arithmetic operations. This instruction is primarily used when performing chained or extended precision subtraction, where the result of a previous operation may influence the next subtraction.

#### How `SBB` Works

- **Operands**: The `SBB` instruction works with two operands (like registers or memory locations), and it subtracts the source operand and the value of the carry flag (CF) from the destination operand.
- **Operation**: The formula it performs is:  
  `Destination = Destination - Source - CF`
  
  The carry flag (CF) typically represents a "borrow" from a previous subtraction that didn’t result in enough digits.

---

### Usage Example for SBB

```assembly
MOV AX, 1000h   ; Load AX with 1000h (hexadecimal for 4096)
MOV BX, 500h    ; Load BX with 500h (hexadecimal for 1280)
CLC             ; Clear carry flag (CF = 0)
SBB AX, BX      ; AX = AX - BX - CF = 1000h - 500h - 0 = B00h (hexadecimal 2816)
```

In this simple example, `SBB` subtracts `BX` from `AX`, along with the carry flag (which is cleared in this case, so CF = 0). The result is stored back in `AX`.

---

### **Chained Subtraction (with Borrow)**

The power of `SBB` becomes apparent when performing extended precision subtraction, such as when subtracting two numbers larger than 16 bits. In such cases, `SBB` can handle the borrowing from a previous subtraction, effectively allowing multi-word arithmetic.

#### Multi-Word Subtraction Example:

```assembly
; Subtract two 32-bit numbers: 12345678h (in DX:AX) and 56789ABCh (in CX:BX)

MOV AX, 5678h   ; Load lower word of second number
MOV BX, 9ABCh   ; Load upper word of second number
MOV DX, 1234h   ; Load upper word of first number
MOV CX, 5678h   ; Load lower word of first number

SUB AX, BX      ; Subtract lower words (AX = AX - BX)
SBB DX, CX      ; Subtract upper words with borrow if SUB overflowed (borrow)
```

In this example, we are subtracting two 32-bit numbers by first subtracting their lower 16 bits (`AX - BX`), and then using `SBB` to subtract the upper 16 bits (`DX - CX`) while taking into account any borrow that might have occurred in the previous subtraction.

---

### Flags Affected by SBB

The `SBB` instruction affects several CPU flags that can be used to manage complex arithmetic operations:

- **Carry Flag (CF)**: Set if the result requires a borrow (i.e., if the source operand is larger than the destination operand).
- **Overflow Flag (OF)**: Set if signed overflow occurs.
- **Zero Flag (ZF)**: Set if the result is zero.
- **Sign Flag (SF)**: Set if the result is negative.
- **Parity Flag (PF)**: Affected according to the result.
- **Auxiliary Carry Flag (AF)**: Affected similarly to the carry flag, but for the lower 4 bits.

#### Example with Borrow

```assembly
MOV AX, 1000h   ; Load AX with 1000h
MOV BX, 2000h   ; Load BX with 2000h
STC             ; Set carry flag (CF = 1)
SBB AX, BX      ; AX = AX - BX - CF = 1000h - 2000h - 1 = EFFFh (-4097 in decimal)
```

Here, we explicitly set the carry flag (`STC`), so the `SBB` instruction subtracts `BX` from `AX` along with the carry flag. The result is `EFFFh`, which is the two’s complement representation of `-4097`.

---

### Conclusion

The `SBB` instruction is essential for handling subtraction in cases where borrowing from previous operations needs to be considered, particularly when working with multi-word or multi-byte values. By incorporating the carry flag, it ensures that extended precision arithmetic can be performed efficiently and accurately. Understanding how `SBB` interacts with flags and multi-step operations is crucial for developing advanced assembly code, particularly when dealing with large numbers or low-level arithmetic.