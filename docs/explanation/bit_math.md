# Bit-Math: The Physics of Hardware Emulation

In hardware emulation, bit utility functions serve as the **"Physics of the Universe."** Without them, your computer would not behave like an 8-bit machine; it would behave like a Python script.

## The Foundation

In the **Ports & Adapters** architecture, the utilities are the most "downstream" dependency. 

*   The **ALU** depends on bit_math.
*   The **Registers** depend on bit_math.
*   The **RAM** depends on bit_math.

Building the ALU first without these utilities would lead to significant technical debt; we would eventually have to rewrite its logic once we realized Python's arbitrary-precision math doesn't match fixed hardware math.

## Python vs. Hardware

The biggest challenge in Python emulation is that Python integers are "infinite."

*   **Hardware:** In an 8-bit register, `255 + 1` equals `0` (Overflow).
*   **Python:** In a script, `255 + 1` equals `256`.

Without utility functions to "clamp" or "wrap" these values, the emulator's Program Counter would eventually hit `257`, `258`, etc., and crash because it exceeded the 8-bit memory limit.

---

## Core Concepts

### 1. Why is an 8-bit register limited to 255?
An "8-bit" register means there are exactly 8 physical wires that can either be "on" (1) or "off" (0). 
The maximum value is represented as `11111111` in binary. 
Calculation: $2^7 + 2^6 + 2^5 + 2^4 + 2^3 + 2^2 + 2^1 + 2^0 = 128 + 64 + 32 + 16 + 8 + 4 + 2 + 1 = 255$.
Once you add 1 to 255, the physical wires have no place to store the "carry" bit, so the register rolls back to `00000000`.

### 2. What is Clamping?
Clamping (or Wrapping) is the process of forcing a number to stay within a specific range. In our case, we ensure every result is between `0` and `255`. If a calculation results in `256`, we "clamp" it back to `0`.

### 3. What is Masking?
Masking is a bitwise technique used to isolate or "filter" specific bits. We use the **Bitwise AND** operator (`&`) with the hexadecimal value `0xFF` (which is `11111111` in binary).
```python
def to_8bit(value):
    """The 'Physics' function that forces Python to behave like an 8-bit chip."""
    return value & 0xFF
```
If `value` is `256` (`100000000`), the mask `0xFF` (`011111111`) wipes out everything except the last 8 bits, resulting in `0`.

### 4. Zero, Carry, and Negative Flags
CPU Flags are single-bit "notes" the CPU makes after an operation so it can make decisions later (like `IF` statements in code).
*   **Zero Flag (Z):** Set to `1` if the result of an operation is exactly `0`. Important for checking equality.
*   **Carry Flag (C):** Set to `1` if an addition exceeded `255` or a subtraction required a "borrow" (went below `0`). It tracks the "lost" bit.
*   **Negative Flag (N):** In signed math, the 7th bit (Most Significant Bit) indicates the sign. If this bit is `1`, the flag is set.

### 5. Signed Numbers (Two's Complement)
Hardware doesn't have a "+" or "-" sign. Instead, it uses a system called **Two's Complement**.
The 8-bit range is split: 
*   `0` to `127` are positive.
*   `128` to `255` represent negative numbers (`255` is `-1`, `254` is `-2`, etc.).
This allows the same hardware circuitry to perform both addition and subtraction.

### 6. Bit-Packing
Bit-packing is the process of taking individual boolean states (e.g., 8 different "On/Off" switches) and combining them into a single 8-bit integer. This is how a CPU's "Status Register" works—it packs the Zero, Carry, and Negative flags into one byte for efficiency.

---

## Utility Responsibilities
Our `bit_math.py` functions will handle:
1. **Truncation:** `result & 0xFF`.
2. **Flag Detection:** Checking the state of the result.
3. **Packing/Unpacking:** Converting between integers and lists of bits.
