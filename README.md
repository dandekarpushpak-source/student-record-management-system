# student-record-management-system
This project is a **Persistent Student Record Management System** built with Python. Unlike a basic script that loses data once closed, this application features a custom file-handling engine that saves and retrieves data from a local text database, making it a practical example of **CRUD (Create, Read, Update, Delete)** operations.

---

## 🚀 Key Features

* **Persistent Storage:** Automatically loads data from and saves to `students.txt`, ensuring information survives program restarts.
* **Complete CRUD Functionality:**
* **Create:** Add new students with unique IDs.
* **Read:** Search for specific records or view a formatted table of all students.
* **Update:** Modify existing names or grades with "skip" logic to keep current values.
* **Delete:** Remove records from the database by ID.


* **Data Integrity & Validation:** Uses a high-order validation function (`validate_input`) to ensure IDs and names aren't empty and grades are numeric.
* **Automatic Organization:** Data is sorted by Student ID before saving and displaying for a cleaner user experience.

---

## 🛠️ Project Architecture

The system follows a structured data-flow model where the memory (dictionary) and the disk (text file) are kept in sync.

* **Data Layer:** Uses a Pipe-delimited (`|`) text file format for simple, human-readable data storage.
* **Logic Layer:** Employs Python dictionaries for fast $O(1)$ lookups and updates during the session.
* **Interface Layer:** A clean, emoji-enhanced CLI menu that handles user navigation and feedback.

---

## 💻 Technical Highlights

* **Lambda Functions:** Uses anonymous functions for flexible, inline input validation logic.
* **File I/O:** Implements `os.path` checks and context managers (`with open`) for safe file handling.
* **String Formatting:** Utilizes f-strings and alignment formatting (e.g., `{s_id:<10}`) to generate professional-looking console tables.
* **Error Resiliency:** Prevents duplicate IDs and handles "File Not Found" scenarios gracefully.

---

## 📖 How to Use

1. **Clone the Repo:**
```bash
git clone https://github.com/your-username/student-record-system.git

```


2. **Run the Application:**
```bash
python student_system.py

```


3. **Manage Records:** Use the numbered menu to start adding students. A `students.txt` file will be created automatically in your folder.

---

* Migrating to a SQL database?
* Generating PDF reports?
* Adding GPA calculation?
* Creating a login system?

Which feature would make this system complete for you?
