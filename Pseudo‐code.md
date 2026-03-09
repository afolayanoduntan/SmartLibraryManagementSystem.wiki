# MAIN PROGRAM Pseudo-code

##### PROGRAM SmartLibraryManagementSystem

##### IMPORT Library.h

##### FUNCTION clearInputBuffer()
#####     cin.clear()
#####     cin.ignore(numeric_limits<streamsize>::max(), '\n')
##### END FUNCTION

##### FUNCTION main()
#####     CREATE Library object library
#####     
#####     SET currentUser = nullptr
#####     SET choice = 0
#####     SET running = true
#####     
#####     DISPLAY welcome header
#####     
#####     WHILE running DO
#####         IF currentUser == nullptr THEN
#####             DISPLAY main menu
#####             INPUT choice
#####             
#####             SWITCH choice
#####                 CASE 1: // Member Login
#####                     INPUT email, password
#####                     currentUser = library.login(email, password)
#####                     IF currentUser != nullptr AND currentUser.getRole() != "Member" THEN
#####                         DISPLAY error message
#####                         SET currentUser = nullptr
#####                     END IF
#####                     BREAK
#####                     
#####                 CASE 2: // Member Registration
#####                     INPUT name, email, password, studentId
#####                     library.registerMember(name, email, password, studentId)
#####                     BREAK
#####                     
#####                 CASE 3: // Librarian Login
#####                     INPUT email, password
#####                     currentUser = library.login(email, password)
#####                     IF currentUser != nullptr AND currentUser.getRole() != "Librarian" THEN
#####                         DISPLAY error message
#####                         SET currentUser = nullptr
#####                     END IF
#####                     BREAK
#####                     
#####                 CASE 4: // Admin Login
#####                     INPUT email, password
#####                     currentUser = library.login(email, password)
#####                     IF currentUser != nullptr AND currentUser.getRole() != "Admin" THEN
#####                         DISPLAY error message
#####                         SET currentUser = nullptr
#####                     END IF
#####                     BREAK
#####                     
#####                 CASE 5: // Exit
#####                     library.saveData()
#####                     DISPLAY goodbye message
#####                     SET running = false
#####                     BREAK
#####                     
#####                 DEFAULT:
#####                     DISPLAY invalid choice
#####                     clearInputBuffer()
#####             END SWITCH
#####             
#####         ELSE IF currentUser.getRole() == "Member" THEN
#####             currentUser.displayMenu()
#####             INPUT choice
#####             
#####             SWITCH choice
#####                 CASE 1: currentUser.displayInfo(); BREAK
#####                 CASE 2: library.displayAllBooks(); BREAK
#####                 
#####                 CASE 3: // Search by Title
#####                     INPUT title
#####                     library.searchBooksByTitle(title, results, resultCount)
#####                     DISPLAY search results
#####                     BREAK
#####                     
#####                 CASE 4: // Search by Author
#####                     INPUT author
#####                     library.searchBooksByAuthor(author, results, resultCount)
#####                     DISPLAY search results
#####                     BREAK
#####                     
#####                 CASE 5: // Borrow Book
#####                     DISPLAY all books with status
#####                     INPUT title
#####                     IF title != "0" THEN
#####                         book = library.findBookByTitle(title)
#####                         IF book == null THEN
#####                             book = library.findBookByTitlePartial(title)
#####                             IF book != null THEN
#####                                 DISPLAY "Did you mean..." and confirm
#####                             END IF
#####                         END IF
#####                         
#####                         IF book != null THEN
#####                             IF member.getBorrowedCount() >= 5 THEN
#####                                 DISPLAY "Maximum books reached"
#####                             ELSE IF book.isAvailable() OR 
#####                                  (book.getStatus() == "Reserved" AND 
#####                                   book.getReservedBy() == member.getEmail()) THEN
#####                                 IF book.borrow(member.getEmail()) THEN
#####                                     member.borrowBook(book.getISBN())
#####                                     library.saveBooks()
#####                                     library.saveUsers()
#####                                 END IF
#####                             ELSE IF book.getStatus() == "Reserved" THEN
#####                                 DISPLAY "Reserved for another member"
#####                             ELSE IF book.getStatus() == "Borrowed" THEN
#####                                 DISPLAY "Book is borrowed - you can reserve it"
#####                             END IF
#####                         ELSE
#####                             DISPLAY "Book not found"
#####                         END IF
#####                     END IF
#####                     BREAK
#####                     
#####                 CASE 6: // Return Book
#####                     IF member.getBorrowedCount() == 0 THEN
#####                         DISPLAY "No books to return"
#####                     ELSE
#####                         DISPLAY member's borrowed books
#####                         INPUT title
#####                         IF title != "0" THEN
#####                             FIND book in member's borrowed list
#####                             IF found THEN
#####                                 IF book.returnBook() THEN
#####                                     member.returnBook(book.getISBN())
#####                                     library.saveBooks()
#####                                     library.saveUsers()
#####                                 END IF
#####                             ELSE
#####                                 DISPLAY "Book not found in your list"
#####                             END IF
#####                         END IF
#####                     END IF
#####                     BREAK
#####                     
#####                 CASE 7: // Reserve Book
#####                     DISPLAY all books
#####                     INPUT title
#####                     IF title != "0" THEN
#####                         book = library.findBookByTitle(title)
#####                         IF book == null THEN
#####                             book = library.findBookByTitlePartial(title)
#####                             IF book != null THEN
#####                                 DISPLAY "Did you mean..." and confirm
#####                             END IF
#####                         END IF
#####                         
#####                         IF book != null THEN
#####                             book.reserve(member.getEmail())
#####                             library.saveBooks()
#####                         ELSE
#####                             DISPLAY "Book not found"
#####                         END IF
#####                     END IF
#####                     BREAK
#####                     
#####                 CASE 8: // View Borrowed Books
#####                     DISPLAY member's borrowed books with details
#####                     BREAK
#####                     
#####                 CASE 9: // Logout
#####                     currentUser.logout()
#####                     SET currentUser = nullptr
#####                     BREAK
#####                     
#####                 DEFAULT: DISPLAY invalid choice; clearInputBuffer()
#####             END SWITCH
#####             
#####         ELSE IF currentUser.getRole() == "Librarian" THEN
#####             currentUser.displayMenu()
#####             INPUT choice
#####             
#####             SWITCH choice
#####                 CASE 1: currentUser.displayInfo(); BREAK
#####                 CASE 2: library.displayAllBooks(); BREAK
#####                 
#####                 CASE 3: // Add Book
#####                     INPUT title, author
#####                     library.addBook(title, author)
#####                     library.saveBooks()
#####                     BREAK
#####                     
#####                 CASE 4: // Remove Book
#####                     library.displayAllBooks()
#####                     INPUT title
#####                     IF title != "0" THEN
#####                         library.removeBook(title)
#####                         library.saveBooks()
#####                     END IF
#####                     BREAK
#####                     
#####                 CASE 5: // Update Book
#####                     IF library.updateBookInformation() THEN
#####                         library.saveBooks()
#####                     END IF
#####                     BREAK
#####                     
#####                 CASE 6: // View Overdue Books
#####                     library.displayOverdueBooks()
#####                     BREAK
#####                     
#####                 CASE 7: // View Borrowed Books
#####                     library.displayBorrowedBooks()
#####                     BREAK
#####                     
#####                 CASE 8: // View Reserved Books
#####                     library.displayReservedBooks()
#####                     BREAK
#####                     
#####                 CASE 9: // Logout
#####                     currentUser.logout()
#####                     SET currentUser = nullptr
#####                     BREAK
#####                     
#####                 DEFAULT: DISPLAY invalid choice; clearInputBuffer()
#####             END SWITCH
#####             
#####         ELSE IF currentUser.getRole() == "Admin" THEN
#####             currentUser.displayMenu()
#####             INPUT choice
#####             
#####             SWITCH choice
#####                 CASE 1: currentUser.displayInfo(); BREAK
#####                 
#####                 CASE 2: // Manage Member Accounts
#####                     DISPLAY submenu
#####                     INPUT subChoice
#####                     
#####                     IF subChoice == 1 THEN
#####                         library.displayAllMembers()
#####                     ELSE IF subChoice == 2 THEN
#####                         INPUT name, email, password, studentId
#####                         library.registerMember(name, email, password, studentId)
#####                     ELSE IF subChoice == 3 THEN
#####                         library.displayAllMembers()
#####                         INPUT email
#####                         IF email != "0" THEN
#####                             FIND member by email
#####                             IF found THEN
#####                                 IF member has no borrowed books THEN
#####                                     CONFIRM removal
#####                                     IF confirmed THEN
#####                                         library.removeMember(index)
#####                                     END IF
#####                                 ELSE
#####                                     DISPLAY "Member has books borrowed"
#####                                 END IF
#####                             ELSE
#####                                 DISPLAY "Member not found"
#####                             END IF
#####                         END IF
#####                     END IF
#####                     BREAK
#####                     
#####                 CASE 3: // Manage Librarian Accounts
#####                     DISPLAY submenu
#####                     INPUT subChoice
#####                     
#####                     IF subChoice == 1 THEN
#####                         library.displayAllLibrarians()
#####                     ELSE IF subChoice == 2 THEN
#####                         INPUT name, email, password
#####                         nextId = library.getNextLibrarianId()
#####                         FORMAT staffId as "LIB" + leadingZeros(nextId)
#####                         userId = "L" + (100 + nextId)
#####                         CREATE new Librarian
#####                         library.addLibrarian(newLibrarian)
#####                     END IF
#####                     BREAK
#####                     
#####                 CASE 4: // Set Library Rules
#####                     library.updateRules()
#####                     BREAK
#####                     
#####                 CASE 5: // Logout
#####                     currentUser.logout()
#####                     SET currentUser = nullptr
#####                     BREAK
#####                     
#####                 DEFAULT: DISPLAY invalid choice; clearInputBuffer()
#####             END SWITCH
#####         END IF
#####     END WHILE
#####     
#####     RETURN 0
##### END FUNCTION


# USER CLASS Pseudo-code
##### ABSTRACT CLASS User
#####     PROTECTED:
#####         string userId
#####         string name
#####         string email
#####         string password
#####         string role
#####     
#####     PUBLIC:
#####         CONSTRUCTOR User(userId, name, email, password, role)
#####             SET this.userId = userId
#####             SET this.name = name
#####             SET this.email = email
#####             SET this.password = password
#####             SET this.role = role
#####         END CONSTRUCTOR
#####         
#####         DESTRUCTOR virtual ~User()
#####             // Empty destructor
#####         END DESTRUCTOR
#####         
#####         // Getters
#####         string getUserId()
#####             RETURN userId
#####         END FUNCTION
#####         
#####         string getName()
#####             RETURN name
#####         END FUNCTION
#####         
#####         string getEmail()
#####             RETURN email
#####         END FUNCTION
#####         
#####         string getRole()
#####             RETURN role
#####         END FUNCTION
#####         
#####         string getPassword()
#####             RETURN password
#####         END FUNCTION
#####         
#####         // Methods
#####         bool login(string enteredPassword)
#####             IF this.password == enteredPassword THEN
#####                 DISPLAY "Login successful! Welcome, " + name + " (" + role + ")"
#####                 RETURN true
#####             ELSE
#####                 DISPLAY "Invalid password."
#####                 RETURN false
#####             END IF
#####         END FUNCTION
#####         
#####         void logout()
#####             DISPLAY "Goodbye, " + name + "!"
#####         END FUNCTION
#####         
#####         void displayInfo() const
#####             DISPLAY "ID: " + userId
#####             DISPLAY "Name: " + name
#####             DISPLAY "Email: " + email
#####             DISPLAY "Role: " + role
#####         END FUNCTION
#####         
#####         // Pure virtual function
#####         PURE VIRTUAL void displayMenu() = 0
##### END CLASS

# MEMBER CLASS Pseudo-code
##### CLASS Member INHERITS User
#####     PRIVATE:
#####         string borrowedBooks[5]
#####         int borrowedCount
#####         string studentId
#####     
#####     PUBLIC:
#####         CONSTRUCTOR Member(userId, name, email, password, studentId)
#####             CALL User CONSTRUCTOR with userId, name, email, password, "Member"
#####             SET this.studentId = studentId
#####             SET borrowedCount = 0
#####             FOR i = 0 TO 4
#####                 SET borrowedBooks[i] = ""
#####             END FOR
#####         END CONSTRUCTOR
#####         
#####         // Getters
#####         string getStudentId()
#####             RETURN studentId
#####         END FUNCTION
#####         
#####         int getBorrowedCount()
#####             RETURN borrowedCount
#####         END FUNCTION
#####         
#####         // Static method
#####         static bool isValidStudentEmail(string email)
#####             RETURN email.find("@bucks.ac.uk") != string::npos
#####         END FUNCTION
#####         
#####         // Override methods
#####         void displayInfo()
#####             CALL User.displayInfo()
#####             DISPLAY "Student ID: " + studentId
#####             DISPLAY "Books Borrowed: " + borrowedCount + "/5"
#####         END FUNCTION
#####         
#####         void displayMenu()
#####             DISPLAY "\n=== MEMBER MENU ==="
#####             DISPLAY "1. View My Information"
#####             DISPLAY "2. Browse All Books"
#####             DISPLAY "3. Search Books by Title"
#####             DISPLAY "4. Search Books by Author"
#####             DISPLAY "5. Borrow a Book"
#####             DISPLAY "6. Return a Book"
#####             DISPLAY "7. Reserve a Book"
#####             DISPLAY "8. View My Borrowed Books"
#####             DISPLAY "9. Logout"
#####             DISPLAY "Enter your choice: "
#####         END FUNCTION
#####         
#####         // Member-specific methods
#####         bool borrowBook(string bookISBN)
#####             IF borrowedCount >= 5 THEN
#####                 RETURN false
#####             END IF
#####             
#####             FOR i = 0 TO 4
#####                 IF borrowedBooks[i] == "" THEN
#####                     SET borrowedBooks[i] = bookISBN
#####                     borrowedCount++
#####                     RETURN true
#####                 END IF
#####             END FOR
#####             
#####             RETURN false
#####         END FUNCTION
#####         
#####         bool returnBook(string bookISBN)
#####             FOR i = 0 TO 4
#####                 IF borrowedBooks[i] == bookISBN THEN
#####                     SET borrowedBooks[i] = ""
#####                     borrowedCount--
#####                     RETURN true
#####                 END IF
#####             END FOR
#####             
#####             DISPLAY "This book is not borrowed by you."
#####             RETURN false
#####         END FUNCTION
#####         
#####         bool hasBook(string bookISBN)
#####             FOR i = 0 TO 4
#####                 IF borrowedBooks[i] == bookISBN THEN
#####                     RETURN true
#####                 END IF
#####             END FOR
#####             RETURN false
#####         END FUNCTION
#####         
#####         void getBorrowedBooks(string books[])
#####             FOR i = 0 TO 4
#####                 SET books[i] = borrowedBooks[i]
#####             END FOR
#####         END FUNCTION
##### END CLASS

# LIBRARIAN CLASS Pseudo-code

##### CLASS Librarian INHERITS User
#####     PRIVATE:
#####         string staffId
#####         string department
#####     
#####     PUBLIC:
#####         CONSTRUCTOR Librarian(userId, name, email, password, staffId, department)
#####             CALL User CONSTRUCTOR with userId, name, email, password, "Librarian"
#####             SET this.staffId = staffId
#####             SET this.department = department
#####         END CONSTRUCTOR
#####         
#####         string getStaffId()
#####             RETURN staffId
#####         END FUNCTION
#####         
#####         string getDepartment()
#####             RETURN department
#####         END FUNCTION
#####         
#####         void displayInfo()
#####             CALL User.displayInfo()
#####             DISPLAY "Staff ID: " + staffId
#####             DISPLAY "Department: " + department
#####         END FUNCTION
#####         
#####         void displayMenu()
#####             DISPLAY "\n=== LIBRARIAN MENU ==="
#####             DISPLAY "1. View My Information"
#####             DISPLAY "2. View All Books"
#####             DISPLAY "3. Add New Book"
#####             DISPLAY "4. Remove Book"
#####             DISPLAY "5. Update Book Information"
#####             DISPLAY "6. View Overdue Books Report"
#####             DISPLAY "7. View Borrowed Books"
#####             DISPLAY "8. View Reserved Books"
#####             DISPLAY "9. Logout"
#####             DISPLAY "Enter your choice: "
#####         END FUNCTION
##### END CLASS

# ADMIN CLASS Pseudo-code

##### CLASS Admin INHERITS User
#####     PRIVATE:
#####         string staffId
#####         string department
#####     
#####     PUBLIC:
#####         CONSTRUCTOR Admin(userId, name, email, password, staffId, department)
#####             CALL User CONSTRUCTOR with userId, name, email, password, "Admin"
#####             SET this.staffId = staffId
#####             SET this.department = department
#####         END CONSTRUCTOR
#####         
#####         string getStaffId()
#####             RETURN staffId
#####         END FUNCTION
#####         
#####         string getDepartment()
#####             RETURN department
#####         END FUNCTION
#####         
#####         void displayInfo()
#####             CALL User.displayInfo()
#####             DISPLAY "Staff ID: " + staffId
#####             DISPLAY "Department: " + department
#####         END FUNCTION
#####         
#####         void displayMenu()
#####             DISPLAY "\n=== ADMIN MENU ==="
#####             DISPLAY "1. View My Information"
#####             DISPLAY "2. Manage Member Accounts"
#####             DISPLAY "3. Manage Librarian Accounts"
#####             DISPLAY "4. Set Library Rules"
#####             DISPLAY "5. Logout"
#####             DISPLAY "Enter your choice: "
#####         END FUNCTION
##### END CLASS

# BOOK CLASS Pseudo-code

##### CLASS Book
#####     PRIVATE:
#####         string isbn
#####         string title
#####         string author
#####         string status    // "Available", "Borrowed", "Reserved"
#####         time_t dueDate
#####         string borrowedBy
#####         string reservedBy
#####         time_t reservationDate
#####     
#####     PUBLIC:
#####         CONSTRUCTOR Book(isbn, title, author)
#####             SET this.isbn = isbn
#####             SET this.title = title
#####             SET this.author = author
#####             SET status = "Available"
#####             SET dueDate = 0
#####             SET borrowedBy = ""
#####             SET reservedBy = ""
#####             SET reservationDate = 0
#####         END CONSTRUCTOR
#####         
#####         // Getters
#####         string getISBN() RETURN isbn
#####         string getTitle() RETURN title
#####         string getAuthor() RETURN author
#####         string getStatus() RETURN status
#####         string getBorrowedBy() RETURN borrowedBy
#####         string getReservedBy() RETURN reservedBy
#####         time_t getDueDate() RETURN dueDate
#####         time_t getReservationDate() RETURN reservationDate
#####         
#####         // Setters
#####         void setStatus(string newStatus) SET status = newStatus
#####         void setBorrowedBy(string email) SET borrowedBy = email
#####         void setReservedBy(string email) SET reservedBy = email
#####         void setDueDate(time_t date) SET dueDate = date
#####         void setReservationDate(time_t date) SET reservationDate = date
#####         
#####         // Core methods
#####         bool borrow(string memberEmail)
#####             IF status == "Available" THEN
#####                 SET status = "Borrowed"
#####                 SET borrowedBy = memberEmail
#####                 SET dueDate = current time + 14 days
#####                 DISPLAY "Book borrowed successfully!"
#####                 RETURN true
#####             ELSE IF status == "Reserved" AND reservedBy == memberEmail THEN
#####                 SET status = "Borrowed"
#####                 SET borrowedBy = memberEmail
#####                 SET reservedBy = ""
#####                 SET dueDate = current time + 14 days
#####                 DISPLAY "Reserved book borrowed successfully!"
#####                 RETURN true
#####             ELSE IF status == "Reserved" THEN
#####                 DISPLAY "Book is reserved for another member."
#####                 RETURN false
#####             ELSE IF status == "Borrowed" THEN
#####                 DISPLAY "Book is already borrowed."
#####                 RETURN false
#####             END IF
#####             RETURN false
#####         END FUNCTION
#####         
#####         bool returnBook()
#####             IF status == "Borrowed" THEN
#####                 SET borrowedBy = ""
#####                 SET dueDate = 0
#####                 
#####                 IF reservedBy != "" THEN
#####                     SET status = "Reserved"
#####                     DISPLAY "Book is now reserved for " + reservedBy
#####                 ELSE
#####                     SET status = "Available"
#####                 END IF
#####                 
#####                 DISPLAY "Book returned successfully!"
#####                 RETURN true
#####             END IF
#####             DISPLAY "Book was not borrowed."
#####             RETURN false
#####         END FUNCTION
#####         
#####         bool reserve(string memberEmail)
#####             IF status == "Available" THEN
#####                 SET status = "Reserved"
#####                 SET reservedBy = memberEmail
#####                 SET reservationDate = current time
#####                 DISPLAY "Book reserved successfully! Expires in 3 days."
#####                 RETURN true
#####             ELSE IF status == "Borrowed" AND reservedBy == "" THEN
#####                 SET reservedBy = memberEmail
#####                 SET reservationDate = current time
#####                 DISPLAY "Book reserved. You'll be notified when available."
#####                 RETURN true
#####             ELSE IF status == "Reserved" THEN
#####                 DISPLAY "Book is already reserved."
#####                 RETURN false
#####             END IF
#####             DISPLAY "Book cannot be reserved."
#####             RETURN false
#####         END FUNCTION
#####         
#####         bool isAvailable()
#####             RETURN status == "Available"
#####         END FUNCTION
#####         
#####         bool isOverdue()
#####             RETURN getDaysOverdue() > 0
#####         END FUNCTION
#####         
#####         int getDaysOverdue()
#####             IF status != "Borrowed" OR dueDate == 0 THEN
#####                 RETURN 0
#####             END IF
#####             
#####             SET now = current time
#####             IF now <= dueDate THEN
#####                 RETURN 0
#####             END IF
#####             
#####             CALCULATE seconds difference
#####             RETURN seconds / (24*60*60)
#####         END FUNCTION
#####         
#####         bool isReservationExpired()
#####             IF status != "Reserved" OR reservationDate == 0 THEN
#####                 RETURN false
#####             END IF
#####             
#####             SET now = current time
#####             CALCULATE days since reservation
#####             RETURN days >= 3
#####         END FUNCTION
#####         
#####         string getDueDateString()
#####             IF dueDate == 0 THEN
#####                 RETURN "No due date"
#####             END IF
#####             FORMAT dueDate as string
#####             RETURN formatted date
#####         END FUNCTION
#####         
#####         void displayInfo()
#####             DISPLAY "ISBN: " + isbn
#####             DISPLAY "Title: " + title
#####             DISPLAY "Author: " + author
#####             DISPLAY "Status: " + status
#####             IF status == "Borrowed" THEN
#####                 DISPLAY "Borrowed by: " + borrowedBy
#####             END IF
#####             IF status == "Reserved" AND reservedBy != "" THEN
#####                 DISPLAY "Reserved for: " + reservedBy
#####             END IF
#####         END FUNCTION
#####         
#####         void displayBrief()
#####             DISPLAY title + " by " + author + " [" + status + "]"
#####             IF status == "Borrowed" THEN
#####                 DISPLAY " - Borrowed by: " + borrowedBy
#####             END IF
#####         END FUNCTION
##### END CLASS

# LIBRARY CLASS Pseudo-code

##### CLASS Library
#####     PRIVATE:
#####         Book* books[100]
#####         int bookCount
#####         User* users[50]
#####         int userCount
#####         int maxBooksPerMember
#####         int loanPeriodDays
#####         int reservationExpiryDays
#####         double overdueFinePerDay
#####     
#####     PUBLIC:
#####         CONSTRUCTOR Library()
#####             SET bookCount = 0
#####             SET userCount = 0
#####             
#####             CREATE default Admin
#####             CREATE default Librarian
#####             CREATE default Member
#####             
#####             CALL loadData()
#####             CALL checkExpiredReservations()
#####             
#####             IF bookCount == 0 THEN
#####                 CREATE 15 default books
#####             END IF
#####         END CONSTRUCTOR
#####         
#####         DESTRUCTOR ~Library()
#####             DELETE all books
#####             DELETE all users
#####         END DESTRUCTOR
#####         
#####         // Book management
#####         void addBook(string title, string author)
#####             IF bookCount < 100 THEN
#####                 GENERATE isbn
#####                 CREATE new Book
#####                 ADD to books array
#####                 bookCount++
#####                 DISPLAY success message
#####             END IF
#####         END FUNCTION
#####         
#####         bool removeBook(string title)
#####             CONVERT title to lowercase
#####             FOR i = 0 TO bookCount-1
#####                 IF book title matches THEN
#####                     IF book is borrowed THEN
#####                         DISPLAY cannot remove
#####                         RETURN false
#####                     END IF
#####                     DISPLAY book found
#####                     CONFIRM removal
#####                     IF confirmed THEN
#####                         DELETE book
#####                         SHIFT remaining books
#####                         bookCount--
#####                         RETURN true
#####                     END IF
#####                 END IF
#####             END FOR
#####             DISPLAY book not found
#####             RETURN false
#####         END FUNCTION
#####         
#####         Book* findBookByISBN(string isbn)
#####             FOR i = 0 TO bookCount-1
#####                 IF books[i].getISBN() == isbn THEN
#####                     RETURN books[i]
#####                 END IF
#####             END FOR
#####             RETURN nullptr
#####         END FUNCTION
#####         
#####         Book* findBookByTitle(string title)
#####             CONVERT title to lowercase
#####             FOR i = 0 TO bookCount-1
#####                 IF lowercase book title == lowercase title THEN
#####                     RETURN books[i]
#####                 END IF
#####             END FOR
#####             RETURN nullptr
#####         END FUNCTION
#####         
#####         Book* findBookByTitlePartial(string title)
#####             CONVERT title to lowercase
#####             FOR i = 0 TO bookCount-1
#####                 IF lowercase book title CONTAINS lowercase title THEN
#####                     RETURN books[i]
#####                 END IF
#####             END FOR
#####             RETURN nullptr
#####         END FUNCTION
#####         
#####         void searchBooksByTitle(string title, Book* results[], int& resultCount)
#####             CONVERT title to lowercase
#####             SET resultCount = 0
#####             FOR i = 0 TO bookCount-1
#####                 IF lowercase book title CONTAINS lowercase title THEN
#####                     ADD to results
#####                     resultCount++
#####                 END IF
#####             END FOR
#####         END FUNCTION
#####         
#####         void searchBooksByAuthor(string author, Book* results[], int& resultCount)
#####             CONVERT author to lowercase
#####             SET resultCount = 0
#####             FOR i = 0 TO bookCount-1
#####                 IF lowercase book author CONTAINS lowercase author THEN
#####                     ADD to results
#####                     resultCount++
#####                 END IF
#####             END FOR
#####         END FUNCTION
#####         
#####         void displayAllBooks()
#####             DISPLAY header
#####             FOR i = 0 TO bookCount-1
#####                 DISPLAY book brief info with status
#####                 IF borrowed THEN show borrower
#####                 IF reserved THEN show reserver
#####             END FOR
#####         END FUNCTION
#####         
#####         void displayAvailableBooks()
#####             DISPLAY header
#####             SET available = 0
#####             FOR i = 0 TO bookCount-1
#####                 IF book is available THEN
#####                     DISPLAY book brief
#####                     available++
#####                 END IF
#####             END FOR
#####         END FUNCTION
#####         
#####         void displayOverdueBooks()
#####             DISPLAY header
#####             SET found = false
#####             FOR i = 0 TO bookCount-1
#####                 IF book is borrowed AND overdue THEN
#####                     DISPLAY book details with days overdue
#####                     SET found = true
#####                 END IF
#####             END FOR
#####             IF NOT found THEN DISPLAY "No overdue books"
#####         END FUNCTION
#####         
#####         void displayBorrowedBooks()
#####             DISPLAY header
#####             SET found = false
#####             FOR i = 0 TO bookCount-1
#####                 IF book status is "Borrowed" THEN
#####                     DISPLAY book with borrower and due date
#####                     IF overdue THEN show overdue status
#####                     SET found = true
#####                 END IF
#####             END FOR
#####             IF NOT found THEN DISPLAY "No borrowed books"
#####         END FUNCTION
#####         
#####         void displayReservedBooks()
#####             DISPLAY header
#####             SET found = false
#####             FOR i = 0 TO bookCount-1
#####                 IF book has reserver THEN
#####                     DISPLAY book with reserver and expiry
#####                     SET found = true
#####                 END IF
#####             END FOR
#####             IF NOT found THEN DISPLAY "No reserved books"
#####         END FUNCTION
#####         
#####         // User management
#####         bool registerMember(string name, string email, string password, string studentId)
#####             CHECK if email exists
#####             VALIDATE student email
#####             GENERATE userId
#####             CREATE new Member
#####             ADD to users array
#####             userCount++
#####             SAVE users
#####             RETURN true
#####         END FUNCTION
#####         
#####         bool registerLibrarian(string name, string email, string password, string staffId, string department)
#####             CHECK if email exists
#####             GENERATE userId
#####             CREATE new Librarian
#####             ADD to users array
#####             userCount++
#####             SAVE users
#####             RETURN true
#####         END FUNCTION
#####         
#####         User* login(string email, string password)
#####             CALL checkExpiredReservations()
#####             FOR i = 0 TO userCount-1
#####                 IF user email matches THEN
#####                     IF user.login(password) THEN
#####                         RETURN user
#####                     END IF
#####                     RETURN nullptr
#####                 END IF
#####             END FOR
#####             DISPLAY "Email not found"
#####             RETURN nullptr
#####         END FUNCTION
#####         
#####         void displayAllMembers()
#####             DISPLAY header
#####             FOR i = 0 TO userCount-1
#####                 IF user role is "Member" THEN
#####                     DISPLAY member details with borrowed count
#####                 END IF
#####             END FOR
#####         END FUNCTION
#####         
#####         void displayAllLibrarians()
#####             DISPLAY header
#####             FOR i = 0 TO userCount-1
#####                 IF user role is "Librarian" THEN
#####                     DISPLAY librarian details
#####                 END IF
#####             END FOR
#####         END FUNCTION
#####         
#####         void displayBorrowingReports()
#####             DISPLAY header
#####             CALCULATE statistics (total, available, borrowed, reserved, overdue)
#####             DISPLAY all books with status
#####             DISPLAY summary statistics
#####             DISPLAY members with borrowed books
#####         END FUNCTION
#####         
#####         bool updateBookInformation()
#####             DISPLAY all books
#####             INPUT title
#####             FIND book
#####             IF found THEN
#####                 DISPLAY current info
#####                 INPUT new title 
#####                 INPUT new author 
#####                 UPDATE if provided
#####                 RETURN true
#####             END IF
#####             RETURN false
#####         END FUNCTION
#####         
#####         void checkExpiredReservations()
#####             SET expiredFound = false
#####             FOR i = 0 TO bookCount-1
#####                 IF book is reserved AND reservation expired THEN
#####                     DISPLAY expired reservation
#####                     SET status to "Available"
#####                     CLEAR reserver and reservation date
#####                     SET expiredFound = true
#####                 END IF
#####             END FOR
#####             IF expiredFound THEN saveBooks()
#####         END FUNCTION
#####         
#####         int getNextLibrarianId()
#####             SET maxId = 0
#####             FOR i = 0 TO userCount-1
#####                 IF user is Librarian THEN
#####                     EXTRACT number from staffId
#####                     UPDATE maxId if larger
#####                 END IF
#####             END FOR
#####             RETURN maxId + 1
#####         END FUNCTION
#####         
#####         void addLibrarian(Librarian* librarian)
#####             ADD to users array
#####             userCount++
#####             saveUsers()
#####         END FUNCTION
#####         
#####         void removeMember(int index)
#####             DELETE user at index
#####             SHIFT remaining users
#####             userCount--
#####             saveUsers()
#####         END FUNCTION
#####         
#####         int getUserCount() RETURN userCount
#####         User* getUser(int index) RETURN users[index]
#####         
#####         // Rules management
#####         void displayRules()
#####             DISPLAY current library rules
#####             DISPLAY "1. Max Books Per Member: " + maxBooksPerMember + " (Fixed)"
#####             DISPLAY "2. Reservation Expiry: " + reservationExpiryDays + " days (Fixed)"
#####             DISPLAY "3. Loan Period: " + loanPeriodDays + " days"
#####             DISPLAY "4. Overdue Fine: GBP " + overdueFinePerDay
#####         END FUNCTION
#####         
#####         void updateRules()
#####             CALL displayRules()
#####             DISPLAY "Select rule to update (3 or 4, 0 to cancel)"
#####             INPUT choice
#####             
#####             IF choice == 3 THEN
#####                 INPUT new loan period
#####                 UPDATE loanPeriodDays
#####             ELSE IF choice == 4 THEN
#####                 INPUT new fine amount
#####                 UPDATE overdueFinePerDay
#####             ELSE
#####                 RETURN
#####             END IF
#####             
#####             saveRules()
#####             DISPLAY "Rule updated"
#####             CALL displayRules()
#####         END FUNCTION
#####         
#####         // File I/O
#####         bool saveData()
#####             saveBooks()
#####             saveUsers()
#####             saveRules()
#####             RETURN true
#####         END FUNCTION
#####         
#####         bool loadData()
#####             loadBooks()
#####             loadUsers()
#####             loadRules()
#####             RETURN true
#####         END FUNCTION
#####         
#####         void saveBooks()
#####             OPEN books.txt
#####             FOR i = 0 TO bookCount-1
#####                 WRITE book data with '|' separator
#####             END FOR
#####             CLOSE file
#####         END FUNCTION
#####         
#####         void loadBooks()
#####             OPEN books.txt
#####             IF file exists THEN
#####                 CLEAR existing books
#####                 WHILE read line
#####                     PARSE book data
#####                     CREATE new book with all attributes
#####                     ADD to books array
#####                 END WHILE
#####             END IF
#####         END FUNCTION
#####         
#####         void saveUsers()
#####             OPEN users.txt
#####             FOR i = 0 TO userCount-1
#####                 WRITE user role, ID, name, email, password
#####                 IF Member THEN write studentId, borrowedCount, borrowed books
#####                 IF Librarian THEN write staffId, department
#####                 IF Admin THEN write staffId, department
#####             END FOR
#####         END FUNCTION
#####         
#####         void loadUsers()
#####             OPEN users.txt
#####             IF file exists THEN
#####                 CLEAR existing users
#####                 WHILE read line
#####                     PARSE user data
#####                     CREATE appropriate user type
#####                     IF Member THEN restore borrowed books
#####                     ADD to users array
#####                 END WHILE
#####             END IF
#####         END FUNCTION
#####         
#####         void saveRules()
#####             OPEN rules.txt
#####             WRITE loanPeriodDays, overdueFinePerDay
#####         END FUNCTION
#####         
#####         void loadRules()
#####             OPEN rules.txt
#####             IF file exists THEN
#####                 READ loanPeriodDays, overdueFinePerDay
#####             END IF
#####         END FUNCTION
#####         
#####         // Helper functions
#####         string toLowerCase(string str)
#####             FOR each character
#####                 CONVERT to lowercase
#####             END FOR
#####             RETURN str
#####         END FUNCTION
#####         
#####         string generateISBN()
#####             FORMAT "LIB-" + bookCount+1 with leading zeros
#####             RETURN formatted string
#####         END FUNCTION
##### END CLASS

