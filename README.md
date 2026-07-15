# 🧾 Budget App — Python Expense Tracker

[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![License](https://img.shields.io/badge/license-MIT-blue?style=for-the-badge)](LICENSE)

A simple **budget management application** built with Python. It lets you manage spending categories, record deposits/withdrawals, transfer funds between categories, and visualize spending with a text-based chart.

> 🎯 Built to practice **Object-Oriented Programming**, data structures, and logic building in Python.

## ✨ Features

- Create budget categories (Food, Travel, etc.)
- Deposit & withdraw with balance checks
- Transfer money between categories
- Track every transaction in a ledger
- View formatted category summaries
- Generate a percentage-based spending chart

## 🧠 Concepts Practiced

`Classes & Objects` · `Lists & Dictionaries` · `Methods` · `String Formatting` · `Loops & Conditions` · `Data Processing`

## 🏗 Project Structure

| Component | Description |
|-----------|-------------|
| `Category` class | Represents a budget category with a transaction ledger |
| `deposit()` | Adds money to the category |
| `withdraw()` | Withdraws if funds are sufficient |
| `get_balance()` | Returns the current balance |
| `transfer()` | Moves money to another category |
| `check_funds()` | Validates available balance |
| `__str__()` | Pretty-prints the category |
| `create_spend_chart()` | Builds a percentage spend chart |

## 💻 How to Run

```bash
# Requires Python 3.8+
python main.py
```

## 🎯 Learning Outcome

- Designing programs with classes
- Managing structured data (ledger)
- Implementing real-world logic (budget tracking)
- Formatting console output for readability

## 📌 Future Improvements

- [ ] Interactive user input menu
- [ ] Persist data to a file / database
- [ ] Add a GUI
- [ ] Export spending reports (CSV)
