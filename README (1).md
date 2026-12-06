# 💧 Tender Requirement Extractor

An AI-powered tool for **pump sales engineers**. Upload a tender pack (PDF, scanned PDF, Excel, drawings) and get back every pump with its technical requirements, every non-technical condition (critical ones highlighted), and a list of issues to double-check - without reading hundreds of pages.

Built for the *Analyzer Tensor - Round 1: Tender Requirement Extraction* challenge. Built with **Python + Streamlit + Google Gemini**.

---

## ✨ Features

| | |
|---|---|
| 🔧 **Part A - Pumps** | Each pump type separately with working / standby / total quantity and ~50 selection parameters (flow, head, NPSH, motor power, speed, liquid, materials, standards, site data ...). Values keep the unit as written **and** a normalised value (m³/h, m, kW, bar, rpm). |
| 📋 **Part B - Conditions** | Eligibility, documents, deadlines, deposits (EMD), penalties, payment, delivery, site terms and anything else. **Critical** (can disqualify the bid) vs **routine**. |
| 🔄 **Corrigenda** | Amendments override the original values; changes are flagged and listed. |
| 🔍 **Never guessed** | Anything not in the tender shows **NOT STATED**. Every value has a source (file, page, clause, quote) and is checked against the document text. |
| ⚠️ **Issues** | Missing data, inconsistent quantities, unrealistic values (e.g. motor smaller than hydraulic power), unverifiable quotes. |
| 📤 **Exports** | Excel workbook, JSON (database master), CSV (one row per pump parameter). |
| 🖼️ **Scans & drawings** | Rotated or skewed scanned pages and drawings are read with Gemini vision. |

---

## 🧰 Tech stack

Python 3.10+ · Streamlit (UI) · PyMuPDF (PDF text, tables, page images) · openpyxl (Excel) · Pillow (images) · Google Gemini via `google-genai` (structured JSON output, vision) · Pydantic (schema) · pint (unit conversion) · RapidFuzz (quote verification) · pandas (exports)

## 🔁 How it works

```
Upload files
   -> ingest      PDF text + tables, scanned pages -> images, Excel -> text, images
   -> classify    main / annexure / BOQ / drawing / corrigendum (corrigenda placed last)
   -> Gemini #1   pumps (all files, JSON schema enforced)
   -> Gemini #2   conditions + tender details (text + scans)
   -> verify      each quote searched in the cited page; page corrected or flagged
   -> normalise   units -> canonical; range / consistency checks; critical-severity rules
   -> output      screen view + Excel + JSON + CSV
```

## 📁 Project structure

```
tender-extractor/
├── app.py                 Streamlit app (UI)
├── run_cli.py             Command-line alternative
├── run_windows.bat        One-click launcher (Windows)
├── run_mac_linux.sh       One-click launcher (Mac/Linux)
├── requirements.txt       Python libraries
├── .env.example           Template for the API key (copy to .env)
├── START_HERE.md          Plain-language quick start
├── demo/                  Fictional demo tender pack + ANSWER_KEY.md
├── docs/                  Setup & GitHub guide (PDF)
├── src/
│   ├── config.py          Settings, API key, model list
│   ├── ingest.py          Read PDFs / Excel / images, build the AI input
│   ├── prompts.py         Generic extraction rules (nothing tender-specific)
│   ├── schema.py          Pydantic models = JSON schema for the AI
│   ├── vocab.py           Fixed parameter names, groups, plausible ranges
│   ├── llm.py             Gemini client (retries, model fallback)
│   ├── units.py           Unit conversion (pint)
│   ├── validate.py        Quote check, sanity checks, critical rules, checklist
│   ├── pipeline.py        Orchestration + final result assembly
│   ├── export.py          JSON / CSV / Excel
│   └── ui_components.py   Theme (CSS) and HTML helpers
└── tests/                 Offline tests (no API key needed)
```

---

## ▶️ Run it in VS Code (step by step)

**You need:** Python 3.10+ (https://www.python.org/downloads/ - tick **Add python.exe to PATH** on Windows) and a free Gemini API key (https://aistudio.google.com/apikey).

1. **Open the folder** - unzip the project, then in VS Code: *File → Open Folder* → choose `tender-extractor` (the folder containing `app.py`). Click *Yes, I trust the authors*.
2. **Open a terminal** - *Terminal → New Terminal*.
3. **Install libraries (one time)**
   ```powershell
   python -m pip install --user -r requirements.txt
   ```
   > Use `python -m pip` (not plain `pip`) - it avoids "Application Control blocked pip.exe" errors on managed Windows PCs.
4. **Add your API key**
   ```powershell
   copy .env.example .env
   ```
   Open `.env` in VS Code, set these two lines, and save (Ctrl+S):
   ```
   GEMINI_API_KEY=AIza...your-key
   GEMINI_MODELS=gemini-3.5-flash,gemini-3.5-flash-lite
   ```
   (Mac/Linux: use `cp .env.example .env`.) The file must be named exactly `.env`.
5. **Start the app**
   ```powershell
   python -m streamlit run app.py
   ```
   The browser opens at http://localhost:8501 (or Ctrl+Click the link in the terminal).
6. **Use it** - drag all files of one tender into the upload box → **Extract requirements** → wait 1-4 minutes → review the *Pumps*, *Conditions*, *Issues* tabs → *Download* the Excel file.
7. **Stop** - click in the terminal and press **Ctrl+C**.

**Try the demo first:** upload the 8 files in `demo/Demo_Tender_Pack/` and compare with `demo/ANSWER_KEY.md`.

**Command-line alternative:** `python run_cli.py path/to/tender_folder --out output`
**Tests (no API key needed):** `python -m pip install --user pytest` then `python -m pytest -q`

---

## 🐙 Upload to GitHub

> The project's `.gitignore` already keeps your `.env` (API key) out of Git. **Never upload your key.**

### Option A - VS Code + Git (recommended)
1. Install Git: https://git-scm.com/downloads (accept defaults), then restart VS Code.
2. One-time identity (VS Code terminal):
   ```powershell
   git config --global user.name "Your Name"
   git config --global user.email "you@example.com"
   ```
3. Create an empty repo on GitHub: **+ → New repository** → name `tender-extractor` → choose **Private** → *do not* tick README/.gitignore → **Create repository**. Copy the repo URL.
4. In the VS Code terminal (inside the project folder):
   ```powershell
   git init
   git add .
   git status
   git commit -m "Initial commit: Tender Requirement Extractor"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/tender-extractor.git
   git push -u origin main
   ```
   Check that `git status` does **not** list `.env`. A browser window may ask you to sign in to GitHub the first time.
5. Refresh the GitHub page - all files should appear.

*Prefer clicking?* In VS Code open the **Source Control** icon (left bar) → **Initialize Repository** → type a message → **Commit** → **Publish Branch** → choose **Private**.

### Option B - Web upload (no Git needed)
1. GitHub → **+ → New repository** → name it, set **Private**, **Create repository**.
2. Click **uploading an existing file**.
3. Open the unzipped folder, press Ctrl+A, and drag **all contents** into the browser (never include `.env`).
4. Scroll down → **Commit changes**.

### Give someone access (e.g. the challenge reviewers)
Repo → **Settings → Collaborators → Add people** → enter the username (e.g. `analyzer-tensor-careers`).

### If you pushed your API key by mistake
Delete the key at https://aistudio.google.com/apikey and create a new one - deleting the file from GitHub is not enough.

---

## ☁️ Deploy a shareable link (free, optional)

1. Push the project to GitHub (above).
2. Go to https://share.streamlit.io → sign in with GitHub → **Create app**.
3. Pick the repository, branch `main`, main file `app.py`.
4. **Advanced settings →** Python 3.12 → **Secrets**:
   ```
   GEMINI_API_KEY = "AIza...your-key"
   GEMINI_MODELS = "gemini-3.5-flash,gemini-3.5-flash-lite"
   ```
5. **Deploy**. Share the `*.streamlit.app` link. (Without a secret, the sidebar asks each user for their own key.)

---

## 🗄️ Output design (database-ready)

* Stable `schema_version`, `tender_id` (hash of file contents), `pump_id`, `condition_id`, `issue_id`.
* Every pump carries **all** vocabulary parameters; missing ones have `status: "not_stated"` → fixed columns across tenders.
* Numeric values keep `value` + `unit` as written and add `value_canonical` + `unit_canonical`.
* Controlled vocabularies for parameter names, condition categories, severities and issue categories.
* Every item has `source {file, location, clause, evidence, grounding}`.
* `*_pump_parameters.csv` (one row per pump parameter) loads straight into SQL / pandas.

## ⚠️ Limitations

* Free Gemini tier has rate limits; very large packs have low-relevance pages skipped (reported in *Issues*).
* Handwriting or very poor scans may be misread - those values show "From scanned image"; verify them.
* AI output can be wrong - always verify critical values against the source before bidding.
* Model names change over time (Dec 2026: `gemini-3.5-flash`, `gemini-3.5-flash-lite`). On a `404 NOT_FOUND` error, set `GEMINI_MODELS` in `.env` to a current model: https://ai.google.dev/gemini-api/docs/models

## 🛠️ Troubleshooting

| Problem | Fix |
|---|---|
| `python` not recognised | Install Python with **Add to PATH**, restart VS Code |
| `pip.exe` blocked | Always use `python -m pip ...` and `python -m streamlit ...` |
| `No module named ...` | Re-run the install step in the same terminal |
| Sidebar shows "Key needed" | `.env` missing/misnamed (not `.env.txt`) or key empty |
| `404 NOT_FOUND` model error | Update `GEMINI_MODELS` in `.env`, save, restart |
| `429` / quota | Free-tier limit - wait a minute and retry |
| Page does not open | Go to http://localhost:8501 manually |

## 🔒 Privacy

Tender files are sent to the Google Gemini API for analysis. Do not upload confidential tenders unless that is permitted for your use. Keep the repository private and never commit `.env`.
