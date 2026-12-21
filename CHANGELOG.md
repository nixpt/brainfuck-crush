# Changelog

## 0.1.0

First release, grown from the single-file demo in
[awesome-crush](https://github.com/nixpt/awesome-crush/tree/main/brainfuck).

- A library instead of a demo: `parse`, `check`, `strip`, `run`, `run_with`, `eval`. Nothing prints; zero capabilities.
- Runs of `+ -` and `< >` fold into one op, `[-]` and `[+]` become one clear op, and brackets are matched once up front (the demo rescanned on every jump).
- The tape grows to the right on demand (default limit 30000 cells) instead of a fixed 32 cells, and moving left of cell 0 is an error instead of being clamped.
- `,` reads from an input string; end of input stores 0, keeps the cell, or stores 255 (`eof` option).
- Output covers every byte value through `conv.chr`, not just printable ASCII.
- Unmatched brackets are reported with line and column; a step limit stops runaway programs and keeps the output printed so far.
