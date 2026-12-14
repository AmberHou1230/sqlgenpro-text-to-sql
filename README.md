# SQLGenPro · Text-to-SQL with OpenAI and Databricks

## Business Objective

Analysts, product managers, and other business users often rely on specialists to query relational databases. SQLGenPro explores how a natural-language interface can help users answer routine questions over food-delivery data. A language model drafts SQL from the question and database schema, and Streamlit presents the generated query and its results for review.

## Goal

Build a Streamlit application that translates natural-language questions into SQL, connects to a database, and supports authenticated sessions and query history. The solution writeup also describes an AWS EC2 deployment with HTTPS.

## Data Description

The example database models a food-delivery service through seven related tables: users, restaurants, menu items, orders, order details, payments, and reviews. These relationships support analyses such as order volumes by restaurant, frequently ordered items, and ratings alongside sales. Use a dataset you have permission to publish or a synthetic substitute for a public demo.

## Tech Stack

| Component | Technology |
| --- | --- |
| Language and interface | Python 3.10, Streamlit |
| SQL generation | OpenAI GPT-4, LangChain, LangChain OpenAI |
| Database | Databricks SQL in the supplied implementation |
| Cloud | Azure Databricks and an AWS EC2 deployment design |
| Infrastructure | Terraform |

## Approach

1. **Set up the development environment**
   - Create a Python virtual environment and install Streamlit, LangChain, OpenAI, and database dependencies.
   - Configure and test a database connection. The writeup discusses Databricks and Snowflake, and the supplied application uses the Databricks SQL connector.
   - Use the notebooks to explore prompts, connector behavior, and application helpers.
2. **Integrate the model and database**
   - Provide the question and schema context to the LLM to generate SQL.
   - Submit queries through the Databricks connector and display returned rows.
   - Handle errors during generation and execution.
3. **Design and refine SQL prompts**
   - Provide schema context and prompt for multi-table joins and common table expressions when needed.
   - Use execution feedback to request corrections when SQL fails. Review generated statements and use a read-only database identity for evaluation.
4. **Build the interface and authentication flow**
   - Collect natural-language questions, show generated SQL and query results, and support history and favorites.
   - Configure sign-in and session state with locally supplied settings.
5. **Add analysis workflows**
   - Provide Quick Analysis, Deep Dive Analysis, and Favorites.
   - Exercise joins and nested queries as part of validation. Compare returned rows with expected results.
6. **Plan AWS deployment**
   - Use the Terraform configuration as an EC2 provisioning reference. The methodology describes HTTPS for deployment.

## Architecture

![SQLGenPro architecture from the ProjectPro solution materials](SQLGenPro.png)

## Project Files

| File | What it does |
| --- | --- |
| [SQLGenPro.py](SQLGenPro.py) | Main Streamlit interface for schema selection, natural-language queries, and analysis. |
| [SQLGenPro_Live.py](SQLGenPro_Live.py) | Alternate Streamlit entry point with saved query history. |
| [utils.py](utils.py) | Schema discovery, SQL generation and correction, query execution, diagrams, and history helpers. |
| [requirements.txt](requirements.txt) | Dependency versions supplied with the original project. |
| [test.sql](test.sql) | SQL examples for development. |
| [SQLGenPro.png](SQLGenPro.png) | Original project architecture graphic. |

## Local Setup

The supplied implementation expects a Databricks SQL warehouse, OpenAI access, local authentication settings, and the schema and tables referenced by the application. From the repository root, install the dependencies and launch Streamlit.

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
streamlit run SQLGenPro.py
```

Supply a local `authenticator.yml` for Streamlit Authenticator and set `OPENAI_API_KEY`, `DATABRICKS_SERVER_HOSTNAME`, `DATABRICKS_HTTP_PATH`, and `DATABRICKS_ACCESS_TOKEN` in your environment. Use a read-only identity on a dedicated demo schema because the application submits model-generated SQL. The public copy includes the core application files. The original datasets, notebooks, and Terraform deployment files are outside this repository. AWS, Azure, and OpenAI usage can incur charges. The supplied archives identify ProjectPro as the project source.
