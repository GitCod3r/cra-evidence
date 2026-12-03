---
name: compliance-os-setup
description: Set up Compliance OS for a software project. Use when the user asks to connect a repository to Compliance OS, add the CRA evidence pipeline to GitLab CI or GitHub Actions, send a first evidence bundle, or work out which Cyber Resilience Act obligations apply to their product.
---

# Compliance OS setup

Skill version: 0.3.2 · Tested with cra-evidence **v0.3.2** (GitLab CI/CD component and GitHub composite action) · 2026-12-03
Canonical copy: https://compliance-os.eu/skills/compliance-os-setup/SKILL.md (versioned with the component at https://gitlab.com/nextgensolutionsltd/cra-evidence)

## What this does

Compliance OS is an obligations register and evidence platform for the EU Cyber Resilience Act (CRA), with NIS2 and AI Act packs. It tracks what a vendor owes, proves it was done, and holds the evidence.

This skill takes a project from nothing to its first ingested evidence bundle:

1. Profile the product.
2. Add the evidence pipeline to CI (GitLab or GitHub).
3. Connect CI to the user's Compliance OS workspace (ingest token + signing identity) — by the user in the UI, or by you through the Compliance OS MCP server when it is connected.
4. Run the pipeline and confirm the bundle arrived.
5. Report which obligations are now evidenced and which still need a human.

## Rules you must follow

- **Secrets.** Never ask the user to paste a token into chat, never write one to a file, a commit, chat output, or a log. If the Compliance OS MCP server is connected with a setup-scope token, you may call `create_ingest_token` and must store the returned value **directly** into CI (`glab variable set CRA_INGEST_TOKEN <value> --masked`, or `gh secret set CRA_INGEST_TOKEN`) in the same step, without printing or repeating it. Without MCP, the user creates the token and you only tell them the variable name.
- **Ask before changing anything.** Show the diff and get a yes before editing CI config, committing, or pushing. Use a branch and a merge request / pull request, not the default branch.
- **Do not mark obligations as met.** Obligations are completed by evidence the platform ingests or by a named human in the app. You report status; you do not assert compliance.
- **Do not invent answers.** If you cannot determine something from the repository (product classification, support period, who the manufacturer is), ask the user.
- **This is not legal advice.** Say so once when you present the applicability summary, and recommend the user confirms product classification with counsel if it is borderline.
- **Keep the evidence honest.** Do not disable, skip, or soften a failing scan or gate to get a green pipeline. Report the failure and stop.

## Inputs to collect from the user first

| Input | Default | Why |
|---|---|---|
| Platform URL | `https://compliance-os.eu` | The ingest endpoint is `<platform URL>/api/ingest`. A workspace on another host uses that host. Preview or SSO-protected deployments block CI pushes — see the preflight in Step 3. |
| CI system | detect from the repo | GitLab CI (`.gitlab-ci.yml`) or GitHub Actions (`.github/workflows/`). Both are supported. |
| Product name as it appears in the workspace | ask | Must match the product the token is created for; it is recorded in every manifest. |
| Default branch name | detect | `git symbolic-ref refs/remotes/origin/HEAD` works on clones that have it; otherwise `git remote show origin | grep 'HEAD branch'`, or the project API (`glab api projects/:id` → `default_branch`, `gh repo view --json defaultBranchRef`). The signing identity embeds it (`main` vs `master` matters). |
| Who merges | ask | Whether you may merge a green merge request yourself, and what to do if only the push step is red (see Step 4). |
| Compliance OS MCP connected? | detect (`claude mcp list` or the client's config) | With an `assistant_setup` token you can add the product, register the signing identity and create the ingest token yourself; with `assistant` (read-only) you can read the register but the user does the setup steps; without MCP, the user does them. |

## Prerequisites

Check these first and stop with a clear message if any are missing:

- A Compliance OS workspace where the user holds an **admin or owner** role (tokens and signing identities are admin-only). Sign-up at the platform URL. The product must exist (Products → Add a product), or you add it through MCP `add_product`.
- A GitLab project with CI/CD enabled and permission to add CI/CD variables, **or** a GitHub repository with Actions enabled and permission to add repository secrets. On GitLab, check with `glab api projects/:id` (`jobs_enabled`, `shared_runners_enabled` or own runners, `container_registry_enabled`).
- A pipeline that builds and pushes a **container image** before the evidence step. The component catalogues an image with syft; a repository that ships only a package, a binary, or a SaaS with no image cannot use it yet — stop and say so (the platform still accepts manually attached evidence).
- Runners that can reach the internet (tool downloads, Sigstore keyless signing, the ingest endpoint).

## Step 1: Profile the product

Read the repository and work out:

- what the product is and how it is distributed (which image, which registry, which pipeline stage and job build and push it, and the exact image tag expression),
- languages and package managers in use (what the SBOM will contain),
- whether a CI file already exists, its `stages:` list, and the default branch,
- whether there is a security policy (`SECURITY.md`), a vulnerability contact, and a stated support period. If any is absent, note it: it becomes a "needs a human" item in Step 5, and you may offer to draft `SECURITY.md` as a separate change.

Then ask the user only what you could not find:

- Is this placed on the EU market as a product with digital elements, or offered purely as a service?
- Who is the manufacturer of record?
- What is the intended support period? (The platform records it in the register; the component can also stamp it into every manifest via the `support_period_end` input.)
- Might it fall into an important (Annex III) or critical (Annex IV) product category under the CRA?

Summarise your findings in a short table and get the user to confirm before continuing. The platform's own scoping wizard (Scoping, in the app) determines scope and class by quoting the regulation at each gate; point the user there rather than deciding the class yourself.

## Step 2: Add the evidence pipeline

There is **no configuration file**. Everything is an input on the include (GitLab) or the action (GitHub). Pin the release tag; never a moving branch. Full input reference: https://gitlab.com/nextgensolutionsltd/cra-evidence/-/blob/main/components/cra-evidence/README.md (`stage`, `image_ref`, `product_name`, `product_version`, `fail_on_kev`, `sign`, `evidence_upload_url` — an optional gs:// or s3:// copy, unrelated to the platform push; its "no evidence_upload_url set — bundle kept as CI artifact only" log line is normal —, `evidence_api_url`, `support_period_end`, `toolkit_ref`).

### GitLab CI

The evidence jobs need a stage that runs **after** the image is built and pushed. Add a new stage (for example `evidence`) to the `stages:` list rather than reusing the build stage, and reference it in `stage:`:

```yaml
stages: [build, evidence]          # add 'evidence' after the stage that pushes the image

include:
  - component: gitlab.com/nextgensolutionsltd/cra-evidence/cra-evidence@v0.3.2
    inputs:
      stage: evidence
      image_ref: "$CI_REGISTRY_IMAGE/<product>:$CI_COMMIT_SHORT_SHA"   # exactly the tag the build job pushes
      product_name: <product>                       # as named in the workspace
      toolkit_ref: v0.3.2                           # pin the scripts to the same release
      evidence_api_url: <platform URL>/api/ingest   # enables the push step
```

Keep `include:` top-level and un-indented; a common mistake is pasting it inside another key. This adds five jobs: `cra:sbom` → `cra:scan-gate` → `cra:sign` → `cra:bundle` → `cra:push`.

### GitHub Actions

Put it in **its own workflow file**, for example `.github/workflows/cra-evidence.yml`, rather than inside an existing release workflow:

```yaml
name: cra-evidence
on:
  push:
    branches: [<default branch>]
    tags: ["v*"]
permissions:
  contents: read
  id-token: write                    # keyless signing via GitHub OIDC
jobs:
  evidence:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      - uses: GitCod3r/cra-evidence/github-action@v0.3.2
        with:
          image_ref: ghcr.io/<org>/<product>:${{ github.sha }}   # the image the release workflow pushed
          product_name: <product>
          evidence_api_url: <platform URL>/api/ingest
        env:
          CRA_INGEST_TOKEN: ${{ secrets.CRA_INGEST_TOKEN }}
```

The image must already exist when this runs (trigger on the same tags your release workflow pushes, or use `workflow_run`). Every run archives the bundle as the artifact `cra-evidence-<product>`, even when the gate fails.

### Guidance for both

- Fit the jobs into the existing stages. Do not reorder or remove the user's jobs.
- Leave the KEV gate on (`fail_on_kev` defaults to true). If the user wants it advisory at first, make that an explicit choice (`fail_on_kev: false`) and note it in the MR description.
- The pipeline produces, per release: `manifest.json` (product, provenance, tool versions, sha256 of every file), `sbom.cdx.json`, `scan.json` / `scan.txt`, `kev_result.json`, and cosign signature bundles under `signatures/`. Versions come from the tag, falling back to the short commit SHA.

## Step 3: Connect CI to the workspace

**Preflight the platform URL first**, before anyone waits for a pipeline:

```sh
curl -sS -X POST "<platform URL>/api/ingest/begin" -H "Content-Type: application/json" -d '{"files":["manifest.json"]}'
```

Expected: an application error such as `{"ok":false,"error":"missing bearer token"}` (HTTP 401). If instead the body says `Protected by Vercel Authentication` / `Protected deployment`, or you get an HTML sign-in page or a redirect, the host is a protected preview and CI can never reach it: stop and ask the user for the production URL.

Then, **with MCP (`assistant_setup` scope)**: call `list_products` (and `add_product` if needed), `register_signing_identity` with the CI system, repository path and default branch, and `create_ingest_token` for the product — storing the returned value straight into CI in the same step and never printing it. Confirm to the user what was created (names only).

**Without MCP**, tell the user to do the following themselves, in the app:

1. **Create an ingest token:** Evidence → *CI ingest tokens* → pick the product, scope `evidence`, a label (for example `gitlab-ci main`) → *Create token*. The token `cri_…` is shown **once**.
2. **Store it in CI:**

| CI system | Where | Name | Options |
|---|---|---|---|
| GitLab | Settings → CI/CD → Variables | `CRA_INGEST_TOKEN` | **Masked**. Tick *Protected* only if the pipelines that push run on protected branches — a protected variable is invisible to MR pipelines from unprotected branches, and `cra:push` then fails with "CRA_INGEST_TOKEN is not". |
| GitHub | Settings → Secrets and variables → Actions → New repository secret | `CRA_INGEST_TOKEN` | — |

There is no workspace or product ID variable: the token is bound to one product, and the endpoint is the `evidence_api_url` input.

3. **Register the pipeline's signing identity** (otherwise bundles land as *present*, never *verified*): Evidence → *Signing identities* → product, mode `keyless (OIDC)`, then:

| CI system | Issuer | Identity (SAN) |
|---|---|---|
| GitLab | `https://gitlab.com` | `https://gitlab.com/<namespace>/<project>//.gitlab-ci.yml@refs/heads/<default branch>` — `<namespace>` is the group path or, for a personal project, the username; the double slash is required |
| GitHub | `https://token.actions.githubusercontent.com` | `https://github.com/<org>/<repo>/.github/workflows/<file>@refs/heads/<default branch>` |

Give the user the exact string for their repository. Leave *accept tags* ticked so tag builds verify too. *Require signed* is optional strict mode (unverified bundles never auto-complete anything).

Explain one consequence up front: a bundle produced on another branch — including the merge-request branch you are about to open — verifies as **failed** because the identity is pinned to the default branch. That is expected; the verified bundle arrives from the first default-branch run after the merge.

Wait for the user to confirm it is done. Do not ask to see the values.

## Step 4: Run and verify

1. Open the merge request / pull request and let the pipeline run. Poll non-interactively (`glab ci list`, `glab ci get -p <id>`, `glab ci trace <job-id>` / `gh run list`, `gh run view --log`); pipelines take several minutes when an image is built first.
2. Read every job's result. Vulnerability findings in `scan.txt` are not failures; only a CISA-KEV-listed CVE fails `cra:scan-gate`, and the bundle is still built and archived (evidence of failure is still evidence). Treat a KEV hit as a finding to report, not a pipeline bug. Artifacts are uploaded even from failed jobs: GitLab `glab api "projects/:id/jobs/<job-id>/artifacts/dist/evidence/manifest.json"` (also `dist/scan.txt`, `dist/evidence/kev_result.json`); GitHub `gh run download <run-id> -n cra-evidence-<product>`.
3. Confirm ingestion from the `cra:push` job log (GitHub: the action's last step). Success prints:
   - `push_evidence: begin (N files) -> <platform URL>/api/ingest/begin`
   - one `push_evidence: uploaded <file>` line per file
   - `push_evidence: complete -> …` followed by a JSON object with the platform's verdict: release reference, gate result, integrity, signature status (`verified`, `present` = no identity registered, `failed` = identity mismatch), and how many obligations were completed, with a flag and reason when completion was withheld
   - `push_evidence: OK (HTTP 200)`

   Failure prints the response body and `ERROR: begin rejected (HTTP <code>).` or `ERROR: ingest rejected (HTTP <code>).` and the job fails; the bundle is still in the `cra:bundle` artifact (and the `cra:push` artifact) so nothing is lost.
4. **Merge policy.** Merge only a green pipeline, and only if the user said you may. If every job is green except `cra:push`, and the failure is reachability (401 from a protected host, DNS, 5xx) rather than a token or gate problem, fix the URL or variable and re-run `cra:push` (GitLab: *Retry* the job, `glab ci retry <job-id>`) before merging; do not merge around it, and do not change `evidence_api_url` to silence it.
5. Tell the user where to see it: **Evidence** (the release, its files, hashes and signature status) and **Register** (per-release rows the bundle evidences). After the merge, check the default-branch run shows `verified` and the obligations completed.

## Step 5: Report

Finish with a short report:

- **Evidenced automatically:** the obligations the bundle completed for this release — read the count and codes from the push JSON, from MCP `register_summary` / `evidence_status`, or from the Register page. If the push failed, say plainly: nothing is evidenced yet, the bundle exists as an artifact, and what unblocks the push.
- **Needs a human:** obligations that require a decision, a document, or a process (vulnerability handling policy and disclosure contact, support period declaration, incident reporting contacts, technical documentation, conformity assessment). With MCP, `register_summary` lists the exact codes and due dates; without it, point to the Register filtered by *Due* / *Upcoming*.
- **Suggested next three actions**, in order.
- **Open findings** from the scan or KEV gate, if any, with counts by severity from `scan.txt` and the KEV catalogue date from `kev_result.json`.

Remind the user that CRA Article 14 reporting deadlines for actively exploited vulnerabilities and severe incidents are tracked in the app (Report incident starts the 24 h / 72 h / 14-day clocks from the awareness instant), and that email alerts are switched on under Profile → Notifications.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `begin rejected (HTTP 401)` with a body mentioning `Protected by Vercel Authentication` / `Protected deployment`, or an HTML sign-in page | The platform URL is a protected preview deployment; the token was never evaluated | Use the production platform URL; run the Step 3 preflight before every pipeline |
| `begin rejected (HTTP 401)` with `{"ok":false,"error":"invalid or revoked token"}` | Token revoked, created for another workspace or product, or pasted with whitespace | Create a new token and replace the variable |
| `cra:push`: `evidence_api_url is set but CRA_INGEST_TOKEN is not` | Variable missing, or *Protected* on a variable while the pipeline runs on an unprotected branch | Add the variable / untick Protected (or run on a protected branch) |
| Signature status `present` | No signing identity registered for the product | Register it (Step 3) and re-verify the release from the Evidence page |
| Signature status `failed` | Identity mismatch: feature branch vs default branch, `main` vs `master`, missing `//` in the GitLab SAN, tag build without *accept tags*, wrong workflow file name on GitHub | Correct the identity string; merge and let the default-branch run produce the verified bundle |
| `cra:sbom` cannot pull the image / SBOM nearly empty | `image_ref` not pushed yet (stage order), tag expression differs from the build job's, or registry auth | Put the evidence stage after the build stage; copy the exact tag expression from the build job |
| `stage evidence is not defined` (or similar) | The chosen stage is missing from `stages:` | Add it to the list |
| KEV gate fails | A dependency has a known exploited vulnerability | Upgrade or replace it. Do not bypass |
| `HTTP 413` on push | Platform or component older than v0.3.0 (single-request cap 4 MB) | Pin `@v0.3.2` / `toolkit_ref: v0.3.2`; the direct-to-storage transport has no cap |
| Two copies of every file in the GitLab artifact | Component older than v0.2.2 | Pin `@v0.3.2` |
| `glab mr create`: `--fill` conflicts with `--title` | CLI flag combination | Use `--title` + `--description`, or `--fill` alone |
| Magic link / sign-in mail "not received" | Spam folder | Check spam; sender is notifications@compliance-os.eu |

## When to stop and hand back

Stop and tell the user plainly if:

- the project is on neither GitLab nor GitHub (the raw API still works: see the platform docs, *Connect your pipeline → Any other CI*),
- the build produces no container image,
- the platform URL fails the Step 3 preflight (protected or unreachable),
- the product looks like it may be an important or critical category and the user is unsure,
- the pipeline would need the user's existing security jobs removed to work,
- anything asks you to handle a secret outside the MCP path described above.

Support: hello@compliance-os.eu · security reports: security@compliance-os.eu · docs: https://compliance-os.eu/docs/pipeline and https://compliance-os.eu/docs/assistant (MCP)

Compliance management tool — engineering and process guidance, not legal advice.
