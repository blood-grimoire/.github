# Security policy

## Reporting a vulnerability

Please report vulnerabilities privately. Do not open a public issue for a security problem.

- **Private vulnerability reporting:** use the Security tab of the relevant repository in this org (GitHub private vulnerability reporting), on the repository the problem lives in.
- **Email:** terramike@gmail.com

Blood Grimoire is a small team. Reports are handled on a best-effort basis; no response-time promise is made here.

## Scope

Scope follows the org's operating categories:

| Category | Network | Authority |
|---|---|---|
| Grimoire developer tools | Local and laboratory | Declared capabilities |
| Blood XRPL qualification | Testnet | Disposable test keys |
| Hookcraft and Castle | Xahau testnet | Experimental account authority |
| Ledger Console and Cartridge House | XRPL mainnet and testnet | House-controlled issuance |
| SanguineOS | Mixed | Application-specific |

The laboratory restrictions — testnet only, throwaway keys only, no payments, no production, no real secrets — bind the laboratory categories (Grimoire developer tools, Blood XRPL qualification, and Hookcraft and Castle). Ledger Console and the Cartridge House run on XRPL mainnet under house-controlled issuance, with their own stated limits; reports concerning them are in scope on that basis.

Blood is early pre-alpha, with unaudited cryptography and TLS and an ownership checker with known gaps. CAST is a statement about evidence; CAST is not qualified, and CAST is not authorized.

## Accountable human

Final authorization for custody, signing, deployment, or mainnet use belongs to a named human — Mike Mingucci. Agents implement, test, document, and review.
