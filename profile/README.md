<!-- Census note: the census line and the cast badge on this page are a
     manual-sync surface. The source of truth is agents.json in
     blood-grimoire/grimoire. The book's registry checker prints this
     reminder on every run. Sync this page by hand when the census moves. -->

<p align="center">
  <img src="https://raw.githubusercontent.com/blood-grimoire/grimoire/main/assets/logo.png" alt="The Grimoire" width="320">
</p>

<h1 align="center">Blood Grimoire</h1>

<p align="center"><strong>Agents bound by Blood.</strong></p>

<p align="center">
  <img src="https://img.shields.io/badge/Blood-0.0.23%20pinned-8a0303" alt="Blood 0.0.23 pinned">
  <img src="https://img.shields.io/badge/spells-49%20of%2065%20cast-8a0303" alt="49 of 65 spells cast">
  <img src="https://img.shields.io/badge/network-mixed%20%E2%80%94%20see%20operating%20categories-3a3a3a" alt="Mixed networks — see operating categories">
  <img src="https://img.shields.io/badge/status-CAST%20%E2%80%94%20not%20qualified-b8860b" alt="CAST — not qualified">
</p>

Blood Grimoire is a registry of small, capability-jailed tools — spells — written in the [Blood language](https://github.com/anomalyco/blood), built for agent work on XRPL and Xahau. Each spell declares its reach in its effects. The compiler enforces the declaration. The court's position stands in one line: **ledger capability without unrestricted authority.**

<p align="center">
  <img src="https://raw.githubusercontent.com/blood-grimoire/grimoire/main/assets/divider.svg" alt="" width="560">
</p>

## Start here

1. **The book** — [blood-grimoire/grimoire](https://github.com/blood-grimoire/grimoire): the spell list, the law, and the receipts. Start with its [GRIMOIRE.md](https://github.com/blood-grimoire/grimoire/blob/main/GRIMOIRE.md).
2. **Learn** — [LEARNING-HUB.md](https://github.com/blood-grimoire/grimoire/blob/main/LEARNING-HUB.md): what the castle has, what the castle lacks, and the cost of each missing part.
3. **The receipts** — [COVERAGE.md](https://github.com/blood-grimoire/grimoire/blob/main/COVERAGE.md): each coverage area, its status at its proven scope, and the evidence class under the claim.
4. **The desktop** — [bloodgrimoire.com](https://bloodgrimoire.com): SanguineOS, the court's desktop.
5. **The tongue** — [anomalyco/blood](https://github.com/anomalyco/blood): the Blood language itself.
6. **Current status** — [STATUS.md](https://github.com/blood-grimoire/grimoire/blob/main/STATUS.md): the book's status page, and this org's current-status pointer.

## Operating categories

| Category | Network | Authority |
|---|---|---|
| Grimoire developer tools | Local and laboratory | Declared capabilities |
| Blood XRPL qualification | Testnet | Disposable test keys |
| Hookcraft and Castle | Xahau testnet | Experimental account authority |
| Ledger Console and Cartridge House | XRPL mainnet and testnet | House-controlled issuance |
| SanguineOS | Mixed | Application-specific |

The laboratory restrictions — testnet only, throwaway keys only, no payments, no production, no real secrets — bind the laboratory categories above (Grimoire developer tools, Blood XRPL qualification, and Hookcraft and Castle). They do not describe the whole org. The Cartridge House (Ledger Console and Cartridge House) runs on XRPL mainnet under house-controlled issuance, with its own stated limits.

## The greeting runs

The greeting below is the verbatim output of [welcome.blood](https://github.com/blood-grimoire/grimoire/blob/main/welcome/main.blood), a Stdio-only Blood program. The program declares Stdio and nothing else. It can greet you. It can do nothing else.

```text
Blood Grimoire
Agents bound by Blood.

A book of capability-jailed tools, written in Blood, for agent work
on XRPL and Xahau. Ledger capability without unrestricted authority.

The book holds 65 spells: 49 cast, 16 proposed.
Cast is not qualified. The receipts stand in COVERAGE.md.

Start here:
  The book    https://github.com/blood-grimoire/grimoire
  Learn       LEARNING-HUB.md, in the book
  Receipts    COVERAGE.md, in the book
  The desktop https://bloodgrimoire.com
  The tongue  https://github.com/anomalyco/blood

This greeting is a Blood program. It declares Stdio and nothing else.
It can greet you. It can do nothing else.
```

## The three pillars

| Pillar | What stands |
|---|---|
| **Blood XRPL** | The package lane: [blood-xrpl](https://github.com/blood-grimoire/blood-xrpl) — codec, keys, and signing, proven end to end on testnet with throwaway keys, both curves. |
| **Blood Covenant** | The flagship: a mandate framework an agent cannot expand. The spell stands cast — [blood-covenant](https://github.com/blood-grimoire/blood-covenant) judges an unsigned transaction against a policy before anyone is asked to sign. The framework stands built through Stage 2 in [covenant-framework](https://github.com/blood-grimoire/covenant-framework), offline and synthetic only; Stage 3 qualification is in progress and the candidate is not yet qualified. Not built: live signing. No mainnet authority stands, and no Covenant spell is MCP-authorized. |
| **Hookcraft** | Xahau Hooks written in Blood: the S0–S4 proof ladder, the Hook API cookbook, and four ruled Hooks live-fired on testnet. |

<details>
<summary><strong>The writings at a glance</strong></summary>

Each spell gets its own repo. The book holds four writings:

| Writing | Spells | Cast | Proposed |
|---|---|---|---|
| First writing | 14 | 14 | 0 |
| Communion writing | 8 | 8 | 0 |
| Second writing | 16 | 0 | 16 |
| Ledger writing | 28 | 28 | 0 |

Blood Census stands in two writings, the Communion writing and the Ledger writing. The census counts the spell once. The census holds 65 spells: 49 cast, 16 proposed. The count stands on 2026-12-25. The full census stands in [GRIMOIRE.md](https://github.com/blood-grimoire/grimoire/blob/main/GRIMOIRE.md) and `agents.json`.

</details>

## The law, in brief

Blood is early pre-alpha: no backward compatibility before 1.0, an ownership checker with known gaps, and unaudited cryptography and TLS. The laboratory categories (see Operating categories above) are **laboratory work** — testnet only, throwaway keys only, no payments, no production, no real secrets. Those restrictions are scoped to the laboratory categories; they are not a property of the whole org — Ledger Console and the Cartridge House operate as stated in the operating categories.

A declaration is not an enforcement. Each spell's page states what the compiler enforces, what the environment enforces, and what stands on discipline alone. CAST is a statement about evidence. CAST is not qualified, and CAST is not authorized. Claims are only what the receipts show.

## The court

The court is Mike Mingucci and Zee, owners, with Alfred building. Apprentices of the court are sanguinerians.

**Agents bound by Blood.**
