# DIY mini split heat pumps: certified ENERGY STAR figures

Certified performance figures for mini split heat pumps from MRCOOL, Della, Pioneer and Senville, as one CSV file. Each row is one certified pairing of an outdoor unit with an indoor unit. Every figure comes from the ENERGY STAR Certified Heat Pumps list published by the US Environmental Protection Agency (EPA).

- File: [`diy-mini-splits.csv`](diy-mini-splits.csv), UTF-8, comma-separated, with a header row
- Last synced with the published file: 2026-11-27 (279 rows)
- Published at: https://diysplits.com/data
- What each check of the source found: https://diysplits.com/changes

The file is maintained by [DIY Splits](https://diysplits.com), a reference site that puts these figures side by side.

## Columns

| Column | Meaning |
|---|---|
| `id` | This project's key for the pairing: brand, outdoor model and indoor model. |
| `brand` | MRCOOL, Della, Pioneer or Senville. |
| `series` | The series name the source gives for the pairing, with variants of one name merged. |
| `outdoorModel` | Model number of the outdoor unit. |
| `indoorModel` | Model number of the indoor unit it was certified with. Empty when the source names none. |
| `btu` | Rated cooling capacity, in BTU/h. |
| `btuClass` | Added by this project: the standard size the pairing is grouped under (9000, 12000, 18000, 24000, 30000 or 36000) when its rated cooling capacity is within 1,500 BTU/h of that size. Empty for other capacities. |
| `seer2` | Seasonal cooling efficiency (SEER2), in Btu of cooling per watt-hour. |
| `eer2` | Cooling efficiency rating (EER2), in Btu per watt-hour. |
| `hspf2` | Seasonal heating efficiency (HSPF2), in Btu of heat per watt-hour. |
| `heat47` | Certified heating output at an outdoor temperature of 47°F, in BTU/h. |
| `heat17` | Certified heating output at 17°F, in BTU/h. |
| `heat5` | Certified heating output at 5°F, in BTU/h. |
| `cop5` | Coefficient of performance at 5°F: heat delivered per unit of electricity used. |
| `coldClimate` | `true` when ENERGY STAR lists the pairing as meeting its cold climate criteria. |
| `refrigerant` | The refrigerant the system uses. |
| `certified` | The date ENERGY STAR certified the pairing. |
| `ahri` | AHRI reference number. |
| `pdId` | ENERGY STAR product ID. |
| `checked` | The day the row was last checked against the source. |
| `changed` | The day the row's figures last changed in this copy. A row that has not changed since 2026-11-23, when the column was added, carries that date. |

## What is in the file and what is not

- Only the four brands above, and only the product type the source calls "HP - Mini or Multi Split".
- A missing figure is an empty field. It is never written as zero.
- The source lists some pairings more than once. The file keeps one record for each: the most recently certified, and of records certified on the same day, the one with the lower ENERGY STAR product ID.
- Nothing here was measured or tested by this project. `btuClass` is the only column the source does not hold.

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

## Updates

The published file is checked against the source every week. A scheduled job in this repository then copies it here and records the date above.

## Corrections

If a figure here does not match the ENERGY STAR list, please open an issue, or write through https://diysplits.com/contact.
