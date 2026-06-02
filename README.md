# 📚 Bookstore REST API

A RESTful API for managing a bookstore, built with **Spring Boot** and **MongoDB**.

## 🛠 Technologies Used

- Java 17
- Spring Boot 3.2.5
- Spring Data MongoDB
- Spring Validation
- Lombok
- Maven

## ⚙️ How to Run Locally

### Prerequisites
- Java 17+
- Maven
- MongoDB (local or [MongoDB Atlas](https://www.mongodb.com/cloud/atlas))

### Steps

1. **Clone the repository**
   ```bash
   git clone <your-repo-url>
   cd bookstore-api
   ```

2. **Configure MongoDB**

   Open `src/main/resources/application.properties` and set your MongoDB URI:
   ```properties
   spring.data.mongodb.uri=mongodb://localhost:27017/bookstoredb
   ```
   Or for MongoDB Atlas:
   ```properties
   spring.data.mongodb.uri=mongodb+srv://<username>:<password>@cluster.mongodb.net/bookstoredb
   ```

3. **Run the application**
   ```bash
   mvn spring-boot:run
   ```

   The server will start on `http://localhost:8080`

---

## 📌 API Endpoints

| Method | Endpoint       | Description            |
|--------|----------------|------------------------|
| POST   | /books         | Add a new book         |
| GET    | /books         | Get all books          |
| GET    | /books/{id}    | Get a book by ID       |
| PUT    | /books/{id}    | Update a book          |
| DELETE | /books/{id}    | Delete a book          |

---

## 📥 Sample Request & Response

### POST /books
**Request Body:**
```json
{
  "title": "Atomic Habits",
  "author": "James Clear",
  "price": 20,
  "isbn": "1234567890",
  "publishedDate": "2018-10-16"
}
```

**Response (201 Created):**
```json
{
  "id": "664abc123def456",
  "title": "Atomic Habits",
  "author": "James Clear",
  "price": 20.0,
  "isbn": "1234567890",
  "publishedDate": "2018-10-16"
}
```

### GET /books
**Response (200 OK):**
```json
[
  {
    "id": "664abc123def456",
    "title": "Atomic Habits",
    "author": "James Clear",
    "price": 20.0,
    "isbn": "1234567890",
    "publishedDate": "2018-10-16"
  }
]
```

### GET /books/{id}
**Response (200 OK):** Returns the book with the given ID.

**Response (404 Not Found):**
```json
{
  "timestamp": "2026-06-03T10:00:00",
  "status": 404,
  "error": "Not Found",
  "message": "Book not found with id: abc123"
}
```

### PUT /books/{id}
**Request Body:** Same as POST. Returns the updated book.

### DELETE /books/{id}
**Response (204 No Content)**

---

## ✅ Validation Rules

- `title` — required
- `author` — required
- `price` — required, must be positive
- `isbn` — required, must be unique

---

## 👤 Author

Abdul Rafay  
iamrafay.00@gmail.com
