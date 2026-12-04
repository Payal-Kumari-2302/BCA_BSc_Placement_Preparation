# 📘 DBMS -- Complete Interview Preparation

**Target Roles:** Entry-Level IT, Technical Support, Service Desk,
Software and Application Support

## ⭐⭐⭐ Priority 1 -- Most Important Questions

### 1. DBMS Fundamentals

**1. ⭐⭐⭐ What is DBMS?**

DBMS stands for Database Management System. It is software used to
create, store, manage, and retrieve data from a database.

**Example:** MySQL, Oracle, MS Access.

**2. ⭐⭐⭐ What is RDBMS?**

RDBMS stands for Relational Database Management System. It stores data
in tables and establishes relationships between tables.

**Example:** MySQL, Oracle, SQL Server.

**3. ⭐⭐⭐ What is the difference between DBMS and RDBMS?**

  -----------------------------------------------------------------------
  DBMS                                RDBMS
  ----------------------------------- -----------------------------------
  Manages databases.                  Manages relational databases.

  Supports different data models.     Uses the relational model.

  Relationships depend on the data    Relationships are established using
  model.                              keys.

  Example: Hierarchical DBMS.         Example: MySQL, Oracle.
  -----------------------------------------------------------------------

**4. ⭐⭐⭐ What is a Database?**

A database is an organized collection of related data that can be easily
accessed, managed, and updated.

**Example:** A college database containing student and teacher records.

**5. ⭐⭐⭐ What are the advantages of DBMS?**

-   Reduces data redundancy.
-   Improves data security.
-   Maintains data consistency.
-   Allows data sharing.
-   Provides backup and recovery.

**6. ⭐⭐⭐ What is Data Redundancy?**

Data redundancy means unnecessary duplication of the same data in
multiple places.

**Example:** Storing the same student's details repeatedly.

**7. ⭐⭐⭐ What is Data Inconsistency?**

Data inconsistency occurs when the same data has different values in
different places.

**Example:** A student's phone number is different in two records.

**8. ⭐⭐⭐ What is Data Abstraction?**

Data abstraction means hiding unnecessary database details and showing
users only the required information.

**9. ⭐⭐⭐ What are the three levels of Data Abstraction?**

1.  **Physical Level:** Describes how data is stored.
2.  **Logical Level:** Describes what data is stored and its
    relationships.
3.  **View Level:** Shows only the required data to users.

**Diagram:**

``` text
       View Level
            |
      Logical Level
            |
      Physical Level
            |
      Database
```

### 2. Keys and Integrity Constraints

**10. ⭐⭐⭐ What is a Key in DBMS?**

A key is an attribute or set of attributes used to identify records
uniquely or establish relationships between tables.

**11. ⭐⭐⭐ What is a Primary Key?**

A primary key uniquely identifies each record in a table. It cannot
contain NULL or duplicate values.

**Example:** Student_ID.

**12. ⭐⭐⭐ What is a Foreign Key?**

A foreign key is an attribute that refers to a key in another table and
establishes a relationship between tables.

**Example:** Department_ID in the Student table refers to Department_ID
in the Department table.

**Diagram:**

``` text
DEPARTMENT
----------------
Department_ID (PK)
Department_Name

        |
        | 1 : Many
        |
        v

STUDENT
----------------
Student_ID (PK)
Student_Name
Department_ID (FK)
```

**13. ⭐⭐⭐ What is a Candidate Key?**

A candidate key is a minimal set of attributes that can uniquely
identify each record in a table.

**Example:** Student_ID and Email, if both are unique.

**14. ⭐⭐⭐ What is a Super Key?**

A super key is a set of one or more attributes that uniquely identifies
a record in a table.

**Example:** Student_ID or Student_ID + Name.

**15. ⭐⭐⭐ What is a Composite Key?**

A composite key is a key formed using two or more attributes to uniquely
identify a record.

**Example:** Student_ID + Course_ID in an Enrollment table.

**16. ⭐⭐⭐ What is Entity Integrity Constraint?**

Entity integrity ensures that a primary key cannot contain NULL values.

**17. ⭐⭐⭐ What is Referential Integrity Constraint?**

Referential integrity ensures that a foreign key refers to an existing
key in the referenced table, or contains NULL if allowed.

### 3. ER Model and Relationships

**18. ⭐⭐⭐ What is an ER Model?**

An Entity-Relationship Model is a conceptual model used to represent
entities, attributes, and relationships in a database.

**19. ⭐⭐⭐ What is an Entity?**

An entity is a real-world object that can be uniquely identified.

**Example:** Student, Employee, Customer.

**20. ⭐⭐⭐ What is an Attribute?**

An attribute is a property or characteristic of an entity.

**Example:** Student_ID, Name, Age.

**21. ⭐⭐⭐ What is a Relationship in DBMS?**

A relationship represents an association between two or more entities.

**Example:** A student enrolls in a course.

**22. ⭐⭐⭐ What are the types of Relationships in DBMS?**

1.  **One-to-One (1:1):** One person has one passport.
2.  **One-to-Many (1:M):** One department has many employees.
3.  **Many-to-One (M:1):** Many employees belong to one department.
4.  **Many-to-Many (M:N):** Many students enroll in many courses.

**Diagram:**

``` text
One-to-One:
Person -------- Passport

One-to-Many:
Department ---- Employee
            |--- Employee
            |--- Employee

Many-to-Many:
Student ------- Course
        \      /
         \    /
          Course
```

### 4. Normalization

**23. ⭐⭐⭐ What is Normalization?**

Normalization is the process of organizing data into tables to reduce
data redundancy and improve data consistency.

**24. ⭐⭐⭐ What are the different Normal Forms?**

-   1NF -- First Normal Form
-   2NF -- Second Normal Form
-   3NF -- Third Normal Form
-   BCNF -- Boyce-Codd Normal Form

**25. ⭐⭐⭐ What is First Normal Form (1NF)?**

A table is in 1NF if every column contains atomic (single) values and
there are no repeating groups.

**Example:** Store each phone number separately instead of multiple
phone numbers in one cell.

**26. ⭐⭐⭐ What is Second Normal Form (2NF)?**

A table is in 2NF if it is in 1NF and has no partial dependency of
non-key attributes on a candidate key.

**27. ⭐⭐⭐ What is Third Normal Form (3NF)?**

A table is in 3NF if it is in 2NF and has no transitive dependency of
non-key attributes on a candidate key.

**28. ⭐⭐⭐ What is BCNF?**

BCNF is a stronger form of 3NF in which every determinant must be a
super key.

### 5. Transaction Management

**29. ⭐⭐⭐ What is a Transaction?**

A transaction is a logical unit of work that performs one or more
database operations.

**Example:** Transferring money from one bank account to another.

**30. ⭐⭐⭐ What are ACID Properties?**

ACID properties ensure reliable database transactions.

-   **Atomicity:** All operations happen or none happen.
-   **Consistency:** The database remains valid before and after a
    transaction.
-   **Isolation:** Transactions do not interfere with each other.
-   **Durability:** Committed changes remain saved.

**31. ⭐⭐⭐ What is Atomicity?**

Atomicity means a transaction is completed entirely or not executed at
all.

**Example:** If money is deducted but not credited, the transaction is
rolled back.

**32. ⭐⭐⭐ What is Consistency?**

Consistency ensures that a transaction takes the database from one valid
state to another valid state.

**33. ⭐⭐⭐ What is Isolation?**

Isolation ensures that concurrent transactions do not interfere with
each other.

**34. ⭐⭐⭐ What is Durability?**

Durability ensures that committed changes remain permanent even after a
system failure.

------------------------------------------------------------------------

## ⭐⭐ Priority 2 -- Important Questions

### 1. DBMS and Database Architecture

**35. ⭐⭐ What is the difference between DBMS and File System?**

  DBMS                          File System
  ----------------------------- --------------------------------
  Stores data in a database.    Stores data in files.
  Reduces data redundancy.      May have more data redundancy.
  Provides database security.   Provides basic file security.
  Supports database recovery.   Has limited recovery features.

**36. ⭐⭐ What is Data Independence?**

Data independence means changing the database schema at one level
without affecting the next higher level.

**Types:** - **Physical Data Independence:** Changes in physical storage
do not affect the logical schema. - **Logical Data Independence:**
Changes in the logical schema do not affect external views.

**37. ⭐⭐ What is Three-Schema Architecture?**

It is a database architecture consisting of three levels: External,
Conceptual, and Internal.

**Diagram:**

``` text
      External Level
             |
     Conceptual Level
             |
       Internal Level
             |
      Physical Storage
```

**38. ⭐⭐ What is Database Schema?**

A schema is the overall logical structure or design of a database.

**Example:** Student table with Student_ID, Name, and Age.

**39. ⭐⭐ What is a Database Instance?**

An instance is the actual data stored in a database at a particular
moment.

**40. ⭐⭐ What is a Data Model?**

A data model defines how data is organized, stored, and related in a
database.

**41. ⭐⭐ What are the Types of Data Models?**

-   Hierarchical Model
-   Network Model
-   Relational Model
-   Entity-Relationship Model
-   Object-Oriented Model

### 2. Entity and Attributes

**42. ⭐⭐ What is a Strong Entity?**

A strong entity has its own primary key and can exist independently.

**Example:** Student.

**43. ⭐⭐ What is a Weak Entity?**

A weak entity cannot be uniquely identified by its own attributes and
depends on a strong entity.

**Example:** Dependent of an Employee.

**44. ⭐⭐ What are the Types of Attributes in DBMS?**

-   **Simple:** Cannot be divided further. Example: Age.
-   **Composite:** Can be divided into smaller parts. Example: Full
    Name.
-   **Single-Valued:** Has one value. Example: Date of Birth.
-   **Multi-Valued:** Has multiple values. Example: Phone Numbers.
-   **Derived:** Calculated from another attribute. Example: Age.
-   **Key Attribute:** Uniquely identifies an entity. Example:
    Student_ID.

**45. ⭐⭐ What is a Composite Attribute?**

A composite attribute can be divided into smaller attributes.

**Example:** Address can be divided into City, State, and PIN Code.

**46. ⭐⭐ What is a Multivalued Attribute?**

A multivalued attribute can have multiple values for one entity.

**Example:** A person can have multiple phone numbers.

**47. ⭐⭐ What is a Derived Attribute?**

A derived attribute is calculated from another attribute.

**Example:** Age is calculated from Date of Birth.

### 3. Keys and Constraints

**48. ⭐⭐ What is an Alternate Key?**

An alternate key is a candidate key that is not selected as the primary
key.

**Example:** If Student_ID is the primary key, Email can be an alternate
key.

**49. ⭐⭐ What is a Unique Key?**

A unique key ensures that values in a column or combination of columns
are unique.

**Example:** Email in a Student table.

**50. ⭐⭐ What is a Natural Key?**

A natural key is an attribute with real-world meaning that can uniquely
identify a record.

**Example:** Passport Number.

**51. ⭐⭐ What is a Surrogate Key?**

A surrogate key is an artificially generated key used to uniquely
identify records.

**Example:** Auto-generated Student_ID.

**52. ⭐⭐ What is a Database Constraint?**

A database constraint is a rule applied to data to maintain accuracy and
integrity.

**Example:** PRIMARY KEY, FOREIGN KEY, NOT NULL, UNIQUE.

### 4. ER Model

**53. ⭐⭐ What are the Symbols used in an ER Diagram?**

  Symbol                 Meaning
  ---------------------- --------------------------
  Rectangle              Entity
  Double Rectangle       Weak Entity
  Oval                   Attribute
  Double Oval            Multivalued Attribute
  Dashed Oval            Derived Attribute
  Underlined Attribute   Key Attribute
  Diamond                Relationship
  Double Diamond         Identifying Relationship

**54. ⭐⭐ What is Cardinality in DBMS?**

Cardinality defines the number of entities that can participate in a
relationship.

**Example:** One department can have many employees (1:M).

**55. ⭐⭐ What is Participation Constraint?**

Participation constraint defines whether all or only some entities must
participate in a relationship.

-   **Total Participation:** Every entity must participate.
-   **Partial Participation:** Participation is optional for some
    entities.

**56. ⭐⭐ What is the Degree of Relationship?**

The degree of a relationship is the number of entity types participating
in it.

-   Unary
-   Binary
-   Ternary

**57. ⭐⭐ What is Generalization?**

Generalization is a bottom-up process of combining similar lower-level
entities into a higher-level entity.

**Example:** Car and Bike are generalized into Vehicle.

**58. ⭐⭐ What is Specialization?**

Specialization is a top-down process of dividing a higher-level entity
into lower-level entities.

**Example:** Employee is divided into Manager and Developer.

### 5. Relational Model

**59. ⭐⭐ What is the Relational Model?**

The relational model organizes data into tables consisting of rows and
columns.

**60. ⭐⭐ What is a Relation?**

A relation is a table in a relational database.

**61. ⭐⭐ What is a Tuple?**

A tuple is a single row or record in a table.

**62. ⭐⭐ What is an Attribute in the Relational Model?**

An attribute is a column in a relational table.

**63. ⭐⭐ What is a Domain?**

A domain is the set of valid values that an attribute can contain.

**Example:** Age can contain integer values within a defined range.

**64. ⭐⭐ What is Degree and Cardinality of a Relation?**

-   **Degree:** Number of columns in a table.
-   **Cardinality:** Number of rows in a table.

**65. ⭐⭐ What is the Difference Between Primary Key and Foreign Key?**

  -----------------------------------------------------------------------
  Primary Key                         Foreign Key
  ----------------------------------- -----------------------------------
  Uniquely identifies records.        Establishes a relationship between
                                      tables.

  Cannot contain NULL.                Can contain NULL if allowed.

  Does not allow duplicate values.    Can contain duplicate values.

  One primary key constraint per      A table can have multiple foreign
  table.                              keys.
  -----------------------------------------------------------------------

### 6. Normalization

**66. ⭐⭐ What is Functional Dependency?**

Functional dependency is a relationship where one attribute determines
another attribute.

**Example:** Student_ID → Student_Name.

**67. ⭐⭐ What is Partial Dependency?**

Partial dependency occurs when a non-key attribute depends on only part
of a composite candidate key.

**68. ⭐⭐ What is Transitive Dependency?**

Transitive dependency occurs when a non-key attribute depends on another
non-key attribute through a key.

**Example:**

``` text
Student_ID → Dept_ID
Dept_ID → Dept_Name

Therefore:
Student_ID → Dept_Name
```

**69. ⭐⭐ What are Anomalies in DBMS?**

Anomalies are problems caused by data redundancy in a database.

Types: - **Insertion Anomaly:** Difficulty inserting data. - **Update
Anomaly:** Same data must be updated in multiple places. - **Deletion
Anomaly:** Deleting one record may remove useful information.

### 7. Transaction Management

**70. ⭐⭐ What are the States of a Transaction?**

-   Active
-   Partially Committed
-   Committed
-   Failed
-   Aborted
-   Terminated

**Diagram:**

``` text
Active
  |
Partially Committed
  |
Committed
  |
Terminated

Active
  |
Failed
  |
Aborted
  |
Terminated
```

**71. ⭐⭐ What is Commit?**

Commit permanently saves all successful changes made by a transaction.

**72. ⭐⭐ What is Rollback?**

Rollback cancels the changes made by an uncommitted transaction.

**73. ⭐⭐ What is Concurrency Control?**

Concurrency control manages simultaneous transactions to maintain
database consistency.

**74. ⭐⭐ What is Serializability?**

Serializability ensures that the result of concurrent transactions is
equivalent to some serial execution of those transactions.

------------------------------------------------------------------------

## ⭐ Priority 3 -- Additional Questions

### 1. Keys and ER Model

**75. ⭐ What is a Prime Attribute?**

A prime attribute is an attribute that is part of at least one candidate
key.

**76. ⭐ What is a Non-Prime Attribute?**

A non-prime attribute is an attribute that is not part of any candidate
key.

**77. ⭐ What is a Recursive Relationship?**

A recursive relationship occurs when an entity is related to itself.

**Example:** An employee manages another employee.

**78. ⭐ What is Aggregation in DBMS?**

Aggregation is an abstraction concept in which a relationship is treated
as a higher-level entity.

### 2. Normalization

**79. ⭐ What is Denormalization?**

Denormalization is the process of combining tables or adding redundant
data to improve read performance.

**80. ⭐ What is the Difference Between Normalization and
Denormalization?**

  Normalization                       Denormalization
  ----------------------------------- -------------------------------
  Reduces data redundancy.            May introduce redundancy.
  Improves data consistency.          Can improve read performance.
  Divides data into related tables.   Combines data where useful.

### 3. Transaction Management and Recovery

**81. ⭐ What is a Deadlock?**

A deadlock occurs when two or more transactions wait indefinitely for
resources held by each other.

**Example:** Transaction A waits for a resource held by B, while B waits
for a resource held by A.

**82. ⭐ What is Database Recovery?**

Database recovery is the process of restoring a database to a consistent
state after a failure.

### 4. Advanced DBMS Concepts

**83. ⭐ What is Indexing?**

Indexing is a technique used to speed up data retrieval from a database.

**Example:** An index helps find a student's record quickly using
Student_ID.

**84. ⭐ What is Hashing?**

Hashing is a technique that uses a hash function to convert a search key
into a location or bucket.

**Example:** Finding a record using its Student_ID through a hash
function.

**85. ⭐ What is Database Security?**

Database security means protecting database information from
unauthorized access, modification, or deletion.

**86. ⭐ What is Database Integrity?**

Database integrity means maintaining the accuracy, correctness, and
consistency of data.

**87. ⭐ What is a Distributed Database?**

A distributed database stores data across multiple connected locations
but appears as a single database to users.

**88. ⭐ What is a Centralized Database?**

A centralized database stores and manages data at a single central
location.

**89. ⭐ What is a Data Warehouse?**

A data warehouse is a centralized repository used to store historical
and integrated data for reporting and analysis.

**90. ⭐ What is Metadata?**

Metadata is data about data. It describes the structure and properties
of stored data.

**Example:** Table name, column name, and data type.

**91. ⭐ What is a Database Administrator (DBA)?**

A DBA is a person responsible for managing, maintaining, and securing
databases.

**92. ⭐ What are the Responsibilities of a DBA?**

-   Database installation and configuration.
-   Backup and recovery.
-   Database security.
-   Performance monitoring.
-   User access management.

------------------------------------------------------------------------

## 🎯 Final Preparation Strategy

  -----------------------------------------------------------------------
  Priority                            Preparation
  ----------------------------------- -----------------------------------
  ⭐⭐⭐ Priority 1                   Learn definitions, differences,
                                      examples, and diagrams thoroughly.

  ⭐⭐ Priority 2                     Understand concepts and practise
                                      explaining them with examples.

  ⭐ Priority 3                       Revise definitions and understand
                                      the basic concepts.
  -----------------------------------------------------------------------

**Total: 92 Questions**
