# Fork rebase log — sing-tun

Running record of upstream rebase events. Each entry documents what upstream
tag/commit the fork was re-grafted onto, what conflicts required manual
resolution, and how the ported patches behaved.

## 2026-08-20 — Rebase feat/masked-mark-coexistence → rebase/v0.8.12-dev

**Old base**: `e5d2fab` (upstream commit, previously our fork root — squashed
initial-import style)

**New base**: `d677342` — `origin/dev` HEAD at rebase time. Chosen because
sing-box v1.14.0-beta.8's `go.mod` references
`v0.8.12-0.20260805001200-da24acaf4de3`, and that commit lives on `dev`; `main`
does not carry it. `d677342` is a few commits ahead of the referenced commit
but includes the same `gtcpip/` package tree upstream sing-box needs.

**Old branch**: `feat/masked-mark-coexistence` — kept in place, not touched.
**New branch**: `rebase/v0.8.12-dev` — new work lands here.

**Local commits carried over**:
- `240481b` (author Lon Lundgren, 2026-05-13) — Partition fwmark field.
  Re-applied as `be3b0c7`.

**Cherry-pick conflicts (semantic resolution)**:
- `redirect_nftables_rules.go` — 1 hunk. Upstream removed a stale trailing
  comment; our patch replaces the inline expression list with a helper call
  (`maskedMetaMarkSetWithCtCopy`). Took our helper form; the helper's masked
  bitwise ops preserve the routing_mark high bits that the inline form loses.
- `redirect_nftables.go` — 1 hunk with a large add/add region. Upstream
  restructured the auto_redirect chain: the L4PROTO check comparison flipped
  from `Neq(TCP) → return` to `Eq(TCP) → continue`, and the Bypass/Reset/
  Already-tracked mark rules moved out of this location into
  `nftablesAddPreMatchRules`. Resolution: took upstream's L4PROTO form; deleted
  the mark rules from this location; separately updated the four moved rules
  in `nftablesAddPreMatchRules` (Bypass, Reset-on-TCP, Already-tracked-bypass,
  AutoRedirectMarkMode-conditional Already-tracked-input) to use the masked
  helper form. The Already-tracked-input rule is new upstream and did not
  exist when 240481b was originally authored; masking it kept the invariant
  uniform.
- `nfqueue_linux.go` — 3 hunks. Upstream introduced `parsePreMatchPacket` for
  packet parsing and a `JudgeFlow` verdict-based interface, replacing the old
  IPv4/IPv6 branching + error-based `PrepareConnection`. Resolution: took
  upstream's structure wholesale; inserted the `existingMark` extraction once
  right after the packet-nil check; changed every `h.setVerdict` call in
  `handlePacket` to the 4-arg form, passing `existingMark` (irrelevant when
  mark==0, honored when mark!=0).

**Build verification**: `go build ./...` clean on Darwin.
**Test suite**: `go test ./...` — all packages pass (2 packages with real
tests: `internal/checksum_test` [ok, 0.264s], `ping` [ok, 2.230s]; others
have no test files).

**Result commit**: `be3b0c7` on `rebase/v0.8.12-dev`.
