# Sales Data Transformation Pipeline

## 📊 Overview
A Python-based data transformation pipeline that processes raw sales Excel data, cleans it, performs calculations, and loads it into a SQL Server database for analysis.

## 🚀 Features
- **Data Import**: Read Excel files using pandas
- **Data Cleaning**: Handle missing values, duplicates, and data type conversions
- **Column Standardization**: Rename columns to snake_case format
- **Data Validation**: Clean numeric fields, dates, and text data
- **Calculations**: Compute gross amount, discount amount, and net amount
- **Date Processing**: Extract year, month, and month name from order dates
- **Database Integration**: Load cleaned data into SQL Server using SQLAlchemy

## 🛠 Technologies Used
- **Python 3.x**
- **Pandas** - Data manipulation and analysis
- **NumPy** - Numerical computing
- **SQLAlchemy** - Database toolkit
- **PyODBC** - SQL Server connectivity
- **Jupyter Notebook** - Interactive development

## 📁 Project Structure
```
Data Analysis/
├── Sales Month Wise/
│   ├── transformation.ipynb    # Main transformation notebook
│   └── sales_jan_raw.xlsx     # Raw sales data (not in repo)
├── .env                       # Environment variables (not in repo)
└── README.md                  # Project documentation
```

## 🔧 Installation

1. **Clone the repository:**
```bash
git clone https://github.com/YOUR_USERNAME/sales-data-analysis.git
cd "Data Analysis"
```

2. **Create virtual environment:**
```bash
python -m venv env
env\Scripts\activate  # Windows
```

3. **Install required packages:**
```bash
pip install pandas numpy sqlalchemy pyodbc openpyxl python-dotenv
```

4. **Setup environment variables:**
Create a `.env` file in the project root:
```
DB_SERVER=your_server_name
DB_DATABASE=your_database_name
DB_USERNAME=your_username
DB_PASSWORD=your_password
```

## 📋 Data Transformation Process

### 1. Column Mapping
Original columns are renamed for consistency:
```python
col_name = {
    'Order ID': 'order_id',
    'Order Date': 'order_date',
    'Product': 'product',
    'Region': 'region',
    'Quantity ': 'quantity',
    'Unit Price': 'unit_price',
    'Discount %': 'discount_percent',
    'Customer': 'customer_id',
    'Notes': 'notes'
}
```

### 2. Data Cleaning Steps
- **Date Standardization**: Convert mixed date formats using `pd.to_datetime()` with mixed format support
- **Numeric Cleaning**: Remove commas from quantity and unit_price, convert to numeric
- **Text Processing**: Remove '?' from notes and apply title case formatting
- **Missing Value Handling**: Replace 'N/A' values with 0 for discount_percent
- **Customer ID Processing**: Convert to uppercase and remove 'CUST-' prefix
- **Duplicate Removal**: Remove duplicates based on order_id, product, and order_date

### 3. Calculated Fields
- **Gross Amount**: `quantity × unit_price`
- **Discount Amount**: `gross_amount × (discount_percent ÷ 100)`
- **Net Amount**: `gross_amount - discount_amount`
- **Date Components**: Extract Year, Month, and Month_Name from order_date

## 🗃 Database Configuration

### Secure Connection Setup
The pipeline uses environment variables for database credentials:

```python
# Using environment variables (recommended)
from dotenv import load_dotenv
import os

load_dotenv()
server = os.getenv('DB_SERVER')
database = os.getenv('DB_DATABASE')
connection_string = f'mssql+pyodbc://@{server}/{database}?driver=ODBC+Driver+17+for+SQL+Server&trusted_connection=yes'
```

### Prerequisites:
- SQL Server with ODBC Driver 17 for SQL Server
- Target database must exist
- Windows Authentication enabled OR valid SQL Server credentials
- Proper network connectivity to SQL Server instance

## 🚀 Usage

1. **Prepare your data:**
   - Place raw Excel file in `Sales Month Wise/` directory
   - Ensure file is named `sales_jan_raw.xlsx` or update the path in the notebook

2. **Configure database connection:**
   - Create `.env` file with your database credentials
   - Or update the connection string directly in the notebook (not recommended for production)

3. **Run the transformation:**
```bash
jupyter notebook "Sales Month Wise/transformation.ipynb"
```

4. **Execute cells in order:**
   - Import libraries
   - Load Excel data
   - Apply column renaming
   - Clean and transform data
   - Calculate derived fields
   - Push to database

## 📊 Output Schema

The final database table includes:

| Column | Type | Description |
|--------|------|-------------|
| order_id | varchar | Unique order identifier |
| order_date | datetime | Order date (standardized format) |
| product | varchar | Product name |
| region | varchar | Sales region |
| quantity | numeric | Quantity ordered (cleaned) |
| unit_price | numeric | Price per unit (cleaned) |
| discount_percent | numeric | Discount percentage (0 if N/A) |
| customer_id | varchar | Customer ID (uppercase, no prefix) |
| notes | varchar | Order notes (cleaned, title case) |
| gross_amount | numeric | Total before discount |
| discount_amount | numeric | Discount value |
| net_amount | numeric | Final amount after discount |
| Year | int | Order year |
| Month | int | Order month (1-12) |
| Month_Name | varchar | Month name (January, February, etc.) |

## 🔍 Data Quality Features

- **Missing Data Handling**: Drops rows with missing critical fields
- **Duplicate Prevention**: Removes duplicate orders automatically  
- **Data Type Validation**: Converts text numbers to proper numeric types
- **Text Standardization**: Consistent formatting for customer IDs and notes
- **Error Handling**: Uses `errors='coerce'` for safe data conversion

## 🔒 Security Best Practices

- Database credentials stored in environment variables
- `.env` file excluded from version control (.gitignore)
- No hardcoded passwords or server names in the codebase
- Windows Authentication recommended when possible
- Sensitive configuration files not committed to repository

## 📝 Error Handling

The pipeline includes robust error handling:
- Invalid dates become `NaT` (Not a Time)
- Non-numeric values become `NaN` then filled with 0
- Missing customer IDs replaced with 0
- Malformed text cleaned and standardized

## 🤝 Contributing

1. Fork the repository
2. Create feature branch (`git checkout -b feature/improvement`)
3. Commit changes (`git commit -am 'Add new feature'`)
4. Push to branch (`git push origin feature/improvement`)
5. Create Pull Request

## 📝 License

This project is licensed under the MIT License.

## 🔧 Troubleshooting

### Common Issues:
1. **ODBC Driver Error**: Install ODBC Driver 17 for SQL Server
2. **Connection Timeout**: Check server name and network connectivity in .env file
3. **Permission Denied**: Ensure database user has INSERT permissions
4. **File Not Found**: Verify Excel file path and name
5. **Environment Variables**: Ensure .env file exists and contains correct values

### Dependencies:
```bash
pip install pandas>=1.3.0
pip install numpy>=1.21.0
pip install sqlalchemy>=1.4.0
pip install pyodbc>=4.0.0
pip install openpyxl>=3.0.0
pip install python-dotenv>=0.19.0
```

### Example .env file structure:
```
# Database Configuration (do not commit this file)
DB_SERVER=your_server_name_here
DB_DATABASE=your_database_name_here
DB_USERNAME=your_username_here
DB_PASSWORD=your_password_here
```

---
**Note**: Always keep your .env file secure and never commit it to version control. Ensure your SQL Server is running and accessible before executing the transformation pipeline.