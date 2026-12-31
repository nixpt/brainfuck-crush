# brainfuck-crush

A [Brainfuck](https://en.wikipedia.org/wiki/Brainfuck) interpreter written in
pure [Crush](https://github.com/nixpt/crush-ast), as a library capsule. Zero
capabilities: it never prints, reads files or touches the host, so a program
that imports it needs no grants for it.

It grew out of the single-file demo in
[awesome-crush](https://github.com/nixpt/awesome-crush/tree/main/brainfuck),
which predates working imports, growable arrays and `conv.chr`.

## Use

```toml
[[dependencies]]
name = "brainfuck"
git = "https://github.com/nixpt/brainfuck-crush"
tag = "v0.1.0"
```

```crush
import brainfuck { run, run_with, eval, check }

print(eval("++++++++[>++++++++<-]>+."))          // A

let r = run(",[.,]", "echo me")                   // r["output"] == "echo me"

let c = check("+[\n++]]")
// {ok: false, error: "unmatched ] at line 2, column 4", line: 2, col: 4}

let s = run_with("+[]", "", {"max_steps": 1000})
// s["ok"] == false, s["error"] == "step limit reached (1000 ops)"
```

## API

- `eval(src)` -- the output of `src` with no input. Throws on any error.
- `run(src, input)` -- `run_with(src, input, {})`.
- `run_with(src, input, opts)` -- returns
  `{ok, output, error, steps, ptr, tape}`. On an error `ok` is false, `error`
  says why, and `output` holds what the program printed before it stopped.
  Options, all optional:
  - `max_steps` (default 10000000): ops to execute before stopping.
  - `max_cells` (default 30000): how far right the tape may grow.
  - `eof`: what `,` stores once the input is used up: `"zero"` (default),
    `"keep"` (leave the cell alone) or `"minus_one"` (store 255).
- `check(src)` -- `{ok, error, line, col}`, the bracket check alone.
- `parse(src)` -- the compiled op list, `{ok, ops, args}`, or the same error
  shape as `check`.
- `strip(src)` -- `src` with every character except the eight commands removed.

## Semantics

- Cells are 8-bit and wrap (`-` on 0 gives 255).
- The tape starts with one cell and grows to the right; moving left of cell 0,
  or past `max_cells`, is an error.
- Every character other than `+ - < > . , [ ]` is a comment.
- Output is `conv.chr(cell)` and input is `conv.ord(char)`, so ASCII and
  Latin-1 text round-trip; an input character past U+00FF is an error.
- `steps` counts executed ops after folding (`+++` is one step), so it is
  smaller than the number of source commands run.

## Step quota

The Crush VM has its own step quota (1,000,000 by default), and one
interpreter op costs many VM steps. Run programs that use this library with a
higher `--max-steps` (the tests use `--max-steps unlimited`).

## Tests

```sh
./run-tests.sh
```

Checks that `src/brainfuck.crush` needs no capabilities, runs the unit tests
(classic programs, input and end of input, wrapping, tape growth, folding,
bracket errors with positions, pointer and step limits) and `crush-pkg check`.
CI runs the same script on Crush 0.16.0.

## License

MIT OR Apache-2.0, at your option. See LICENSE-MIT and LICENSE-APACHE.
