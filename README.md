📘 SQLite Database Management System (Python)

This is a simple command-line based CRUD (Create, Read, Update, Delete) application built using Python and SQLite. It allows users to manage personal records such as name, age, gender, address, contact, and email.

🚀 Features

✅ Create a database and table automatically

➕ Insert new records

📄 View all records

✏️ Update specific fields

❌ Delete records

💾 Persistent storage using SQLite

🛠️ Technologies Used

Python 3

SQLite (sqlite3 module)

📂 Project Structure
```
project/
│
├── main.py              # Main application file
├── Sqlitedatabasenew.db # SQLite database (auto-created)
└── README.md            # Project documentation
```
⚙️ Installation & Setup

Make sure Python is installed on your system.
Clone or download this repository.
Navigate to the project folder.
cd your-project-folder
Run the program:
python main.py

🧑‍💻 Usage

After running the program, you will see a menu:
```
1) Insert Record
2) Fetch Record
3) Update Record
4) Delete Record
```
🔹 Insert Record

Enter user details like name, age, gender, etc.

🔹 Fetch Record

Displays all records stored in the database.

🔹 Update Record

Choose which field to update (Name, Age, etc.)

Enter the ID and new value.

🔹 Delete Record

Enter the ID of the record to delete.

🗃️ Database Schema
```
Table Name: datas
Column	Type	Description
id	INTEGER	Primary Key (Auto Increment)
name	TEXT	User's name
age	INTEGER	User's age
gender	TEXT	Gender
address	TEXT	Address
contact	TEXT	Contact number
mail	TEXT	Email address
```
⚠️ Notes

The database file (Sqlitedatabasenew.db) is created automatically on first run.
Ensure valid input types (e.g., numeric values for age).
The program runs in an infinite loop until manually exited.

🔮 Future Improvements

Input validation
Search functionality
GUI interface (Tkinter / PyQt)
Error handling improvements
Data export (CSV/Excel)

📜 License

This project is open-source and free to use for learning purposes.
