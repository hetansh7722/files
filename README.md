# MERN Practical – Authentication & Testing

## Project Structure
```
project/
│── models/
│   ├── User.js
│   └── Product.js
│── routes/
│   ├── authRoutes.js
│   └── productRoutes.js
│── middleware/
│   └── authMiddleware.js
│── uploads/          ← auto-created on first upload
│── server.js
│── .env
│── package.json
│── README.md
```

## Installation

```bash
npm install
```

## Environment Setup (.env)
```
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/mern_practical
JWT_SECRET=mysecretkey
```

## Run the Server

```bash
node server.js
```

You should see:
```
🚀 Server started on port 5000
✅ MongoDB Connected
```

---

## API Endpoints

### ✅ STEP 1 – Basic Server
- **GET** `http://localhost:5000/`
- Response: `API Running`

---

### 👤 STEP 5 – Register
- **POST** `http://localhost:5000/api/auth/register`
- **Headers:** `Content-Type: application/json`
- **Body (JSON):**
```json
{
  "email": "test@gmail.com",
  "password": "123456"
}
```
- Response: `{ "message": "User Registered Successfully" }`

---

### 🔑 STEP 6 – Login (Get JWT Token)
- **POST** `http://localhost:5000/api/auth/login`
- **Headers:** `Content-Type: application/json`
- **Body (JSON):**
```json
{
  "email": "test@gmail.com",
  "password": "123456"
}
```
- Response: `{ "token": "eyJhbGci...", "userId": "...", "email": "test@gmail.com" }`
- ⚠️ **Copy the token – you'll need it for protected routes!**

---

### 🛒 STEP 9 – Add Product (Protected + Image Upload)
- **POST** `http://localhost:5000/api/products`
- **Headers:** `Authorization: <paste token here>`
- **Body (form-data):**
  - `name` → `Laptop` (Text)
  - `price` → `999` (Text)
  - `image` → select an image file (File)
- Response: Product object with image path

---

### 📦 Get All Products (Public)
- **GET** `http://localhost:5000/api/products`
- No headers needed
- Response: Array of all products

---

### 💳 STEP 10 – Payment API
- **POST** `http://localhost:5000/api/payment`
- **Headers:** `Content-Type: application/json`
- **Body (JSON):**
```json
{
  "amount": 500
}
```
- Success Response: `{ "status": "success", "message": "Payment processed successfully", "amount": 500 }`
- Failure (amount ≤ 0): `{ "status": "failed", "message": "Invalid amount" }`

---

## 🔁 Final Test Flow (Postman)

1. **Register** → POST `/api/auth/register`
2. **Login** → POST `/api/auth/login` → Copy the `token`
3. **Add Product** → POST `/api/products` → Paste token in Authorization header, use form-data
4. **Get Products** → GET `/api/products`
5. **Payment** → POST `/api/payment` with amount

---

## Features Covered

| Feature | Status |
|---|---|
| JWT Authentication | ✅ |
| Password Hashing (bcrypt) | ✅ |
| Protected Routes (Middleware) | ✅ |
| Image Upload (Multer) | ✅ |
| Mock Payment API | ✅ |
| MongoDB Integration | ✅ |
| CORS Enabled | ✅ |
| Environment Variables (.env) | ✅ |
