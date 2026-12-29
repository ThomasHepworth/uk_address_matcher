<p align="center">
<img src="https://raw.githubusercontent.com/moj-analytical-services/uk_address_matcher/4c9f0cab71225a8b370c594d7f5c300b7f7a72b0/docs/site/assets/images/uk_address_matcher_web_wide.png" alt="UK Address Matcher Logo" height="150px">
</p>

[![pypi](https://img.shields.io/github/v/release/moj-analytical-services/uk_address_matcher)](https://pypi.org/project/uk_address_matcher/#history)
[![Documentation](https://img.shields.io/badge/API-documentation-blue)](https://moj-analytical-services.github.io/uk_address_matcher/)

# High performance UK addresses matcher (geocoder)

Fast, simple address matching (geocoding) in Python.

For full documentation, see our [main documentation site](https://moj-analytical-services.github.io/uk_address_matcher/).

## Why use this library

- **Simple.** Setup in seconds, runs on a laptop. No separate infrastructure of services needed.
- **Fast.** Match 100,000 addresses in ~30 seconds.
- **Proven accuracy.** We use public, labelled datasets to measure and document accuracy.
- **Support for Ordnance Survey data.** We offer first-party support and an automated data preparation pipeline through [`ukam_os_builder`](https://github.com/moj-analytical-services/ukam_os_builder). You can also match against any other canonical dataset.

The end-to-end process of matching 100,000 addresses to Ordnance Survey data, including all software downloads and data processing takes:

- Less than a minute if you are matching to a small area such as a local council region.
- If matching to the whole UK, there's a one-time preprocessing step that takes around 10 minutes.  Subsequent matching of 100k records takes less than a minute.

## What does `uk_address_matcher` do?

`uk_address_matcher` finds the best known address for each address in your dataset.

<img src="docs/site/assets/images/uk_address_matcher_dfd.excalidraw.png" alt="Data flow diagram showing how uk_address_matcher cleans and matches addresses" width="100%">

- **\[OPTIONAL\]**: Construct Ordnance Survey canonical data using [ukam_os_builder](https://github.com/moj-analytical-services/ukam_os_builder). Skip this step if you already have a canonical dataset or are using another source.
- **Input:** provide a messy dataset, such as addresses typed by users, and a canonical dataset of known addresses. See the [input data requirements](https://moj-analytical-services.github.io/uk_address_matcher/get_started/#input-data-requirements).
- **Preparation:** addresses are cleaned, standardised, and enriched with useful features such as postcodes. See the [canonical dataset preprocessing guidance](https://moj-analytical-services.github.io/uk_address_matcher/get_started/#choose-whether-to-pre-process-your-canonical-dataset).
- **Matching:** configurable matching stages compare each messy address with candidate canonical addresses, from exact matches through to probabilistic matching with Splink.
- **Output:** the matched address, its ID and the reason for the match. The default Splink model also gives a [confidence score](https://moj-analytical-services.github.io/uk_address_matcher/choosing_a_matching_threshold/) from 0 to 1. Exact matches and unmatched addresses have no score.

## Installation

```bash
pip install uk_address_matcher
```

## Inputs

You provide two datasets:

-  a "messy" dataset of addresses that you want to match
-  a "canonical" dataset of known addresses, often an Ordnance Survey dataset such as AddressBase or NGD.

The package will find the best matching canonical address for each messy address.

## Example:

Your address files need `address_concat` and an entity ID: prefer `address_id`,
or use the supported `unique_id` alias. Supply exactly one ID column. Entity IDs
may repeat across textual variants of an address.

`postcode` is optional; when omitted or null, it is extracted from `address_concat`.

The example CSV files use `unique_id` for the input IDs.

### Messy data

| unique_id | address_concat | postcode |
|----------|----------------|----------|
| m_1 | Flat A Example Court, 10 Demo Road, Townton | AB1 2BC |

### Canonical data

| unique_id | address_concat | postcode |
|----------|----------------|----------|
| c_1 | 9 Demo Road, Townton | AB1 2BC |
| c_2 | Flat A, 10 Demo Road, Townton | AB1 2BC |
| c_3 | Flat B, 10 Demo Road, Townton | AB1 2BC |
| c_4 | Flat C, 10 Demo Road, Townton | AB1 2BC |
| c_5 | Basement Flat, 10 Demo Road, Townton | AB1 2BC |

You can match it as follows:

```python
import duckdb
from uk_address_matcher import AddressMatcher

con = duckdb.connect()
messy = con.read_csv("example_data/messy_example.csv")
canonical = con.read_csv("example_data/canonical_example.csv")

matcher = AddressMatcher(
    canonical_addresses=canonical,
    addresses_to_match=messy,
    con=con,
)
with matcher.match() as result:
    result.matches().select(
        "address_id, canonical_address_id, match_reason, match_confidence"
    ).show()
con.close()
```

The matcher links `m_1` to Flat A (`c_2`). The confidence score is shown here to four decimal places.

| address_id | canonical_address_id | match_reason | match_confidence |
|------------|----------------------|--------------|-----------------:|
| m_1 | c_2 | splink: probabilistic match | 0.9938 |

## Development

Before proposing changes, read the [contribution guidelines](CONTRIBUTING.md),
including scope agreement, documentation and AI-use expectations.

Security checks and maintainer setup are documented in
[developer security administration](security/README.md). Contributors should run the
checks but leave security baselines and exceptions to maintainers. Report vulnerabilities
privately using the [security policy](SECURITY.md).

The scripts and tests will run better if you create .vscode/settings.json with the following:

```json
{
    "jupyter.notebookFileRoot": "${workspaceFolder}",
    "python.analysis.extraPaths": [
        "${workspaceFolder}"
    ],
    "python.testing.pytestEnabled": true,
    "python.testing.unittestEnabled": false,
    "python.testing.pytestArgs": [
        "-v",
        "--capture=tee-sys"
    ]
}
```

