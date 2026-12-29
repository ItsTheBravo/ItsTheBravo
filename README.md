# Hi, I'm John-Paul McGrath

## Retail Insights & Data Analyst, building AI and automation

I build automation and AI tools that run in production and say when they are wrong. At CPM Ireland I built a field-rep assistant for 21 field reps across two client teams (live in production: 19 of 21 reps active, 1,420 store briefs opened in two months), a release-blocked weekly reporting pipeline that has saved about 396 hours, and moved Power BI work into version-controlled code. Before that, 3+ years in retail analytics and about 7 years in retail operations.

**What that looks like in practice:** deterministic answers where the numbers must be exact, a language model only where wording helps and a guard checks it, tests and CI on everything, and a build that stops rather than publishes a wrong figure.

---

## Featured work

Some of these are anonymised copies of real work projects (client, retailer and people names are placeholders, data is synthetic), published with my employer's permission. The demos are built from scratch on invented or open data.

| Project | What it shows |
|---|---|
| [**rep-brief-agent**](https://github.com/ItsTheBravo/rep-brief-agent) | A field-rep assistant (Copilot Studio, Teams, Power Apps), built for 21 field reps across two client teams and live in production (19 of 21 active, 94.3% of 615 questions answered straight away; store prep 7.2 to 0.8 minutes, timed with 5 reps). Deterministic by design, with a 100-input evaluation (91 right), a 40-case red-team set and reconciliation gates. |
| [**grounded-answer-demo**](https://github.com/ItsTheBravo/grounded-answer-demo) | Using an LLM safely: retrieval, an output guard, one retry then a fixed fallback, a 68-case evaluation, human approvals, cost logging. RAG with citations (TF-IDF baseline, embedder pluggable). |
| [**scorecard-builder**](https://github.com/ItsTheBravo/scorecard-builder) | A scheduled weekly build with release-blocking checks, a runbook, and about 16 hours of manual work a week down to about a minute (timed), about 396 hours saved over 25 weekly cycles. |
| [**kpi-hub**](https://github.com/ItsTheBravo/kpi-hub) | Monthly KPI scoring for two countries from one schema: the data build, Power BI model and dictionary are generated together, figures are checked against the build, and only a signed-off release publishes. About 20 hours a month down to about 5 minutes. |
| [**bi-mcp-server**](https://github.com/ItsTheBravo/bi-mcp-server) | A read-only Model Context Protocol server that lets an AI assistant look up KPIs and their definitions. Synthetic data, with a tool-call evaluation. |
| [**data-contract-checks**](https://github.com/ItsTheBravo/data-contract-checks) | Data contracts for BI feeds: a bad delivery is blocked instead of published. |
| [**scheduled-report-demo**](https://github.com/ItsTheBravo/scheduled-report-demo) | A scheduled GitHub Actions report that runs tests and data checks, and fails loudly instead of publishing a bad number. |
| [**report-export-runner**](https://github.com/ItsTheBravo/report-export-runner) | Browser automation (Playwright) with retries, waits, safe reruns and a run log. |
| [**automation-playbook**](https://github.com/ItsTheBravo/automation-playbook) | How I run automation: register, ROI with real figures only, intake scoring, decision records, runbook and roadmap templates. |
| [**teddy-office**](https://github.com/ItsTheBravo/teddy-office) | A multi-agent VS Code extension: roles, a review council, budgets, approvals, a tool bridge. |
| [**dublin-bikes-lakehouse**](https://github.com/ItsTheBravo/dublin-bikes-lakehouse) | Which bike stations let commuters down? 7.1 million open readings on Databricks (PySpark, Delta Lake), with the main table worked out again in DuckDB: all 2,552 figures match. |
| [**cso-grocery-inflation-dbt**](https://github.com/ItsTheBravo/cso-grocery-inflation-dbt) | Which foods rose fastest in price, and did sales move with them? dbt Core and DuckDB on open CSO data, with 92 tests that caught all 33 mistakes planted on purpose. |
| [**irish-grid-airflow-pipeline**](https://github.com/ItsTheBravo/irish-grid-airflow-pipeline) | Airflow 3 and PostgreSQL on Docker. A bad day of electricity data is stopped, raises an alert and can be rerun on its own. CI breaks two of the 90 days on every push to prove it. |
| [**row-level-security-demo**](https://github.com/ItsTheBravo/row-level-security-demo) | One Power BI report where each person sees only their own stores. Tested by asking Power BI Desktop's engine as 19 invented people. I broke 13 rules on purpose, and the tests caught all 11 that changed what someone saw. |
| [**report-lineage-check**](https://github.com/ItsTheBravo/report-lineage-check) | Which slides break when a Power BI column or measure is renamed? It reads the DAX in Python report scripts and names the script, line and slides. Caught all 43 renames that affect a slide. |

More: [lowcode-flow-export](https://github.com/ItsTheBravo/lowcode-flow-export) (Power Automate flow and Copilot Studio topic as code), [assistant-usage-dashboard](https://github.com/ItsTheBravo/assistant-usage-dashboard) (usage and cost dashboard on synthetic logs), [streamlit-scorecard](https://github.com/ItsTheBravo/streamlit-scorecard) (Streamlit app, PDF and PowerPoint export, 270+ tests), [voice-assistant-live](https://github.com/ItsTheBravo/voice-assistant-live) (offline voice assistant), [pbir-report-generator](https://github.com/ItsTheBravo/pbir-report-generator) (Power BI reports as code), [dashboard-audit](https://github.com/ItsTheBravo/dashboard-audit) (read-only Power BI audit), [weekly-report-builder](https://github.com/ItsTheBravo/weekly-report-builder) (Streamlit report demo), [actions-pdf-render](https://github.com/ItsTheBravo/actions-pdf-render) (CI with a PDF render test).

Analyst side: [supply-chain-analytics](https://github.com/ItsTheBravo/supply-chain-analytics) (late-delivery prediction on 180k+ orders, PostgreSQL, Python ETL, machine learning, Tableau) and [analyst-showcase](https://github.com/ItsTheBravo/analyst-showcase) (test-versus-control analysis with confidence intervals, annotated SQL).

Built with Claude Code and other AI coding tools, with tests and review on everything shipped.

---

## Experience

**CPM Ireland (Oct 2025 to present), Retail Insights & Data Analyst**  
Analytics for 10+ FMCG, telecoms and utilities clients. Built a Streamlit tool that turned a day-and-a-half weekly client report into about 10 minutes of review. Own the reporting pipeline: SQL Server and Azure SQL, Power BI dataflows, semantic models and DAX.

**Dunnes Stores (Apr 2023 to Sep 2025), Store Demand Analyst**  
Reduced waste by 18% across 100+ locations through better forecasting and reporting. Led a systems implementation that improved reporting efficiency by 30%. Built a Power BI dashboard for the convenience department.

**Lidl (May 2018 to Apr 2023), Deputy Store Manager**  
Cut waste by 15% using stock forecasting and ordering data.

---

## What I Build With

**Data and analytics:**
- Power BI (DAX, data modelling, Power Query and dataflows)
- SQL (SQL Server, Azure SQL)
- Python (pandas, scikit-learn, LightGBM, SHAP, Streamlit, pytest)
- GitHub Actions, Power BI as code (PBIR, TMDL), Copilot Studio, Playwright
- Data engineering: PySpark and Delta Lake on Databricks, dbt, DuckDB, Airflow, Docker, PostgreSQL
- LLM applications: guardrails, evaluation, retrieval, human-in-the-loop
- Tableau, Advanced Excel and VBA

**Systems:**
- Oracle EDW
- Microsoft Dynamics
- ERP and inventory management systems

**Outside work:**
- Git and GitHub
- Smart home automation with custom IoT integrations

---

## Education and certifications

- Postgraduate Diploma in Supply Chain Analytics, Atlantic Technological University, First Class Honours (Oct 2026). MSc dissertation on explainable demand forecasting (LightGBM, SHAP) due Jan 2027
- Level 7 Diploma in Applied Software Development, CCT College Dublin (2024-2025)
- Level 7 Certificate in Computer Science, Coláiste Dhulaigh (2020)
- Google Advanced Data Analytics Professional Certificate (2024)
- IBM SkillsBuild badges: Python for Data Science, Data Analysis with Python, Data Visualization with Python, AI Fundamentals (2025)
- Anthropic Academy courses (2026)

---

## Why Supply Chain Plus Data

Most data analysts learn tools but lack domain knowledge. Most supply chain people understand the business but lack technical depth. I work across both.

When you understand demand forecasting, inventory turns and supplier lead times, you ask better questions. When you know Python, SQL and Power BI, you answer them faster.

---

## After Work

Technology enthusiast who maintains a smart home automation platform. Podcast listener (supply chain, analytics, tech). Gamer who enjoys optimisation challenges.

---

## Connect

- **LinkedIn:** https://www.linkedin.com/in/johnpmcgrath98/
- **Email:** johnpmcgrath1996@gmail.com
- **Location:** Dublin, Ireland
