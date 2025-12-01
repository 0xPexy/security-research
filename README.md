## Web3 Security Research Portfolio

This repository is my public Web3 security research portfolio.  
It tracks **accepted findings** from competitive audits (contests) and bug bounty programs.

Detailed write‑ups, PoCs, and tests live in `findings-2025.md` and future year‑specific files.

---

## Timeline (2025)

Only **accepted** findings with **Medium or higher severity** (M/H, including Critical) are counted here.

| Date  | Platform    | Program                          | Severity |
|:-----:|-------------|----------------------------------|----------|
| 25.09 | Cantina     | Kuru Contracts                   | 1H 1M    |
| 25.08 | HackenProof | Engage Protocol DualDefense      | 2C (=2H) |
| 25.08 | Sherlock    | USG Tangent                      | 1H       |
| 25.07 | Code4Rena   | GTE Spot CLOB and Router         | 1M       |
| 25.07 | Sherlock    | Mellow Flexible Vaults           | 1H 1M    |

---

## Repo Structure

- `README.md`  
  - Portfolio overview, yearly timeline, and high‑level summary.
- `findings-2025.md`  
  - Detailed reports, PoCs, and tests for 2025 contests and bounty programs.

---

## How I Work

- Focus on **threat modeling** and concrete **attack paths** that connect on‑chain and off‑chain assumptions.
- When possible, provide **Foundry test‑based PoCs** so issues are fully reproducible from the report.
- Separate **impact** (user/economic effect) from **likelihood** (how often the scenario can realistically occur).

