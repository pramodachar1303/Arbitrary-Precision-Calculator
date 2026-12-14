# Arbitrary Precision Calculator (APC)

An **Arbitrary Precision Calculator** implemented in C using **Doubly Linked Lists (DLL)** to perform arithmetic operations on large signed integers beyond the limits of standard C data types.

---

## Objective

Standard integer types in C (`int`, `long`, `long long`) have fixed bit widths and overflow when dealing with very large numbers. This project overcomes that limitation by storing each decimal digit in a dynamically allocated doubly linked list node, enabling arithmetic on integers of arbitrary length via command-line arguments.

---

## Features

- **Supported Operations**:
  - Addition (`+`)
  - Subtraction (`-`)
  - Multiplication (`*`, `x`, `X`)
  - Integer Division (`/`)
- **Signed Arithmetic**: Supports optional `+` and `-` prefixes on both operands and handles sign combinations cleanly (including `-0` suppression).
- **Input Validation**: Checks argument count, operator validity, empty or sign-only operands, non-digit characters, and division by zero.
- **Memory Management**: Dynamically allocates digit nodes and frees all operand, intermediate, and result lists before exiting.

---

## How It Works

1. **Command-Line Validation (`cla_validation`)**:
   Verifies that exactly 4 arguments are passed (`<program> <operand1> <operator> <operand2>`), the operator is valid, both operands contain only an optional leading `+`/`-` followed by digits, and the divisor is not zero when dividing.
2. **Doubly Linked List Representation (`create_list`, `remove_pre_zeros`)**:
   Each operand's digits are stored one digit per node (`head` points to the Most Significant Digit, `tail` points to the Least Significant Digit). Leading zeros are stripped while preserving a single `0` node when the value is zero.
3. **Sign Resolution & Operation Dispatch (`main.c`)**:
   - Signs (`sign1`, `sign2`) are separated from magnitudes.
   - Addition and subtraction handle mixed signs by comparing magnitudes (`compare_list`) and routing to either `addition()` or `subtraction()`.
   - Multiplication and division compute the result sign as positive when signs match and negative when they differ.
4. **Arithmetic Algorithms**:
   - **Addition (`addition.c`)**: Traverses from `tail` to `head` summing digits with carry propagation.
   - **Subtraction (`subtraction.c`)**: Traverses from `tail` to `head` subtracting the smaller magnitude from the larger magnitude with borrow propagation.
   - **Multiplication (`multiplication.c`)**: Multiplies digit-by-digit with carry, appends positional zeros, and accumulates partial products using `addition()`.
   - **Division (`division.c`)**: Performs digit-by-digit long division from `head` to `tail` using repeated `subtraction()`.
5. **Output & Cleanup**:
   Prints the final signed result and deallocates all linked lists with `delete_list()`.

---

## Project Structure

| File | Description |
| :--- | :--- |
| `apc.h` | Node structure definition, constants (`SUCCESS`, `FAILURE`, `SAME`, `OPERAND1`, `OPERAND2`), and function prototypes |
| `main.c` | Entry point, sign handling, operation dispatch, result display, and memory cleanup |
| `apc.c` | Argument validation, DLL insertion/deletion helpers, list comparison, length calculation, and leading-zero removal |
| `addition.c` | Arbitrary-precision addition (`addition`) |
| `subtraction.c` | Arbitrary-precision subtraction (`subtraction`) |
| `multiplication.c` | Arbitrary-precision multiplication (`multiplication`) |
| `division.c` | Arbitrary-precision integer division (`division`) |

---

## Compilation & Usage

### Compile

```bash
gcc *.c -o a.out
```

### Run

```bash
./a.out <operand1> <operator> <operand2>
```

> **Note:** When using `*` in bash/Linux shells, quote or escape it (`'*'` or `\*`) or use `x` / `X` to prevent shell wildcard expansion.

### Examples

```bash
./a.out 12345678901234567890 + 98765432109876543210
# Result: 111111111011111111100

./a.out -1234 - +123
# Result: -1357

./a.out 123456 x 654321
# Result: 80779853376

./a.out 1000000000 / -10
# Result: -100000000
```
