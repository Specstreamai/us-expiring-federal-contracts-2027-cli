# US Expiring Federal Contracts 2027 CLI

Open source MIT Python CLI and 50 row zero PII CSV sample from the live SpecStream `expiring-contracts` catalog, covering **233,286 verified records** in the full dataset.

* **Full downloadable CSV dataset (233,286 rows, $15 to $99 instant CSV export or $49/month Monthly Pro Pass for 5,000 rows/month):** [https://specstream.ai/data/expiring-contracts/window/2027-expirations](https://specstream.ai/data/expiring-contracts/window/2027-expirations)
* **Browse all expiring contracts datasets:** [https://specstream.ai/data/expiring-contracts](https://specstream.ai/data/expiring-contracts)
* **Live API and MCP server ($2 free credit, no card required):** [https://specstream.ai/app](https://specstream.ai/app)

## Usage

```bash
python3 cli.py --limit 10
python3 cli.py --search cloud --json
SPECSTREAM_API_KEY=your_key python3 cli.py --live-query "US Expiring Federal Contracts 2027 CLI" --limit 5
```

## Schema

| Column | Description |
| --- | --- |
| `Expiration date` | Verified field from the live SpecStream expiring contracts dataset |
| `Potential end` | Verified field from the live SpecStream expiring contracts dataset |
| `Award ID` | Verified field from the live SpecStream expiring contracts dataset |
| `Incumbent contractor` | Verified field from the live SpecStream expiring contracts dataset |
| `UEI` | Verified field from the live SpecStream expiring contracts dataset |
| `Agency` | Verified field from the live SpecStream expiring contracts dataset |
| `Sub agency` | Verified field from the live SpecStream expiring contracts dataset |
| `NAICS` | Verified field from the live SpecStream expiring contracts dataset |
| `NAICS sector` | Verified field from the live SpecStream expiring contracts dataset |
| `Total obligated USD` | Verified field from the live SpecStream expiring contracts dataset |
| `Potential value USD` | Verified field from the live SpecStream expiring contracts dataset |
| `Scope` | Verified field from the live SpecStream expiring contracts dataset |
| `Place city` | Verified field from the live SpecStream expiring contracts dataset |
| `Place state` | Verified field from the live SpecStream expiring contracts dataset |
| `Set aside` | Verified field from the live SpecStream expiring contracts dataset |
| `Business size` | Verified field from the live SpecStream expiring contracts dataset |
| `Start date` | Verified field from the live SpecStream expiring contracts dataset |
| `Source` | Verified field from the live SpecStream expiring contracts dataset |

## License

MIT License. Sample data released under CC BY 4.0 by SpecStream (`https://specstream.ai`).
