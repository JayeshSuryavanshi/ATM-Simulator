# ATM Simulator

A desktop ATM (Automated Teller Machine) simulator built as a Database Management
System (DBMS) course project. The application reproduces the common operations of a
real ATM through a Java Swing graphical interface backed by a MySQL database accessed
via JDBC.

## Overview

The simulator presents a login screen where a customer authenticates with an account
number and PIN. After successful authentication, a menu exposes the supported banking
operations. All account data, balances, and transactions are stored in and read from a
MySQL database, with each operation issuing SQL queries through JDBC prepared
statements.

## Features

Based on the operations implemented in the source code, the simulator supports:

- **Login / PIN authentication** — validates the entered account number and PIN against
  the `Account` table (`login.java`).
- **Check Balance** — displays the current and savings balances for the account
  (`CheckBalance.java`).
- **Withdraw** — withdraws funds from the savings or current balance, in multiples of 100
  (`Withdraw.java`).
- **Deposit** — deposits funds into the savings or current balance, in multiples of 100
  (`Deposit.java`).
- **Transfer Money** — transfers funds from the logged-in account to another account
  number (`Transfer.java`).
- **Change PIN** — updates the account PIN after verifying the old PIN
  (`ChangePin.java`).
- **Mini Statement** — shows recent transactions (last month) in a table
  (`Statement.java`).
- **Order Cheque Book** — places a cheque book order, displaying the delivery address
  pulled from the customer record (`OrderSlip.java`).
- **Exit** — closes the session.

The main menu wiring for these operations lives in `Menu.java`, and `Atm.java` is the
program entry point.

## Tech Stack

- **Language:** Java (targeting Java SE 1.8, per the project's Eclipse classpath)
- **GUI:** Java Swing / AWT
- **Database:** MySQL
- **Database access:** JDBC using the MySQL Connector/J driver
  (`com.mysql.jdbc.Driver`)
- **IDE:** Eclipse (project includes `.project` / `.classpath`)

## Database Schema

The schema is defined in `ATM Simulator/Database_schema.txt` and consists of four tables:

- **Customer** — `customerId`, `customerName`, `residence`, `street`, `city`, `state`,
  `contact`
- **Account** — `accountNumber`, `customerId`, `pin`, `savingBalance`, `currentBalance`
- **Transaction** — `transactionId`, `accountNumber`, `transactionDateTime`,
  `transactionType`, `accountType`, `receiver`, `transactionAmount`, `sender`
- **OrderChequeBook** — `accountNumber`, `orderDateTime`

The database is expected to be named `ATM`.

## Project Structure

```
ATM-Simulator/
├── README.md
└── ATM Simulator/
    ├── src/
    │   ├── Atm.java          # Application entry point (main)
    │   ├── login.java        # Login window and authentication
    │   ├── Menu.java         # Main operations menu
    │   ├── CheckBalance.java # Display balances
    │   ├── Withdraw.java     # Withdraw funds
    │   ├── Deposit.java      # Deposit funds
    │   ├── Transfer.java     # Transfer funds between accounts
    │   ├── ChangePin.java    # Change account PIN
    │   ├── Statement.java    # Mini statement of recent transactions
    │   ├── OrderSlip.java    # Order a cheque book
    │   └── ATMImage.jpg      # Background image for the UI
    ├── Database_schema.txt   # SQL table definitions
    ├── Sql Schema.odt        # Schema documentation (OpenDocument)
    ├── .project              # Eclipse project metadata
    └── .classpath            # Eclipse classpath
```

## Prerequisites

- Java Development Kit (JDK) 8 or later
- A running MySQL server
- MySQL Connector/J (JDBC driver) JAR on the classpath

## Database Setup

1. Create a database named `ATM`:

   ```sql
   CREATE DATABASE ATM;
   USE ATM;
   ```

2. Create the tables using the definitions in
   `ATM Simulator/Database_schema.txt`.

3. Insert at least one `Customer` and a matching `Account` row so you have credentials
   to log in with.

> **Note on credentials:** The source connects to MySQL using
> `jdbc:mysql://localhost:3306/ATM` with the user `root` and a sample password. These are
> hardcoded placeholders for the local course-project setup. Update them in the source to
> match your own MySQL credentials before running. For any non-local use, move credentials
> out of source code (for example, into environment variables or a config file).

## Compile and Run

From the `ATM Simulator` directory, with the MySQL Connector/J JAR available:

```bash
cd "ATM Simulator"

# Compile (output to a bin directory)
javac -d bin src/*.java

# Run, placing the MySQL connector JAR on the classpath
java -cp "bin:/path/to/mysql-connector-java.jar" Atm
```

On Windows, use `;` instead of `:` as the classpath separator:

```bash
java -cp "bin;C:\path\to\mysql-connector-java.jar" Atm
```

The application loads `ATMImage.jpg` from the working directory, so run it from the
directory that contains the image (or adjust the path).

Alternatively, import the project into Eclipse using the included `.project` /
`.classpath`, add the MySQL Connector/J library, and run `Atm.java`.

## Notes

This project was created for educational purposes as a DBMS course project to demonstrate
database-driven application development. It is not intended for production use; the UI uses
fixed pixel coordinates, and credentials are stored in source.
