# OneSeat: JEE 2025 Cutoff Explorer

Search JoSAA 2025 closing ranks to see which colleges and branches were within reach for a given rank and category.

**Live:** https://oneseat.vercel.app

## What it shows

- **JoSAA 2025 Round 6** (final round) closing ranks for IITs, NITs, IIITs and GFTIs, across all categories
- **CSAB Special round** closing ranks where seats were filled (IITs don't take part in CSAB, so they show no value)
- IIT ranks are JEE Advanced ranks (marked `ADV`); everything else is JEE Main
- Gender-neutral seats; reserved category cutoffs are category ranks

## Filters

- Program length: 4-year B.Tech, 5-year dual/integrated, or both
- Browse by major field or by specific branch
- Category
- General cutoff limit (1 lakh, 50,000, 25,000, 10,000 or no limit)
- Institute type (IIT / NIT / IIIT / GFTI) and home state
- Sort by Round 6 rank, CSAB rank or college name

## Run locally

The whole app, data included, is a single `index.html`. Open it in a browser, or serve the folder:

```bash
python -m http.server 8000
```

## Disclaimer

Cutoffs are from the 2025 counselling rounds and change every year. Check the official JoSAA and CSAB websites before making choices.
