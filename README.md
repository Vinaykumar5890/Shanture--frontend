📊 Shanture Backend (Auth + Analytics API)
A Node.js, Express, and MongoDB backend for handling user authentication and analytics data, with JWT middleware for secured routes.
🚀 Features

User Authentication (Register/Login with JWT)
Protected Analytics Endpoints
JWT Middleware
MongoDB + Mongoose ODM
CORS Enabled for Frontend Integration
Environment-based Configuration

📂 Project Structure
Shanture-backend/
│── middlewares/        # JWT middleware
│── routes/             # Auth & Analytics routes
│── models/             # Mongoose schemas
│── server.js           # Main entry file
│── .env                # Environment variables
│── package.json
│── README.md
│── .gitignore

⚙️ Installation
Clone the repository:
git clone https://github.com/Vinaykumar5890/Shanture-backend.git
cd Shanture-backend

Install dependencies:
npm install

📌 Environment Variables
Create a .env file in the root folder:
PORT=3000
MONGO_URI=mongodb://localhost:27017/shanture
JWT_SECRET=your_secret_key

▶️ Running the Project
Start development server with Nodemon:
npm run dev

Start production server:
npm start

📡 API Endpoints
🔑 Auth (Public)

POST /api/auth/register → Register new user

Body: { "name": "string", "email": "string", "password": "string" }
Response (200): { "message": "User registered successfully" }
Error (400): { "error": "All fields are required" | "Email already in use" | "Password must be at least 6 characters" }


POST /api/auth/login → Login & receive JWT

Body: { "email": "string", "password": "string" }
Response (200): { "token": "jwt_token_here" }
Error (400): { "error": "Invalid credentials" }



📊 Analytics (Protected by JWT middleware)

GET /api/analytics/revenue?startDate=ISODate&endDate=ISODate → Fetch total revenue by date range

Headers: Authorization: Bearer <jwt_token>
Query Params: startDate (ISO string), endDate (ISO string)
Response (200): { "totalRevenue": number }
Error (400): { "error": "Valid startDate and endDate required" }


GET /api/analytics/top-products?startDate=ISODate&endDate=ISODate → Fetch top 5 products by quantity sold

Headers: Authorization: Bearer <jwt_token>
Response (200): [{ "productId": "id", "name": "string", "category": "string", "totalSales": number }]


GET /api/analytics/top-customers?startDate=ISODate&endDate=ISODate → Fetch top 5 customers by revenue spent

Headers: Authorization: Bearer <jwt_token>
Response (200): [{ "customerId": "id", "name": "string", "region": "string", "type": "string", "totalSpent": number }]


GET /api/analytics/region-sales?startDate=ISODate&endDate=ISODate → Fetch sales statistics by region

Headers: Authorization: Bearer <jwt_token>
Response (200): [{ "region": "string", "totalRevenue": number, "totalOrders": number }]


GET /api/analytics/average-order-value?startDate=ISODate&endDate=ISODate → Fetch average order value

Headers: Authorization: Bearer <jwt_token>
Response (200): { "avgOrderValue": number }



🧪 Testing with Postman
1. Register a User

Method: POST
URL: https://shanture-backend-4s8t.onrender.com/api/auth/register
Body (JSON):{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "password123"
}



2. Login and Get JWT Token

Method: POST
URL: https://shanture-backend-4s8t.onrender.com/api/auth/login
Body (JSON):{
  "email": "john@example.com",
  "password": "password123"
}


Response: Copy the token from the response.

3. Access Protected Analytics Endpoint

Method: GET
URL: https://shanture-backend-4s8t.onrender.com/api/analytics/revenue?startDate=2024-01-01T00:00:00Z&endDate=2024-12-31T23:59:59Z
Headers:
Authorization: Bearer <paste_your_token_here>


Expected Response:{
  "totalRevenue": 15000
}



🗄️ Database Schema
Models

Usered: { name: String, email: String (unique), password: String, createdAt: Date }
Customered: { name: String, region: String, type: String (enum: ["Individual", "Business"]) }
Producted: { name: String, category: String, price: Number }
Saled: { productId: ObjectId (ref: Producted), customerId: ObjectId (ref: Customered), quantity: Number, totalRevenue: Number, reportDate: Date }

🔧 Dependencies



Package
Version
Purpose



express
^4.18.2
Web framework


mongoose
^8.0.0
MongoDB ODM


cors
^2.8.5
Cross-origin support


dotenv
^16.3.1
Environment variables


jsonwebtoken
^9.0.2
JWT authentication


bcrypt
^5.1.1
Password hashing


🚀 Deployment
Render.com

Fork/Clone this repository.
Connect to Render.com.
Create a new Web Service and link your GitHub repo.
Set environment variables in Render dashboard:
MONGO_URI: Your MongoDB Atlas connection string
JWT_SECRET: A strong secret key
PORT: 10000 (Render default)


Deploy! The app will be live at https://<your-app-name>.onrender.com.

Live Demo: https://shanture-backend-4s8t.onrender.com
MongoDB Setup

Create a free cluster on MongoDB Atlas.
Add your IP to allowlist: 0.0.0.0/0 (for testing).
Get the connection string and update MONGO_URI in .env.

🛠️ Seeding Database
Run this script to populate sample data (create seed.js in root):
// seed.js
const mongoose = require('mongoose');
// Import your models
const Saled = require('./models/Saled');
const Producted = require('./models/Producted');
const Customered = require('./models/Customered');

mongoose.connect(process.env.MONGO_URI);

// Sample data seeding logic here
// ...

console.log('Database seeded!');

Run: node seed.js
🔍 Troubleshooting

Cannot GET /: Normal – root route not defined. Use /api/auth/* or /api/analytics/*.
401 Unauthorized: Invalid/missing JWT token. Login first.
400 Bad Request: Invalid date range or missing fields.
500 Internal Server Error: Check MongoDB connection or server logs.
CORS Issues: Ensure frontend origin is allowed in CORS config.

🤝 Contributing
Contributions are welcome! Please open an issue before making major changes. Fork the repo, create a feature branch, and submit a PR.
📜 License
MIT License
👨‍💻 Author

Vinay Kumar - GitHub

📞 Contact

Repository: https://github.com/Vinaykumar5890/Shanture-backend
Issues: https://github.com/Vinaykumar5890/Shanture-backend/issues


⭐ Star this repo if it helps you!