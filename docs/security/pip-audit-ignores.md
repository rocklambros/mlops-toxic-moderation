# pip-audit suppressions

`scripts/run_pip_audit.sh` reads this table and passes each active row to `pip-audit` as
`--ignore-vuln`. `tests/unit/test_vuln_ledger.py` fails the build if a row has no reason, has
no parseable expiry date, or has expired, and `python -m scripts.vuln_ledger` exits non-zero on
a lapsed row so the audit stops rather than continuing with an empty ignore list.

Rules, in the order they matter:

1. A suppression is a decision about **this** project, not about the advisory. The reason must
   say why the vulnerable code path is unreachable here, not that a fix is unavailable.
2. Expiry is at most 30 days out. On day 20 of a 19-day project, an expiry beyond the due date
   is a decision nobody will ever revisit.
3. Upgrading is always preferred. Add a row only when the fixed version is not installable —
   for example when it requires a Python this project does not run.

Every advisory raised so far was answered by upgrading the pin in the relevant `.in` and
recompiling the lock -- fifty-eight of them across pip, setuptools, protobuf, pillow and
starlette, none suppressed. The three rows below are the residue: `semgrep==1.172.0` pins
`mcp==1.23.3` **exactly**, so no version of semgrep takes the fix and there is nothing to
upgrade to.

**Re-decided 2026-11-30.** The rows lapsed on 2026-08-15 and failed every build until now.
Upgrading was checked first, per rule 3, and does not help. Every semgrep from 1.181.1 to
1.187.0, the newest on that date, pins `mcp==1.29.0` exactly. That version fixes these three
but carries five newer advisories (CVE-2026-59951, CVE-2026-115563, CVE-2026-116684,
CVE-2026-116685 and CVE-2026-116686), each fixed only in `mcp` 1.30.0, which no semgrep
release accepts. An upgrade would trade three rows for five on the same unreachable path.
The project is also retired: its AWS stack was destroyed on 2026-11-30, so this scanner
now guards a repository, not a service. The next re-decision should start by checking
whether a semgrep release has moved to `mcp` 1.30.0 or later.

| Vulnerability | Package | Reason it is not exploitable here | Expires |
|---|---|---|---|
| PYSEC-2026-3481 | mcp | `mcp` is reached only through `semgrep mcp`, the Model Context Protocol server. This project invokes `semgrep scan` from `ci.yml` and `make scan`; the server transport is never started, so the vulnerable path has no caller here. It is also confined to `requirements/security.txt`, which builds a throwaway `.venv-scan` and is installed into no image that ships. | 2026-12-30 |
| PYSEC-2026-3482 | mcp | Same package and same reachability argument as PYSEC-2026-3481: the scan entrypoint never constructs an MCP server. | 2026-12-30 |
| PYSEC-2026-3483 | mcp | Same package and same reachability argument as PYSEC-2026-3481. Fixed in mcp 1.28.1. `semgrep==1.172.0` cannot accept it, and every newer semgrep pins `mcp==1.29.0`, which carries five other advisories. | 2026-12-30 |
