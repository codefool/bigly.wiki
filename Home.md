Welcome to the bigly wiki!

## Number
A number <i>x</i> is a positive integer with base <i>b</i> and magnitude <i>m</i>.

## Domain of a <i>x</i>
Given a positive number <i>x</i> with base b and magnitude m, x is at most (b^m - 1) and at least 0, or 0 <= <i>x</i> <= (b^m - 1)
b = 10, m = 2: x <= 10^2 - 1 <= 100 - 1 <= 99.
b = 2, m = 5:  x <= 2^5 - 1 <= 32 - 1 <= 31.

Conversely, the domain of a negative <i>x</i> is at most 0 and at least -(b^m - 1), or 0 >= <i>x</i> >= -(b^m - 1)

## Addition of positive <i>x</i>
When adding two positive <i>x</i>, the sum is at most 2b^m - 2 and at least 0, or 2b^m - 2 >= <i>x</i> >= 0
Proof: x1 + x2 <= (b^n - 1) + (b^n -1) <= 2(b^n - 1) <= 2(b^n) - 2
x1 = x2 = 0: 

b = 10, m = 2, x1 = 99, x2 = 99:
: x1 + x2 <= 2b^m - 2
: 99 + 99 <= 2(10^2) - 2
: 198 <= 2(100) - 2
: 198 <= 200 - 2
: 198 <= 198

b = 2, m = 5, x1 = 31, x2 = 31:
: x1 + x2 <= 2b^m - 2
: 31 + 31 <= 2(2^5) - 2
: 62 <= 2(32) - 2
: 62 <= 64 - 2
: 62 <= 62

Conversely, addition of two negative <i>x</i>, the sum is at lease -(2b^m - 2) and at most 0, or  0 >= <i>x</i>  >= -(2b^m - 2)


## Subtraction



