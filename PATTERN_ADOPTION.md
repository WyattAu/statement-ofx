# PATTERN_ADOPTION

Pattern relationships for statement-ofx, declared against the WyattAu
pattern canon per references/adoption-format.md. Rows claim what the
code shows; patterns with no relationship here are omitted.

| Pattern | Status | Evidence |
|---|---|---|
| T1 | adopted | src/lib.rs:77 (parse_ofx_with_scale returns a typed recon_kit statement; signed decimal strings parse at src/lib.rs:171 and never construct a float) |
| P11 | partial | src/lib.rs:193 (fraction digits beyond the declared scale are an error, not a truncation; minor-unit rule only, no partition operator in this crate) |
| P64 | adopted | tests/properties.rs:39 (scale_never_silently_truncates; hostile record fields covered at tests/properties.rs:20) |
