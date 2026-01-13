# Vehicle Rental System - SQL Queries

## Project Overview

This project contains a collection of SQL queries designed for a **Vehicle Rental System** database. The system manages users, vehicles, and booking operations for a rental service that handles multiple vehicle types including cars, bikes, and trucks.

The queries demonstrate various SQL concepts including JOINs, subqueries, filtering, aggregation, and grouping operations to retrieve and analyze rental business data.

**Author:** AFIF AHMED  
**Date:** January 2026

---

## Database Schema

The project uses three main tables:

### 1. **Users Table**
Stores customer and admin information.

| Column   | Type                        | Description                    |
|----------|-----------------------------|--------------------------------|
| user_id  | INT (Primary Key)           | Unique user identifier         |
| name     | VARCHAR(100)                | User's full name               |
| email    | VARCHAR(100) UNIQUE         | User's email address           |
| password | VARCHAR(255)                | Encrypted password             |
| phone    | VARCHAR(20)                 | Contact phone number           |
| role     | ENUM('Admin', 'Customer')   | User role/permission level     |

### 2. **Vehicles Table**
Contains information about all rental vehicles.

| Column              | Type                                        | Description                      |
|---------------------|---------------------------------------------|----------------------------------|
| vehicle_id          | INT (Primary Key)                           | Unique vehicle identifier        |
| name                | VARCHAR(100)                                | Vehicle name/model               |
| type                | VARCHAR(50)                                 | Vehicle type (car, bike, truck)  |
| model               | VARCHAR(50)                                 | Year or model variant            |
| registration_number | VARCHAR(50) UNIQUE                          | License plate number             |
| rental_price        | DECIMAL(10,2)                               | Daily rental rate                |
| status              | ENUM('available', 'rented', 'maintenance')  | Current vehicle status           |

### 3. **Bookings Table**
Tracks all vehicle rental bookings.

| Column      | Type                                                  | Description                    |
|-------------|-------------------------------------------------------|--------------------------------|
| booking_id  | INT (Primary Key)                                     | Unique booking identifier      |
| user_id     | INT (Foreign Key → Users)                             | Customer who made the booking  |
| vehicle_id  | INT (Foreign Key → Vehicles)                          | Vehicle being rented           |
| start_date  | DATE                                                  | Rental start date              |
| end_date    | DATE                                                  | Rental end date                |
| status      | ENUM('pending', 'confirmed', 'completed', 'cancelled')| Booking status                 |
| total_cost  | DECIMAL(10,2)                                         | Total rental cost              |

---

## SQL Queries and Solutions

### **Query 1: INNER JOIN - Retrieve Booking Information**

**Objective:** Fetch complete booking details including customer name and vehicle name.

**SQL Concepts Used:** INNER JOIN, Multiple table relationships

```sql
SELECT 
    b.booking_id,
    u.name AS customer_name,
    v.name AS vehicle_name,
    b.start_date,
    b.end_date,
    b.status
FROM Bookings b
INNER JOIN Users u ON b.user_id = u.user_id
INNER JOIN Vehicles v ON b.vehicle_id = v.vehicle_id
ORDER BY b.booking_id;
```

**Expected Output:**

| booking_id | customer_name | vehicle_name   | start_date  | end_date   | status    |
|------------|---------------|----------------|-------------|------------|-----------|
| 1          | Alice         | Honda Civic    | 2023-10-01  | 2023-10-05 | completed |
| 2          | Alice         | Honda Civic    | 2023-11-01  | 2023-11-03 | completed |
| 3          | Charlie       | Honda Civic    | 2023-12-01  | 2023-12-02 | confirmed |
| 4          | Alice         | Toyota Corolla | 2023-12-10  | 2023-12-12 | pending   |

**Explanation:**
- Joins three tables (Bookings, Users, Vehicles) to create a comprehensive view
- Displays human-readable names instead of ID numbers
- Orders results by booking_id for easy reference

---

### **Query 2: NOT EXISTS - Find Unbooked Vehicles**

**Objective:** Identify all vehicles that have never been rented.

**SQL Concepts Used:** Subquery, NOT EXISTS, Correlated subquery

```sql
SELECT 
    v.vehicle_id,
    v.name,
    v.type,
    v.model,
    v.registration_number,
    v.rental_price,
    v.status
FROM Vehicles v
WHERE NOT EXISTS (
    SELECT 1 
    FROM Bookings b 
    WHERE b.vehicle_id = v.vehicle_id
);
```

**Expected Output:**

| vehicle_id | name       | type  | model | registration_number | rental_price | status      |
|------------|------------|-------|-------|---------------------|--------------|-------------|
| 3          | Yamaha R15 | bike  | 2023  | GHI-789             | 30.00        | available   |
| 4          | Ford F-150 | truck | 2020  | JKL-012             | 100.00       | maintenance |

**Explanation:**
- Uses NOT EXISTS to check for absence of bookings
- Helps identify underutilized inventory
- Useful for business decisions regarding vehicle fleet management

---

### **Query 3: WHERE Clause - Filter Available Vehicles**

**Objective:** Retrieve all available vehicles of type 'car'.

**SQL Concepts Used:** WHERE clause, Multiple conditions with AND

```sql
SELECT 
    vehicle_id,
    name,
    type,
    model,
    registration_number,
    rental_price,
    status
FROM Vehicles
WHERE type = 'car' 
  AND status = 'available';
```

**Expected Output:**

| vehicle_id | name           | type | model | registration_number | rental_price | status    |
|------------|----------------|------|-------|---------------------|--------------|-----------|
| 1          | Toyota Corolla | car  | 2022  | ABC-123             | 50.00        | available |

**Explanation:**
- Filters vehicles by both type and availability status
- Essential for customer-facing search functionality
- Ensures only rentable vehicles are displayed to customers

---

### **Query 4: GROUP BY and HAVING - Popular Vehicles**

**Objective:** Find vehicles with more than 2 bookings to identify popular inventory.

**SQL Concepts Used:** GROUP BY, HAVING, COUNT aggregate function

```sql
SELECT 
    v.name AS vehicle_name,
    COUNT(b.booking_id) AS total_bookings
FROM Vehicles v
INNER JOIN Bookings b ON v.vehicle_id = b.vehicle_id
GROUP BY v.vehicle_id, v.name
HAVING COUNT(b.booking_id) > 2;
```

**Expected Output:**

| vehicle_name | total_bookings |
|--------------|----------------|
| Honda Civic  | 3              |

**Explanation:**
- Groups bookings by vehicle to calculate popularity
- HAVING filters groups after aggregation (COUNT > 2)
- Helps identify high-demand vehicles for business insights
- Can inform purchasing decisions for expanding the fleet

---

## Usage Instructions

1. **Database Setup:**
   - Create a MySQL or compatible SQL database
   - Run the schema creation scripts (included in queries.sql as comments)
   - Insert sample data for testing

2. **Running Queries:**
   - Open queries.sql in your preferred SQL client
   - Execute queries individually or as a batch
   - Verify output against expected results

3. **Testing:**
   - All queries have been tested with sample data
   - Expected outputs are documented in the queries.sql file

---

## Key Features

✅ Well-documented SQL queries with clear comments  
✅ Demonstrates multiple SQL concepts (JOINs, subqueries, aggregation)  
✅ Practical real-world scenarios for a rental business  
✅ Expected outputs included for verification  
✅ Professional code structure with proper formatting  
✅ Follows SQL best practices and naming conventions

---

## Technologies Used

- **SQL**: Structured Query Language (MySQL compatible)
- **Database**: Relational Database Management System (RDBMS)

---

## Business Applications

These queries support various business operations:

- **Customer Service**: Quick lookup of booking details
- **Inventory Management**: Track vehicle utilization and identify unused inventory
- **Marketing**: Identify popular vehicles to optimize fleet composition
- **Operations**: Filter available vehicles for customer inquiries

---

## Future Enhancements

Potential additions to this project:

- Payment tracking and revenue reporting queries
- Customer loyalty analysis (repeat customers)
- Vehicle maintenance scheduling queries
- Date range availability checks
- Average rental duration analysis

---

## Contact

**Author:** AFIF AHMED  
**Project:** Vehicle Rental System SQL Queries  
**Version:** 1.0  
**Last Updated:** January 2026

---

## License

This project is created for educational and demonstration purposes.
