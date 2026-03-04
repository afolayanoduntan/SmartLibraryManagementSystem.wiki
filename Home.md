# Requirements for Smart Library Management System

## Functional Requirements:

### **Book Management**

1. The system will keep records of every library book.

2. The books will be identified by title, author, status(Available, Borrowed, or Reserved).

3. Librarian can add books to the catalog, update, and delete books.

### Book Status Tracking

1. There will be three statuses of books; that is, Available, Borrowed, or Reserved.

2. The system will be capable of automatically updating the status of a book based on avaliability, borrowed, and reservations.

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


## Explanation Of the Functional Requirment:

The functional requirements entail the fundamental activities and functions that my SLMS system needs to execute. Book Management helps the system to have full records of all the library books whereby the books are defined by some vital characteristics such as title, author, and status. This will enable the librarians to be in complete control of the catalog with capability of adding new books to the catalog, updating current information and deleting titles as needed. Book Status Tracking has three different states of books, i.e. Available, Borrowed, or Reserved, and automatically changes its status, depending on the actions of a user. When a member loans a book, the system automatically transforms the status of the book to Borrowed and the name of a borrower and the due date is possessed. In the same way, when a book is in reserve, it will change the status to Reserved and follow the member who reserved the book. This automated tracking system keeps proper real-time records on the location and the availability of all books. Search Functionality gives members the acceess to locate books easily by searching either by title or author, with the search results showing the current availability of each book clearly. This enables the members to know promptly as to the books that they can borrow at any given moment and those that are not available because they are either reserved or borrowed by other members.

## Explaination of the Non-Functional Requirements:

The non-functional requirements specify the quality features and functionality character of my SLMS system. Performance requirements make the system responsive and efficient to use, with book search operations taking less than 3 seconds to react, and all status changes being processed in real time to give the user a smooth user experience. Reliability ensures the integrity of data by having mechanisms that avoid any conflict like two members cannot borrow the same book at the same time; all records of books between system session is also handled by persistent file storage mechanism. Usability deals with the end-user experience, with error messages being clear and informative when members are trying to do an invalid action such as borrowing a book that is in reservation, and presenting the details of books in a well-formatted and readable display, making it easy to view information at a glance. Maintainability considers the long-term sustainability of the codebase by strictly applying Object-Oriented Programming principles, such as encapsulation hides internal data, inheritance forms logical class hierarchies, and polymorphism allows flexible behavior, and each class has one and well-defined responsibility that makes the system simpler to debug, extend, and modify in future.




## The Reason I Developed SLMS for Univerity Students:

I wanted to create this SLMS project among students and not the general audience at the City Library since the students are the largest user group with the highest library engagements. Predictable patterns in borrowing patterns of student users, the need to access course related materials and facilities such as reservations systems of high demand textbooks are the most beneficial to student users. With student-centered approach, I would develop specific functionality like student email authentication (bucks.ac.uk), borrowing restrictions suitable to academic workloads, and reservation systems to popular titles. The given specialization enables a more significant application of OOP concepts, such as inheritance via the Member class, and requires the presentation of the fundamental principles needed to complete the assignment. The student-centered design also reduces the scope to a manageable level and at the same time demonstrates all the necessary OOP concepts of encapsulation, inheritance and polymorphism using the User-Member-Librarian-Admin hierarchy of class.

