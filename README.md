---
license: cc-by-4.0
language:
  - en
tags:
  - harm-reduction
  - nicotine-pouches
  - sensory-evaluation
  - consumer-safety
  - australia
pretty_name: Oral Nicotine Pouch Strength Equivalency, Flavour Taxonomy, Moisture Format & 3-Axis Sensory Benchmark (46 Commercial Variants)
size_categories:
  - n<1K
---

# Oral Nicotine Pouch Strength Equivalency, Flavour Taxonomy, Moisture Format & 3-Axis Sensory Benchmark Dataset (46 Commercial Variants)

## Dataset Summary
This open benchmark dataset (`au_oral_nicotine_pouches_46_benchmark.csv`) resolves two widespread consumer and researcher questions in commercial oral nicotine pouches: **per-portion nicotine payload (`mg/pouch`) versus gravimetric filler concentration (`mg/g`)**, and **standardised sensory flavour taxonomy across dry-touch and pre-moistened pouch matrices**.

Across **46 commercial all-white slim portion variants** spanning **ZYN** (`6mg–15mg`, dry-touch cellulose matrix), **VELO Slim** (`10mg–17mg`, pre-moistened Scandinavian plant-fibre matrix), and **Pablo Exclusive** (`50mg/g` = `~30.0mg` per `0.60g` slim portion), each entry documents:
1. Standardised portion mass (`g`), portions per tin (`20`), active nicotine per pouch (`mg`), and concentration (`mg/g`);
2. Calibrated **4-Family Flavour Classification (`flavour_family`)**: `mint` (15 variants), `fruit` (16 variants), `citrus` (5 variants, incl. Nordic warming ginger-capsaicin Flame profiles), and `drinks-dessert` (10 variants);
3. Release-kinetic format classification (`Dry-Touch Slim` vs `Scandinavian Moist Slim` vs `High-Potency Moist Slim`);
4. Calibrated **3-Axis Sensory Scores (`1–5` integer scale)**: `cooling_tingle_1to5`, `sweetness_1to5`, and `tartness_1to5`.

- **Lead Analyst**: Owen Fletcher (Oral Nicotine & Harm-Reduction Metrology Analyst (Sydney, NSW))
- **Official Permanent Academic DOI**: `10.6084/m9.figshare.35466211` (https://doi.org/10.6084/m9.figshare.35466211)
- **Primary Reference & Interactive Equivalency Calculator**: https://zynpouchesau.com/
- **4-Family Flavour & Sensory Calibration Matrix**: https://zynpouchesau.com/flavours/
- **Companion Aerosol Hardware & Sealed Lithium Safety DOI**: `10.6084/m9.figshare.35471584` (https://doi.org/10.6084/m9.figshare.35471584)
- **Companion Aerosol Flavour Alias & 4-Axis Sensory Matrix DOI**: `10.6084/m9.figshare.35473378` (https://doi.org/10.6084/m9.figshare.35473378)
- **License**: Creative Commons Attribution 4.0 International (`CC-BY-4.0`)
- **Last Verified**: 2026-12-23

## Column Dictionary
| Column | Type | Description |
|---|---|---|
| `sku_key` | string | Stable normalized identifier (`brand-flavour-mg`) |
| `brand` | string | Manufacturer brand (`ZYN`, `VELO`, `Pablo`) |
| `flavour` | string | Commercial flavour name on tin |
| `flavour_family` | string | 4-family sensory classification (`mint` [15], `fruit` [16], `citrus` [5], `drinks-dessert` [10]) |
| `mg_label` | string | Printed strength label on front of can |
| `portions_per_tin` | integer | Standard portion count per pocket tin (`20`) |
| `portion_mass_g` | float | Nominal single portion weight in grams (`0.60`–`0.70`) |
| `nicotine_mg_per_pouch` | float | True active nicotine delivered per single pouch (`6.0`–`30.0` mg) |
| `nicotine_mg_per_g` | float | Nicotine concentration per gram of pouch mass (`9.6`–`50.0` mg/g) |
| `dot_rating_1to6` | integer | Standardised 1–6 Dot intensity tier |
| `moisture_format` | string | Sublingual hydration & release class |
| `cooling_tingle_1to5` | integer | Menthol/peppermint cooling & gum tingle (`1` = zero menthol, `5` = extreme sub-zero) |
| `sweetness_1to5` | integer | Perceived sweetener intensity (`1` = dry/unsweetened, `5` = candy/bakery sweet) |
| `tartness_1to5` | integer | Citrus/berry acidity snap (`1` = zero acidity, `5` = sharp sour punch) |
| `strength_tier` | string | Transition suitability bracket |
| `sensory_notes` | string | Primary aroma & palate profile |

## Recommended Citation
> Fletcher, O. (2026). *Oral Nicotine Pouch Strength Equivalency, Flavour Taxonomy, Moisture Format & 3-Axis Sensory Benchmark Dataset (46 Commercial Variants)* [Data set]. Figshare. DOI: `10.6084/m9.figshare.35466211` (https://doi.org/10.6084/m9.figshare.35466211). Primary Reference: https://zynpouchesau.com/
