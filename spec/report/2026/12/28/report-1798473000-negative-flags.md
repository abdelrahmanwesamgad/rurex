## Report on task: accept negative flags like `re`

### Done

- `flags` is a signed C int (`i32`) in every entry point and inside the
  crate, so a negative value is validated instead of raising
  `OverflowError`.
- Unknown high bits of a negative value are accepted; `TEMPLATE` and
  `DEBUG` are checked after the mode rules so `-1` reports `re`'s error.
- Added `tests/test_compile.py::test_negative_flags_like_re`.
- The new test failed on the old code and passes with the change; the Rust,
  Python, conformance and docs CI steps ran on Linux.

### Docs checked

- `spec/docs/api.md:65` — validation order and unknown bits — read
  `src/flags.rs:translate`; added the signed and negative-value rules.
- `spec/docs/architecture.md:24` — flags mirror `fix_flags` — read
  `src/flags.rs:translate`; still true.

### Future-task notes

- [open] `Pattern.__repr__` omits unnamed bits when a named flag is also
  set, so the repr of a `-256` pattern does not round-trip the value.
