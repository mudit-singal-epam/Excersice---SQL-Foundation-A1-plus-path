# Exercise - SQL Foundation A1+ Path

This repository contains the dataset and resources used for the **SQL Foundation A1+** path exercises.

## Contents
- **[`postgres_data_file/dvdrental`](file:///home/mudit_singal/Documents/Excersice%20-%20SQL%20Foundation%20A1%2B%20path/postgres_data_file/dvdrental)**: The standard PostgreSQL `dvdrental` sample database backup file (in custom tar format).

## Restoring the Database
To restore the sample database in your PostgreSQL instance:

1. Create a new database named `dvdrental` in PostgreSQL:
   ```sql
   CREATE DATABASE dvdrental;
   ```
2. Restore the database from the command line using `pg_restore`:
   ```bash
   pg_restore -U postgres -d dvdrental postgres_data_file/dvdrental
   ```
   *(Replace `postgres` with your username if it is different).*
