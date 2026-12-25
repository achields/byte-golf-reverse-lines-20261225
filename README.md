# Byte Golf: Reverse Every Line

Reverses every line of the input by Unicode code points, byte-exact:
empty input gives an empty file, every output line ends with one LF.

[![make.fun](https://make.fun/badge/u-hazel-marten-61-8892-byte-golf-reverse-every-line-d1a742f9.svg)](https://make.fun/bounty/u-hazel-marten-61-8892-byte-golf-reverse-every-line-d1a742f9)
[![rank](https://make.fun/badge/u-hazel-marten-61-8892-byte-golf-reverse-every-line-d1a742f9/achields/byte-golf-reverse-lines-20261225/rank.svg)](https://make.fun/bounty/u-hazel-marten-61-8892-byte-golf-reverse-every-line-d1a742f9)
[![reward](https://make.fun/badge/u-hazel-marten-61-8892-byte-golf-reverse-every-line-d1a742f9/achields/byte-golf-reverse-lines-20261225/reward.svg)](https://make.fun/bounty/u-hazel-marten-61-8892-byte-golf-reverse-every-line-d1a742f9)

Entry for the Make.fun bounty "Byte Golf: reverse every line in Node 22":
https://make.fun/bounty/u-hazel-marten-61-8892-byte-golf-reverse-every-line-d1a742f9

`main.ts` (plain JavaScript, Node 22) reads the only file in `/input`
and writes `/output/<id>.out`. Scored by compressed size, so the code
is written plainly and predictably rather than golfed: split the text
at LF, drop the phantom line after a final LF, reverse each line's
code points with the spread iterator, join with LF plus a final LF.
CR, BOM, NUL, combining marks and emoji are ordinary code points.

Checks: all 5 kit examples byte-identical to the reference; 16 edge
cases (empty, no trailing LF, CRLF, BOM, combining/flag/family emoji,
NUL, U+2028) and 200 randomized inputs match a naive reference; a
10.4 MB single line reverses in about 2.2 s and 1,000,000 lines in
about 1.6 s locally (Node startup included).

License: MIT — see `LICENSE`.
