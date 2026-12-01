# Handoff

Where the project stands, and exactly what to do next. Update this file whenever the stage
changes or a machine changes.

- Last updated: 2026-11-30
- Owner: Rock Lambros
- Primary execution machine: Jetson (aarch64 build box). The 2026-11-30 teardown ran from the Mac
- Branch: `main`

## Current stage

**Retired. The AWS stack was destroyed on 2026-11-30, after course grades were posted.**

What happened, in order:

1. `.github/workflows/deploy.yml` was disabled in GitHub (`gh workflow disable deploy.yml`),
   because its OIDC role was about to be destroyed and every push to `main` would fail.
2. `terraform plan -destroy` reported 126 resources. `terraform apply` of that saved plan
   destroyed all of them except two, which the Sandbox OU service control policy refused:
   the GuardDuty detector and the `toxic-mod-trail` CloudTrail trail. That refusal is the
   guardrail working. The SCP denies anyone inside the member account blinding its own audit
   trail, and loosening it to finish a teardown would defeat it. Both go with the account.
3. A sweep afterwards found no instance, volume, Elastic IP, RDS instance, load balancer,
   ECR repository or log group. The five secrets are in their 7-day deletion window.
4. The member account is being closed from the management account. A closed account can be
   reopened for 90 days, after which AWS deletes it and everything left in it.

Left in the account until closure, all of it small:

| What | Why it survived |
|---|---|
| `rockcyber-mlops-toxic-tfstate-<ACCOUNT_ID>` | Terraform state bucket, created by `bootstrap.sh`, not by Terraform |
| `toxic-mod-cloudtrail-<ACCOUNT_ID>` | The v1 trail bucket, no longer managed |
| `toxic-mod-cloudtrail-v2-<ACCOUNT_ID>`, `toxic-mod-trail`, GuardDuty | SCP-protected, see step 2 |
| RDS snapshot `toxic-mod-final-20260731212718` plus 9 automated snapshots | The final snapshot is the only copy of the graded data; it is what makes the 90-day reopen worth anything |

**A defect found during teardown.** `make aws-destroy` lists `db-dump` as a prerequisite, and
`db_dump.sh` writes the dump to the deploy bucket, which is `force_destroy = true`. The
destroy therefore deletes the dump it just took. On this path the RDS final snapshot is the
real backup and the dump is ceremony. It was skipped for this teardown. If the stack is
rebuilt, write the dump to the state bucket or drop the prerequisite from `aws-destroy`.

The addresses the README published went back to the AWS pool. The README keeps them as text
and no longer links to them, because AWS can hand them to someone else.

**Dependency audit is red by decision.** From 2026-08-15 to 2026-11-30, `deps-audit`
refused to run, because three `mcp` suppressions in `docs/security/pip-audit-ignores.md` had
expired. Re-deciding them made it run again, and it reports about 75 fixable advisories that
piled up in the meantime: pillow 12.3.0 (fixed in 13.0.0), filelock 3.32.2 (4.2.1), gitpython
3.1.58 (3.2.0), urllib3 2.7.0 (2.8.0), pyjwt 2.13.0 (2.14.0), tornado 6.5.7 (6.6), certifi
2026.7.22 (2026.10.18), pip 26.1.2 (26.2) and setuptools 83.0.0 (84.1.0). They are left
unfixed because nobody deploys this repository any more. A rebuild starts by recompiling
every lock with the `make *-lock` targets inside a linux/arm64 Python 3.11 container, because
the locks record the hashes of aarch64 wheels and do not install from a Mac-compiled lock.

## Rebuild

Everything needed is outside AWS: the code and Terraform here, the model in the W&B registry
(digests in `MODEL_CARD.md`), and the Jigsaw corpus via `make fetch-data`. A rebuild is a new
member account:

1. `infra/aws/bootstrap.sh` from the management account. It creates the account, the
   permission sets and the state bucket. AWS may refuse to reuse the closed account's root
   email; plan on a new address.
2. `aws configure sso --profile rc-mlops`, choosing the new account and `MlopsToxicAdmin`.
3. `terraform init` with the new state bucket, then `terraform apply`.
4. Seed the S3 model mirror from W&B, update the OIDC role ARN in the repository settings,
   re-enable the deploy workflow, and push.

What a rebuild cannot recover is the graded traffic: the prediction log, the review labels,
and the drift history. `make seed-demo` produces a comparable dataset, not the same one.

## What is not finished

**One thing, item 2.** The other two were open earlier on 2026-08-10 and are struck through
rather than deleted, because how they closed is the useful part -- both were closed by
running the thing rather than by re-reading the code, and both turned out to be broken in a
way no amount of re-reading would have shown. `docs/rubric-conformance.md` carries the same
list at the bottom of the self-grade.

1. ~~`survives_stop_start` is unverified.~~ **Done, 2026-08-10.** The full cycle ran and
   the stack came back healthy with the data intact: `docs/evidence/p5-stop-start-cycle.md`.
   Note that `make aws-up` prints a missing-boot-marker warning on the current fleet. That is
   expected and explained in the evidence document; it disappears on any instance that is
   replaced.
2. **The demo window is open with no scheduled close.** `tests/unit/test_demo_window.py`
   goes red on 2026-09-15 as a backstop. Close it with `make close-demo`, which also rotates
   the reviewer secret and the demo API key, then records nothing — you do that in the
   manifest, and `tests/unit/test_post_demo_closure.py` stays red until you do.
3. ~~The SNS alert subscription is unconfirmed.~~ **Confirmed and delivering, 2026-08-10.**
   Four CloudWatch alarms — `backend-health-probe`, `backend-status-check`,
   `health-probe-not-running`, `predict-unavailable` — and the `$100` `toxic-mod-monthly`
   budget all publish to `toxic-mod-alerts`, and a test message was delivered end to end.

   It had no confirmed subscriber at all until today: AWS deletes an unconfirmed email
   subscription after three days, so the one Terraform created on first apply had silently
   expired and every alarm was publishing into nothing. If `aws sns
   list-subscriptions-by-topic` ever shows `PendingConfirmation` again, that is the same
   failure — re-apply Terraform to resend, and confirm within three days.

## Rubric self-grade

`docs/rubric-conformance.md` grades the live system clause by clause, parsing the clauses out
of `docs/week9_FinalProject.md` so the matrix cannot drift from the assignment. Every clause
is PASS except rubric 1.3, which is **PARTIAL**: it asks for the best-performing model to be
promoted, and the promoted classical pipeline scores macro PR-AUC 0.6632 against the
DistilBERT challenger's 0.7268. The challenger is not promoted because its int8 export is
refused at 0.5728 against a 0.05 parity ceiling and float32 does not fit the instance budget.

## Operations

| Task | Command |
|---|---|
| Bring the stack up and gate on health | `make aws-up` |
| Check the three live endpoints | `make deploy-verify` |
| Offline submission check | `make submission-check` |
| Logged-out deliverable check | `pytest tests/integration/test_submission_logged_out.py` |
| Roll a new SHA | `gh workflow run deploy.yml --ref main` |
| Roll back to the previous SHA | `make rollback SHA=$(aws ssm get-parameter --name /toxic/deploy/previous-sha --query Parameter.Value --output text)` |
| Dump the database and stop everything | `make aws-down` |
| Close the public demo window | `make close-demo` |
| Debug without SSH | `docs/runbooks/no-ssh-debug.md` |

**The deploy workflow requires the repository variable `AWS_DEPLOY_ROLE_ARN`.** It was unset
until 2026-08-10, which is why every deploy run before then failed in 14 seconds at
`configure-aws-credentials` with "Could not load credentials from any providers". If deploys
start failing that way again, check `gh variable list` first.

---

---

## Root user: break-glass, preserved

**Nothing in this project deletes, disables, or revokes a root user.** AWS Organizations centralized root access management is deliberately not enabled. Two reasons, both verified:

1. **It has no OU or per-account scoping.** It is organization-wide, so it binds every current and future member account rather than just this project's. This project's blast-radius boundary is the `Sandbox` OU, and anything that cannot be scoped to it is disqualified. Note that an earlier version of this file claimed it would reach RCAP. That was wrong: RCAP runs in the management account, and the feature applies to member accounts only. Reason 2 is the load-bearing one.
2. **`sts:AssumeRoot` is not a substitute for root.** It covers exactly five managed task policies. Restoring IAM user permissions after an admin lockout, activating IAM access to the Billing console, S3 MFA Delete, certain tax invoices, RI Marketplace seller registration, and the KMS unmanageable-key path all still require real root sign-in.

Root is hardened instead: MFA enrolled, no access keys, never used for routine work, strong password in a password manager, and a CloudTrail plus EventBridge alarm that fires on any root activity.

**The root email matters because it is the break-glass path.** Organizations creates member accounts with no root password, so establishing break-glass means running root password recovery once through `rock+aws-mlops-toxic@rockcyber.com`. `rockcyber.com` routes through Mimecast, whose recipient validation sometimes rejects plus-addressed mail.

This is a thing to confirm early, not a one-way door. The bootstrap sets BILLING, OPERATIONS, and SECURITY alternate contacts to `rock@rockcyber.com`, so operational mail lands regardless, and the management account can change a member account's root email without root credentials if the address turns out to be bad. To skip the question entirely, make `aws-mlops@rockcyber.com` an alias onto `rock@rockcyber.com` and use it as the root address. An alias is not a mailbox and costs no license seat.

---

## Why switching machines is safe

Three properties make this project machine-portable, so moving costs one `aws configure sso` run:

1. **No static credentials exist.** Every AWS credential is a short-lived Identity Center session or an OIDC web identity.
2. **Terraform state lives in S3**, not on local disk.
3. **Every artifact lives in the repository.**

## Stages

| Stage | Where | Produces | Status |
|---|---|---|---|
| A. Author spec, bootstrap script, Terraform, workflows | Any machine, zero AWS calls | Committed code | **Complete** |
| B. Install tooling, enable Identity Center, `aws configure sso` | The machine that will operate the account | An SSO profile | **Complete on Mac and Jetson, 2026-07-30** |
| C. Run `bootstrap.sh`, then `terraform apply` | Same machine, or CI | Live AWS resources | **Complete.** 102 Terraform resources; last apply 2026-08-10 opened the demo window, 1 add 3 change 0 destroy |
| 0-5. Data firewall through deployment | Jetson, RunPod, CI | The graded system | **Complete.** See `docs/rubric-conformance.md` |

## What exists right now

| Artifact | Path | State |
|---|---|---|
| AWS stack | three EC2, one RDS, `us-west-2` | Destroyed 2026-11-30; member account being closed |
| Terraform | `infra/terraform/` | Destroyed; 14 state entries remain for the SCP-protected trail and detector |
| Deploy workflow | `.github/workflows/deploy.yml` | Disabled in GitHub 2026-11-30; its OIDC role no longer exists |
| Promoted model | W&B `toxic-clf` at `production` | Public, verified logged out |
| Submission manifest | `docs/submission-manifest.yml` | Four deliverables verified logged out |
| Rubric self-grade | `docs/rubric-conformance.md` | All PASS except 1.3 PARTIAL |
| Model card | `MODEL_CARD.md` | v1.1.0, digest of record |
| Security policy | `SECURITY.md` | Claim / status / evidence table |
| Rollback | `infra/ROLLBACK.md`, `infra/aws/rollback.sh` | Rehearsed against the live stack |
| No-SSH recovery | `docs/runbooks/no-ssh-debug.md` | Written 2026-08-10 |
| SBOM and AIBOM | `sbom.json`, `aibom.json` | Generated from the hashed lock, provably severable |

## Machine notes

Two Jetson gotchas, because they are the ones most likely to cost an hour on a fresh session:

- `/usr/local/bin` shadows `~/.local/bin` on this box. Check `which -a aws` and
  `which -a terraform` before believing a version string; the pinned pair is AWS CLI 2.36.3
  and Terraform 1.15.8.
- A plain `aws sso login` opens a PKCE flow against `127.0.0.1`, which cannot complete on a
  headless machine. Use `aws sso login --profile rc-mlops --use-device-code`.

The account-foundation reference — Identity Center setup, the two SCP traps that silently
deny the workload, and the root-user break-glass reasoning — is in the two sections above,
**Root user: break-glass, preserved** and **Why switching machines is safe**. Both still
apply; they describe work that is now done rather than work to do.

`docs/superpowers/specs/2026-07-30-aws-account-foundation-design.md` section 15 records every
AWS API claim, its source, and whether it was confirmed or refuted. Use it instead of
re-researching.
