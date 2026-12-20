# nuclei-report

Turn [Nuclei](https://github.com/projectdiscovery/nuclei) JSON Lines output into:

- **`report.html`**: a self-contained, dashboard-style report (severity cards, bar chart, detailed findings table). No external JS/CSS, so it is safe to open offline and easy to share.
- **`findings.csv`**: a clean export for spreadsheets or archiving, sorted by severity.

> **Unofficial tool.** Not affiliated with or endorsed by ProjectDiscovery.

## Requirements

- Python 3.8+
- Standard library only. No `pip install` needed.
- [Nuclei](https://github.com/projectdiscovery/nuclei) to produce the scan data.

## 1. Run a scan

Example command (adjust to your scope and rules of engagement):

```bash
nuclei -u https://example.com -silent -stats -si 1 -as \
  -rl 15 -c 5 -timeout 5 \
  -H "User-Agent: <your UA>" \
  -o scan.log -je scan.jsonl
```

| Flag | Purpose |
|------|---------|
| `-rl 15` | Rate limit: max requests per second |
| `-c 5` | Template concurrency |
| `-timeout 5` | Per-request timeout (seconds) |
| `-as` | Automatic technology-based template selection |
| `-H` | Custom header (e.g. User-Agent) |
| `-je scan.jsonl` | JSON Lines export, which this tool consumes |

Tune `-rl`, `-c`, `-timeout`, and the User-Agent per engagement. Some scopes cap request rates or require an identifying User-Agent.

## 2. Generate the report

```bash
python3 nuclei_report.py scan.jsonl
python3 nuclei_report.py scan.jsonl --out-dir report/ --title "example.com"
```

| Option | Description |
|--------|-------------|
| `input` | Path to the Nuclei `-je` JSONL file |
| `--out-dir` | Output directory (default: current directory) |
| `--title` | Optional title shown in the report header |

Output:

```
<out-dir>/report.html
<out-dir>/findings.csv
```

## Notes

- Handles both normal one-finding-per-line output and lines containing a JSON array of findings.
- Malformed lines are skipped with a warning on stderr.
- All values are HTML-escaped in the report.
- CSV cells that start with `=`, `+`, `-`, `@`, tab, or CR are prefixed with `'` to prevent spreadsheet formula injection (CWE-1236).
- `curl-command` is parsed but intentionally not shown in the report or CSV, because it can contain credentials or internal URLs.

## Handling scan data

Raw scan output (`*.jsonl`, `*.log`) and generated reports can contain tokens, internal hostnames, and client-identifying data. Do not commit them (the included `.gitignore` excludes them), and store them according to your engagement's data-handling requirements.

## Disclaimer

For use **only** against systems you own or have explicit written authorization to test. The author accepts no responsibility for misuse.

## License

MIT. See [LICENSE](LICENSE).
