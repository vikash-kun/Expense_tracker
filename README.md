# Expense Tracker

## Overview

Expense Tracker is a Python project developed using Jupyter Notebook. It helps users manage their daily expenses by allowing them to add, view, search, delete, and analyze expense records. The project also supports saving data to a CSV file, loading saved data, and visualizing expenses with a bar chart.

## Features

- Add a new expense
- View all expenses
- Search expenses by category
- Delete an expense
- Calculate total expenses
- Calculate average expense
- Find the highest expense
- Find the lowest expense
- Save expenses to a CSV file
- Load expenses from a CSV file
- Display expenses using a bar chart

## Technologies Used

- Python
- Jupyter Notebook
- CSV Module
- OS Module
- Matplotlib

## Project Structure

```
expense-tracker/
│── Expense_Tracker.ipynb
│── expenses.csv
│── README.md
│── requirements.txt
└── .gitignore
```

## Installation

1. Clone the repository.

```bash
git clone https://github.com/your-username/expense-tracker.git
```

2. Open the project folder.

```bash
cd expense-tracker
```

3. Install the required dependency.

```bash
pip install -r requirements.txt
```

4. Start Jupyter Notebook.

```bash
jupyter notebook
```

5. Open `Expense_Tracker.ipynb` and run all cells.

## Functions

| Function | Description |
|----------|-------------|
| `add_expense()` | Adds a new expense |
| `view_expenses()` | Displays all expenses |
| `search_expense()` | Searches for an expense by category |
| `delete_expense()` | Deletes an expense |
| `total_expenses()` | Calculates the total amount spent |
| `average_expense()` | Calculates the average expense |
| `highest_expense()` | Displays the highest expense |
| `lowest_expense()` | Displays the lowest expense |
| `save_to_csv()` | Saves expenses to a CSV file |
| `load_from_csv()` | Loads expenses from a CSV file |
| `expense_chart()` | Displays a bar chart of expenses |

## Example CSV Output

```csv
Category,Amount
travel,2000.0
food,120.0
hotel,12999.0
```

## Future Improvements

- Menu-driven interface
- Monthly expense reports
- Expense categories and filters
- Pie chart visualization
- SQLite database integration
- Graphical User Interface (Tkinter)

## Author

Vikash-kun