# Vehicle Management System

A clean, object-oriented Java command-line application for managing vehicle inventory records. Built to demonstrate core Java programming principles, modular object-oriented design, and efficient data management.

Developed and maintained by **[@atharva1145](https://github.com/atharva1145)**.

---

## 🚀 Features

- **Add New Vehicles**: Record vehicle attributes including make, model, year, and price.
- **View Inventory**: Display all stored vehicles in a formatted output listing.
- **In-Memory Management**: Maintain dynamic vehicle records using Java collections (`ArrayList`).
- **Interactive CLI Interface**: User-friendly menu loop with input validation.

---

## 🛠️ Technology Stack

- **Language**: Java (JDK 8 or higher)
- **Architecture**: Object-Oriented Design (Encapsulation, Data Transfer Objects, Manager Pattern)

---

## 📁 Project Structure

```
Vehicle Management System/
├── Main.java           # Entry point and interactive CLI user interface
├── Vehicle.java        # Entity class representing vehicle data model
├── VehicleManager.java # Service layer for managing vehicle collections
├── .gitignore          # Git ignore rules for Java binaries & IDE files
└── README.md           # Project documentation
```

---

## ⚙️ Building & Running

### Prerequisites

- Java Development Kit (JDK 8 or higher)
- Command Line Interface (Terminal / PowerShell / Command Prompt)

### Compilation

Compile the Java source files using `javac`:

```bash
javac Main.java Vehicle.java VehicleManager.java
```

### Execution

Run the application entry point:

```bash
java Main
```

---

## 💡 Example Usage

```text
Vehicle Management System
1. Add Vehicle
2. View Vehicles
3. Exit
Enter your choice: 1
Enter make: Toyota
Enter model: Camry
Enter year: 2022
Enter price: 25000
Vehicle added successfully!

Vehicle Management System
1. Add Vehicle
2. View Vehicles
3. Exit
Enter your choice: 2
All Vehicles:
Make: Toyota, Model: Camry, Year: 2022, Price: $25000.0

Vehicle Management System
1. Add Vehicle
2. View Vehicles
3. Exit
Enter your choice: 3
Exiting...
```

---

## 👤 Author

**Atharva**
- GitHub: [@atharva1145](https://github.com/atharva1145)

---

## 📄 License

This project is open-source under the [MIT License](LICENSE).
