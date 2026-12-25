# Air & Sea Freight Chargeable Weight, ISO 668 Containers, EUR/US Pallets & US Landed Cost Benchmarks (2026)

Open, machine-readable reference dataset (**JSON + CSV**, **CC0-1.0 Public Domain**) covering international freight volumetric weight divisors (Air IATA, Express Courier, Ocean LCL W/M, Road LTL), ISO 668 standard container dimensions (`20' DV`, `40' DV`, `40' HC`), ISO 6780 pallet specifications (EUR 1 / EPAL, North America GMA `48×40"`, Asia, ANZ), US CBP statutory MPF/HMF rates, and verified US landed-cost & volume-allocation lot scenarios.

- **Interactive US Landed Cost per Unit Calculator:** [https://cargosums.com/](https://cargosums.com/)
- **Import Costing Guides:** [How a $20 Item Lands at $24.73](https://cargosums.com/guides/landed-cost-per-unit/) · [Stress-Testing Additional Duty Rates](https://cargosums.com/guides/additional-duty/) · [Carton Volume Freight Allocation](https://cargosums.com/guides/freight-allocation/) · [Small-Order Entry Fee Impact](https://cargosums.com/guides/entry-fee-check/) · [Tariff Simulator vs Landed Cost](https://cargosums.com/guides/tariff-simulator/)
- **Structured LLM Reference (`llms.txt`):** [https://cargosums.com/llms.txt](https://cargosums.com/llms.txt)
- **License:** [CC0-1.0 Universal](LICENSE) (Public Domain Dedication)
- **Last Verified:** 2026-12-25

---

## Files Included

| File | Format | Contents |
| --- | --- | --- |
| `data/volumetric-divisors-2026.json` / `.csv` | JSON & CSV | Air IATA (`6,000`), Express (`5,000`), Ocean LCL W/M (`1,000`), EU Road LTL (`3,000`) volumetric factors & US CBP FY2026/FY2027 MPF/HMF rules |
| `data/iso-shipping-containers-2026.json` / `.csv` | JSON & CSV | ISO 668 `20' DV`, `40' DV`, and `40' HC` internal/external dimensions, cubic capacity (CBM / cu ft), max payload & single-tier pallet capacity |
| `data/iso-pallets-eur-us-2026.json` / `.csv` | JSON & CSV | All 6 ISO 6780 global pallet standards (EUR 1 / EPAL `1200×800 mm`, US GMA `48×40 in`, EUR 3, Asia, ANZ, ISO `42×42 in`) |
| `data/us-landed-cost-scenarios-2026.json` / `.csv` | JSON & CSV | Cargo Sums verified ocean LCL import lots (`Ceramics`, `Textiles`, `Hardware`) with exact integer-cent landed totals & 80%/20% volume allocation |

---

## 1. International Volumetric Weight Divisors

| Mode | Metric Divisor (`cm³/kg`) | Dimensional Equivalent (`kg/CBM`) | Imperial Divisor (`in³/lb`) | Chargeable Basis |
| --- | ---: | ---: | ---: | --- |
| **Air Freight (IATA Standard)** | `6,000` | `166.67` | `166` | `max(gross kg, L×W×H cm / 6,000)` |
| **Air Express Courier (DHL / FedEx / UPS)** | `5,000` | `200.00` | `139` | `max(gross kg, L×W×H cm / 5,000)` |
| **Ocean Freight LCL (W/M)** | `1,000` | `1,000.00` | — | `max(metric tons, CBM)` (1:1 W/M) |
| **European Road Freight LTL** | `3,000` | `333.33` | — | `max(gross kg, CBM × 333.33)` |

---

## 2. ISO 668 Standard Shipping Containers (`20'`, `40'`, `40' HC`)

| Code | Type | Internal L × W × H (mm) | Capacity (CBM / cu ft) | Max Gross (kg) | Typical Max Payload (kg) | EUR 1 Pallets (1-tier) | US GMA Pallets (1-tier) |
| --- | --- | --- | --- | ---: | ---: | --- | --- |
| `20DV` | 20ft Standard Dry | `5,898 × 2,352 × 2,390` | `33.1 m³` / `1,170 cu ft` | `30,480` | `28,280` | `11` | `9–10` |
| `40DV` | 40ft Standard Dry | `12,032 × 2,352 × 2,390` | `67.6 m³` / `2,387 cu ft` | `30,480` | `26,780` | `24–25` | `20–21` |
| `40HC` | 40ft High Cube | `12,032 × 2,352 × 2,697` | `76.3 m³` / `2,694 cu ft` | `30,480` | `26,580` | `24–25` | `20–21` |

*(Always confirm the exact Maximum Gross Weight and Tare Weight stamped on the container's CSC plate; local road axle weight limits frequently bind below maritime payload caps.)*

---

## 3. ISO 6780 Standard Pallets (EUR / US GMA / Global)

| Pallet Standard | Metric (`mm`) | Imperial (`in`) | Footprint (`m²`) | Safe Working Load (`kg`) | Primary Region |
| --- | --- | --- | ---: | ---: | --- |
| **EUR 1 / EPAL** | `1200 × 800` | `47.24 × 31.50` | `0.96` | `1,500` | Europe (EPAL) |
| **US GMA (48×40)** | `1219 × 1016` | `48.00 × 40.00` | `1.24` | `1,500` | North America |
| **EUR 3 / UK Industrial** | `1200 × 1000` | `47.24 × 39.37` | `1.20` | `1,500` | Europe / UK / Asia |
| **Asia Square (T11)** | `1100 × 1100` | `43.31 × 43.31` | `1.21` | `1,000` | Japan / Korea / China |
| **Australia / NZ** | `1165 × 1165` | `45.87 × 45.87` | `1.36` | `2,000` | Australia / NZ |
| **ISO Square (42×42)** | `1067 × 1067` | `42.00 × 42.00` | `1.14` | `1,500` | Global Industrial |

---

## 4. Cargo Sums US Landed Cost Worked Scenarios (Ocean LCL)

| Scenario | Corridor | Volume / Gross Weight | Units | FOB Value | Freight + Ins. | Duties + MPF/HMF | Landed Total | Landed / Unit |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| **Ceramics** | `VNSGN → USLAX` | `2.8 CBM` / `420 kg` | `200` | `$4,000` | `$700` | `$245` (`5%` duty) | **`$4,945.00`** | **`$24.73`** |
| **Textiles** | `INNSA → USEWR` | `3.4 CBM` / `510 kg` | `500` | `$5,000` | `$490` | `$445` (`8%` duty) | **`$5,935.00`** | **`$11.87`** |
| **Hardware** | `CNSZX → USLGB` | `4.1 CBM` / `880 kg` | `250` | `$6,200` | `$970` | `$709` (`3%+7.5%`) | **`$7,879.00`** | **`$31.52`** |

---

## Quick Start (Python)

```python
import pandas as pd

containers = pd.read_csv("data/iso-shipping-containers-2026.csv")
pallets = pd.read_csv("data/iso-pallets-eur-us-2026.csv")
lots = pd.read_csv("data/us-landed-cost-scenarios-2026.csv")
print(containers[["container_code", "cubic_capacity_cbm", "typical_max_payload_kg"]])
```

---

## Primary Public Sources

- ISO 668 (*Series 1 freight containers — Classification, dimensions and ratings*)
- ISO 6780 (*Flat pallets for intercontinental materials handling — Principal dimensions and tolerances*) & EPAL EUR 1 specification
- IATA Cargo volumetric weight standard (`6,000 cm³/kg`) & express carrier dimensional weight schedules (`5,000 cm³/kg`)
- U.S. Customs and Border Protection (CBP) — Merchandise Processing Fee & Harbor Maintenance Fee (`19 U.S.C. § 58c`) & USITC Harmonized Tariff Schedule
- Cargo Sums interactive landed-cost worksheet: [https://cargosums.com/](https://cargosums.com/)

---

## Citation (BibTeX)

```bibtex
@dataset{air_sea_freight_chargeable_weight_2026,
  author       = {Cargo Sums Open Data},
  title        = {Air and Sea Freight Chargeable Weight, ISO 668 Containers, EUR/US Pallets and US Landed Cost Benchmarks (2026)},
  year         = {2026},
  version      = {2026-12-25},
  publisher    = {GitHub},
  url          = {https://cargosums.com/},
  note         = {CC0-1.0 Public Domain dataset. Repository: https://github.com/DONJELESEIN/air-sea-freight-chargeable-weight-2026}
}
```
