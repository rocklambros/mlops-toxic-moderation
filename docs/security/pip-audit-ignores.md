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

**Re-decided 2026-11-30.** The rows lapsed on 2026-08-15. From then on the audit refused to
run at all, so it also stopped reporting everything else. Upgrading was checked first, per
rule 3, and cannot clear `mcp`: every semgrep from 1.181.1 to 1.187.0, the newest on that
date, pins `mcp==1.29.0` exactly, and five newer advisories (the GHSA rows below) affect
both 1.23.3 and 1.29.0 and are fixed only in `mcp` 1.30.0, which no semgrep accepts. The
reachability argument is the same for all eight.

The project is retired. Its AWS stack was destroyed on 2026-11-30, and this repository is no
longer deployed. The audit that this ledger re-enabled also reports about 75 fixable
advisories in other packages (pillow, filelock, gitpython, urllib3, pyjwt, tornado, certifi,
pip, setuptools) that accumulated while it was refusing to run. Those are **not** suppressed
here and `deps-audit` stays red on them by decision: a lock refresh on a repository nobody
deploys is churn without a reader. Anyone reviving this project starts with
`docs/HANDOFF.md`, which lists them, then recompiles the locks before anything else.

| Vulnerability | Package | Reason it is not exploitable here | Expires |
|---|---|---|---|
| PYSEC-2026-3481 | mcp | `mcp` is reached only through `semgrep mcp`, the Model Context Protocol server. This project invokes `semgrep scan` from `ci.yml` and `make scan`; the server transport is never started, so the vulnerable path has no caller here. It is also confined to `requirements/security.txt`, which builds a throwaway `.venv-scan` and is installed into no image that ships. | 2026-12-30 |
| PYSEC-2026-3482 | mcp | Same package and same reachability argument as PYSEC-2026-3481: the scan entrypoint never constructs an MCP server. | 2026-12-30 |
| PYSEC-2026-3483 | mcp | Same package and same reachability argument as PYSEC-2026-3481. Fixed in mcp 1.28.1, which `semgrep==1.172.0` cannot accept. | 2026-12-30 |
| GHSA-84m7-p3x7-pcfv | mcp | CVE-2026-59951, Streamable HTTP server session reclamation. Server transport only, and `semgrep mcp` is never started here. Fixed in mcp 1.30.0, which no semgrep release accepts. | 2026-12-30 |
| GHSA-5h93-6whr-6q8j | mcp | CVE-2026-116685, client transports following redirects. This project never constructs an MCP client. Same fix constraint as GHSA-84m7-p3x7-pcfv. | 2026-12-30 |
| GHSA-w4fh-qvv9-3v23 | mcp | CVE-2026-116684, server-side bearer authentication. No MCP server runs. Same fix constraint as GHSA-84m7-p3x7-pcfv. | 2026-12-30 |
| GHSA-rwrf-2pqf-9j8j | mcp | CVE-2026-116686, client-side outputSchema handling. No MCP client exists here. Same fix constraint as GHSA-84m7-p3x7-pcfv. | 2026-12-30 |
| GHSA-qx49-fqc8-xw99 | mcp | CVE-2026-115563, `mcp.client.auth` OAuth client. No MCP client exists here. Same fix constraint as GHSA-84m7-p3x7-pcfv. | 2026-12-30 |
