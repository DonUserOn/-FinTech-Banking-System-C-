# 💳 FinTech Banking System (C++)

A console-based financial technology (FinTech) application developed in C++ that simulates real-world banking operations with integrated credit card validation. The system combines secure user authentication, transaction management, and data persistence to demonstrate practical software engineering and algorithmic concepts.

---

## 🚀 Features

- 🔐 **User Authentication**
  - Secure login using PIN verification

- 💳 **Credit Card Validation**
  - Validates card numbers using the Luhn Algorithm
  - Prevents invalid transactions

- 💰 **Banking Operations**
  - Check account balance
  - Deposit funds
  - Withdraw funds with validation

- 💾 **Data Persistence**
  - Saves and loads account balance using file handling

- 📜 **Transaction History**
  - Tracks deposit and withdrawal operations during the session

- 🖥️ **Interactive Interface**
  - Menu-driven command-line interface

---

## 🧠 Technologies Used

- C++
- Standard Template Library (STL)
  - `vector`, `string`
- File Handling (`fstream`)
- Algorithmic Logic (Luhn Algorithm)

---

## 🏗️ System Design

The application is structured into two main components:

- **BankAccount Class**
  - Manages account operations, balance, and transaction history
  - Implements Object-Oriented Programming principles (encapsulation)

- **Card Validation Module**
  - Implements the Luhn Algorithm to verify credit card numbers before processing transactions

This modular design ensures separation of concerns and improves maintainability.

---

## ▶️ How to Run

1. Compile the program:
   ```bash
   g++ main.cpp -o fintech
