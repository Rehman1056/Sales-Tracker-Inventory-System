# Sales Tracker & Inventory System

A simple console-based sales tracking and inventory management system written in C++ using standard file I/O and fixed-size arrays.

## Project Overview

`Sales Tracker & Inventory System` (`Sales.cpp`) is a terminal application for managing up to 100 products (`MAX_PRODUCTS = 100`), tracking inventory quantities and prices, recording daily sales across days `1–7`, generating day-wise revenue reports, and persisting records to plain text files (`data.txt`, `sales.txt`, and `inventory.txt`).

## Project Purpose

Built as a foundational C++ programming project demonstrating:
- Console menu-driven application architecture and password-gated entry.
- Parallel array storage, pointers, C-string comparison/copying, and duplicate product checking.
- Persistent storage and reporting using `std::ifstream` and `std::ofstream`.

## Features

- **Password-Protected Access** (`login()`): Prompts for the admin password before displaying the main menu (default password in `Sales.cpp`: `admin123`).
- **Add New Product** (`[1]`): Adds a unique product name (up to 29 characters), quantity, and price, then saves to `data.txt`.
- **View Inventory** (`[2]`): Displays a formatted table of all products with index, name, quantity, and unit price.
- **Record a Sale** (`[3]`): Deducts sold quantity from stock (validating available stock and day number `1–7`), appends the transaction to `sales.txt`, and updates `data.txt`.
- **View Daily Sales Report** (`[4]`): Reads `sales.txt` for a given day (`1–7`), prints matching items sold with unit prices, and computes total revenue.
- **Edit Product Price & Quantity** (`[5]`): Updates price and quantity (validating non-negative values) for a selected product and saves to `data.txt`.
- **Delete a Product** (`[6]`): Removes a product by index, shifts remaining entries, and saves to `data.txt`.
- **Load Inventory From File** (`[7]`): Imports inventory records from `inventory.txt`.
- **Save Inventory To File** (`[8]`): Exports current inventory records to `inventory.txt`.

## Technologies Used

- **Language:** C++ (standard library `<iostream>` and `<fstream>`)
- **Storage:** Plain-text files (`data.txt`, `sales.txt`, `inventory.txt`)

## Project Structure

```text
Sales-Tracker-Inventory-System-main/
├── .gitignore
├── README.md
└── Sales.cpp      # Complete console application source code
```

*(At runtime, the program creates/reads `data.txt`, `sales.txt`, and `inventory.txt` in the working directory.)*

## Requirements

- Any standard C++ compiler (`g++` or `clang++`)

## How to Compile & Run

1. **Compile:**
   ```bash
   g++ Sales.cpp -o SalesTracker
   ```
   *(Or on macOS with `clang++`: `clang++ Sales.cpp -o SalesTracker`)*

2. **Run:**
   ```bash
   ./SalesTracker
   ```

## Usage Instructions

1. Launch `./SalesTracker`.
2. Enter the admin password (`admin123` by default, defined in `login()` inside `Sales.cpp`).
3. On startup, the program attempts to load existing inventory from `data.txt`.
4. Choose an option (`1–8`) from the console menu to manage products, record sales, view daily revenue reports, or import/export `inventory.txt`, or enter `0` to exit.

## Future Improvements

- Move the login password out of source code and mask/limit password input safely.
- Replace fixed-size parallel C-string arrays with `std::vector` and `std::string` (or `struct Product`) to support spaces in product names cleanly during file I/O.
- Add input validation for non-numeric input (`cin.fail()`) and negative sale quantities.
- Store product names or IDs in `sales.txt` so deleting/reordering products does not shift historical sale indices.

## Author

- **Malik Muhammad Ariyan**
