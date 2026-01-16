# Simple Order Create API (Django REST Framework)

This project is a simple backend REST API built using Django and Django REST Framework.  
It allows creating an order by linking a User, Product, and Quantity.


# Features
- Create Order API (POST)
- Uses Django REST Framework
- Foreign key validation (User & Product must exist)
- Quantity validation (> 0)
- Clean project structure
- SQLite database


# Tech Stack
- Python
- Django
- Django REST Framework
- SQLite




## ⚙️ Setup Instructions

### 1️⃣ Clone the repository
```bash
git clone <your-repo-url>
cd Simple-Order-API
2️⃣ Create virtual environment
python -m venv env
env\Scripts\activate   
3️⃣ Install dependencies
pip install -r requirements.txt
4️⃣ Run migrations
python manage.py makemigrations
python manage.py migrate
5️⃣ Create superuser (optional)
python manage.py createsuperuser
6️⃣ Run the server
python manage.py runserver
# Admin Panel

http://127.0.0.1:8000/admin/
Create:

User

Product

# API Endpoint
Create Order
POST /order/

Request Body
json

{
  "user": 1,
  "product": 1,
  "quantity": 2
}
Success Response
json

{
  "id": 1,
  "user": 1,
  "product": 1,
  "quantity": 2
}

# Validation Rules
User must exist

Product must exist

Quantity must be greater than 0

# Author
Kavya P K



