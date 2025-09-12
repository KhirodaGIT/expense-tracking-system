# 💰 Expense Management System

A **full-stack Expense Management System** built using **Python, FastAPI, MySQL, and Streamlit**.  
This project enables individuals and small businesses to **track, analyze, and manage expenses** with features like CRUD operations, analytics, automated reporting, and error logging.  

It follows **modular design** with separate backend (FastAPI APIs) and frontend (Streamlit UI), making it both **scalable and maintainable**.  

---

## 🚀 Getting Started  

### 🔑 Prerequisites  
- Python **3.10+**  
- MySQL **8+**  
- pip (Python package manager)  

### ⚙️ Environment Setup  

1. Create a `.env` file (or copy from `.env.example`) with the following:  

```env
# MySQL
DB_HOST=localhost
DB_PORT=3306
DB_USER=your_user
DB_PASSWORD=your_password
DB_NAME=expense_manager

# App
API_HOST=127.0.0.1
API_PORT=8000
PAGE_SIZE=5
ALLOWED_CATEGORIES=Food,Rent,Shopping,Entertainment,Other
```

2. Install dependencies:  
```bash
pip install -r requirements.txt
```

3. Initialize the database schema in MySQL:  
```sql
CREATE TABLE IF NOT EXISTS expenses (
  id INT AUTO_INCREMENT PRIMARY KEY,
  date DATE NOT NULL,
  category VARCHAR(50) NOT NULL,
  item VARCHAR(255) NOT NULL,
  amount DECIMAL(10,2) NOT NULL,
  notes VARCHAR(255),
  UNIQUE KEY uniq_expense (date, category, item, amount)
);
```

4. Run the backend:  
```bash
cd backend
uvicorn server:app --reload
```

5. Run the frontend (in a new terminal):  
```bash
cd frontend
streamlit run app.py
```

6. Access the app:  
- UI → [http://localhost:8501](http://localhost:8501)  
- API Docs → [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)  

---

## 📊 How It Works  

- **MySQL + Python** → CRUD functions encapsulate DB operations  
- **FastAPI Endpoints** → Provides REST APIs with built-in Swagger docs  
- **Logging** → Records database actions, validation errors, and exceptions  
- **Postman Verified** → APIs tested independently before frontend wiring  
- **Streamlit UI** → User-friendly dashboard with analytics & charts  

---

## 🔎 API Endpoints  

| Method | Path              | Description                   |
|--------|-------------------|-------------------------------|
| GET    | `/expenses/{date}` | Get expenses for a date       |
| POST   | `/expenses/{date}` | Add/update an expense         |
| POST   | `/analytics/`      | Get category-wise analytics   |
| GET    | `/monthly_summary/`| Get monthly expense summary   |

---

## 🧪 Testing  

Run unit tests with Pytest:  
```bash
cd backend
pytest -q
```

Seed DB with test data:  
```bash
python seed_test_data.py --start 2024-01-01 --end 2024-12-31 --rows 500
```

---

## 📜 Logging & Monitoring  

- Log file: `backend/logs/app.log`  
- Logs include → SQL queries, request metadata, validation errors  

---

## 🛠️ Troubleshooting  

- **Swagger not loading** → Ensure `uvicorn server:app --reload` is run from backend  
- **MySQL errors** → Check `.env` credentials & confirm DB is running  
- **CORS issues** → Enable CORS middleware in FastAPI  
- **Pagination errors** → Verify `PAGE_SIZE=5` in `.env`  

---


## 🚀 Features  
- ✅ **CRUD Operations** with MySQL  
- 📊 **Data Analysis**: Summaries by date & category  
- 📝 **Automated Reporting**  
- 🔐 **Error Logging System**  
- 🌐 **Streamlit UI** for easy interaction  

---

## 🛠️ Tech Stack  
- **Backend**: Python (FastAPI services)  
- **Frontend**: Streamlit  
- **Database**: MySQL  
- **HTTP Testing**: Postman  
- **Testing**: Pytest  
- **Utilities**: Logging, Reporting  

---

## 📂 Project Structure  
```
PROJECT-EXPENSE-TRAKING/
│
├── backend/
│   ├── server.py              # FastAPI server logic (APIs for CRUD operations)
│   └── db_helper.py           # SQL database interactions and helpers
│
├── frontend/
│   ├── app.py                  # Core Streamlit app (entry point)
│   ├── add_update_ui.py        # Tab 1: Add / Edit / Delete expenses
│   ├── analytics_category.py   # Tab 2: Category-wise analytics
│   └── analytics_months.py     # Tab 3: Monthly expense trends
│
├── tests/
│   ├── conftest.py             # Pytest setup for imports
│   ├── requirements.txt        # Testing dependencies
│   └── backend/
│       └── test_db_helper.py   # Unit tests for database functions
│
├── .gitignore                  # Git ignore rules
├── requirements.txt            # Project dependencies
└── README.md                   # Project overview
```

---

## ⚙️ Installation & Setup  
```bash
# Clone repository
git clone https://github.com/KhirodaGIT/expense-tracking-system.git
cd expense-tracking-system

# Install dependencies
pip install -r requirements.txt

# Run backend
uvicorn backend.main:app --reload

# Run frontend
streamlit run frontend/app.py
```

---

## 🎯 Use Cases  
- Personal finance tracking  
- Small business budgeting  
- Expense & financial reporting  

---

## 📸 Screenshots  

### 1. Dashboard - Add/Update Expenses  
![Dashboard Screenshot](screenshots/dashboard.png)

### 2. Analytics by Category  
![Analytics by Category](screenshots/analytics-category.png)

### 3. Expense Breakdown by Category  
![Expense Breakdown](screenshots/expense-breakdown.png)

---

## 🤝 Contribution  
Fork, improve, and create a pull request 🚀  
 
---

## 📞 Contact  
🔗 LinkedIn: **[Khiroda Kumar Gouda](www.linkedin.com/in/khiroda-kumar-gouda-330998262)**  
