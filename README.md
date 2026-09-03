# FastAPI Expense Tracker

A simple expense tracking API built with **Python, FastAPI, and Uvicorn**.
The application allows users to create, view, update, delete, and sort expenses. Expense data is stored in a JSON file.

## Features

* Create a new expense
* View all expenses
* View a specific expense by ID
* Update an existing expense
* Delete an expense
* Sort expenses by different fields
* Handle errors for invalid or duplicate expense IDs
* Interactive API documentation with Swagger UI

## Technologies Used

* Python
* FastAPI
* Uvicorn
* JSON

## Project Structure

```text
fastapi-expense-tracker/
│
├── main.py
├── expenses.json
├── requirements.txt
└── README.md
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/miraj-dinajpur/FastAPI-Expense-Tracker.git
```


### 2. Navigate to the project directory

```bash
cd fastapi-expense-tracker
```

### 3. Install the required packages

```bash
pip install -r requirements.txt
```

### 4. Run the application

```bash
uvicorn main:app --reload
```

The application will be available at:

```text
http://127.0.0.1:8000
```

## API Documentation

FastAPI automatically provides interactive API documentation.

### Swagger UI

```text
http://127.0.0.1:8000/docs
```

### ReDoc

```text
http://127.0.0.1:8000/redoc
```

## API Endpoints

| Method | Endpoint               | Description                               |
| ------ | ---------------------- | ----------------------------------------- |
| GET    | `/hello`               | Returns a simple greeting                 |
| GET    | `/about`               | Returns information about the application |
| GET    | `/view`                | View all expenses                         |
| GET    | `/view/{expense_id}`   | View a specific expense                   |
| GET    | `/sort`                | Sort expenses                             |
| POST   | `/create`              | Create a new expense                      |
| PUT    | `/edit/{expense_id}`   | Update an existing expense                |
| DELETE | `/delete/{expense_id}` | Delete an expense                         |

## Example Expense

```json
{
    "id": "E011",
    "name": "Lunch",
    "amount": 500,
    "category": "Food",
    "date": "2026-08-01",
    "description": "Lunch at restaurant"
}
```

## Sorting Expenses

Expenses can be sorted using the `sorted_by` and `order` query parameters.

Example:

```text
/sort?sorted_by=amount&order=asc
```

For descending order:

```text
/sort?sorted_by=amount&order=desc
```

Available fields for sorting include:

* `name`
* `amount`
* `category`
* `date`
* `description`

## Data Storage

Expense information is stored in the `expenses.json` file.

Each expense contains:

* ID
* Name
* Amount
* Category
* Date
* Description

## Error Handling

The application handles errors when:

* An expense ID does not exist
* An expense ID already exists when creating a new expense

Example error response:

```json
{
    "detail": "Expense not found."
}
```

## Project Purpose

This project was created to practice building a simple API using **Python and FastAPI**, including creating endpoints, handling requests, working with JSON data, and performing basic CRUD operations.

## Author

Md. Mahmudul Hasan Miraj

Build with the help of my mentor


