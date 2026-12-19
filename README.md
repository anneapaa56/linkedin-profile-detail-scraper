# LinkedIn Profile Detail Scraper (Python + Apify)

Wrapper for [`bhansalisoft/linkedin-profile-detail-scraper`](https://apify.com/bhansalisoft/linkedin-profile-detail-scraper). Supply one or more LinkedIn profile IDs/usernames, run the Actor, and export the returned dataset to JSON.

## Install and configure

```bash
pip install -r requirements.txt
```

Set `APIFY_API_TOKEN`:

```cmd
set APIFY_API_TOKEN=YOUR_APIFY_API_TOKEN
```

PowerShell: `$env:APIFY_API_TOKEN="YOUR_APIFY_API_TOKEN"`  
Linux/macOS: `export APIFY_API_TOKEN="YOUR_APIFY_API_TOKEN"`

## Run

```bash
python linkedin_profile_detail_scraper.py --profiles "johndoe" --output profile.json
```

Multiple profiles:

```bash
python linkedin_profile_detail_scraper.py --profiles "johndoe,jane-doe,alex-smith" --delay 5 --proxy --output profiles.json
```

## Parameters

| Option | Default | Meaning |
|---|---|---|
| `--profiles` | Required | Comma-separated profile IDs/usernames, converted to Actor array `Linkedin_Profile_ID`. |
| `--delay` | `5` | Actor `Delay` value. |
| `--proxy` | Off | Enables `proxySettings.useApifyProxy`. |
| `--output` | Timestamped file | JSON destination. |

## Python usage

```python
import os
from linkedin_profile_detail_scraper import LinkedInProfileDetailScraper

scraper = LinkedInProfileDetailScraper(os.environ["APIFY_API_TOKEN"])
result = scraper.scrape(
    profile_ids=["johndoe", "jane-doe"],
    delay="5",
    output_file="profiles.json",
)
print(result["total_records"])
```

The Actor input uses `Linkedin_Profile_ID` (array), `Delay`, and `proxySettings`. See the [Actor input schema](https://apify.com/bhansalisoft/linkedin-profile-detail-scraper/input-schema).

## Output and troubleshooting

The JSON file preserves dataset records as returned by the Actor. Inspect the run and logs in [Apify Console](https://console.apify.com/) if the Actor fails or returns no records. Keep your API token secret.

## Responsible use

Use only data you are authorized to access. Follow LinkedIn and Apify terms and applicable privacy/data-protection laws. Do not access private data or bypass access controls.
