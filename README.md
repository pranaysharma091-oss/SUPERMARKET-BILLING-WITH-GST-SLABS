# Supermarket Billing with GST Slabs

## Project Overview
This is a menu-driven C++ supermarket billing application. It allows a user to add products to a cart, view cart details, calculate GST, apply a membership discount, generate a formatted bill, and save each completed bill in a text file.

## Key Features
1. **Product and Cart Management** – Add up to 100 products with item code, name, quantity, unit price, and GST rate; view the current cart.
2. **GST and Membership Discount Calculation** – Supports GST slabs of 0%, 5%, 12%, 18%, and 28%. A 10% discount is applied when the customer answers `y` or `Y` to the membership question.
3. **Bill Generation and File Handling** – Prints an itemized bill and GST-slab summary, then appends the bill to `sales_today.txt`.

## C++ Concepts Used
- Structures: `Item`, `Cart`, and `Amount`
- Function overloading: three versions of `computeAmount()`
- Class and object: `BillingCounter`
- Array: stores cart items
- File handling: `ofstream` with `ios::app`
- Output formatting: `iomanip` (`setw`, `fixed`, `setprecision`)
- Encapsulation: private and public members in `BillingCounter`

## Requirements
- A C++ compiler such as GCC / MinGW
- C++11 or later

## How to Compile and Run

### Linux / macOS
```bash
g++ supermarket_billing.cpp -o billing
./billing
```

### Windows (MinGW)
```bash
g++ supermarket_billing.cpp -o billing.exe
billing.exe
```

## How to Use
1. Run the program.
2. Select **1 – Add item to cart**.
3. Enter the item's code, name, quantity, unit price (before GST), and GST slab.
4. Repeat option 1 to add more products.
5. Select **2 – View cart** to review the items and current total.
6. Select **3 – Checkout and print bill**.
7. Enter `y` or `Y` for membership to receive the 10% discount; enter `n` for no discount.
8. The bill is displayed and appended to `sales_today.txt`.
9. Select **4 – Exit** to close the program.

## Input Rules
- Maximum cart capacity: 100 items.
- Quantity must be greater than zero.
- Unit price must be zero or greater.
- GST must be one of: `0`, `5`, `12`, `18`, `28`.
- Enter numeric values for item code, quantity, price, GST, and menu choice.

## Output and Files
- The formatted bill is displayed in the terminal.
- `sales_today.txt` is created in the program's current working directory (if it does not exist).
- Each checkout is appended to the end of the file; previous bills are not overwritten.

## Notes / Limitations
- The membership discount is fixed at 10%.
- The program uses a fixed-size cart array of 100 items.
- The program validates quantity, price, and GST slab, but it assumes numeric input fields contain valid numeric data.
- The program is a lab/demo application and does not implement a product database, inventory tracking, or persistent cart storage.

## Author
Pranay Sharma
