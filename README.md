# DIY mini split heat pumps: certified ENERGY STAR figures

Certified performance figures for mini and multi split heat pumps from the makers listed at https://diysplits.com/brands, as one CSV file. Each row is one certified listing: an outdoor unit and, in most rows, the indoor unit it was certified with. Every figure comes from the ENERGY STAR Certified Heat Pumps list published by the US Environmental Protection Agency (EPA).

- File: [`diy-mini-splits.csv`](diy-mini-splits.csv), UTF-8, comma-separated, with a header row and CRLF line endings
- Last synced with the published file: 2026-12-01 (279 rows)
- Published at: https://diysplits.com/data
- What each check of the source found: https://diysplits.com/changes

The file is maintained by [DIY Splits](https://diysplits.com), a reference site that puts these figures side by side.

## Columns

| Column | Meaning |
|---|---|
| `id` | Added by this project: a key for the row, made from the brand, the outdoor model and the indoor model. |
| `brand` | The maker's name, as the site writes it. The makers are listed at https://diysplits.com/brands. |
| `series` | The series name the source gives, with the word "Series" removed and a known misspelling or difference in capitals corrected. |
| `outdoorModel` | Model number of the outdoor unit. |
| `indoorModel` | Model number of the indoor unit it was certified with. Empty when the source names none. |
| `btu` | Rated cooling capacity, in BTU/h. |
| `btuClass` | Added by this project: the nearest standard size (9000, 12000, 18000, 24000, 30000 or 36000) when the rated cooling capacity is within 1,500 BTU/h of it. Empty for other capacities. |
| `seer2` | Seasonal cooling efficiency (SEER2), in Btu of cooling per watt-hour. |
| `eer2` | Cooling efficiency rating (EER2), in Btu per watt-hour. |
| `hspf2` | Seasonal heating efficiency (HSPF2), in Btu of heat per watt-hour. |
| `heat47` | Certified heating output at an outdoor temperature of 47°F, in BTU/h. |
| `heat17` | Certified heating output at 17°F, in BTU/h. |
| `heat5` | Certified heating output at 5°F, in BTU/h. |
| `cop5` | Coefficient of performance at 5°F: heat delivered per unit of electricity used. |
| `coldClimate` | `true` when ENERGY STAR lists the pairing as meeting its cold climate criteria; `false` otherwise, including when the source gives no value. |
| `refrigerant` | The refrigerant the system uses. |
| `certified` | The date ENERGY STAR certified the pairing. |
| `ahri` | AHRI reference number. |
| `pdId` | ENERGY STAR product ID. |
| `checked` | Added by this project: the day the row was last checked against the source. |
| `changed` | Added by this project: the day the row's figures last changed in this copy. A row that has not changed since recording began, on 2026-11-23, carries that date, and a row added later carries the day it was added. |

## What is in the file and what is not

- Only the makers listed at https://diysplits.com/brands, and only the product type the source calls "HP - Mini or Multi Split".
- A missing figure is an empty field. It is never written as zero. A heat output at 5°F of more than twice the same pairing's output at 47°F is treated as a likely error in the source and is left empty too; https://diysplits.com/data lists each one.
- The source lists some pairings more than once, sometimes with the outdoor and indoor model numbers swapped. The file keeps one record for each: the most recently certified. Of records certified on the same day, it keeps the lower ENERGY STAR product ID where the model numbers are the same, and the higher where the outdoor and indoor model numbers are swapped.
- Nothing here was measured or tested by this project. Four columns are not in the source: `id`, `btuClass`, `checked` and `changed`.

## Example

Download `diy-mini-splits.csv` from this repository, then:

```python
import pandas as pd

df = pd.read_csv("diy-mini-splits.csv")

# 12,000 BTU/h pairings, by heating output kept at 5°F
size = df[df["btuClass"] == 12000].copy()
size["kept5"] = size["heat5"] / size["heat47"]
print(size.sort_values("kept5", ascending=False)[["brand", "outdoorModel", "hspf2", "heat5", "kept5"]].head(10))
```

## Source and licence

Source: [ENERGY STAR Certified Heat Pumps](https://data.energystar.gov/Active-Specifications/ENERGY-STAR-Certified-Heat-Pumps/83eb-xbyy), US Environmental Protection Agency.

The source's metadata names its licence as the [EPA data licence](https://edg.epa.gov/EPA_Data_License.html), which says that data produced by the EPA is in the public domain by default.

The file as published on 2026-11-27 (279 rows, four makers) is deposited at Zenodo: https://doi.org/10.5281/zenodo.24584660

## Updates

The published file is checked against the source every week. A scheduled job in this repository then copies it here and records the date above.

## Corrections

If a figure here does not match the ENERGY STAR list, please open an issue, or write through https://diysplits.com/contact.
