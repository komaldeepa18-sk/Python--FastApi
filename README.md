# Python--FastApi
This project demonstrates real-time examples using the FastAPI framework, focusing on employee record management. It integrates with MongoDB for persistent storage and leverages Swagger UI for interactive API documentation and testing.
The application showcases core FastAPI features including:
- ✅ Request validation using Pydantic models
- 🔍 Path and query parameter handling
- 🧾 CRUD operations (Create, Read, Update, Delete)
- 📦 MongoDB integration for data persistence
- 🌐 Swagger UI for seamless API interaction

🧠 Technologies Used
- FastAPI – High-performance Python web framework
- MongoDB – NoSQL database for storing employee records
- Pydantic – Data validation and parsing
- Uvicorn – ASGI server for running FastAPI
- Swagger UI – Auto-generated API docs

📁 Project Structure
fastapi-employee-app/
│
├── main.py                # FastAPI app entry point
├── models.py              # Pydantic models for request validation
├── database.py            # MongoDB connection logic
├── crud.py                # CRUD operation functions
├── routes/
│   └── employee.py        # API endpoints for employee operations
├── requirements.txt       # Python dependencies
└── README.md              # Project documentation



📚 Features
🧾 Employee Record Management
- Create: Add new employee records via POST request
- Read: Retrieve employee details using path and query parameters
- Update: Modify existing employee data
- Delete: Remove employee records from the database
✅ Validation
- Ensures required fields (e.g., name, email, role) are present
- Validates data types and formats (e.g., email, age)
🌐 Swagger UI
- Accessible at http://localhost:8000/docs
- Allows testing endpoints with live data

🧪 Example Endpoints
POST /employee/
GET /employee/{id}
GET /employee/?role=manager
PUT /employee/{id}
DELETE /employee/{id}



🚀 Getting Started
🔧 Installation
git clone https://github.com/komaldeepa18-sk/Python--FastApi.git
cd fastapi-employee-app
pip install -r requirements.txt


🏁 Run the App
uvicorn main:app --reload



🧠 Future Enhancements
- JWT-based authentication
- Role-based access control
- Pagination and filtering
- Docker containerization

🙏 Acknowledgments
Special thanks to the FastAPI and MongoDB communities for their excellent documentation and support and my co worker Sharvan Kumar.
