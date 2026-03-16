# Computational 2D Materials Database

This is an **unofficial mirror** of the [Computational 2D Materials Database (C2DB)](https://c2db.fysik.dtu.dk) maintained by the Technical University of Denmark (DTU).

> **Why this mirror exists:** C2DB states that data can be obtained by contacting their team. After reaching out and receiving no response, I scraped the full database and made it available here so others can access it directly without depending on email replies.

**Index date:** 2026-03-16

## Contents

| Path | Description |
|---|---|
| `index.csv` | Full property index — 12,467 materials, 89 columns (formula, band gaps, magnetic properties, topology, etc.) |
| `cif/` | 12,340 CIF (Crystallographic Information File) structure files |

### `index.csv` columns (selected)

| Column | Example |
|---|---|
| Formula | `MoS2` |
| Energy above hull [eV/atom] | `0.0` |
| Heat of formation [eV/atom] | `-1.21` |
| Band gap (PBE) [eV] | `1.58` |
| Band gap (HSE06) [eV] | `2.24` |
| Band gap (G₀W₀) [eV] | `2.53` |
| Magnetic state | `NM` |
| Layer group | `p-3m1` |
| Dynamically stable | `Yes` |
| Topology | `trivial` |
| C2DB UID | `MoS2-...` |
| ... | *(89 columns total — see header row for full list)* |

### CIF files

Each `.cif` file is named by its C2DB identifier (e.g., `12AgBr-1.cif`) and contains the relaxed 2D crystal structure in standard CIF format.

## Quick Start

```python
import pandas as pd

df = pd.read_csv("index.csv")

# Stable semiconductors with PBE band gap > 1 eV
stable = df[(df["Dynamically stable"] == "Yes") & (df["Band gap (PBE) [eV]"] > 1.0)]
print(f"{len(stable)} stable semiconductors found")
```

## Disclaimer

- **This is not an official release.** All data originates from [C2DB (https://c2db.fysik.dtu.dk)](https://c2db.fysik.dtu.dk) by DTU.
- **No license is provided.** The original database has its own terms of use — refer to the C2DB website for details.
- If you use this data in publications, please cite the original C2DB papers:

  > S. Haastrup et al., *The Computational 2D Materials Database: high-throughput modeling and discovery of atomically thin crystals*, 2D Mater. **5**, 042002 (2018).
  >
  > M. N. Gjerding et al., *Recent progress of the Computational 2D Materials Database (C2DB)*, 2D Mater. **8**, 044002 (2021).

## Source

All data was retrieved from **https://c2db.fysik.dtu.dk**.
