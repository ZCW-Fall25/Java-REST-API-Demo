# Book API - Spring Boot REST API

A simple Spring Boot REST API for managing authors and books with a one-to-many relationship.

## Project Structure

```
src/main/java/com/example/api/
├── model/
│   ├── Author.java
│   └── Book.java
├── repository/
│   ├── AuthorRepository.java
│   └── BookRepository.java
├── service/
│   ├── AuthorService.java
│   └── BookService.java
├── controller/
│   ├── AuthorController.java
│   └── BookController.java
└── BookApiApplication.java

src/main/resources/
└── application.properties
```

## Setup and Running

### Prerequisites
- Java 17 or higher
- Maven 3.6+

### Build the project
```bash
mvn clean install
```

### Run the application
```bash
mvn spring-boot:run
```

The API will start on `http://localhost:8080`

## API Endpoints

### Authors

**Get all authors**
```
GET /api/authors
```

**Get author by ID**
```
GET /api/authors/{id}
```

**Create new author**
```
POST /api/authors
Content-Type: application/json

{
  "name": "J.K. Rowling",
  "email": "jk@example.com"
}
```

**Update author**
```
PUT /api/authors/{id}
Content-Type: application/json

{
  "name": "Updated Name",
  "email": "updated@example.com"
}
```

**Delete author**
```
DELETE /api/authors/{id}
```

### Books

**Get all books**
```
GET /api/books
```

**Get book by ID**
```
GET /api/books/{id}
```

**Get books by author**
```
GET /api/books/author/{authorId}
```

**Create new book**
```
POST /api/books
Content-Type: application/json

{
  "title": "Harry Potter and the Philosopher's Stone",
  "isbn": "978-0747532693",
  "publicationYear": 1997,
  "author": {
    "id": 1
  }
}
```

**Update book**
```
PUT /api/books/{id}
Content-Type: application/json

{
  "title": "Updated Title",
  "isbn": "978-0747532693",
  "publicationYear": 1997,
  "author": {
    "id": 1
  }
}
```

**Delete book**
```
DELETE /api/books/{id}
```

## Example Usage

### 1. Create an author
```bash
curl -X POST http://localhost:8080/api/authors \
  -H "Content-Type: application/json" \
  -d '{"name":"George R.R. Martin","email":"george@example.com"}'
```

### 2. Create a book for that author
```bash
curl -X POST http://localhost:8080/api/books \
  -H "Content-Type: application/json" \
  -d '{"title":"A Game of Thrones","isbn":"978-0553103540","publicationYear":1996,"author":{"id":1}}'
```

### 3. Get all books by author
```bash
curl http://localhost:8080/api/books/author/1
```

### 4. Get all authors
```bash
curl http://localhost:8080/api/authors
```

## Database

By default, this application uses H2 in-memory database for development. Configuration can be found in `application.properties`.

### H2 Console
Access the H2 console at: `http://localhost:8080/h2-console`
- JDBC URL: `jdbc:h2:mem:testdb`
- Username: `sa`
- Password: (leave empty)

## Key Features

- **One-to-Many Relationship**: Each author can have multiple books, but each book has only one author
- **Cascade Operations**: Deleting an author automatically deletes all their books
- **RESTful Endpoints**: Full CRUD operations for both authors and books
- **Transaction Management**: Service layer methods are transactional
- **Proper HTTP Status Codes**: Returns appropriate status codes (201 Created, 204 No Content, 404 Not Found, etc.)
- **Lazy Loading**: Books are lazily loaded from authors to improve performance
