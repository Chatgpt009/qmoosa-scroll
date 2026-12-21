# Scroll — QMoosa PQC Project Collection (`qmoosa-scroll`)

- **GitHub Owner:** [Chatgpt009](https://github.com/Chatgpt009)
- **Primary Blockchain:** **Scroll** (`scroll`)
- **Ecosystem / VM:** EVM ZK-Rollup · `zkEVM`
- **Primary Wallets:** MetaMask
- **PQC Migration Note:** Bytecode-equivalent EVM with AA upgrade path
- **Total Unique Projects in this Repo:** **2,500** (omniverse: 2500)
- **GitHub Pages URL (after enabling Pages):** https://chatgpt009.github.io/qmoosa-scroll/

> Part of the **40-Blockchain × 2,500-Project = 100,000 PQC Projects** collection under [Chatgpt009](https://github.com/Chatgpt009).
> Uses a clean 1-repo-per-blockchain structure instead of 100,000 separate repos so GitHub rate limits are respected.

## Included Components
- `registry/tokens.json` — All **2,500** unique projects whose primary blockchain is **Scroll**
- `registry/blockchains.json` — Full 40-blockchain catalog metadata
- `lean-proofs/TokenomicsInvariants.lean` — Formally verified invariants (Lean 4.37.1)
- `crypto-inventory/` — 4-Category 5W1H Cryptographic Inventory + CycloneDX 1.6 CBOM + SAST scanner
- `web/` — Zero-build GitHub Pages explorer (standalone)

## Sample Projects (First 15 of 2,500)

| ID | Symbol | Project Name | Category | Conway Rule | PQC Standards |
| -- | ------ | ------------ | -------- | ----------- | ------------- |
| 8 | `QHYPER0008` | Hyperverse Prime Token | `omniverse` | `B3678/S34678` | FIPS-204-ML-DSA-65, FIPS-205-SLH-DSA |
| 48 | `QHORIZ0048` | Horizon Prime Token | `omniverse` | `B3678/S34678` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-87, FIPS-205-SLH-DSA |
| 88 | `QEQUIN0088` | Equinox Prime Token | `omniverse` | `B3/S234` | FIPS-203-ML-KEM-1024, FIPS-204-ML-DSA-65 |
| 128 | `QMATRI0128` | Matrix Prime Token | `omniverse` | `B3678/S34678` | FIPS-204-ML-DSA-65, FIPS-205-SLH-DSA |
| 168 | `QAETHE0168` | Aether Alpha Token | `omniverse` | `B36/S23` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-65 |
| 208 | `QLATTI0208` | Lattice Alpha Token | `omniverse` | `B3678/S34678` | FIPS-203-ML-KEM-1024, FIPS-204-ML-DSA-65 |
| 248 | `QNADIR0248` | Nadir Alpha Token | `omniverse` | `B3/S234` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-65 |
| 288 | `QPRISM0288` | Prism Alpha Token | `omniverse` | `B3/S234` | FIPS-203-ML-KEM-1024, FIPS-204-ML-DSA-65 |
| 328 | `QCONTI0328` | Continuum Beta Token | `omniverse` | `B3/S23` | FIPS-203-ML-KEM-1024, FIPS-204-ML-DSA-65 |
| 368 | `QQUASA0368` | Quasar Beta Token | `omniverse` | `B3678/S34678` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-65 |
| 408 | `QINFIN0408` | Infinity Beta Token | `omniverse` | `B3/S234` | FIPS-204-ML-DSA-65, FIPS-205-SLH-DSA |
| 448 | `QXENOV0448` | Xenoverse Gamma Token | `omniverse` | `B36/S23` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-87, FIPS-205-SLH-DSA |
| 488 | `QASTRA0488` | Astral Gamma Token | `omniverse` | `B36/S23` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-87, FIPS-205-SLH-DSA |
| 528 | `QMERID0528` | Meridian Gamma Token | `omniverse` | `B3/S234` | FIPS-204-ML-DSA-65, FIPS-205-SLH-DSA |
| 568 | `QVECTO0568` | Vectoris Gamma Token | `omniverse` | `B3/S23` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-65 |

## Local Verification

```powershell
lean lean-proofs/TokenomicsInvariants.lean
python crypto-inventory/scan_cbom.py
python -m http.server 8080 --directory web
```
