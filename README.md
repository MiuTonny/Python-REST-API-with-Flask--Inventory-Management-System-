# 📦 Inventory Management System (Flask + CLI + OpenFoodFacts API)

A complete Inventory Management System built using:

- **Flask** (REST API backend)
- **Python CLI** (frontend interface)
- **OpenFoodFacts API** (external product data)
- **Pytest** (automated unit tests)
- **In-memory database** (`items` array)

This project simulates an e-commerce admin tool where employees can create, read, update, and delete inventory items — with optional automatic product lookup via barcode.

---

## 🚀 Features

### **REST API (Flask)**
- Get all inventory items  
- Get a single item by ID  
- Create items manually  
- Create items using barcode lookup  
- Update item quantity, name, brand, or ingredients  
- Delete items  
- Search OpenFoodFacts by name  
- Lookup OpenFoodFacts by barcode  

### **CLI Application**
User-friendly command-line interface allowing:
- View all inventory  
- View item details  
- Add from barcode (auto-fill from OpenFoodFacts API)  
- Add manually  
- Update stock level  
- Delete items  
- Search OpenFoodFacts (no save)

### **Testing**
- Full coverage of CRUD routes  
- External API mocked using `unittest.mock`  
- Pytest test suite (`tests/test_app.py`, `tests/test_cli.py`)

---

## 📁 Project Structure

Python-REST-API-with-Flask--Inventory-Management-System-/
│
├── app.py # Flask REST API
├── cli.py # CLI entry point
├── inventory_cli/
│ ├── commands.py # CLI commands
│ ├── menu.py # CLI menu UI
│
├── tests/
│ ├── test_app.py # API tests
│ ├── test_cli.py # CLI tests
│
├── requirements.txt
└── README.md


---

## 🧪 Installation & Setup

### 1. Clone the repo
```bash
git clone <your-repo-url>
cd Python-REST-API-with-Flask--Inventory-Management-System-

python3 -m venv venv
source venv/bin/activate

pip install -r requirements.txt

python app.py

http://127.0.0.1:5000

python cli.py

API Endpoints
Base URL
http://127.0.0.1:5000

CRUD Routes
Method	Route	Description
GET	/inventory	Get all items
GET	/inventory/<id>	Get item by ID
POST	/inventory	Create item (manual or via barcode)
PATCH	/inventory/<id>	Update an item
DELETE	/inventory/<id>	Delete an item
External API (OpenFoodFacts)
Method	Route	Description
GET	/inventory/lookup/<barcode>	Fetch product by barcode
GET	/inventory/search?name=milk	Search product by name

External API: OpenFoodFacts

This project integrates with the public OpenFoodFacts database:

Fetch product by barcode

Search products by name


CLI Commands (User Flow)

When you run:

python cli.py


You will see:

=== Inventory Management CLI ===
1. View all inventory
2. View item details
3. Add item from barcode
4. Add item manually
5. Update stock quantity
6. Delete item
7. Find item on OpenFoodFacts (no save)
8. Quit

Running Tests
pytest


✔ Tests run in isolated environment
✔ Mocked network calls
✔ Coverage includes CRUD logic + external API integration

📦 Example JSON Request
Create item manually:
POST /inventory
{
  "name": "House Blend Coffee",
  "brand": "Starbucks",
  "quantity": 5
}

Create item using barcode:
POST /inventory
{
  "barcode": "737628064502",
  "quantity": 1
}

Author

MiuTonny



