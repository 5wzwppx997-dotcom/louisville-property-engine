# louisville-property-engine
enter address in and zoning and neighborhood report comes out
# Louisville Property Engine

A Python tool that turns a Louisville address into a quick property snapshot: zoning, neighborhood, incentive flags, and Census trends.

**Question:** What can public data tell you about a property's best use before you pay for a full study?

## Run it

```
pip install -r requirements.txt
python property_engine.py "1900 W Muhammad Ali Blvd, Louisville, KY 40203"
```

The Census trend table needs a free key from https://api.census.gov/data/key_signup.html. Set it as `CENSUS_API_KEY` in your environment. Never put it in the code.

Run the tests with `python -m pytest`. They work offline.

## Data sources

| Item | Source |
| --- | --- |
| Address match and census tract | US Census Geocoder |
| Zoning | LOJIC open data |
| Neighborhood and Opportunity Zone | Louisville Metro open data |
| Population, income, home value, rent | Census ACS 5-year estimates |

## Design choices

- **Every section is labeled** as live data, a manual lookup, a link, or an analyst's assumption.
- **A failed lookup reads "unavailable," never "no."** ArcGIS servers can report an error inside a normal response, which would otherwise look like "not in an Opportunity Zone."
- **Crime is a link, not a number.** An early version returned countywide crime counts for a single neighborhood because the server ignored the location filter. The source layer had no usable locations, so I took the feature out.
- **The trend starts in 2020** because earlier releases use different tract boundaries.

## Limits

- It is a screening tool, not an appraisal or a full highest and best use study.
- The WEOP flag matches on neighborhood name, not the program's legal boundary.
- Opportunity Zone designations change. Confirm current status before relying on the flag.
- Estimates for a single census tract have wide margins of error.
