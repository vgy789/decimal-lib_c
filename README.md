[На русском 🇷🇺](README_RUS.md)

# Decimal Library

A C library for exact base-10 arithmetic without the rounding errors of binary floating-point numbers.

**Built:** July 9–August 18, 2024.

The custom `s21_decimal` type is suitable for calculations where decimal precision matters. It supports arithmetic, comparison, conversion, rounding and sign operations.

## Implementation highlights

- A number uses a 96-bit integer mantissa, a sign and a scale from 0 to 28.
- The public value fits into four 32-bit words.
- Intermediate calculations use an internal 192-bit `big_decimal`.
- Operands are scale-aligned before addition and comparison.
- Division is implemented with integer operations instead of `float` or `double`.
- Banker's rounding reduces oversized intermediate results to 96 bits.
- Operations report overflow and invalid input through error codes.

Supported range: ±79,228,162,514,264,337,593,543,950,335.

## Build and test

```bash
make
make test
make gcov_report
```

Use the library from the project root:

```c
#include "decimal/s21_decimal.h"
```

```bash
gcc example.c s21_decimal.a -I. -o example
```

Tests use Check; test cases are generated from `test/in` with `checkmk`.

## License

Apache License 2.0. See [LICENSE](LICENSE).
