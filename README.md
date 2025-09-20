# Library Management System Database

## Assignment: Week 8 Final Project - Question 1

**Student:** Peculiar Chukwudi  
**Course:** Database Management  
**Submission:** Complete Database Management System

## Real-World Use Case
**Library Management System** - A comprehensive database for managing library operations including books, authors, members, staff, and borrowing records.

## Database Schema Overview

### Tables Created:
1. **authors** - Store author information
2. **categories** - Book categories/genres
3. **books** - Book inventory with availability tracking
4. **book_authors** - Junction table for book-author relationships
5. **members** - Library members
6. **staff** - Library staff information
7. **borrowing_records** - Track book borrowing/returns
8. **member_profiles** - Extended member information

### Constraints Implemented:
- **PRIMARY KEY**: All tables have proper primary keys
- **FOREIGN KEY**: Referential integrity maintained
- **NOT NULL**: Required fields enforced
- **UNIQUE**: Email addresses and ISBN numbers
- **CHECK**: Status enums for data validation

### Relationships:
- **One-to-Many**: Categories → Books, Members → Borrowing Records
- **Many-to-Many**: Books ↔ Authors (via book_authors junction table)
- **One-to-One**: Members → Member Profiles

## Files:
- `library_management_system.sql` - Complete database implementation

## How to Run:
1. Install MySQL
2. Execute the SQL file: `mysql -u username -p < library_management_system.sql`
3. Database will be created and ready for use