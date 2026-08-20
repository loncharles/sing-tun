# Fork patches — sing-tun

Ledger of every non-upstream commit on this fork. Each row corresponds to a
commit whose message ends with an `Origin:` trailer. Grep-able (see
`git log --grep 'Origin:'`) and machine-readable.

Conventions:
- `Origin: local` — commit authored here, not derived from another repo.
- `Origin: <name>-port <spec> <sha>` — commit ported from another fork; sha
  refers to the source commit.
- Commit subject prefix `[local]` or `[<name>-port <spec>]` matches the
  Origin: trailer for `git log --oneline` clarity.

## Current patch stack (on `rebase/v0.8.12-dev`, based on upstream `origin/dev` at `d677342`)

| Order | Origin | Purpose | Notes |
|-------|--------|---------|-------|
| 1 | local | Partition fwmark field for auto_redirect and routing_mark coexistence | Semantic re-application onto upstream's restructured `nftablesAddPreMatchRules` + `parsePreMatchPacket` — masked helpers (`maskedMetaMarkCmp`, `maskedCtMarkCmp`, `maskedMetaMarkSet`, `maskedMetaMarkSetWithCtCopy`) live in `redirect_nftables_rules.go`; callsites in `redirect_nftables.go` cover the four rules in `nftablesAddPreMatchRules` (Bypass, Reset-on-TCP, Already-tracked-bypass, and the AutoRedirectMarkMode-conditional `Already-tracked-input`); `nfqueue_linux.go` extracts `existingMark` from `attr.Mark` once and passes it as the 4th arg to every `setVerdict` call, so `AutoRedirectMarkMask` low bits are cleanly OR-composed with the routing_mark high bits at verdict-write time. |
