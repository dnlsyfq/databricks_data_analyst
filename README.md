
```
SHOW CATALOGS;

SELECT current_catalog(), current_schema()

SHOW SCHEMAS;

SHOW SCHEMAS IN dbacademy; // catalogue

SHOW TABLES;

values(DA.schema_name)


USE CATALOG dbacademy;
-- USE SCHEMA IDENTIFIER(DA.schema_name);
USE SCHEMA labuser12081645_1761657713;

SELECT current_catalog(), current_schema()

SHOW VOLUMES;

LIST '/Volumes/dbacademy/labuser12081645_1761657713/backup'
```


### Create Table from CSV FROM Volume

```


SELECT *
FROM csv.`/Volumes/dbacademy/labuser12081645_1761657713/backup`

CREATE OR REPLACE TABLE au_products AS
SELECT *
FROM read_files(
  '/Volumes/dbacademy/' || DA.schema_name || '/backup/au_products.csv',
  format => 'csv',
  header => true
);

CREATE OR REPLACE TABLE au_products_with_schema AS
SELECT *
FROM read_files(
  '/Volumes/dbacademy/' || DA.schema_name || '/backup/au_products.csv',
  format => 'csv',
  header => true,
  schema => '
    productid STRING,
    productname STRING,
    listprice DOUBLE
  '
);

SELECT *
FROM au_products_with_schema;
```

```
DROP TABLE IF EXISTS au_products_copy_into;


-- Create an empty table
-- You can define the schema of the table if you desire
CREATE TABLE au_products_copy_into(
  productid STRING,
  productname STRING,
  listprice DOUBLE
);


-- Copy the files into the table and merge the schema
COPY INTO au_products_copy_into
FROM 'REPLACE WITH THE PATH TO YOUR backup VOLUME'     -- TO DO: Add your path to the backup volume here
FILEFORMAT = CSV
FORMAT_OPTIONS ('header'='true', 'inferSchema'='true');
```


```
DROP TABLE IF EXISTS au_products_copy_into;


-- Create an empty table
-- You can define the schema of the table if you desire
CREATE TABLE au_products_copy_into(
  productid STRING,
  productname STRING,
  listprice DOUBLE
);


-- Copy the files into the table and merge the schema
COPY INTO au_products_copy_into
FROM '/Volumes/dbacademy/labuser12081645_1761657713/backup'     -- TO DO: Add your path to the backup volume here
FILEFORMAT = CSV
FORMAT_OPTIONS ('header'='true', 'inferSchema'='true');

```


```
-- Use our catalog and schema
USE CATALOG dbacademy;
USE SCHEMA labuser12081645_1761657713;

-- Drop the tables if they exist to start from the beginning
DROP TABLE IF EXISTS emp_bronze_raw;
DROP TABLE IF EXISTS emp_silver_streaming;

-- Create the employees table
CREATE TABLE emp_bronze_raw (
    EmployeeID INT,
    FirstName VARCHAR(20),
    Department VARCHAR(20)
);

-- Insert 5 rows of sample data
INSERT INTO emp_bronze_raw (EmployeeID, FirstName, Department)
VALUES
(1, 'John', 'Marketing'),
(2, 'Raul', 'HR'),
(3, 'Michael', 'IT'),
(4, 'Panagiotis', 'Finance'),
(5, 'Aniket', 'Operations');
```


```

CREATE OR REFRESH STREAMING TABLE emp_silver_streaming 
SCHEDULE EVERY 1 HOUR     -- Scheduling the refresh is optional
SELECT 
  *, 
  current_timestamp() AS IngestDateTime
FROM STREAM emp_bronze_raw;
```

```
DESCRIBE HISTORY emp_silver_streaming;
```
