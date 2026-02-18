# Requirements for Smart Library Management System

## Functional Requirements:

### **Book Management**

The system will keep records of every library book.

The books will be identified by a unique identifier (ISBN), title, author, publishing date and status.

One can add books to the catalog, update, and delete books.

### Book Status Tracking

There will be three statuses of books; that is, Available, Borrowed, or Reserved.

The system will be capable of automatically updating the status of a book based on the borrowing, returns, and reservations.

The system will also record who has borrowed/reserved a book and his/her due date.

### Search Functionality

Members will be enabled to search through books on the basis of book title or author.

Book availability status shall be presented in search results.

### Specialized Book Types

The system will differentiate regular books and reference books.

They will not be able to borrow reference books (they can use them in the library).

## Non-Functional Requirements:

### Performance

Book search operations should take less than 3 seconds to deliver results.

Status updates will be processed instantly.

### Reliability

The system will ensure integrity of data (two members cannot be borrowing a book at the same time)

Between system sessions, book records will be maintained.

### Usability

The system will give proper error messages whenever an invalid operation is engaged.

Book details will be presented in readable format.

### Maintainability

The code will be based on OOP (encapsulation, inheritance, polymorphism).

Classes will have distinct, single responsibilities.