<div align="center">
  <img src="assets/oss-ecosystem.svg" alt="chuanfeng-he Open Source Engineering Portfolio" width="100%" />
</div>

<br/>

I maintain zero-dependency Python developer infrastructure, AI coding-agent security & verification gateways, and real-time embodied-robotics safety tooling — and contribute bug fixes and regression suites to upstream open-source ecosystems.

---

### Flagship Maintained Open-Source Projects

| Project | Domain | Highlights & Ecosystem Integration |
| :--- | :--- | :--- |
| **[ctxwarden](https://github.com/chuanfeng-he/ctxwarden)** | AI Agent Security & SARIF Firewall | Bidirectional prompt-injection (`SEC001`–`SEC008`), MCP Lethal-Trifecta (`MCP001`), outbound privacy airlock (`PRV001`–`PRV006`) & `AGENTS.md` context-rot scanner (`v0.1.1` released). Live GitHub Code Scanning SARIF v2.1.0 + Codex automated PR triage. Indexed on TensorBlock MCP Index. |
| **[portradar](https://github.com/chuanfeng-he/portradar)** | Local Network & Process Infrastructure | Cross-platform listening-socket, *"Why Is This Running?"* process-ancestry, Git-repo attribution, and `0.0.0.0` wildcard exposure auditor (`PRAD001`–`PRAD008`, `v0.1.1` released) with live dark-glass Web Flight-Deck & read-safe `stdio` MCP server. Indexed on TensorBlock MCP Index. |
| **[vla-governor](https://github.com/chuanfeng-he/vla-governor)** | Embodied AI & VLA Robotics | Real-time Vision-Language-Action chunk temporal ensembler, C1 quintic/cubic latency stitcher, 6/7-DoF kinematic safety shield, and 3D browser Dual-Arm Flight-Deck (`SO-101`, `ALOHA`, `Franka`, `Baxter`). Indexed on TensorBlock MCP Index & Awesome-MCP-List. |
| **[sqljsonl](https://github.com/chuanfeng-he/sqljsonl)** | Data & Transcript Analytics | Zero-dependency SQLite JSON1 + FTS5 full-text SQL engine and local Web Studio for querying multi-gigabyte `.jsonl` / `.jsonl.gz` streams and coding-agent transcripts. Indexed on TensorBlock MCP Index & Awesome-MCP-List. |
| **[honestdiff](https://github.com/chuanfeng-he/honestdiff)** | AI PR Anti-Cheat & Verification | AST git-diff analyzer detecting test reward-hacking (deleted assertions, skipped tests, swallowed exceptions, lint suppressions `HD001`–`HD008`) and mapping 2-hop reverse-import blast radius. |
| **[urdf-xray](https://github.com/chuanfeng-he/urdf-xray)** | Robot Simulation & Physics Linting | Zero-ROS2 browser 3D URDF joint-slider & camera-frustum viewer, MuJoCo/Isaac SPD inertia-tensor physics linter (`URDF001`–`URDF010`), and analytical `SE(3)` forward-kinematics MCP server. Indexed on TensorBlock MCP Index. |

<details>
<summary><b>Additional Maintained Developer & Research Tools (7 repositories)</b></summary>
<br/>

- **[tex2skill](https://github.com/chuanfeng-he/tex2skill)** — Deterministic arXiv & LaTeX paper compiler expanding `\newcommand` macros and extracting equations, algorithms, and GFM tables into progressive-disclosure `SKILL.md` bundles + Web Studio + MCP.
- **[ddlcanvas](https://github.com/chuanfeng-he/ddlcanvas)** — Multi-dialect SQL DDL (`PostgreSQL`, `MySQL`, `SQLite`) & live `.db` Sugiyama ER diagram SVG generator, FK/missing-index migration doctor (`DDL001`–`DDL008`), and topological synthetic seed MCP server.
- **[openapideck](https://github.com/chuanfeng-he/openapideck)** — OpenAPI 3.0/3.1 contract breaking-change diff auditor (`OAS001`–`OAS008`), stateful CRUD mock server with fault/latency injection, and SSRF-guarded API-to-MCP bridge.
- **[regexrail](https://github.com/chuanfeng-he/regexrail)** — Pure-Python regular expression AST parser, vector SVG railroad diagram renderer, and Thompson-NFA catastrophic backtracking (ReDoS) static analyzer (`REDOS001`–`REDOS004`).
- **[ttftstat](https://github.com/chuanfeng-he/ttftstat)** — `httpstat` meets `hyperfine` for LLM and SSE streaming APIs: socket-to-token phase waterfall, true TTFT, reasoning-phase duration, and p50/p95/p99 inter-token tail jitter.
- **[mcp-heist](https://github.com/chuanfeng-he/mcp-heist)** — Playable 10-vault local browser & terminal security sandbox teaching MCP indirect prompt injection, tool-description poisoning, rug-pull servers, and defense-in-depth architecture patching.
- **[repobiome](https://github.com/chuanfeng-he/repobiome)** — Offline CSS-animated SVG codebase ecosystem terrarium and structural telemetry visualizer.

</details>

---

### Selected Upstream Open-Source Contributions

- **[Imbad0202/academic-research-skills#1322](https://github.com/Imbad0202/academic-research-skills/pull/1322)** *(Merged · 61.3k+ ★)* — Fixed unquoted invalid YAML date/timestamp crashes (`ValueError`) in the Obsidian literature-corpus adapter so malformed notes route cleanly to the schema-validated rejection log without aborting vault imports.
- **[handsomestWei/patent-disclosure-skill#53](https://github.com/handsomestWei/patent-disclosure-skill/pull/53)** *(Merged · 14.5k+ ★)* — Fixed unreachable disjunctive multi-claim reference parsing, reversed-range validation, and incremental `claim_map` self/forward-reference masking in `audit_claims.py`.
- **[miqdadbadjuber/anti-slop](https://github.com/miqdadbadjuber/anti-slop/commits/main/?author=chuanfeng-he)** *(6 PRs Merged — Top #3 Contributor: [#92](https://github.com/miqdadbadjuber/anti-slop/pull/92), [#93](https://github.com/miqdadbadjuber/anti-slop/pull/93), [#94](https://github.com/miqdadbadjuber/anti-slop/pull/94), [#95](https://github.com/miqdadbadjuber/anti-slop/pull/95), [#96](https://github.com/miqdadbadjuber/anti-slop/pull/96), [#97](https://github.com/miqdadbadjuber/anti-slop/pull/97) · 11.7k+ ★)* — Sustained core `antislop-pixel` visual-verification pipeline engineering across `record.py`, `render.py`, `gate.py`, `shots.py`, `spec.py`, and `measure.py` (adaptive keyframe scroll coverage, `#fragment` URI & `--strict` canvas gates, stale-render & batch target guards, small-slice overlap & `--crop` bounds validation, `rgba()`/CSS Color 4 token normalization, and `--offline` text/color drift gates).
- **[jaredpalmer/kev#319](https://github.com/jaredpalmer/kev/pull/319)** *(Merged · 10.9k+ ★)* — Applied scored-cohort and `drop_ids` filtering to `versus` reference panels in `kev.rounds.compare` so Round 29 paired-bootstrap evaluations match committed reference cohorts.
- **[mli/autocut#148](https://github.com/mli/autocut/pull/148)** *(Merged · 7.9k+ ★)* — Prevented `--to-md` (`trans_srt_to_md`) from overwriting existing edited Markdown files without `--force`, preserved `pathlib.Path` support, and propagated invalid non-`.srt` CLI exits cleanly.
- **[XuehaiPan/nvitop#246](https://github.com/XuehaiPan/nvitop/pull/246)** *(Merged · 7.3k+ ★)* — Fixed `NA` / `NaN` per-process GPU memory propagation (Windows WDDM / MIG) in `select_devices(..., free_accounts=...)` and `nvisel --account-as-free`.
- **[ACE-Music/ACE-Music-V1-Flash#231](https://github.com/ACE-Music/ACE-Music-V1-Flash/pull/231)** *(Merged · 7.0k+ ★)* — Fixed enharmonic single-accidental chord spelling, `K:` clef/staff modifier preservation, `::` repeat-bar accidental resets, and inline `[V:...]` voice tracking in ABC score transposition.
- **[subframe7536/maple-font#895](https://github.com/subframe7536/maple-font/pull/895)** *(Confirmed & Tracked in #896 · 30.4k+ ★)* — Identified CFF/CFF2 `.otf` `KeyError: 'glyf'` crash in browser feature freezing and contributed CID-keyed CFF/CFF2 verification test cases adopted to validate the upcoming WASM font engine rewrite.
- **[citrolabs/ego-lite#1000](https://github.com/citrolabs/ego-lite/issues/1000)** *(28.8k+ ★)* — Diagnosed and supplied a tested patch for Linux coarse-timestamp VFS inode-reuse stale cache reads in `PageLedgerStore` immutable snapshot mode.
- **[AgriciDaniel/claude-obsidian#238](https://github.com/AgriciDaniel/claude-obsidian/pull/238)** *(17.3k+ ★)* — Fixed `.gitignore` `WM_PATHNAME` bracket character-class path-separator boundaries, leading `]` / backslash escapes, and trailing-space parity in `claude_obsidian/gitignore.py`.
- **[Anionex/banana-slides#695](https://github.com/Anionex/banana-slides/pull/695)** *(16.2k+ ★)* — Enforced `pages_order` permutation completeness and uniqueness before mutating project/page state (`Fixes #686`) so partial updates cannot introduce duplicate `order_index` values.
- **[Hut-hzf/ung220z-tool#78](https://github.com/Hut-hzf/ung220z-tool/pull/78)** *(8.8k+ ★)* — Fixed randomized PTY delimiter framing, non-`/ #` prompt stripping, command-echo substring false matches, and `IAC IAC` unescaping in `ontkit/core.py`.
- **[HKUDS/AgentPilot#140](https://github.com/HKUDS/AgentPilot/pull/140)** *(8.2k+ ★)* — Preserved BM25 ranking signals, partial lexical token boosts, and zero-score noise filtering for multi-word local skill queries (`Fixes #115`).
- **[MinishLab/semble#356](https://github.com/MinishLab/semble/pull/356)** *(6.6k+ ★)* — Enforced `filter_languages` and `filter_paths` intersection, empty-match short-circuiting, and `selector`-scoped symbol-definition reranking in `SembleIndex.search`.
- **[kalil0321/reverse-api-engineer#221](https://github.com/kalil0321/reverse-api-engineer/pull/221)** *(6.3k+ ★)* — Aborted active OpenCode sessions/subagents and unblocked concurrent prompt waits on fatal SSE `/event` stream failures, non-2xx responses, and premature EOF.
- **[NousResearch/hermes-agent-self-evolution#510](https://github.com/NousResearch/hermes-agent-self-evolution/pull/510)** *(6.0k+ ★)* — Preserved exact `Fraction` rational group averages through validation/test tie-breaks and paired sign-flip permutation p-value gates in `evolution/targets/gate.py`.
- **[mcncarl/yichen-skills#38](https://github.com/mcncarl/yichen-skills/pull/38)** *(5.6k+ ★)* — Handled SQLite 3.41–3.46 `no such tokenizer: MMFtsTokenizer` errors during full-scope encrypted FTS5 physical B-tree integrity verification.
