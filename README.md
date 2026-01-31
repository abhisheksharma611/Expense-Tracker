🧾 Budget App – Python Expense Tracker

This is a simple budget management application built using Python.
The program allows users to manage different spending categories, track transactions, transfer money, and display a spending chart.

This project helped me practice object oriented programming, data structures, and logic building in Python.

🚀 Features

Create different budget categories (Food, Travel, etc.)

Deposit money into a category

Withdraw money with balance checking

Transfer money between categories

Track all transactions in a ledger

Display current balance of each category

Generate a percentage based spending chart

🧠 Concepts Used

Classes and Objects
Lists and Dictionaries
Functions and Methods
String Formatting
Loops and Conditions
Data processing and calculations

🏗 Project Structure
🔹 Category Class

Represents a budget category.

Methods included:

Method	Description
deposit(amount, description)	Adds money to the category
withdraw(amount, description)	Withdraws money if balance is sufficient
get_balance()	Returns current balance
transfer(amount, category)	Transfers money to another category
check_funds(amount)	Checks if enough balance is available
__str__()	Prints category details in formatted style

Each category keeps a ledger that stores all transactions.

💻 How to Run:
Make sure Python is installed
Save the code in a file, for example:
budget_app.py


Run the program:
python budget_app.py

🎯 Learning Outcome:

Through this project, I learned how to:
Design a program using classes
Manage structured data
Implement real world logic (budget tracking)
Format output for better readability

📌 Future Improvements:

Add user input interface
Store data permanently in files
Add graphical interface
Export spending reports
