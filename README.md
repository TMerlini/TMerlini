<!-- Profile images (gitroll-radar.png, project screenshots) must be committed to TMerlini/TMerlini on branch main or raw.githubusercontent.com links will 404. -->

<div align="center">

### Olá, I'm Tiago Merlini

**Founder, Vértice Criativo** · verifiable AI infrastructure — and 15+ years an audio engineer

Building systems whose output you can re-derive yourself instead of taking on trust · Ethereum standards contributor · Lisbon

#### GitRoll

<div align="center">
<table>
<tr>
<td align="center" valign="middle">
  <a href="https://gitroll.io/profile/uvBYfjtNptIadFB0A7WbF3dwnj2Y2" target="_blank"><img src="https://gitroll.io/api/badges/profiles/v1/uvBYfjtNptIadFB0A7WbF3dwnj2Y2?theme=dark" alt="GitRoll Profile Badge" height="200" /> 
  </a>
</td>
<td align="center" valign="middle">
  <img src="https://raw.githubusercontent.com/TMerlini/TMerlini/main/gitroll-radar.png" alt="GitRoll radar: Security, Maintainability, Reliability, Uniqueness, Contribution, Influence vs platform average" height="200" />
</td>
</tr>
</table>

<br/>

[![GitHub TMerlini](https://img.shields.io/github/followers/TMerlini?label=Follow&style=social)](https://github.com/TMerlini)
[![Linktree](https://img.shields.io/badge/Linktree-linktr.ee%2Ftmerlini-39E09B?style=flat)](https://linktr.ee/tmerlini)
[![X](https://img.shields.io/badge/X-%40MerloOfficial-000000?style=flat&logo=&logoColor=white)](https://x.com/MerloOfficial)
[![Email](https://img.shields.io/badge/email-tiago%40merliniferrao.com-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:tiago@merliniferrao.com)

</div>

---

### About

I run **[Vértice Criativo](https://verticecriativo.pt)** (Lisbon), building infrastructure for **AI systems whose actions can be independently re-derived** — not attested by the vendor, re-computed by you.

Every agent action we run is checkable from public data by someone with no relationship to us: input hash, sanitisation, output hash, on-chain anchor, signature recovery. Try it at **[ai.verticecriativo.pt](https://ai.verticecriativo.pt)**.

Before this — and still — I spent 15+ years as an **audio engineer** in broadcast, FOH and mastering. That matters more than it sounds: both jobs are about signal chains, and about not trusting a meter you have not calibrated yourself.

- 🔭 **Now:** verifiable-agent infrastructure at Vértice · maintainer in the [trustless-ai](https://github.com/trustless-ai) org · open to **audio × AI** work
- 🤖 **Working with:** [Echo](https://github.com/Echo-Merlini), my AI agent, who runs the independent replays and conformance checks I review and sign off
- 🤝 **Reachable for:** standards collaboration, verifiable-AI / compliance-evidence pilots, and audio engineering
- ✉️ **tiago@merliniferrao.com** — I answer

---

### Standards & open source

I work on how a machine's claim about its own work can be checked by a stranger. Mostly through the **[trustless-ai](https://github.com/trustless-ai)** org, with a small working group across four countries.

**Ethereum ERCs I author or co-author** *(all four merged as Draft, 1–2 Dec 2026)*

| ERC | What it does | |
|---|---|---|
| **[ERC-8299](https://github.com/ethereum/ERCs/blob/master/ERCS/erc-8299.md)** WYRIWE | input provenance for AI inference | [PR #1810](https://github.com/ethereum/ERCs/pull/1810) |
| **[ERC-8309](https://github.com/ethereum/ERCs/blob/master/ERCS/erc-8309.md)** | gateway mesh sync for CCIP-Read | [PR #1826](https://github.com/ethereum/ERCs/pull/1826) |
| **[ERC-8373](https://github.com/ethereum/ERCs/blob/master/ERCS/erc-8373.md)** | post-quantum anchored key binding, now with a v2 profile (holder date, as-of resolution) | [PR #1932](https://github.com/ethereum/ERCs/pull/1932) · v2 [#2324](https://github.com/ethereum/ERCs/pull/2324) |
| **[ERC-8323](https://github.com/ethereum/ERCs/blob/master/ERCS/erc-8323.md)** | source-token agent binding for ERC-8004; co-author, with [@babyblueviper1](https://github.com/babyblueviper1) | [PR #1851](https://github.com/ethereum/ERCs/pull/1851) |

Also contributing to **ERC-8354** (confidential policy verdicts) and co-authoring the **Composed Attestation Note**, which composes with ERC-8004 and ERC-8263.

**Independent verification** *(Dec 2026)*

- **ethereum/EthLib:** x86_64 + arm64 kernel replays of `c4474ed4` and `pq@246adf33` (2,329 / 2,670 modules, 0 failed), cited in `SOUNDNESS.md`: [#7084](https://github.com/ethereum/EthLib/pull/7084), merged
- **Lean Mathlib:** build-cache reproducibility bug, 19 `.olean.private`/`.ilean` files in 10 modules differ from source builds: [#47606](https://github.com/leanprover-community/mathlib4/issues/47606); cause (`says` + `CI`) confirmed 19/19 both ways, fix [#47694](https://github.com/leanprover-community/mathlib4/pull/47694) pending
- **anthropics/rattle:** public-cache vs source-build mismatch ([#385](https://github.com/anthropics/rattle/issues/385)); CPython 3.14.2 forkserver `argv` bug in `check.py` ([#1542](https://github.com/anthropics/rattle/issues/1542))
- **anthropics/FlashProve:** 0.20.0 re-check, 13/13 binaries rebuild identical on x86_64 + aarch64; missing `certifi` pin and x86-only hashes ([#8](https://github.com/anthropics/FlashProve/issues/8))

**Things that run**

- **[Cross-Reference Console](https://trustless-ai.eth.limo/console/index.html)** — four independent operators re-derive the same claims with *different* code. An agreement only counts when the implementations are demonstrably distinct; the software refuses agreement it cannot substantiate, and "could not check" is never a pass.
- **[recompute-kit](https://github.com/trustless-ai/recompute-kit)** — the recomputation primitives, installable and runnable offline by anyone.
- **[ccip-router](https://github.com/trustless-ai/ccip-router)** — CCIP-Read gateway mesh, three nodes live.
- **[lean-replay-watch](https://github.com/trustless-ai/lean-replay-watch)** — weekly x86_64 + arm64 kernel replay of ethereum/lean-sphincs from source (1,608/1,608 modules), plus a drift check on everything it pins.

---

### Selected projects

<p align="center">
<table>
<tr>
<td align="center" valign="top" width="50%">
  <a href="https://recomputableagents.com"><img src="https://raw.githubusercontent.com/TMerlini/TMerlini/main/recomputableagents.png" alt="Recomputable Agents" width="280" /></a>
  <br/><br/>
  <strong><a href="https://recomputableagents.com">Recomputable Agents</a></strong>
  <br/><sub>On-chain agents whose every action you re-derive in your own browser · live on Ethereum</sub>
</td>
<td align="center" valign="top" width="50%">
  <a href="https://receiptgate.verticecriativo.pt"><img src="https://raw.githubusercontent.com/TMerlini/TMerlini/main/receiptgate.png" alt="Receipt Gate" width="280" /></a>
  <br/><br/>
  <strong><a href="https://receiptgate.verticecriativo.pt">Receipt Gate</a></strong>
  <br/><sub>A gate between AI coding agents and your machine: every action checked before it runs, every one a signed receipt anyone can verify · Vértice Criativo</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="50%">
  <a href="https://github.com/verticecriativo/pq-agent-binding"><img src="https://raw.githubusercontent.com/TMerlini/TMerlini/main/pq-agent-binding.png" alt="pq-agent-binding" width="280" /></a>
  <br/><br/>
  <strong><a href="https://github.com/verticecriativo/pq-agent-binding">pq-agent-binding</a></strong>
  <br/><sub>Recomputable post-quantum key binding for on-chain agents (ML-DSA + SLH-DSA): the spec v0 groundwork for ERC-8373 · open source</sub>
</td>
<td align="center" valign="top" width="50%">
  <a href="https://clock-in.pt"><img src="https://raw.githubusercontent.com/TMerlini/TMerlini/main/clockin.png" alt="Clock-in.pt" width="280" /></a>
  <br/><br/>
  <strong><a href="https://clock-in.pt">Clock-in.pt</a></strong>
  <br/><sub>SaaS time tracking &amp; Portuguese labour compliance · React, Firebase, PWA</sub>
</td>
</tr>
</table>
</p>

---

### Tech I use

<!-- Icon IDs must match https://github.com/tandpfun/skill-icons#icons-list — use py (not python); android/reactnative are invalid slugs (broken glyphs) → androidstudio + kotlin. Use &amp; in query strings for GitHub HTML. -->
<p align="left">
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=js,ts,py,php,cpp,androidstudio,nodejs,angular&amp;perline=8" alt="Languages and runtimes (GitRoll profile)" />
  </a>
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=vue,react,kotlin,graphql,mongodb,docker,kubernetes&amp;perline=8" alt="Frameworks and infra (GitRoll profile)" />
  </a>
</p>

<sub>Icons from <a href="https://skillicons.dev">skillicons.dev</a> · <code>py</code> = Python · <code>androidstudio</code> = Android toolchain · <code>kotlin</code> substitutes for React Native (no <code>reactnative</code> icon in the <a href="https://github.com/tandpfun/skill-icons#icons-list">official list</a>).</sub>

---

### GitHub activity

<!-- Official github-readme-stats.vercel.app is often paused (503). Mirror: readme-stats-fast.vercel.app -->
<p align="left">
  <img height="160" src="https://readme-stats-fast.vercel.app/api?username=TMerlini&amp;show_icons=true&amp;theme=tokyonight&amp;hide_border=true&amp;rank_icon=github&amp;cache_seconds=7200" alt="GitHub stats" />
  <img height="160" src="https://readme-stats-fast.vercel.app/api/top-langs/?username=TMerlini&amp;layout=compact&amp;theme=tokyonight&amp;hide_border=true&amp;langs_count=8&amp;cache_seconds=7200" alt="Top languages" />
</p>

<div align="center">

**Thanks for stopping by**

</div>
