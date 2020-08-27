# SQL COMMON DATA TYPES

* INT - WHOLE NUMBERS
* DECIMAL(M,N) - Floating point numbers with a precision of M digits and N of those digits represent the decimals
* VARCHAR(X) - Strings of X Length
* BLOB - Binary Large Objects
* DATE - 'YYYY-MM-DD'
* TIMESTAMP - 'YYYY-MM-DD HH:MM:SS'

# DDL (Data Definition Language)

## CREATE - Creates a table

**CREATE TABLE { TABLE_NAME } ( [ COLUMN_NAME { DATA_TYPE}] )**

`
CREATE TABLE table1 (
  field1 INT,
  field2 VARCHAR(10),
  date_created TIMESTAMP,
  PRIMARY KEY(field1)
);
`

## DESCRIBE - Describes a table

DESCRIBE [ TABLE_NAME ]

## DROP - Delete a table

DROP TABLE [ TABLE_NAME ]

## ALTER - modifies a Table

ALTER TABLE [ TABLE_NAME ] [ FUNCTION ]

`ALTER TABLE table1 ADD field3 DECIMAL (5,2);`

`ALTER TABLE table1 DROP COLUMN field3;`


# DML (Data Manipulation Language)

## INSERT

INSERT INTO { TABLE_NAME } VALUES ([ VALUE_ASSIGNMENTS])

`
INSERT INTO table1  VALUES (1, 'TEST', '2014-02-13');
`


# DQL (Data Query Language)
## Select
SELECT {* / [ FIELD_NAMES ]} FROM [ TABLE_NAMES [ ALIAS ] ] [ WHERE [ CONDITIONS] ]

`
SELECT field1, field2 FROM table1 WHERE field2 = "TEST";
`

# DCL (Data Control Language)

