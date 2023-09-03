# The fixed type

The fixed type is a 16 bit number with 8 fractional bits.

There are some functions declared in `fixed.c` for working with fixed numbers. These are the following:
- add (it is the same as using the `+` operator)
- sub (it is the same as using the `-` operator)
- abs
- sign


There are also other functions defined but they shouldn't be used as they aren't efficient enough.

- mul
- div
- sqr
- sqrt
- rotate

# BCD functions

There are functions defined for BCD addition and subtraction in `fixed.c`.
- addBCD
- subBCD

Binary Coded Decimals are stored as an array of `uint8_t` values for digits.