# Food Warehouse Management System (C++)

## 📌 Overview

This project is a C++ object-oriented simulation of a food warehouse management system.
The system models customers, volunteers, and order processing using a time-based simulation.

The warehouse operates by receiving orders, assigning them to volunteers, and processing them step-by-step until delivery is completed.

---

## 🧠 Key Concepts & Features

* Object-Oriented Design (OOP)
* Inheritance and Polymorphism
* Memory Management (Rule of 5)
* Simulation of time-based processes
* Command Line Interface (CLI)
* State management for orders (Pending → Collecting → Delivering → Completed)

---

## 🏗️ System Architecture

### Main Components

* **Warehouse**
  Manages customers, volunteers, and orders.

* **Customer**
  Represents users placing orders (Soldier / Civilian).

* **Volunteer (Abstract Class)**
  Handles orders:

  * Collector – collects orders
  * Driver – delivers orders

* **Order**
  Tracks order lifecycle and status.

* **BaseAction (Abstract Class)**
  Represents user commands (order, step, status, etc.)

---

## ⚙️ How It Works

1. The system loads initial data from a configuration file.
2. The warehouse opens and waits for user commands.
3. Each command updates the system state.
4. Simulation progresses using `step` commands.

---

## 🚀 How to Run

### 1. Compile

```bash
make
```

### 2. Run

```bash
./bin/warehouse configFileExample.txt
```

---

## 💻 Available Commands

```text
order <customer_id>
customer <name> <type> <distance> <max_orders>
orderStatus <order_id>
customerStatus <customer_id>
volunteerStatus <volunteer_id>
step <number_of_steps>
log
close
```

---

## 📂 Project Structure

```text
.
├── src/        # Implementation files (.cpp)
├── include/    # Header files (.h)
├── bin/        # Build output (ignored in Git)
├── Makefile
├── configFileExample.txt
```

---

## 🧪 Example Usage

```text
warehouse is open!
order 0
orderStatus 0
step 1
orderStatus 0
```

Example output:

```text
OrderID: 0
OrderStatus: PENDING

OrderID: 0
OrderStatus: COLLECTING
```

---

## 🛠️ Technologies

* C++
* STL (Standard Template Library)
* Makefile (build system)
* Linux / Unix environment

---

## 🎯 What I Learned

* Designing a full OOP system from scratch
* Managing memory safely in C++
* Working with abstract classes and polymorphism
* Building a CLI-based simulation system
* Structuring a multi-file C++ project

---

## 📌 Notes

* The program is designed to run on a Unix/Linux environment.
* Memory management was implemented carefully to avoid leaks.
* The system supports multiple types of customers and volunteers with different behaviors.

---

## 👤 Author

Idan Oshri
Computer Science Graduate

---
