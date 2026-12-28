## Report on task: no panic on non-ASCII pattern errors

### Done

- `src/error.rs`: the duplicate-group scan compares bytes, and the
  unknown-extension message reads characters, so neither slices a string
  inside a multibyte character (#127, #135).
- Added tests for both to `tests/test_error_parity.py`.

### Future-task notes

- [open] `group_redefinition` remembers only the first named group, so
  `(?P<a>x)(?P<b>y)(?P<b>z)` reports `was group 1` where `re` says 2. It
  also counts a `(` inside a character class as a group.
