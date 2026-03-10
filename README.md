# FMCG AI-Powered Analytics Assistant

An intelligent **AI-driven analytics system** that converts natural language business questions into SQL queries, executes them on structured retail data, and generates structured business insights.

This project demonstrates how **Large Language Models (LLMs)** can be integrated into data analytics workflows to create a **natural language interface for enterprise data analysis**.

---

# Project Overview

Business teams in FMCG organizations often require quick answers to operational questions such as:

- Did a promotion increase sales?
- Which regions are performing best?
- Which categories are seeing inventory reductions?
- What were the total sales last month?

Traditionally, answering these questions requires:

1. Data analysts
2. SQL knowledge
3. Manual dashboard exploration

This project builds an **AI-powered analytics assistant** that allows users to simply ask questions in natural language.

Example:

```
Did last month's campaign improve sales in the South region?
```

The system automatically:

1. Converts the question to SQL
2. Executes the SQL query
3. Returns results
4. Generates business insights

---

# System Architecture

```
User Question
      │
      ▼
LLM (Natural Language → SQL)
      │
      ▼
DuckDB Query Execution
      │
      ▼
Query Result
      │
      ▼
LLM Insight Generation
      │
      ▼
Structured Business Report
```

---

# Key Features

- Natural Language → SQL conversion
- Multi-table relational data analysis
- LLM-powered business insight generation
- Structured output reporting
- SQL safety validation
- Schema-aware query generation

---

# Dataset

The project uses a simulated FMCG beverage dataset stored in Excel with multiple sheets.

### Data Tables

| Table | Description |
|-----|-----|
| product_master | Product SKU information |
| pos_transactions | Point-of-sale sales data |
| region_master | Region hierarchy |
| distributor_sales | Distributor level sales |
| inventory_snapshot | Inventory stock levels |
| promo_master | Promotion campaign details |
| wms_sku_mapping | Warehouse SKU mapping |

These tables represent a typical **retail data warehouse structure**.

---

# Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core implementation |
| DuckDB | Analytical SQL engine |
| Groq API | LLM inference |
| Pandas | Data processing |
| Streamlit | UI layer (optional extension) |
| Jupyter | Experimentation environment |

---

# Why DuckDB?

DuckDB is used because it provides:

- Fast analytical SQL queries
- In-memory processing
- No database server required
- Excellent integration with Pandas

This makes it ideal for **local analytical pipelines**.

---

# Why LLM-Based SQL Generation?

Traditional BI tools require users to:

- Write SQL
- Build dashboards
- Understand schema

Using LLMs enables:

- Natural language interaction
- Faster data exploration
- Reduced dependency on analysts

This approach is increasingly used in modern **AI-powered analytics platforms**.

---

# Installation

Clone the repository:

```
git clone https://github.com/yourusername/fmcg-ai-analytics-assistant.git
```

Navigate into the project:

```
cd fmcg-ai-analytics-assistant
```

Install dependencies:

```
pip install -r requirements.txt
```

---

# Environment Setup

Create a `.env` file in the root directory.

```
GROQ_API_KEY=your_api_key_here
```

The project uses the Groq API for LLM inference.

---


Example queries executed in the script:

```
Did last month's campaign improve sales in the South region?

Which categories saw inventory reduction during promotions?
```

---

# Example Workflow

Example question:

```
What were the total units sold last month?
```

Generated SQL:

```
SELECT SUM(units_sold)
FROM pos_transactions
WHERE DATE_TRUNC('month', transaction_date) =
      DATE_TRUNC('month', (SELECT MAX(transaction_date) FROM pos_transactions));
```

Generated insight:

- Result summary
- Key metrics
- Analytical reasoning
- Business interpretation
- Data limitations
- Recommended next analysis

---

# SQL Safety Mechanism

The system validates generated SQL before execution.

Forbidden operations include:

- DROP
- DELETE
- UPDATE
- INSERT
- ALTER

This ensures safe execution when working with LLM-generated queries.

---

# Design Tradeoffs

### LLM for SQL generation

Pros:
- Flexible natural language interface
- No need for predefined dashboards

Cons:
- Requires prompt engineering
- Possible hallucinations if schema grounding is weak

### DuckDB vs Traditional Databases

DuckDB was chosen over PostgreSQL because:

- No server setup required
- Faster analytical queries for local datasets
- Easy integration with Pandas

However, production deployments could replace DuckDB with:

- Snowflake
- BigQuery
- PostgreSQL

---

# Limitations

- Accuracy depends on prompt design
- Complex analytical questions may require manual SQL refinement
- Works best with well-structured relational data
