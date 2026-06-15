# AccuKnox Scan (Consolidated)

A single GitHub Action that runs any combination of AccuKnox security scans —
**SAST, IaC, DAST, Secret detection, and SBOM generation** — and uploads the
results to your AccuKnox CSPM panel. One action, one set of credentials, one
download of the scanner.

Pick the scans you want with the `scan_type` input:

| `scan_type` value | Scan | What it does |
|-------------------|------|--------------|
| `sast` | SAST (OpenGrep) | Static analysis of source code |
| `sq-sast` | SAST (SonarQube) | Static analysis via SonarQube / SonarCloud |
| `iac` | Infrastructure as Code | Misconfiguration scan of Terraform, Kubernetes, etc. |
| `dast` | Dynamic Application Security Testing | ZAP baseline / full scan of a running app |
| `secret` | Secret detection | Finds committed credentials and secrets |
| `sbom` | SBOM generation | Software Bill of Materials for a path or container image |
| `container` | Container image scan | Vulnerability scan of a container image |

`scan_type` accepts a **comma/space-separated list**, so you can run as many
scans as you want in a single step.

---

## Why this action

- **One step, many scans.** `scan_type: "sast,iac,secret,sbom"` runs them all in
  sequence — no need to wire up five separate actions.
- **Shared setup.** The `accuknox-aspm-scanner` binary is downloaded once (pinned
  by `scanner_version`) and reused across every scan.
- **Shared credentials.** `accuknox_endpoint`, `accuknox_token`, and
  `accuknox_label` are provided once and apply to all scans.
- **Drop-in replacement** for the individual `sast`, `sq-sast`, `iac`, `dast`,
  `secret`, and SBOM actions.

---

## Prerequisites

- A GitHub-hosted runner (e.g. `ubuntu-latest`) or a self-hosted runner with
  **Docker available** — the scanner runs in `--container-mode`.
- Your AccuKnox panel **endpoint**, **token**, and a **label**, stored as
  repository or organization secrets.
- For `sq-sast`: a reachable SonarQube / SonarCloud instance and a token.
- For `dast`: a target application URL reachable from the runner.

Store secrets under **Settings → Secrets and variables → Actions**:

| Secret | Used by |
|--------|---------|
| `ACCUKNOX_ENDPOINT` | all scans |
| `ACCUKNOX_TOKEN` | all scans |
| `ACCUKNOX_LABEL` | all scans |
| `SONAR_TOKEN`, `SONAR_HOST_URL`, `SONAR_PROJECT_KEY` | `sq-sast` |
| `ANTHROPIC_API_KEY` | `sast` with AI analysis |

---

## Quick start

```yaml
name: AccuKnox Security
on: [push]

jobs:
  scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: AccuKnox Scan
        uses: accuknox/accuknox-scan-action@latest
        with:
          scan_type: "sast,iac,secret,sbom"
          accuknox_endpoint: ${{ secrets.ACCUKNOX_ENDPOINT }}
          accuknox_token: ${{ secrets.ACCUKNOX_TOKEN }}
          accuknox_label: ${{ secrets.ACCUKNOX_LABEL }}
          sbom_project_name: "my-project"
```

---

## Full workflow example

A complete, copy-paste pipeline exercising **every** scan type. Save it as
`.github/workflows/accuknox-security.yml`.

**Before you run it:**

1. Add these repository secrets (**Settings → Secrets and variables → Actions**):
   `ACCUKNOX_ENDPOINT`, `ACCUKNOX_TOKEN`, `ACCUKNOX_LABEL`. Add the `SONAR_*`
   secrets only if you keep the SonarQube job.
2. Replace the few values marked `# CHANGE ME`.
3. Drop any job you don't need (e.g. delete `dast` if you have no live URL).

Triggers: runs on every push to `main` and on PRs, weekly on a schedule (catches
newly disclosed CVEs even when code hasn't changed), and on demand via the
**Run workflow** button (`workflow_dispatch`).

```yaml
name: AccuKnox Security Suite

on:
  push:
    branches: [main]
  pull_request:
  schedule:
    - cron: "0 2 * * 1"      # weekly — Mondays at 02:00 UTC
  workflow_dispatch:          # adds a manual "Run workflow" button

permissions:
  contents: read

jobs:
  # ----------------------------------------------------------------
  # SAST + IaC + Secret + SBOM — all in one step
  # ----------------------------------------------------------------
  static-scans:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: AccuKnox Scan
        uses: accuknox/accuknox-scan-action@latest
        with:
          scan_type: "sast,iac,secret,sbom"

          accuknox_endpoint: ${{ secrets.ACCUKNOX_ENDPOINT }}
          accuknox_token: ${{ secrets.ACCUKNOX_TOKEN }}
          accuknox_label: ${{ secrets.ACCUKNOX_LABEL }}
          soft_fail: "true"                 # report findings, don't fail the build
          upload_results: "true"            # upload SBOM as an artifact

          sast_severity: "HIGH,CRITICAL"
          sbom_project_name: "my-project"   # CHANGE ME

  # ----------------------------------------------------------------
  # SonarQube SAST (delete this job if you don't use SonarQube)
  # ----------------------------------------------------------------
  sonarqube-sast:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: AccuKnox SQ-SAST
        uses: accuknox/accuknox-scan-action@latest
        with:
          scan_type: "sq-sast"
          accuknox_endpoint: ${{ secrets.ACCUKNOX_ENDPOINT }}
          accuknox_token: ${{ secrets.ACCUKNOX_TOKEN }}
          accuknox_label: ${{ secrets.ACCUKNOX_LABEL }}
          sonar_project_key: ${{ secrets.SONAR_PROJECT_KEY }}
          sonar_token: ${{ secrets.SONAR_TOKEN }}
          sonar_host_url: ${{ secrets.SONAR_HOST_URL }}

  # ----------------------------------------------------------------
  # DAST against a deployed/staging URL (delete if not applicable)
  # ----------------------------------------------------------------
  dast:
    runs-on: ubuntu-latest
    steps:
      - name: AccuKnox DAST
        uses: accuknox/accuknox-scan-action@latest
        with:
          scan_type: "dast"
          accuknox_endpoint: ${{ secrets.ACCUKNOX_ENDPOINT }}
          accuknox_token: ${{ secrets.ACCUKNOX_TOKEN }}
          accuknox_label: ${{ secrets.ACCUKNOX_LABEL }}
          dast_target_url: "https://staging.my-app.example.com"   # CHANGE ME
          dast_scan_type: "baseline"        # or "full-scan"
          dast_severity_threshold: "HIGH"

  # ----------------------------------------------------------------
  # Container image scan — build from your Dockerfile, then scan it
  # ----------------------------------------------------------------
  container-scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Build image
        run: docker build -t my-app:${{ github.sha }} .   # CHANGE ME (image name)

      - name: AccuKnox Container Scan
        uses: accuknox/accuknox-scan-action@latest
        with:
          scan_type: "container"
          accuknox_endpoint: ${{ secrets.ACCUKNOX_ENDPOINT }}
          accuknox_token: ${{ secrets.ACCUKNOX_TOKEN }}
          accuknox_label: ${{ secrets.ACCUKNOX_LABEL }}
          container_image_ref: "my-app:${{ github.sha }}"   # match the name above
          container_severity: "HIGH,CRITICAL"
```

---

## Focused examples

### SAST with AI analysis

```yaml
- uses: accuknox/accuknox-scan-action@latest
  with:
    scan_type: "sast"
    accuknox_endpoint: ${{ secrets.ACCUKNOX_ENDPOINT }}
    accuknox_token: ${{ secrets.ACCUKNOX_TOKEN }}
    accuknox_label: ${{ secrets.ACCUKNOX_LABEL }}
    sast_severity: "HIGH,CRITICAL"
    sast_ai_analysis: "true"
    anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
```

### SonarQube SAST

```yaml
- uses: accuknox/accuknox-scan-action@latest
  with:
    scan_type: "sq-sast"
    accuknox_endpoint: ${{ secrets.ACCUKNOX_ENDPOINT }}
    accuknox_token: ${{ secrets.ACCUKNOX_TOKEN }}
    accuknox_label: ${{ secrets.ACCUKNOX_LABEL }}
    sonar_project_key: ${{ secrets.SONAR_PROJECT_KEY }}
    sonar_token: ${{ secrets.SONAR_TOKEN }}
    sonar_host_url: ${{ secrets.SONAR_HOST_URL }}
```

### SBOM of a container image (instead of a path)

```yaml
- uses: accuknox/accuknox-scan-action@latest
  with:
    scan_type: "sbom"
    accuknox_endpoint: ${{ secrets.ACCUKNOX_ENDPOINT }}
    accuknox_token: ${{ secrets.ACCUKNOX_TOKEN }}
    accuknox_label: ${{ secrets.ACCUKNOX_LABEL }}
    upload_results: "true"
    sbom_scan_type: "image"
    sbom_image_ref: "ghcr.io/my-org/my-app:latest"
    sbom_project_name: "my-project"
```

### Container image vulnerability scan

Build the image from your Dockerfile first, then scan it by tag:

```yaml
- uses: actions/checkout@v4

- name: Build image
  run: docker build -t my-app:${{ github.sha }} .

- name: Scan image
  uses: accuknox/accuknox-scan-action@latest
  with:
    scan_type: "container"
    accuknox_endpoint: ${{ secrets.ACCUKNOX_ENDPOINT }}
    accuknox_token: ${{ secrets.ACCUKNOX_TOKEN }}
    accuknox_label: ${{ secrets.ACCUKNOX_LABEL }}
    container_image_ref: "my-app:${{ github.sha }}"
    container_severity: "HIGH,CRITICAL"
```

The image just needs to be present in the runner's local Docker daemon (built
in a previous step). You can pair it with SBOM in one step:
`scan_type: "container,sbom"`.

### DAST against a running app

```yaml
- uses: accuknox/accuknox-scan-action@latest
  with:
    scan_type: "dast"
    accuknox_endpoint: ${{ secrets.ACCUKNOX_ENDPOINT }}
    accuknox_token: ${{ secrets.ACCUKNOX_TOKEN }}
    accuknox_label: ${{ secrets.ACCUKNOX_LABEL }}
    dast_target_url: "https://my-app.example.com"
    dast_scan_type: "baseline"      # or full-scan
    dast_severity_threshold: "HIGH"
```

---

## Inputs

### Common

| Input | Required | Default | Description |
|-------|----------|---------|-------------|
| `scan_type` | yes | – | Scans to run: any of `sast`, `sq-sast`, `iac`, `dast`, `secret`, `sbom`, `container` (comma/space separated) |
| `accuknox_endpoint` | yes | – | AccuKnox CSPM panel endpoint URL |
| `accuknox_token` | yes | – | AccuKnox auth token |
| `accuknox_label` | yes | – | Label for associating scan results |
| `scanner_version` | no | `v0.14.6` | `accuknox-aspm-scanner` release tag |
| `soft_fail` | no | `true` | Do not fail the pipeline on findings (all scans) |
| `upload_results` | no | `false` | Upload the SBOM results as an artifact (SBOM only) |

### SAST — `sast` (OpenGrep)

| Input | Default | Description |
|-------|---------|-------------|
| `sast_severity` | `HIGH` | Severities (MEDIUM, HIGH, CRITICAL) |
| `sast_ai_analysis` | `false` | Enable AI analysis |
| `anthropic_api_key` | `""` | Anthropic key for AI analysis |

### SAST — `sq-sast` (SonarQube)

| Input | Default | Description |
|-------|---------|-------------|
| `sonar_project_key` | `""` | Project key (required for sq-sast) |
| `sonar_org_id` | `""` | Organisation ID (cloud only) |
| `sonar_token` | `""` | Auth token (required for sq-sast) |
| `sonar_host_url` | `""` | Host URL (required for sq-sast) |
| `skip_sonar_scan` | `false` | Skip scan, upload existing report |

### IaC — `iac`

| Input | Default | Description |
|-------|---------|-------------|
| `iac_directory` | `.` | Directory to scan |
| `iac_file` | `""` | Single file to scan (mutually exclusive with directory) |
| `iac_compact` | `true` | Do not display code blocks |
| `iac_quiet` | `true` | Display only failed checks |
| `iac_framework` | `""` | Restrict to a framework, e.g. Kubernetes/Terraform |

### DAST — `dast`

| Input | Default | Description |
|-------|---------|-------------|
| `dast_target_url` | `""` | Target URL (required for DAST) |
| `dast_scan_type` | `baseline` | `baseline` or `full-scan` |
| `dast_severity_threshold` | `HIGH` | LOW, MEDIUM, HIGH |

### Secret — `secret`

| Input | Default | Description |
|-------|---------|-------------|
| `secret_results` | `""` | verified, unknown, unverified, filtered_unverified |
| `secret_branch` | `""` | Branch to scan (`all-branches` for all) |
| `secret_exclude_paths` | `""` | Comma-separated paths to exclude |
| `secret_additional_arguments` | `""` | Extra args for the secret scanner |
| `secret_base_command` | `""` | Override the base scan command |

### SBOM — `sbom`

| Input | Default | Description |
|-------|---------|-------------|
| `sbom_scan_type` | `path` | `path` or `image` |
| `sbom_image_ref` | `""` | Image reference (required when type is image) |
| `sbom_scan_path` | `.` | Filesystem path (when type is path) |
| `sbom_severity` | `UNKNOWN,LOW,MEDIUM,HIGH,CRITICAL` | Severities to include |
| `sbom_project_name` | `""` | AccuKnox project name (required for SBOM) |

### Container — `container`

| Input | Default | Description |
|-------|---------|-------------|
| `container_image_ref` | `""` | Image (built in a previous step) to scan, e.g. `my-app:latest` (required for container) |
| `container_severity` | `UNKNOWN,LOW,MEDIUM,HIGH,CRITICAL` | Severities to include |

---

## How it works

1. **Setup** — validates the common credentials, parses `scan_type` into exact
   tokens, downloads the `accuknox-aspm-scanner` binary once into `$RUNNER_TEMP`,
   and records which scans were requested.
2. **Scans** — each requested scan runs in its own step, in this fixed order:

   ```
   sast → sq-sast → iac → dast → secret → sbom → container
   ```

   Each scan invokes the scanner in `--container-mode` and uploads its findings
   to the AccuKnox panel under your `accuknox_label`.
3. **Artifact** — if `upload_results: "true"` and `sbom` is in `scan_type`, the
   SBOM result (`results-sbom.json`) is uploaded as `accuknox-sbom-results`.

---

## Outputs & artifacts

- Findings for every scan are uploaded to the **AccuKnox CSPM panel**, viewable
  under the `accuknox_label` you provided.
- When `upload_results: "true"` and `sbom` is in `scan_type` (either `path` or
  `image`), the SBOM result is attached to the workflow run as the
  **`accuknox-sbom-results`** artifact (`results-sbom.json`).

---

## Notes & troubleshooting

- **Docker required.** The scanner runs in `--container-mode`; GitHub-hosted
  `ubuntu-latest` runners already provide Docker. Self-hosted runners must have a
  working Docker daemon.
- **`scan_type` token matching is exact.** `sast` and `sq-sast` are distinct —
  listing `sast` does **not** trigger `sq-sast` and vice versa. Unknown values
  produce a warning; an empty/invalid list fails the step.
- **`soft_fail` is global.** With `soft_fail: "false"`, the first scan that finds
  blocking issues fails the job and later scans in the list do not run. Use
  `soft_fail: "true"` (default) to report everything without breaking the build.
- **`sq-sast` requirements.** `sonar_project_key`, `sonar_token`, and
  `sonar_host_url` are mandatory; the step errors early if any is missing.
- **`dast` requirements.** `dast_target_url` is mandatory and must be reachable
  from the runner.
- **`sbom` requirements.** `sbom_project_name` is mandatory. For
  `sbom_scan_type: "image"`, `sbom_image_ref` is also required.
- **`container` requirements.** `container_image_ref` is mandatory and must
  refer to an image already present in the runner's Docker daemon — build it in
  a previous step (`docker build -t my-app:tag .`) before this scan.
- **Pinning.** Pin the action to a tag (`@v1`) and set `scanner_version` to a
  specific release for reproducible runs.
