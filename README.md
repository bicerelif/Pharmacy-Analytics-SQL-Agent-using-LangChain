# Pharmacy Analytics SQL Agent using LangChain

A GenAI-powered Text-to-SQL analytics assistant built with **LangChain SQL Agent**, **Streamlit**, and **SQLite**. This project allows users to ask natural language questions about a pharmacy business database and receive business-friendly answers generated from SQL query results.

## Project Overview

Many business users need insights from databases but do not know how to write SQL queries. This project solves that problem by providing a natural language interface for querying pharmacy-related business data.

Users can ask questions such as:

- Which medicines are below the reorder level?
- What are the top 5 best-selling medicines?
- What is the total sales revenue by month?
- Which customers spent the most?
- Which supplier provides the highest number of medicines?

The LangChain SQL Agent interprets the question, inspects the database schema, generates a SQL query, executes it safely, and returns the result in a readable format.

## Features

- Natural language to SQL query generation
- LangChain SQL Agent integration
- SQLite pharmacy business database
- Streamlit web interface
- SQL safety validation for read-only queries
- Business-friendly responses
- Example business questions
- Pharmacy sales, inventory, customer, supplier, and medicine analytics
- Easy local setup
- Docker support

## Tech Stack

| Layer | Technology |
|---|---|
| Programming Language | Python |
| GenAI Framework | LangChain |
| Agent Type | LangChain SQL Agent |
| Database | SQLite |
| Frontend | Streamlit |
| Data Handling | Pandas |
| Environment Management | python-dotenv |
| Optional Deployment | Docker |

## Project Structure

```text
pharmacy-analytics-sql-agent/
├── app.py
├── README.md
├── requirements.txt
├── .env.example
├── .gitignore
├── Dockerfile
├── docker-compose.yml
├── database/
│   ├── create_tables.sql
│   └── pharmacy.db
├── src/
│   ├── agent.py
│   ├── charts.py
│   ├── config.py
│   ├── create_database.py
│   ├── db.py
│   ├── test_queries.py
│   └── validator.py
├── data/
├── screenshots/
└── .streamlit/
```

## Database Schema

The project uses a pharmacy business database with the following main tables:

### customers
Stores customer information.

Example columns:

- customer_id
- customer_name
- email
- city
- registration_date

### medicines
Stores medicine/product information.

Example columns:

- medicine_id
- medicine_name
- category
- price
- supplier_id
- expiry_date

### suppliers
Stores supplier information.

Example columns:

- supplier_id
- supplier_name
- country
- contact_email

### inventory
Stores stock information.

Example columns:

- inventory_id
- medicine_id
- stock_quantity
- reorder_level
- last_updated

### sales
Stores sales transaction headers.

Example columns:

- sale_id
- customer_id
- sale_date
- payment_method

### sale_items
Stores products included in each sale.

Example columns:

- sale_item_id
- sale_id
- medicine_id
- quantity
- unit_price

## How It Works

```text
User Question
     ↓
Streamlit Interface
     ↓
LangChain SQL Agent
     ↓
Database Schema Inspection
     ↓
SQL Query Generation
     ↓
SQL Safety Validation
     ↓
SQLite Database Execution
     ↓
Business-Friendly Answer
```

The agent uses the database schema to understand available tables and columns. It then generates SQL queries based on the user’s question and returns the answer in natural language.

## Example Questions

You can ask questions like:

```text
Which medicines are below reorder level?
Show the top 5 best-selling medicines.
What is the total revenue by month?
Which customers spent the most money?
Show total sales by medicine category.
Which suppliers provide the most medicines?
List medicines that will expire soon.
What is the average order value?
```

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/pharmacy-analytics-sql-agent.git
cd pharmacy-analytics-sql-agent
```

### 2. Create a Virtual Environment

For macOS/Linux:

```bash
python -m venv .venv
source .venv/bin/activate
```

For Windows:

```bash
python -m venv .venv
.venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create a `.env` file from the example file:

```bash
cp .env.example .env
```

Then add your API key:

```env
OPENAI_API_KEY=your_openai_api_key_here
```

## Create the Database

Run the database creation script:

```bash
python src/create_database.py
```

This will create and populate the SQLite pharmacy database.

## Run the Application

Start the Streamlit app:

```bash
streamlit run app.py
```

Then open the local URL shown in the terminal, usually:

```text
http://localhost:8501
```

## Docker Usage

You can also run the project using Docker.

### Build and Run

```bash
docker compose up --build
```

The app should be available at:

```text
http://localhost:8501
```

## Security Measures

Because SQL agents can generate and execute SQL queries, this project includes basic safety measures:

- Only read-only SQL queries are allowed.
- Dangerous SQL keywords such as `DROP`, `DELETE`, `UPDATE`, `INSERT`, `ALTER`, and `TRUNCATE` are blocked.
- The agent is instructed to answer only database-related questions.
- Large results should be limited.
- The database should be accessed with minimal required permissions.

Example validator logic:

```python
def is_safe_sql(sql: str) -> bool:
    blocked_keywords = [
        "DROP", "DELETE", "UPDATE", "INSERT",
        "ALTER", "TRUNCATE", "CREATE", "REPLACE"
    ]

    sql_upper = sql.upper().strip()

    if not sql_upper.startswith("SELECT"):
        return False

    for keyword in blocked_keywords:
        if keyword in sql_upper:
            return False

    return True
```

## Example Output

User question:

```text
Which medicines are below reorder level?
```

Generated SQL example:

```sql
SELECT m.medicine_name, i.stock_quantity, i.reorder_level
FROM medicines m
JOIN inventory i ON m.medicine_id = i.medicine_id
WHERE i.stock_quantity < i.reorder_level;
```

Example answer:

```text
The following medicines are below their reorder level and should be restocked soon.
```

## Business Value

This project demonstrates how Generative AI can make database analytics more accessible to non-technical users. Instead of writing SQL manually, business users can ask questions in natural language and receive useful insights from structured data.

Potential use cases include:

- Inventory monitoring
- Sales analysis
- Customer spending analysis
- Supplier performance tracking
- Pharmacy business reporting
- Self-service business intelligence

## Future Improvements

Possible improvements for future versions:

- Add PostgreSQL support
- Add user authentication
- Add role-based database access
- Add chart generation with Plotly
- Add query history
- Add user feedback for generated answers
- Add Turkish language support
- Add LangSmith tracing and monitoring
- Deploy the app to Streamlit Community Cloud, Render, or Railway
- Add automated tests for SQL generation and safety validation

## Portfolio Description

You can use this description in your CV or LinkedIn profile:

```text
Built a GenAI-powered Text-to-SQL analytics assistant using LangChain SQL Agent. Designed a relational pharmacy business database, implemented natural language querying, added SQL safety validation, and developed a Streamlit interface for business analytics.
```

## Skills Demonstrated

- Generative AI application development
- LangChain SQL Agent usage
- Text-to-SQL implementation
- Prompt engineering
- SQL and relational database design
- Streamlit application development
- Python backend development
- Data analytics and business intelligence
- Secure AI application design

## License

This project is for educational and portfolio purposes. You can modify and extend it based on your own requirements.

