# Vendor Performance Analysis

A comprehensive vendor performance analysis system that ingests multi-source inventory, sales, and purchase data into SQLite, performs exploratory data analysis (EDA), generates vendor KPIs, and delivers insights via Jupyter notebooks and Power BI dashboard.

## Project Overview

This project demonstrates end-to-end data engineering and analytics workflows:
- **Data Ingestion**: Automates loading of CSV files (inventory, sales, purchases, invoices) into SQLite
- **ETL & Aggregation**: Merges vendor data and computes key performance indicators (KPIs)
- **Exploratory Analysis**: Discovers patterns in vendor performance, pricing, and freight costs
- **Interactive Visualizations**: Jupyter notebooks for stakeholder reporting; Power BI dashboard for executive dashboards

## Architecture

```
Raw Data (CSV)
    ↓
[ingestion_db.py] → SQLite Database (inventory.db)
    ↓
[get_vender_summary.py] → Vendor Summary (CSV/DB)
    ↓
[EDA.ipynb] & [Vendor Performance Analysis.ipynb]
    ↓
Insights & Dashboards (Power BI)
```

## Data Sources

The project processes six CSV files located in the `data/` folder:

| File | Purpose |
|------|---------|
| `begin_inventory.csv` | Starting inventory snapshot |
| `end_inventory.csv` | Ending inventory snapshot |
| `purchases.csv` | Purchase orders (vendor, quantity, price) |
| `purchase_prices.csv` | Volume-based pricing tiers |
| `sales.csv` | Sales transactions and revenue |
| `vendor_invoice.csv` | Invoice details including freight costs |

## Project Structure

```
.
├── ingestion_db.py                 # Loads CSV files into SQLite database
├── get_vender_summary.py           # Generates vendor KPI summary (SQL queries + aggregations)
├── EDA.ipynb                       # Exploratory data analysis & statistics
├── Vendor Performance Analysis.ipynb # Main analysis, vendor rankings & insights
├── Vendor Performance Dashboard.pbix # Power BI dashboard for executives
├── inventory.db                    # SQLite database (generated after ingestion)
├── data/                           # Source CSV files
│   ├── begin_inventory.csv
│   ├── end_inventory.csv
│   ├── purchase_prices.csv
│   ├── purchases.csv
│   ├── sales.csv
│   └── vendor_invoice.csv
└── logs/                           # Execution logs (ingestion, summaries)
```

## Scripts & Notebooks

### `ingestion_db.py`
Loads all CSV files into SQLite database (`inventory.db`).
- Creates tables: `begin_inventory`, `end_inventory`, `purchases`, `purchase_prices`, `sales`, `vendor_invoice`
- Logs execution time and status to `logs/ingestion_db.log`

**Run:**
```powershell
python ingestion_db.py
```

### `get_vender_summary.py`
Aggregates vendor data across purchases, sales, invoices, and pricing:
- **Freight Summary**: Total freight costs per vendor
- **Purchase Summary**: Merge purchases with volume-based pricing; compute total units and dollars
- **Sales Summary**: Revenue and units sold per vendor
- **Final KPIs**: Margin, ROI, cost efficiency, and vendor ranking

**Run:**
```powershell
python get_vender_summary.py
```

Output saved as CSV and stored in database.

### `EDA.ipynb`
Exploratory Data Analysis notebook covering:
- Data quality checks (nulls, duplicates, data types)
- Vendor count, revenue distribution, and seasonal trends
- Price variance analysis across brands
- Freight cost anomalies

### `Vendor Performance Analysis.ipynb`
Main analysis and insights:
- Vendor ranking by profitability and efficiency
- Top/bottom performers by revenue, margin, and ROI
- Category performance (by brand/product)
- Competitive pricing analysis
- Actionable recommendations for vendor management

### `Vendor Performance Dashboard.pbix`
Power BI dashboard (Windows only) with:
- Vendor scorecard (KPIs and rankings)
- Sales vs. cost trends
- Freight efficiency dashboard
- Drill-down capabilities for detailed analysis

## Dependencies

Required Python packages:
```
pandas
sqlalchemy
sqlite3 (included with Python)
jupyter
matplotlib
seaborn
numpy
```

## Quick Start

### 1. Setup Environment

```powershell
# Create virtual environment
python -m venv .venv
.\.venv\Scripts\Activate.ps1

# Install dependencies
pip install pandas sqlalchemy jupyter matplotlib seaborn numpy
```

### 2. Run Data Pipeline

```powershell
# Load CSV files into database
python ingestion_db.py

# Generate vendor summary
python get_vender_summary.py
```

Check logs in `logs/` for status and execution times.

### 3. Open Jupyter Notebooks

```powershell
jupyter notebook
```

Open `EDA.ipynb` for data exploration, then `Vendor Performance Analysis.ipynb` for insights.

### 4. View Power BI Dashboard (Windows)

Open `Vendor Performance Dashboard.pbix` with Microsoft Power BI Desktop.

## Key Metrics & KPIs

- **Total Purchase Dollars**: Sum of all vendor purchases
- **Total Units Purchased**: Volume of goods from each vendor
- **Revenue**: Total sales generated from vendor products
- **Gross Margin**: Revenue minus cost of goods sold
- **ROI**: (Revenue – Cost) / Cost × 100
- **Freight Cost per Unit**: Freight / Total units
- **Price Efficiency**: Actual price vs. contract price variance

## Analysis Insights

- **Vendor Segmentation**: A/B/C classification by spend and profitability
- **Cost Drivers**: Identify high-freight vendors and pricing outliers
- **Opportunity Analysis**: Consolidate spending; negotiate better terms
- **Inventory Health**: Turnover rates; slow-moving SKUs

## Dependencies & Tech Stack

- **Python 3.8+**: Core language
- **Pandas**: Data manipulation and aggregation
- **SQLAlchemy + SQLite**: Database abstraction and storage
- **Jupyter**: Interactive analysis notebooks
- **Matplotlib/Seaborn**: Data visualization
- **Power BI**: Executive dashboard (Windows)

## Resume Highlights

This project demonstrates:
- **ETL Pipeline Design**: Automated data ingestion and transformation
- **SQL & Database Design**: Multi-table queries, JOIN operations, aggregations
- **Data Analysis**: Exploratory analysis, statistical insights, KPI definition
- **Python Automation**: Batch processing, logging, modular script design
- **Visualization & Communication**: Jupyter notebooks and Power BI dashboards
- **End-to-End Analytics**: From raw data to actionable business insights

## Usage Notes

- Ensure `data/` folder contains all six CSV files before running ingestion
- SQLite database is auto-created in `inventory.db` on first run
- Logs are appended to files in `logs/` (check for errors if processing fails)
- Power BI requires Windows OS and Microsoft Power BI Desktop installed

## Future Enhancements

- Parameterized date filtering in SQL queries
- Automated alert system for outlier detection
- Cloud deployment (AWS S3 → Lambda → RDS)
- Real-time dashboard updates with streaming data

## License

Portfolio project for demonstration purposes.
