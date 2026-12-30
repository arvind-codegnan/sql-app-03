# CDG-HYD-DA-026

## SQL Exercises ON modifying the structure of existing tables using the `ALTER TABLE` statement.

This pack contains 10 standalone-table exercises. Each table uses only the following MySQL data types:

- `INT`
- `VARCHAR`
- `DECIMAL`
- `DATE`

No SQL constraints are used.

## Rules

1. Use only the datatypes mentioned above.
2. Do not add any constraints.
3. Do not use `PRIMARY KEY`, `FOREIGN KEY`, `UNIQUE`, `NOT NULL`, `DEFAULT` or `AUTO_INCREMENT`.
4. Do not delete or recreate tables to achieve the required changes. Use `ALTER TABLE`.
5. Execute `DESC table_name` or `DESCRIBE table_name` after every alteration to verify the structure.
6. Assume that the tables already exist with the initial structures provided below.

## Recommended Order for Every Use Case

1. Read the scenario and column requirements.
2. Write and execute the `CREATE TABLE` statement.
3. Inspect the table structure using `DESCRIBE`.
4. Use `SHOW CREATE TABLE` and verify the table definition.
5. Complete the single-row INSERT exercises.
6. Complete the multi-row INSERT exercises.
7. Retrieve the inserted records using `SELECT *`.
8. Complete the UPDATE exercises.
9. Verify the updated records using SELECT statements.
10. Complete the DELETE exercises.
11. Verify the final contents of the table.

---

# Exercise 1: Product Catalogue

### Scenario

An online shopping company maintains product information in a `products` table. The company wants to modify the table structure as its business requirements change.

### Initial table structure

| Column Name | Datatype |
|---|---|
| product_id | INT |
| product_name | VARCHAR(100) |
| description | VARCHAR(500) |
| category | VARCHAR(50) |
| sub_category | VARCHAR(50) |
| price | DECIMAL(10,2) |
| quantity | INT |
| manufacture_date | DATE |

### Tasks

1. Rename the column `product_name` to `name`.
2. Increase the size of the `name` column to `VARCHAR(150)`.
3. Change the datatype of `description` to `VARCHAR(1000)`.
4. Rename the column `quantity` to `stock_quantity`.
5. Add a new column `brand` with datatype `VARCHAR(50)`.
6. Add a column `discount_percentage` with datatype `DECIMAL(5,2)` at the beginning of the table.
7. Add a column `weight` with datatype `DECIMAL(8,2)` immediately after the `price` column.
8. Drop the column `manufacture_date`.
9. Change the datatype of `price` to `DECIMAL(12,2)`.
10. Display the final table structure.

---

# Exercise 2: Employee Information

### Scenario

An organisation maintains employee details in an `employees` table. The HR department wants to introduce additional employee information and modify existing column definitions.

### Initial table structure

| Column Name | Datatype |
|---|---|
| employee_id | INT |
| first_name | VARCHAR(50) |
| last_name | VARCHAR(50) |
| email | VARCHAR(100) |
| phone | VARCHAR(15) |
| department | VARCHAR(50) |
| designation | VARCHAR(50) |
| salary | DECIMAL(10,2) |
| joining_date | DATE |

### Tasks

1. Rename `employee_id` to `emp_id`.
2. Rename `first_name` to `employee_first_name`.
3. Increase the size of `employee_first_name` to `VARCHAR(100)`.
4. Change the datatype of `phone` to `VARCHAR(20)`.
5. Add a column `gender` with datatype `VARCHAR(10)`.
6. Add a column `date_of_birth` with datatype `DATE` immediately after `last_name`.
7. Add a column `city` with datatype `VARCHAR(50)` at the beginning of the table.
8. Add a column `bonus` with datatype `DECIMAL(10,2)` immediately after `salary`.
9. Drop the column `designation`.
10. Rename the column `joining_date` to `date_of_joining`.
11. Display the final table structure.

---

# Exercise 3: Student Marks Register

### Scenario

An educational institution maintains student marks in a `student_marks` table. The institution wants to store additional academic information.

### Initial table structure

| Column Name | Datatype |
|---|---|
| student_id | INT |
| student_name | VARCHAR(100) |
| course_name | VARCHAR(100) |
| subject_name | VARCHAR(100) |
| marks | DECIMAL(5,2) |
| total_marks | DECIMAL(5,2) |
| percentage | DECIMAL(5,2) |
| exam_date | DATE |

### Tasks

1. Rename `student_id` to `roll_number`.
2. Rename `student_name` to `name`.
3. Increase the size of `name` to `VARCHAR(150)`.
4. Change the datatype of `course_name` to `VARCHAR(150)`.
5. Add a column `batch_number` with datatype `INT`.
6. Add a column `college_name` with datatype `VARCHAR(150)` at the beginning of the table.
7. Add a column `grade` with datatype `VARCHAR(5)` immediately after `percentage`.
8. Add a column `result_status` with datatype `VARCHAR(20)` immediately after `grade`.
9. Drop the column `total_marks`.
10. Rename `exam_date` to `date_of_examination`.
11. Display the final table structure.

---

# Exercise 4: Bank Account Register

### Scenario

A bank maintains customer account information in a `bank_accounts` table. The bank wants to modify the structure to capture additional account details.

### Initial table structure

| Column Name | Datatype |
|---|---|
| account_id | INT |
| customer_name | VARCHAR(100) |
| account_number | VARCHAR(30) |
| account_type | VARCHAR(30) |
| branch_name | VARCHAR(100) |
| balance | DECIMAL(12,2) |
| opening_date | DATE |

### Tasks

1. Rename `account_id` to `id`.
2. Rename `customer_name` to `account_holder_name`.
3. Increase the size of `account_holder_name` to `VARCHAR(150)`.
4. Change the datatype of `account_number` to `VARCHAR(40)`.
5. Add a column `ifsc_code` with datatype `VARCHAR(20)`.
6. Add a column `customer_phone` with datatype `VARCHAR(15)` immediately after `account_holder_name`.
7. Add a column `customer_email` with datatype `VARCHAR(100)` at the beginning of the table.
8. Add a column `minimum_balance` with datatype `DECIMAL(10,2)` immediately after `balance`.
9. Drop the column `branch_name`.
10. Rename `opening_date` to `account_opening_date`.
11. Display the final table structure.

---

# Exercise 5: Real Estate Property Register

### Scenario

A real estate company maintains property details in a `properties` table. The company wants to add new property attributes and modify existing columns.

### Initial table structure

| Column Name | Datatype |
|---|---|
| property_id | INT |
| property_name | VARCHAR(100) |
| property_type | VARCHAR(50) |
| location | VARCHAR(100) |
| city | VARCHAR(50) |
| area | DECIMAL(10,2) |
| price | DECIMAL(12,2) |
| listed_date | DATE |

### Tasks

1. Rename `property_id` to `id`.
2. Rename `property_name` to `name`.
3. Increase the size of `name` to `VARCHAR(150)`.
4. Change the datatype of `location` to `VARCHAR(150)`.
5. Add a column `owner_name` with datatype `VARCHAR(100)`.
6. Add a column `owner_contact` with datatype `VARCHAR(15)` immediately after `owner_name`.
7. Add a column `property_status` with datatype `VARCHAR(30)` at the beginning of the table.
8. Add a column `bedrooms` with datatype `INT` immediately after `property_type`.
9. Add a column `bathrooms` with datatype `INT` immediately after `bedrooms`.
10. Drop the column `listed_date`.
11. Change the datatype of `price` to `DECIMAL(15,2)`.
12. Display the final table structure.

---

# Exercise 6: Hotel Reservation Register

### Scenario

A hotel maintains guest reservation information in a `hotel_reservations` table. The management wants to update the table structure to accommodate additional booking details.

### Initial table structure

| Column Name | Datatype |
|---|---|
| reservation_id | INT |
| guest_name | VARCHAR(100) |
| phone | VARCHAR(15) |
| room_number | INT |
| room_type | VARCHAR(50) |
| check_in_date | DATE |
| check_out_date | DATE |
| total_amount | DECIMAL(10,2) |

### Tasks

1. Rename `reservation_id` to `booking_id`.
2. Rename `guest_name` to `customer_name`.
3. Increase the size of `customer_name` to `VARCHAR(150)`.
4. Change the datatype of `phone` to `VARCHAR(20)`.
5. Add a column `number_of_guests` with datatype `INT`.
6. Add a column `email` with datatype `VARCHAR(100)` immediately after `customer_name`.
7. Add a column `booking_date` with datatype `DATE` at the beginning of the table.
8. Add a column `advance_amount` with datatype `DECIMAL(10,2)` immediately after `total_amount`.
9. Add a column `payment_status` with datatype `VARCHAR(30)` immediately after `advance_amount`.
10. Drop the column `room_number`.
11. Rename `check_in_date` to `arrival_date`.
12. Display the final table structure.

---

# Exercise 7: Vehicle Sales Register

### Scenario

An automobile dealership maintains vehicle sales information in a `vehicle_sales` table. The dealership wants to introduce additional vehicle and customer information.

### Initial table structure

| Column Name | Datatype |
|---|---|
| sale_id | INT |
| vehicle_name | VARCHAR(100) |
| brand | VARCHAR(50) |
| model | VARCHAR(50) |
| fuel_type | VARCHAR(30) |
| customer_name | VARCHAR(100) |
| sale_price | DECIMAL(12,2) |
| sale_date | DATE |

### Tasks

1. Rename `sale_id` to `vehicle_sale_id`.
2. Rename `vehicle_name` to `name`.
3. Increase the size of `name` to `VARCHAR(150)`.
4. Change the datatype of `fuel_type` to `VARCHAR(50)`.
5. Add a column `registration_number` with datatype `VARCHAR(30)`.
6. Add a column `customer_phone` with datatype `VARCHAR(15)` immediately after `customer_name`.
7. Add a column `vehicle_type` with datatype `VARCHAR(50)` at the beginning of the table.
8. Add a column `manufacturing_year` with datatype `INT` immediately after `model`.
9. Add a column `discount` with datatype `DECIMAL(10,2)` immediately after `sale_price`.
10. Drop the column `brand`.
11. Rename `sale_date` to `date_of_sale`.
12. Display the final table structure.

---

# Exercise 8: Medical Appointment Register

### Scenario

A hospital maintains patient appointment information in a `medical_appointments` table. The hospital wants to improve the table structure to capture more patient and appointment details.

### Initial table structure

| Column Name | Datatype |
|---|---|
| appointment_id | INT |
| patient_name | VARCHAR(100) |
| doctor_name | VARCHAR(100) |
| department | VARCHAR(50) |
| appointment_date | DATE |
| appointment_fee | DECIMAL(8,2) |
| patient_age | INT |

### Tasks

1. Rename `appointment_id` to `id`.
2. Rename `patient_name` to `name`.
3. Increase the size of `name` to `VARCHAR(150)`.
4. Change the datatype of `department` to `VARCHAR(100)`.
5. Add a column `patient_phone` with datatype `VARCHAR(15)`.
6. Add a column `patient_email` with datatype `VARCHAR(100)` immediately after `name`.
7. Add a column `hospital_name` with datatype `VARCHAR(150)` at the beginning of the table.
8. Add a column `doctor_specialization` with datatype `VARCHAR(100)` immediately after `doctor_name`.
9. Add a column `appointment_status` with datatype `VARCHAR(30)` immediately after `appointment_date`.
10. Drop the column `patient_age`.
11. Change the datatype of `appointment_fee` to `DECIMAL(10,2)`.
12. Display the final table structure.

---

# Exercise 9: Training Course Fee Register

### Scenario

A training institute maintains information about its courses in a `training_courses` table. The institute wants to modify the table to include additional course and trainer details.

### Initial table structure

| Column Name | Datatype |
|---|---|
| course_id | INT |
| course_name | VARCHAR(100) |
| category | VARCHAR(50) |
| duration | INT |
| course_fee | DECIMAL(10,2) |
| start_date | DATE |
| end_date | DATE |

### Tasks

1. Rename `course_id` to `id`.
2. Rename `course_name` to `name`.
3. Increase the size of `name` to `VARCHAR(150)`.
4. Change the datatype of `category` to `VARCHAR(100)`.
5. Add a column `trainer_name` with datatype `VARCHAR(100)`.
6. Add a column `trainer_email` with datatype `VARCHAR(100)` immediately after `trainer_name`.
7. Add a column `institute_name` with datatype `VARCHAR(150)` at the beginning of the table.
8. Add a column `number_of_students` with datatype `INT` immediately after `duration`.
9. Add a column `discount` with datatype `DECIMAL(8,2)` immediately after `course_fee`.
10. Drop the column `end_date`.
11. Rename `start_date` to `course_start_date`.
12. Display the final table structure.

---

# Exercise 10: Online Order Register

### Scenario

An e-commerce company maintains order information in an `orders` table. The company wants to modify the table structure to capture additional order and delivery information.

### Initial table structure

| Column Name | Datatype |
|---|---|
| order_id | INT |
| customer_name | VARCHAR(100) |
| product_name | VARCHAR(100) |
| quantity | INT |
| unit_price | DECIMAL(10,2) |
| total_amount | DECIMAL(12,2) |
| order_date | DATE |

### Tasks

1. Rename `order_id` to `id`.
2. Rename `customer_name` to `buyer_name`.
3. Increase the size of `buyer_name` to `VARCHAR(150)`.
4. Change the datatype of `product_name` to `VARCHAR(150)`.
5. Add a column `customer_email` with datatype `VARCHAR(100)`.
6. Add a column `delivery_address` with datatype `VARCHAR(250)` immediately after `buyer_name`.
7. Add a column `order_status` with datatype `VARCHAR(30)` at the beginning of the table.
8. Add a column `discount_amount` with datatype `DECIMAL(10,2)` immediately after `total_amount`.
9. Add a column `delivery_date` with datatype `DATE` immediately after `order_date`.
10. Drop the column `unit_price`.
11. Rename `order_date` to `date_of_order`.
12. Display the final table structure.

---

# Submission Checklist

For every exercise, verify:

1. The SQL statement used for each alteration.
2. The output of `DESC table_name` before alterations.
3. The output of `DESC table_name` after alterations.
4. The final table structure.

---

# Submission
1. Create a file and save all the SQL commands in it:
`your-name-sql-app-03-solution.sql`

2. Upload the file to the sql-app-01-solutions folder in the shared Google Drive:
`CDG-HYD-DA-026 -> Classroom Assignments -> sql-app-03-solutions`

---

# Softwares
1. MySQL Database Server 9.7
2. MySQL Workbench 8.0
