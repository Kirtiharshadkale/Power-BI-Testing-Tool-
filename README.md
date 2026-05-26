# ⚡ PBI Migration Test Runner UI

A lightweight, zero-dependency web UI for generating Power BI migration test artefacts.

**AAS Tabular Cube → Microsoft Fabric Semantic Model**

## 🚀 Deploy to GitHub Pages (2 minutes)

1. Fork or clone this repository
2. Go to **Settings → Pages**
3. Set source: **Deploy from a branch → `main` → `/root`**
4. Your app is live at `https://<your-username>.github.io/<repo-name>/`

## 🗂 What's in this repo

```
index.html                  ← The entire UI (single file, no build step)
README.md                   ← This file
```

## 🧭 How to use

| Step | What you do |
|---|---|
| 1 · Configuration | Enter AAS + Fabric connection details, model name |
| 2 · Data Objects  | Add tables & measures manually or upload a CSV |
| 3 · Test Options  | Toggle test suites, set tolerances |
| 4 · Generate      | Download `.py` script + GitHub Actions `.yml` |
| 5 · Results       | Preview test scope before running |

## 📄 Generated files

| File | Purpose |
|---|---|
| `<ModelName>_<date>_test_runner.py` | Python script — run against live sources |
| `<ModelName>_<date>_ci_workflow.yml` | Drop into `.github/workflows/` for CI/CD |

## 🔐 Security

- Credentials are **never stored or transmitted** — only used locally to build the connection string in the script
- For production use, remove credentials from the script and use **environment variables** or **GitHub Secrets**

## ▶️ Running the generated script

```bash
pip install pyodbc pandas tabulate colorama
python <ModelName>_<date>_test_runner.py
```

## 📋 CSV upload format

```csv
type,name
fact,FactSales
dim,DimCustomer
dim,DimDate
measure,[Total Sales]
measure,[Gross Margin %]
calc_table,DateTable
calc_column,FactSales.GrossProfit
```
