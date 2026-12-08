# Kathmandu Valley Air Quality & Smog Analysis (2022–2026)

An end-to-end, reproducible data science investigation of $\text{PM}_{2.5}$ air pollution, meteorological trapping, persistent smog episodes, and Tihar festival impacts in the Kathmandu Valley.

---

## Key Findings at a Glance
1. **Chronic Guideline Exceedance:** **88.8%** of valid days (`2022–2025`) exceed the WHO 2021 24-hour $\text{PM}_{2.5}$ guideline (`15 µg/m³`), while Nepal's NAAQS (`40 µg/m³`) is $2.67\times$ less stringent.
2. **Thermal Inversion & Wind Trapping:** Daily $\text{PM}_{2.5}$ correlates strongly and negatively with 2m temperature ($r = -0.65$), peaking during dry winter inversions (`Dec–Feb`, mean `51.0 µg/m³`) and clearing during the summer monsoon (`Jun–Sep`, mean `20.4 µg/m³`).
3. **Multi-Month Episode Persistence:** Using a rigorous threshold of $\ge 3$ consecutive valid days above `15 µg/m³`, we detect **29 pollution episodes** (longest lasting **193 days**), with a very large regime separation (**Cohen's $d = 1.44$**).

---

## Can You Run This Without an API Key?
* **Yes — Core & Offline Analysis (2022–2025):** All historical datasets (`cleaned_air_quality.csv`, `cleaned_weather.csv`, `kathmandu_integrated_air_quality_weather.csv`, `ktmaqi.csv`, `ktmpm2.5.csv`) are included in this repository. Anyone cloning the repo can run the entire core analysis, episode detection, bootstrap confidence intervals, and AQI exercise advisory **immediately without any API key**.
* **Optional — Live 2025–2026 OpenAQ Ground-Station Update:** To pull fresh 2025–2026 ground-station readings from OpenAQ v3 (`docs.openaq.org`) and re-verify Tihar 2025, Spring 2026, and Tihar 2026, you will need your own free OpenAQ v3 API key.

---

## Setup & Installation

### 1. Clone the Repository
```bash
git clone https://github.com/<your-username>/kathmandu-smog-analysis.git
cd kathmandu-smog-analysis
```

### 2. Create a Virtual Environment & Install Dependencies
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### 3. Configure Your Environment Variables (`.env`)
Copy `.env.example` to `.env` and insert your free OpenAQ v3 key from [explore.openaq.org/account](https://explore.openaq.org/account):
```bash
cp .env.example .env
```
Edit `.env`:
```env
OPENAQ_API_KEY=your_actual_openaq_api_key
```
> **Security Note:** `.env` and all generated `*.png` chart outputs are excluded via `.gitignore` so secrets and local images are never pushed to GitHub. Running the notebook regenerates all figures automatically.

---

## Repository Structure
* `the-smog-year-kathmandu-2022-2025.ipynb` — Main end-to-end visual analysis notebook (Level 1 Foundation, Track A Episode Anatomy, and Bonus 2025–2026 OpenAQ/Bootstrap/AQI modules).
* `cleaned_air_quality.csv` & `cleaned_weather.csv` — Cleaned hourly $\text{PM}_{2.5}/\text{PM}_{10}$ and meteorological series aligned to `Asia/Kathmandu` (`UTC+5:45`).
* `kathmandu_integrated_air_quality_weather.csv` — Merged hourly dataset (`22,536` rows).
* `data_audit_report.md` & `documentation/` — Data quality audit notes, cleaning decisions, and project brief documentation.
* `phase10_charts.py` — Standalone chart generation script.
* `references.txt` — Regulatory benchmarks (WHO 2021 AQG, Nepal NAAQS) and data source citations.
