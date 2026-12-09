# AGENTS.md — statement-ofx

<!-- gen-agents-md v1 managed: begin (regenerate with scripts/gen-agents-md.py) -->
Generated 2026-12-09 from engineering-standards/estate.yml.

**What this is**: OFX 1.x bank-statement adapter producing recon-kit Statements. Signs become direction at the boundary; amounts go from decimal string to integer minor units without a float on the path (0.07 through a float is 6.999999999999999, and which way that rounds decides whether a line matches). OFX publishes the closing balance but not the opening, so the adapter derives it and records that the balance identity is trivial for this format. Scale is explicit because OFX does not declare it. Published 2026-10-07.

| Registry | |
|---|---|
| area | money |
| status | core |
| crates.io | `statement-ofx` |
| site | https://statement-ofx.wyattau.com/ |
| docs tier | k |

**Canon**: validation ladder and invariants live in engineering-standards/
AGENTS.md; fleet rules in ~/.config/opencode/instructions/; key pattern
in the estate-keys skill. Dogfood before writing: `gh search code --owner WyattAu`.
<!-- gen-agents-md v1 managed: end -->

<!-- hand-authored: preserved on regeneration -->
## Hard rules

- (repo-specific rules; what would break if an agent ignored them?)

## Known traps

- (lessons that cost real debugging time)
<!-- end hand-authored -->
