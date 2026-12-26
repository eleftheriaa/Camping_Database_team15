# Camping Management Database

A desktop application for managing an organized campsite, supporting camper registration, reservation management, payment tracking, and campsite usage statistics.

## Overview

The application provides a system for managing the main operations of a campsite. It allows receptionists to register campers, handle bookings and payments, and access statistical information about campsite usage.

## Technologies

- **Python** – Application development.
- **Tkinter** – Graphical user interface (GUI).
- **SQLite** – Relational database for storing and managing campsite data.
- **SQL** – Queries for CRUD operations and statistical analysis.
- **tkcalendar** – Date selection in the graphical interface.

## Database

The database is designed using a relational schema implemented in SQLite. SQL queries are used to manage camper records, reservations, and payments, as well as retrieve statistical data about campsite operations.

The `connection.py` file contains the database connection logic and SQL queries used by the application, including those for generating statistics.

## Installation & Setup

1. Clone or download this repository.
2. Install the required dependency:

   ```bash
   pip install tkcalendar
   ```

3. (Optional) Install [DB Browser for SQLite](https://sqlitebrowser.org/) to inspect and manage the database.
4. Run the application:

   ```bash
   python camping.py
   ```

## Login

To access the application as a receptionist, use the following login code:

- **Receptionist code:** `01234`

![image](https://github.com/user-attachments/assets/69a264c8-8635-4eb0-8511-a1e1e2cf2c8e)


