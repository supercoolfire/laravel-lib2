# Library Management System - MVP Todo
## Core Features to Implement:
### 1. Authentication System
- [ ] Login/Register forms
- [ ] Role-based authentication (Admin, Librarian, User)
- [ ] Protected routes
### 2. Admin Dashboard
- [ ] Manage users (CRUD operations)
- [ ] Manage roles and permissions
- [ ] Manage books (CRUD operations)
- [ ] System overview/statistics
### 3. Librarian Dashboard
- [ ] Manage books (add, edit, delete)
- [ ] View borrowing records
- [ ] Approve/manage book returns
### 4. User Dashboard
- [ ] Browse available books
- [ ] Borrow books
- [ ] View borrowed books
- [ ] Return books
### Files to Create:
- [ ] `src/pages/Index.tsx` - Main landing/login page
- [ ] `src/pages/Dashboard.tsx` - Role-based dashboard router
- [ ] `src/pages/AdminDashboard.tsx` - Admin interface
- [ ] `src/pages/LibrarianDashboard.tsx` - Librarian interface
- [ ] `src/pages/UserDashboard.tsx` - User interface
- [ ] `src/components/AuthForm.tsx` - Login/Register component
- [ ] `src/components/BookCard.tsx` - Book display component
- [ ] `src/lib/auth.ts` - Authentication utilities
- `src/lib/data.ts` - Mock data and API functions
### Data Structure:
- [ ] `Users`: id, name, email, role, createdAt
- [ ] `Books`: id, title, author, isbn, available, totalCopies, borrowedCopies
- [ ] `Borrowings`: id, userId, bookId, borrowDate, returnDate, status
