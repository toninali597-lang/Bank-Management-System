# 🏦 Bank Management System
<p align="center">
  <img src="./amg.banke.png" width="700">
</p>

A console-based **Bank Management System** developed in **C++** using **Visual Studio**.

## ✨ Features

* 👥 Manage bank clients.
* ➕ Add new clients and users.
* 🗑️ Delete clients and users.
* ✏️ Update client and user information.
* 🔎 Search for clients and users.
* 💰 Deposit and withdraw money.
* 📊 Display total balances.
* 🔐 User login and authentication.
* 🛡️ Permission-based access control.
* 💾 Save and load data using text files.
* 🔄 Manage multiple users with different permissions.

## 🛠️ Technologies

* C++
* Visual Studio 2022
* Console Application
* File Handling
* Object-Oriented Programming Concepts
* Vectors and Structures

## 📁 Data Files

The program uses two text files to store data:

* `Clients.txt` — Stores client information.
* `Users.txt` — Stores usernames, passwords, and permissions.

The program reads and writes these files during operation.

## 🔐 User Permissions

The system supports different permissions for users, including:

* 📋 List Clients
* ➕ Add New Client
* 🗑️ Delete Client
* ✏️ Update Client
* 🔎 Find Client
* 💳 Transactions
* 👤 Manage Users

Users can also be given **Full Access**.

## 💳 Transactions

The Transactions menu provides:

1. 💵 Deposit
2. 💸 Withdraw
3. 📊 Total Balances
4. 🔙 Return to Main Menu

## 🚀 How to Run

1. Open the project in **Visual Studio 2022**.
2. Open `learn to test.vcxproj`.
3. Make sure `Clients.txt` and `Users.txt` are in the same project folder.
4. Build the project using `Ctrl + Shift + B`.
5. Run the project using `Ctrl + F5`.

## 🖥️ Main Menu

The system provides the following options:

1. Show Client List
2. Add New Client
3. Delete Client
4. Update Client Information
5. Find Client
6. Transactions
7. Manage Users
8. Logout

## 📌 Project Structure

```text
Bank-Management-System
│
├── learn to test.cpp
├── learn to test.vcxproj
├── learn to test.vcxproj.filters
├── Clients.txt
└── Users.txt
```

## 🎯 Project Goal

The goal of this project is to build a simple console-based banking system that demonstrates client management, user authentication, permissions, transactions, and file-based data storage.
