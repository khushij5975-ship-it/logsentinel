# LogSentinel

A small, dependency-free Python tool that analyzes **SSH auth logs** and **web access logs**
to detect brute-force attacks, password spraying, directory scanning and exploit probes.
It produces text, JSON or standalone HTML reports and can be used in cron jobs or CI
(via exit codes).

Built as a cybersecurity learning project: it demonstrates log parsing, sliding-window
detection algorithms, severity scoring, reporting and unit testing.

## Quick start

Requires Python 3.8+ and nothing else.

```bash
# 1. (optional) regenerate the sample logs
python3 scripts/generate_sample_logs.py

# 2. analyze the samples
python3 -m logsentinel --auth samples/auth.log --web samples/access.log --year 2026

# 3. make an HTML report
python3 -m logsentinel --auth samples/auth.log --web samples/access.log --year 2026 \
    --format html -o report.html

# 4. run the tests
python3 -m unittest discover -s tests -t .
```

Optional install as a command: `pip install .` then run `logsentinel ...`.

To analyze real logs (only ones you own or are authorized to analyze):

```bash
sudo python3 -m logsentinel --auth /var/log/auth.log --web /var/log/nginx/access.log
```

## Detection rules

| Rule | Severity | Triggers when |
|------|----------|---------------|
| `ssh-bruteforce` | medium / high (30+) | 5+ failed SSH logins from one IP within 5 minutes |
| `ssh-password-spraying` | high | 5+ *distinct usernames* tried from one IP within 10 minutes |
| `ssh-success-after-failures` | critical | a successful login follows 5+ failures from the same IP |
| `web-scanning` | medium | 15+ responses of 401/403/404 from one IP within 60 seconds |
| `web-attack-probes` | medium / high | 3+ requests matching traversal, SQLi, XSS or sensitive-file signatures |

All thresholds are adjustable, for example `--bf-failures 10 --bf-window 120`. See `--help`.

## Useful options

| Option | Purpose |
|--------|---------|
| `--format text\|json\|html` | choose report format |
| `-o FILE` | write the report to a file |
| `--export-ips FILE` | list IPs with medium+ findings (**review before blocking**) |
| `--fail-on high` | exit code 2 if any finding is high or worse (for cron/CI alerts) |
| `--year 2026` | syslog timestamps have no year, so set it for old logs |

## How it works

```
log files -> parsers.py -> Event objects -> detectors.py -> Finding objects -> report.py
```

- `parsers.py`: regex parsers for sshd syslog lines and combined-format web logs.
- `detectors.py`: each rule is a function; most use a two-pointer sliding window
  (`max_window`) to find the densest burst of activity in O(n log n).
- `report.py`: text, JSON and HTML renderers (all HTML output is escaped).
- `cli.py`: argument parsing, exit codes, file output.

## Project layout

```
logsentinel/     the package
tests/           unittest suite (parsers, detectors, CLI)
scripts/         sample log generator
samples/         generated logs + example reports
```

## Extending it

- Add a detector: write `detect_xxx(events, thresholds) -> List[Finding]` in `detectors.py`
  and append it to `DETECTORS`.
- Support another log format: add a parser returning `Event` objects.
- Ideas: GeoIP enrichment, AbuseIPDB lookups, a fail2ban-style auto-ban action,
  watch mode that tails a log file, Slack/email alerts, a Flask dashboard.

## Limitations

- Looks at per-IP behavior, so distributed attacks from many IPs are not correlated.
- Syslog lines have no year or timezone; the tool assumes the `--year` you give (or the current year).
- Signature matching is simple and will not catch obfuscated payloads. It is an educational
  tool, not a replacement for a WAF, fail2ban or a SIEM.
- Behind a proxy or load balancer, web logs may show the proxy's IP unless configured otherwise.

## Responsible use

Analyze only systems and logs you own or have permission to examine. The sample logs use
reserved documentation IP ranges (RFC 5737 / RFC 2544) and contain no real data.

## License

MIT
