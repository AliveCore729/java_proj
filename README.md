# 📌 Event Management System (Java Swing)

## 📖 Introduction
The **Event Management System** is a desktop-based application developed using **Java Swing** that demonstrates fundamental concepts of software development through a simple and interactive graphical interface.

This project is designed as a **learning-oriented application** that allows users to manage event-related data efficiently. It provides basic functionalities such as adding, updating, deleting, and viewing events, making it an ideal example for understanding **GUI-based application development in Java**.

The system focuses on simplicity, clarity, and practical implementation of core programming concepts rather than complex features.

---

## 🎯 Objective
The main objective of this project is to:

- Provide a practical understanding of **Java GUI development**
- Demonstrate the use of **object-oriented programming (OOP) principles**
- Implement **event-driven programming**
- Showcase how data can be managed and displayed using **tables (`JTable`)**
- Build a complete, working desktop application without external dependencies

---

## 🧠 Conceptual Foundations

### 1. Object-Oriented Programming (OOP)
- Use of classes and objects to represent real-world entities (Event)
- Encapsulation of event data within a structured format

### 2. Event-Driven Programming
- GUI actions (button clicks, table selection) trigger specific operations
- Implementation using **ActionListeners**

### 3. Graphical User Interface (GUI)
- Built using **Java Swing components**
- Layout management for organizing UI elements

### 4. Data Representation
- Events are stored in memory using collections (like lists)
- Displayed using **JTable with a table model**

---

## ⚙️ System Overview

The application provides a **user-friendly interface** divided into two main sections:

### 📝 Event Input Form (Left Panel)
Allows users to input and modify event details such as:
- Title
- Date
- Venue
- Organizer
- Event Type
- Number of Attendees

### 📊 Event Display Table (Right Panel)
- Displays all events in tabular form
- Enables selection of events for update or deletion

---

## ✨ Features

- ➕ Add new events
- ✏️ Update existing events
- ❌ Delete selected events
- 📋 View all events in a structured table
- 🔢 Display total number of events
- 📥 Auto-load sample data at startup
- ✅ Basic input validation

---

## 📦 Event Data Model

Each event contains the following attributes:

- **Title** – Name of the event
- **Date** – Event date (stored as text)
- **Venue** – Location of the event
- **Organizer** – Person or organization conducting the event
- **Type** – Category of event
- **Attendees** – Number of participants

---

## 🛠️ Technologies Used

- **Java**
- **Java Swing**

No external libraries or frameworks are used.

---

## 📂 Project Structure

```text
java_proj/
├── App.java        # Main application file (GUI + logic)
├── run.sh          # Script to compile and run the project
├── README.md       # Project documentation
└── .gitignore      # Ignored files and folders
```

---

## 🚀 How to Run

### Option 1: Using Script
```bash
chmod +x run.sh
./run.sh
```

### Option 2: Manual Compilation

```bash
javac -d out App.java
java -cp out App
```

---

## 💻 Requirements

* Java JDK 17 or later
* Any OS with GUI support (Linux / Windows / macOS)

Check Java version:

```bash
java -version
javac -version
```

---

## 🔄 Working of the Application

When the application starts:

* A GUI window is displayed
* Sample events are loaded automatically
* Event count is shown

### User Workflow

1. Enter event details in the form
2. Click **Add** → Event is stored and displayed
3. Select an event from table → Form auto-fills
4. Click **Update** → Modify event
5. Click **Delete** → Remove event
6. Click **Clear** → Reset form

---

## ✅ Validation Mechanism

The system ensures correctness by:

* Preventing empty fields
* Ensuring attendees is numeric
* Disallowing negative values
* Requiring selection before update/delete

---

## 📉 Limitations

* No data persistence (data lost after closing app)
* Dates stored as plain text
* No database integration
* No login/authentication
* No search or filtering

---

## 🔮 Future Enhancements

* 💾 Database integration (MySQL)
* 📅 Date picker support
* 🔍 Search and filter functionality
* 📤 Export to CSV/Excel
* 🧩 Modular class design
* 🔐 Authentication system
* 🎨 Improved UI

---

## 🎓 Learning Outcomes

This project helps in understanding:

* Java fundamentals
* Object-oriented programming
* Swing GUI development
* Event handling
* Table handling (`JTable`)
* Form validation

---

## 👨‍💻 Author

GitHub: **AliveCore729**
