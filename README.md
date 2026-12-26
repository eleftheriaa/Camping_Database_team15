# Camping Management Database

A Python desktop application for managing an organized campsite, including camper registration, reservation management, payment tracking, and campsite usage statistics.

## 1. Database Design

The database was designed following a structured database development process, starting with a conceptual model and progressing to a relational schema.

### Entity-Relationship Diagram (ERD)

The initial design was represented using an Entity-Relationship Diagram (ERD), identifying the main entities, their attributes, and the relationships between them.

![Entity-Relationship Diagram](docs/ERD.png)

### Relational Schema

The ERD was then translated into a relational schema, defining the database tables, primary keys, foreign keys, and relationships between tables.

![Relational Database Schema](docs/SCHEMA.jpeg)

## 2. Database Implementation

The relational database was implemented using **SQLite**.

SQL queries were developed to support:
- CRUD operations for managing campers, reservations, and payments.
- Relationships between reservations, accommodations, and additional services.
- Statistical queries for analysing campsite usage.

The `connection.py` file contains the database connection logic and SQL queries used by the application, including those for generating statistics.

## 3. Application Development

A desktop application was developed using **Python** and **Tkinter**, providing a graphical interface for interacting with the database.

The application supports:
- Camper registration and information management.
- Reservation management.
- Payment tracking.
- Access to campsite usage statistics.

## Technologies

- **Python** – Application development.
- **Tkinter** – Graphical user interface (GUI).
- **SQLite** – Relational database management.
- **SQL** – Database operations and statistical queries.
- **tkcalendar** – Date selection in the graphical interface.

## Installation & Setup

1. Clone or download this repository.
2. Install the required dependency:

   ```bash
   pip install tkcalendar
   ```

3. (Optional) Install [DB Browser for SQLite](https://sqlitebrowser.org/) to inspect the database.
4. Run the application:

   ```bash
   python camping.py
   ```

## Login

To access the application as a receptionist, use the demonstration login code:

- **Short Demo** 
![Entity-Relationship Diagram](docs/demo.gif)
