### ➖ **SUB Instruction: Subtraction**

The `SUB` instruction in the Intel 8086 architecture is used for **basic subtraction** of one operand from another. It subtracts the source operand (which can be a register, memory, or an immediate value) from the destination operand (register or memory) and stores the result back in the destination operand. Unlike `SBB`, `SUB` does not take the carry flag into account, making it suitable for simple subtraction operations where borrowing from previous operations is not necessary.

---

### How `SUB` Works

- **Operands**: `SUB` requires two operands:
  - **Destination**: The value that will be subtracted from.
  - **Source**: The value that will be subtracted.
  
The operation performed is:
```
Destination = Destination - Source
```

---

### Usage Example for SUB

```assembly
MOV AX, 1000h    ; Load AX with 1000h (hexadecimal for 4096)
MOV BX, 500h     ; Load BX with 500h (hexadecimal for 1280)
SUB AX, BX       ; AX = AX - BX = 1000h - 500h = B00h (hexadecimal 2816)
```

In this example, the `SUB` instruction subtracts the value in `BX` (1280) from the value in `AX` (4096), and stores the result (2816) back in `AX`.

---

### SUB with Immediate Value

You can also use an immediate value as the source operand for direct subtraction:

```assembly
MOV AX, 3000h    ; Load AX with 3000h (hexadecimal for 12288)
SUB AX, 2000h    ; AX = 3000h - 2000h = 1000h (hexadecimal for 4096)
```

Here, `SUB` directly subtracts the immediate value `2000h` from `AX`, resulting in `1000h` (4096 in decimal).

---

### **Flags Affected by SUB**

The `SUB` instruction affects the following CPU flags:

- **Carry Flag (CF)**: Set if there is a borrow from the subtraction (i.e., if the source operand is larger than the destination operand).
- **Overflow Flag (OF)**: Set if signed overflow occurs (i.e., if the result is too large or too small to fit in the destination operand).
- **Zero Flag (ZF)**: Set if the result of the subtraction is zero.
- **Sign Flag (SF)**: Set if the result is negative.
- **Parity Flag (PF)**: Affected according to the number of set bits in the result.
- **Auxiliary Carry Flag (AF)**: Set if there is a borrow from the lower 4 bits (nibble).

---

### Example with Flag Effects

Let’s explore how the flags behave after a subtraction that results in negative or zero:

```assembly
MOV AX, 1000h    ; Load AX with 1000h (4096 decimal)
MOV BX, 2000h    ; Load BX with 2000h (8192 decimal)
SUB AX, BX       ; AX = 1000h - 2000h = -1000h (F000h, -4096 in decimal)
```

In this case:
- **Carry Flag (CF)** will be set because a borrow occurred (AX was smaller than BX).
- **Overflow Flag (OF)** will not be set because the result fits within the allowed range for signed 16-bit integers.
- **Zero Flag (ZF)** will be clear since the result is not zero.
- **Sign Flag (SF)** will be set because the result is negative (`F000h` represents `-4096`).
- **Parity Flag (PF)** will be affected depending on the number of 1-bits in the result.

---

### Multi-Byte and Multi-Word Subtraction

For large number or multi-word arithmetic, `SUB` is typically used with `SBB` (Subtract with Borrow) to handle situations where the subtraction of the lower part of a number chain causes a borrow into the next higher word or byte.

---

### Conclusion

The `SUB` instruction is a fundamental tool for basic subtraction operations in the 8086 processor. It provides a straightforward mechanism to subtract two values while affecting several important CPU flags, which can then be used for conditional branching or further arithmetic operations. Combined with instructions like `SBB`, `SUB` can also be employed for multi-byte or multi-word subtraction, allowing for more complex arithmetic in assembly programming.