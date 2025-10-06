# 📦 Inventory Management Web App

A simple **Flask-based Inventory Management System** that tracks products, warehouses, and product movements (in, out, transfers).  
It provides CRUD operations for Products, Locations, and Movements, along with a **balance report per location**.

---

## 🚀 Features

- ✅ Manage **Products** (Add / Edit / View)
- ✅ Manage **Locations** (Add / Edit / View)
- ✅ Track **Product Movements** (inbound, outbound, transfers)
- ✅ **Balance Report** showing current stock per product in each location
- ✅ Auto database setup + sample data (just `python run.py`)
- ✅ SQLite by default (works out of the box)
- ✅ Can switch to MySQL/Postgres with `DATABASE_URL`

---

## 📂 Project Structure

inventory-app/
│── run.py # Entry point (auto DB + seed on first run)
│── requirements.txt
│── README.md
│
├── app/
│ ├── init.py # App factory + DB setup
│ ├── models.py # SQLAlchemy models
│ ├── forms.py # WTForms
│ ├── routes/
│ │ ├── product.py
│ │ ├── location.py
│ │ ├── movement.py
│ │ └── report.py
│ └── templates/ # Jinja2 templates (Bootstrap UI)
│ ├── base.html
│ ├── index.html
│ ├── product/.html
│ ├── location/.html
│ ├── movement/\*.html
│ └── report.html
└── instance/
└── inventory.sqlite # Auto-created database

---

## ⚙️ Setup & Run

### 1. Clone & Enter Project

```bash
git clone https://github.com/Janani12005/inventory-app.git
cd inventory-app

### 2. Create Virtual Environment
python -m venv .venv


Activate it:

Windows (PowerShell):

.venv\Scripts\activate


Mac/Linux (bash/zsh):

source .venv/bin/activate

3. Install Dependencies
pip install -r requirements.txt

4. Run App
python run.py


👉 Open: http://127.0.0.1:5000

On first run:

instance/inventory.sqlite is created

Sample Products, Locations, and 20 Movements are inserted

📊 Sample Data

Products: A, B, C, D

Locations: Warehouse X, Warehouse Y, Warehouse Z, Shop Front

Movements: 20 movements (in, out, transfers) preloaded

Check report at:
👉 http://127.0.0.1:5000/report

🔧 Environment Variables

Optional:

SECRET_KEY → Flask session key (default: "dev-secret-change-me")

DATABASE_URL → Custom DB (e.g., mysql+pymysql://user:pass@localhost/db)

AUTO_SEED=0 → Skip auto seeding on startup

👨‍💻 Author

Janani
Inventory Management Test Project (Flask)

Do you want me to also **add a section for “Future Improvements”** (authentication, REST API, Docker, etc.) in the README to make it look even more professional for submission?
```
