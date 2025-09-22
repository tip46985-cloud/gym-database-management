# Gym Database Management with Python and SQL

## 📌 Assignment Overview
This project demonstrates how Python interacts with SQL databases using **SQLite3**, focusing on **CRUD** (Create, Read, Update, Delete) operations in the context of a gym’s membership and workout session management system.

The database contains two tables:
- **Members**: Stores member information (ID, name, age).
- **WorkoutSessions**: Stores workout session details (linked to members).

---

## 🎯 Tasks Implemented
### Part 1: CRUD Operations
1. **Add a Member**  
   Function to insert a new member into the database.
2. **Add a Workout Session**  
   Function to log a workout session for a specific member.
3. **Update Member Age**  
   Function to update the age of a member (with existence check).
4. **Delete a Workout Session**  
   Function to remove a workout session using its session ID.

### Part 2: Advanced SQL Queries
- **Get Members in Age Range**  
  Uses `BETWEEN` to list members whose ages fall within a given range.

---

## 🛠️ Technologies Used
- Python 3
- SQLite3 (lightweight database engine)
- Git & GitHub

---

## ▶️ How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com/tip46985-cloud/gym-database-management.git
   cd gym-database-management

