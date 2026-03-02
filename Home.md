# Requirements for Smart Library Management System

## Functional Requirements:

### **Book Management**

1. The system will keep records of every library book.

2. The books will be identified by a unique identifier (ISBN), title, author, publishing date and status.

3. Administrator can add books to the catalog, update, and delete books.

### Book Status Tracking

1. There will be three statuses of books; that is, Available, Borrowed, or Reserved.

2. The system will be capable of automatically updating the status of a book based on the borrowing, returns, and reservations.

3. The system will also record who has borrowed/reserved a book and their due date.

### Search Functionality

4. Members will be enabled to search through books on the basis of book title or author.

5. Book availability status shall be presented in search results.

## Non-Functional Requirements:

### Performance

1. Book search operations should take less than 3 seconds to deliver results.

2. Status updates will be processed instantly.

### Reliability

1.The system will ensure integrity of data (two members cannot be borrowing a book at the same time)

2. Between system sessions, book records will be maintained.

### Usability

3. The system will give proper error messages whenever an invalid operation is engaged.

4. Book details will be presented in readable format.

### Maintainability

1. The code will be based on OOP (encapsulation, inheritance, polymorphism).

2. Classes will have distinct, single responsibilities.