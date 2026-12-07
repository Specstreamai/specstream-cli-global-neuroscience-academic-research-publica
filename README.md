# Global Neuroscience Academic Research Publications CLI

Zero dependency Python CLI and verified 50 row zero PII CSV sample for the **Global Academic Research Publications v2 Directory** (25,129,382 total rows across global open access academic lab and research publication lists on SpecStream).

## Quick Start

```bash
python3 cli.py --limit 5 --json
python3 cli.py --search "active" --limit 10
```

Query the live SpecStream API ($2 free credit on signup, no card required at https://specstream.ai/app):

```bash
export SPECSTREAM_API_KEY="ss_live_..."
python3 cli.py --live-query "Global Neuroscience Academic Research Publications"
```

## Sample Schema

Columns: `title`, `work_id`, `field`, `topic`, `venue`, `work_type`, `oa_status`, `citations_str`, `year`, `source_url`

## Full Dataset

* Browse the complete live catalog: https://specstream.ai/data/global-academic-lab-v2-lists
* All buyable datasets: https://specstream.ai/data

## License

MIT License. Copyright (c) 2026 SpecStream SAS.
