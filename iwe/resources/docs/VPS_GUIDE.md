# iwe VPS Installation, Template Store & AI Agent Setup Guide

This guide covers installing **`iwe`** on a local machine or headless Linux VPS without cloning the repository, configuring where Template Bundles are stored and discovered, and equipping AI coding agents with the `iwe` Agent Skill.

---

## 1. Local & VPS Installation (No Repo Clone Required)

`iwe` is packaged as a standalone Python CLI tool with its boilerplate templates, guides, and Agent Skill embedded in the wheel.

### Prerequisites (Ubuntu / Debian VPS)
- Python 3.10+ (`python3 --version`)
- `git`
- At least 1 GB RAM (2 GB+ recommended when running headless Chromium)

### Step 1: Install `iwe`

Choose one of the following isolated installation methods:

#### Option A: `uv` (Fastest, Recommended)
```bash
# Install uv if not present
curl -LsSf https://astral.sh/uv/install.sh | sh

# Install iwe globally as a CLI tool
uv tool install git+https://github.com/Oluwaferanmi-Michael/iwe.git
```

#### Option B: `pipx`
```bash
sudo apt-get update && sudo apt-get install -y pipx
pipx ensurepath

# Install iwe globally
pipx install git+https://github.com/Oluwaferanmi-Michael/iwe.git
```

#### Option C: Dedicated Virtual Environment (`venv` + `pip`)
```bash
python3 -m venv /opt/iwe-venv
/opt/iwe-venv/bin/pip install --upgrade pip
/opt/iwe-venv/bin/pip install git+https://github.com/Oluwaferanmi-Michael/iwe.git

# Symlink binary onto PATH
sudo ln -sf /opt/iwe-venv/bin/iwe /usr/local/bin/iwe
```

### Step 2: Install Headless Chromium & Linux System Dependencies

Playwright requires Chromium and its shared OS libraries on a headless Linux VPS. Run `playwright install` using the Python environment where `iwe` was installed:

```bash
# If installed with uv:
~/.local/share/uv/tools/iwe/bin/playwright install chromium
sudo ~/.local/share/uv/tools/iwe/bin/playwright install-deps chromium

# If installed with pipx:
~/.local/pipx/venvs/iwe/bin/playwright install chromium
sudo ~/.local/pipx/venvs/iwe/bin/playwright install-deps chromium

# If installed in /opt/iwe-venv:
/opt/iwe-venv/bin/playwright install chromium
sudo /opt/iwe-venv/bin/playwright install-deps chromium
```

> **Tip (Fonts on Minimal VPS Images):** Minimal Ubuntu/Debian servers often ship with almost no system fonts, causing PDFs to render missing glyphs. Install standard font families:
> ```bash
> sudo apt-get install -y fonts-liberation fonts-dejavu-core fonts-noto-core
> ```

### Step 3: Verify the Installation (Smoke Test)

```bash
# Confirm CLI is on PATH
iwe --help

# Scaffold a temporary bundle and render a test PDF
iwe new smoke-test -t /tmp/iwe-smoke
iwe generate smoke-test -t /tmp/iwe-smoke --data /tmp/iwe-smoke/smoke-test/sample.json --output /tmp/smoke-test.pdf --json

# Clean up smoke test
rm -rf /tmp/iwe-smoke /tmp/smoke-test.pdf
```

A healthy installation exits with code `0` and prints:
```json
{"status": "success", "document_path": "/tmp/smoke-test.pdf", "bundle": "smoke-test"}
```

### Upgrading `iwe` on the VPS

```bash
# uv
uv tool upgrade iwe

# pipx
pipx upgrade iwe

# venv
/opt/iwe-venv/bin/pip install --upgrade --force-reinstall git+https://github.com/Oluwaferanmi-Michael/iwe.git
```

---

## 2. Template Store Location Guide

`iwe` discovers Template Bundles from a **Templates Directory** without requiring any central registry file. Every subfolder inside the Templates Directory (excluding hidden folders starting with `.` or `_`) is treated as a Template Bundle.

### Directory Resolution Precedence

When any command (`list`, `sample`, `preview`, `generate`, `new`) runs, `iwe` resolves the active Templates Directory in this exact order:

| Priority | Source | Example | Behavior |
| :--- | :--- | :--- | :--- |
| **1** | CLI flag `-t` / `--templates-dir` | `iwe list -t /srv/iwe-templates` | Always wins for that command invocation |
| **2** | Environment variable `IWE_TEMPLATES_DIR` | `export IWE_TEMPLATES_DIR=/srv/iwe-templates` | Overrides all workspace and home defaults |
| **3** | Workspace `./iwe-templates/` | `<cwd>/iwe-templates/` | Primary local project directory (used automatically if it exists, and created by `iwe new` when no higher tier is set) |
| **4** | Workspace `./templates/` | `<cwd>/templates/` | Legacy compatibility fallback (used if `./iwe-templates/` does not exist) |
| **5** | User Home `~/.iwe/templates/` | `/home/ubuntu/.iwe/templates/` | Global fallback for reading bundles when no local workspace directory exists |

### Recommended Layouts for a VPS

#### Pattern A: Single Shared Template Store (Multi-Agent / Multi-Service VPS)
Keep all organization templates in one dedicated directory (optionally backed by its own Git repo) and point `IWE_TEMPLATES_DIR` to it:

```bash
sudo mkdir -p /srv/iwe-templates
sudo chown -R $USER:$USER /srv/iwe-templates
```

Persist the environment variable in `~/.bashrc` or `/etc/environment`:
```bash
export IWE_TEMPLATES_DIR="/srv/iwe-templates"
```

Directory structure:
```text
/srv/iwe-templates/
├── commercial-invoice/
│   ├── template.html
│   ├── schema.py
│   ├── config.json
│   ├── sample.json
│   └── assets/
├── executive-report/
│   └── ...
└── certificate/
    └── ...
```

#### Pattern B: Global User Store (Zero Config)
Place bundles in `~/.iwe/templates/`. Any script or AI agent running from any directory (that doesn't have its own `./iwe-templates/` or `./templates/`) will automatically discover them.

#### Pattern C: Project-Scoped Store
Keep templates version-controlled alongside an application in `./iwe-templates/`. Running `iwe new <bundle_name>` inside the project automatically creates `./iwe-templates/<bundle_name>/`.

### Generated Document Output Location
By default, `iwe generate` writes PDFs to `./generated/<bundle_name>-<timestamp>.pdf` relative to the current working directory. On a VPS, pass `--output /path/to/output.pdf` explicitly so scripts and agents always know the exact destination path.

---

## 3. AI Agent Skill Setup & Operation

`iwe` ships with a built-in **Agent Skill** (`SKILL.md`) authored for autonomous coding agents. It teaches agents the canonical domain vocabulary, how to scaffold and author valid Template Bundles, print CSS rules, `--json` automation mode, and exit codes.

### Installing the Agent Skill

#### Inside a Project Workspace (Default)
Run from the root of any workspace where your AI agent operates:
```bash
iwe skill install
```
This writes the skill to:
```text
.agents/skills/iwe/SKILL.md
```

#### Installing for Global Agent Harnesses
If your agent runtime reads skills from a global directory (e.g., `~/.agents/skills/` or `~/.gemini/skills/`), copy the installed skill there:
```bash
mkdir -p ~/.agents/skills/iwe
cp .agents/skills/iwe/SKILL.md ~/.agents/skills/iwe/SKILL.md
```

#### Exporting Offline Reference Guides for Agents
To give an agent full local access to the CLI, Template Authoring, and VPS guides in markdown:
```bash
iwe guide --export ./docs/iwe
```
Or view any topic directly in the terminal:
```bash
iwe guide --topic cli
iwe guide --topic templates
iwe guide --topic vps
```

### Headless VPS Conventions for AI Agents

When an AI agent operates `iwe` on a headless VPS:
1. **Always pass `--json`**: Structured JSON envelopes on stdout/stderr make parsing deterministic.
   ```bash
   iwe generate invoice --data /tmp/payload.json --output /tmp/invoice.pdf --json
   ```
2. **Use `--no-open` with `preview`**: Headless servers have no GUI browser. Use `--no-open --json` to compile and verify HTML/schema integrity without attempting to launch a browser:
   ```bash
   iwe preview invoice --data /srv/iwe-templates/invoice/sample.json --no-open --json
   ```
3. **Check Exit Codes**:
   - `0`: Success.
   - `1`: Validation error (`schema.py`), missing bundle, or malformed JSON payload. Read stderr and fix the payload or schema.
   - `2`: Playwright/Chromium rendering error (usually missing Chromium binary or OS deps — revisit Step 2).
4. **Verify Active Template Store**: Have the agent run `iwe list --json` first to confirm which bundles are visible from the active Templates Directory.

---

## 4. End-to-End Integration: Tally + Framer + Hermes + Cloudflare R2

When running `iwe` on a VPS behind an existing AI agent webhook (such as Hermes at `lead-webhook.splashscreen.ca`), **Cloudflare R2** provides a zero-egress, serverless way to host generated PDFs and status payloads for a Framer results page.

### Architecture Flow

```text
Tally Form (embedded in Framer)
   ├─ 1. Tally webhook -> POST https://lead-webhook.splashscreen.ca (async)
   └─ 2. Framer listens to Tally.FormSubmitted -> routes parent page to /results?id=<submissionId>

Hermes Agent on VPS
   ├─ 3. Analyzes Tally submission -> builds structured JSON payload
   ├─ 4. Writes row (with results + pdf_url) to Google Sheets
   ├─ 5. Runs: iwe generate <bundle> --data /tmp/<id>.json --output /tmp/<id>.pdf --json
   └─ 6. Uploads to Cloudflare R2 bucket:
         • pdfs/<id>.pdf     -> https://reports.splashscreen.ca/pdfs/<id>.pdf
         • results/<id>.json -> https://reports.splashscreen.ca/results/<id>.json

Framer /results?id=<submissionId> Page
   └─ 7. Polls https://reports.splashscreen.ca/results/<id>.json every 2s:
         • 404 -> show "Analyzing your responses..." loading state
         • 200 -> render dynamic results + "Download PDF" button (pdf_url)
```

### Cloudflare R2 Setup Checklist

1. **Create an R2 Bucket** (e.g. `splashscreen-reports`) in the Cloudflare dashboard.
2. **Attach a Custom Domain** (e.g. `reports.splashscreen.ca`) to the bucket, or keep the bucket private and have Hermes mint SigV4 **presigned URLs** (max 7-day TTL) for sensitive reports.
3. **Configure CORS** on the R2 bucket so the Framer `/results` page can fetch `results/<id>.json`:
   ```json
   [
     {
       "AllowedOrigins": ["https://splashscreen.ca", "https://www.splashscreen.ca"],
       "AllowedMethods": ["GET", "HEAD"],
       "AllowedHeaders": ["*"],
       "MaxAgeSeconds": 3600
     }
   ]
   ```
4. **Set an Object Lifecycle Rule** for automatic cleanup (no VPS cron job needed):
   - Prefix `pdfs/` → Delete after **30 days** (adjust to 7–90 days as needed).
   - Prefix `results/` → Delete after **30 days**.
5. **Create an R2 API Token** with **Object Read & Write** scoped only to `splashscreen-reports`, and export `R2_ACCOUNT_ID`, `R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY`, and `R2_BUCKET` in Hermes's VPS environment.

### Uploading from the VPS (Example)

Using the AWS CLI (S3-compatible) or `boto3` after `iwe generate` succeeds:

```bash
# 1. Generate PDF via iwe
iwe generate lead-report \
  --data /tmp/${SUBMISSION_ID}.json \
  --output /tmp/${SUBMISSION_ID}.pdf \
  --json

# 2. Upload PDF and results JSON to R2
R2_ENDPOINT="https://${R2_ACCOUNT_ID}.r2.cloudflarestorage.com"

aws s3 cp /tmp/${SUBMISSION_ID}.pdf "s3://${R2_BUCKET}/pdfs/${SUBMISSION_ID}.pdf" \
  --endpoint-url "${R2_ENDPOINT}" \
  --content-type "application/pdf" \
  --content-disposition "attachment; filename=\"report-${SUBMISSION_ID}.pdf\""

aws s3 cp /tmp/${SUBMISSION_ID}-result.json "s3://${R2_BUCKET}/results/${SUBMISSION_ID}.json" \
  --endpoint-url "${R2_ENDPOINT}" \
  --content-type "application/json"

# 3. Clean up local temp files
rm -f /tmp/${SUBMISSION_ID}.pdf /tmp/${SUBMISSION_ID}.json /tmp/${SUBMISSION_ID}-result.json
```

> **Note on Framer iframe redirects:** When Tally is embedded inside an iframe on Framer, listen for Tally's `Tally.FormSubmitted` `postMessage` event in Framer and redirect the parent window (`window.location.href = "/results?id=" + id`) so the entire page navigates rather than only the iframe.

