### 🔢 **AAM Instruction (ASCII Adjust AX After Multiply)**

![AAD Instruction](https://github.com/KirinDenis/Mystery-of-Base-Z-47-DOS-Game/blob/main/teach/Images/AAM.png)

**📝 Description:**
The `AAM` (ASCII Adjust AX After Multiply) instruction is used in the Intel 8086 microprocessor to adjust the result of a multiplication operation on unpacked BCD (Binary-Coded Decimal) numbers. This instruction is specifically designed to convert the result in the `AX` register into two separate unpacked BCD digits after a multiplication.

**🔧 **Syntax:  
```
AAM
```

**🛠️ **Operation:**  
When `AAM` is executed, it performs the following operation:
```
AH ← AL / 10
AL ← AL % 10
```
This means the contents of the `AL` register (lower byte of `AX`) are divided by 10. The quotient is stored in `AH`, and the remainder is stored back in `AL`.

**💡 Example Usage:**

[**Turbo Assembler Examples**](https://github.com/KirinDenis/Mystery-of-Base-Z-47-DOS-Game/blob/1537508a82e9581888b4de381f8611924dfbd78e/teach/Arithmetic/Arith.asm#L42)

Let's say you've multiplied two unpacked BCD numbers and the result is in the `AX` register. For example, if `AL` = `3Ch` (60 in decimal) before the `AAM` instruction, executing `AAM` will convert `60` to two separate BCD digits.

```assembly
	mov al, 0Ah  ; AL = 0Ah (10 in decimal)
	mov ah, 05h  ; AH = 05h (5 in decimal)
	mul ah       ; AX = AL * AH = 32h (50 in decimal)
	aam          ; AX = 0500h -> AH 05h, AL 00h -> Adjust AX for BCD

	mov ax,0010h ; AX = 16 decimal
        aam          ; AX = 0106h -> AH 01h, AL 06h -> Adjust AX for BCD 

        mov ax,00FFh
        aam         ; ERROR Parity Flag is UP
```

After this operation:
- `AL` = `0Ah` (10 in decimal)
- `AH` = `05h` (5 in decimal)
- `AX` = `0500h` (BCD representation of 50)

**📜 Historical Context:**

The `AAM` instruction is closely related to `AAD`, both of which were developed to facilitate operations on unpacked BCD numbers. BCD was commonly used in financial and commercial applications, where precise decimal arithmetic was necessary. The introduction of `AAM` simplified the process of converting binary results back into a format suitable for further BCD processing.

**🔎 Interesting Nuances:**

- **Fixed Divisor:** The `AAM` instruction always divides the value in `AL` by 10, meaning it specifically adjusts the result of operations on decimal numbers. Unlike general division instructions, you can't specify a different divisor.

- **Legacy Importance:** Though not frequently used today, `AAM` was vital in early computing environments where BCD arithmetic was a standard requirement, particularly in business and accounting software.

- **Specific to AX:** Like `AAD`, the `AAM` instruction operates only on the `AX` register, highlighting its design for a very specific use case.

💻 **Final Note:** The `AAM` instruction is a fascinating glimpse into how early processors like the 8086 handled decimal arithmetic in an era before floating-point units became standard. While it’s less relevant in modern programming, it remains an important part of the x86 legacy, ensuring compatibility with older software and demonstrating the complexity of early computational challenges.