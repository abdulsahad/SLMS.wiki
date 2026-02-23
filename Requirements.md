# Functional Requirements

### Members:

* Log in securely and view personal borrowing information.

* Search for books by title or author and check their availability.

* Borrow books (up to 5 at a time) and update the system status.

* Return books and update the system.

* Reserve books that are currently borrowed; reservation expires in 3 days if not collected.

### Librarians:

* Add new books to the system.

* Remove books from the system.

* Generate simple reports, e.g., list of overdue books.

* Handle borrow and reservation requests.

### Administrators:

* Manage member and librarian accounts.

* Set library rules such as borrow limits and penalties for overdue books.

### System Features:

* Automatic book status tracking (Available, Borrowed, Reserved).

* Notifications to members for due dates, overdue books, or available reservations (Will try or for future may be).


# Non-Functional Requirements

* System must respond to actions quickly (borrow or reserve).
* Secure login with username and password for all users.
* Maintain encapsulation and object-oriented design principles.
* Track borrowed and reserved books with accurate status updates.
* Maximum of 5 books per member at a time.
* System must be maintainable and extendable for future features.
