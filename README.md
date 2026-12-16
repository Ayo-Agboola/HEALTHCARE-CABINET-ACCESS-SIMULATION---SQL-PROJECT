🏥 Medication Cabinet Access Control System

SQL | Relational Data Modelling | Business Rules | Access Control | Data Auditing

## 🗺 Entity Relationship Diagram (ERD)

The ERD illustrates the relational data model, showing
the four core entities, their attributes, primary and
foreign keys, and relationships.

![Medication Cabinet Access Control ERD](medication-cabinet-access-control-erd.png)

📌 Project Overview

This project demonstrates how relational data modelling and SQL can be used to design a structured system for managing and auditing access to restricted medication cabinets in a hospital environment.

The project is based on a real-world operational problem: ensuring that access to sensitive medication cabinets is restricted to authorised personnel while maintaining accountability and traceability of every access attempt.

The project focuses on translating operational requirements into a relational data model. It identifies the key entities, defines their attributes, establishes relationships, and implements business rules that determine how different personnel can access restricted cabinets.

The resulting SQL database provides a structured approach to managing personnel information, access requirements, eligibility checks and access audit records.

🎯 Project Objectives

The project was designed to:

- Translate a real-world access control problem into a structured relational data model.
- Identify and define the entities, attributes and relationships required to represent the system.
- Establish primary and foreign keys to maintain referential integrity.
- Implement access control rules using SQL conditions and logical expressions.
- Record and monitor access attempts for accountability and auditing.
- Demonstrate how structured data can support operational compliance and decision-making.

🧩 Data Modelling Approach

The data model was developed around the operational requirements of the hospital environment.

The modelling process involved identifying the major entities within the system, determining the information each entity needed to store, and defining how the entities relate to one another.

The model consists of four primary entities:

1. Roles

Represents the different professional roles within the hospital and their associated access levels.

Attributes:

- role_id (Primary Key)
- role_name
- access_level

2. Personnel

Stores information about hospital personnel and links each individual to their designated professional role.

Attributes:

- person_id (Primary Key)
- first_name
- last_name
- role_id (Foreign Key)

3. Cabinets

Represents the medication cabinets and their respective access requirements.

Attributes:

- cabinet_id (Primary Key)
- cabinet_name
- required_access_level

4. Cabinet Log

Maintains records of access attempts, including the personnel involved, the cabinet targeted, the time of access and the outcome.

Attributes:

- log_id (Primary Key)
- cabinet_id (Foreign Key)
- person1_id (Foreign Key)
- person2_id (Foreign Key)
- opened_at
- was_opened

🔗 Entity Relationships and Database Structure

The relational model establishes the following relationships:

- Roles and Personnel: One role can be assigned to multiple personnel, while each personnel record is associated with a role.
- Cabinets and Cabinet Log: One cabinet can have multiple access attempts recorded against it.
- Personnel and Cabinet Log: A personnel record can appear in multiple access attempts, either as the first or second authorised individual.

These relationships provide a structured way of connecting personnel, professional roles, medication cabinets and access records.

Primary and foreign keys are used to establish relationships and maintain referential integrity across the database.

🔐 Business Rules and Access Control Logic

An important part of the modelling process was translating the hospital's operational requirements into logical conditions that could be implemented using SQL.

The system applies the following rules:

1. Each professional role has an assigned access level.
2. Each medication cabinet has a minimum required access level.
3. Two personnel members must be presented for a joint access attempt.
4. The combined access levels of the two personnel must meet or exceed the cabinet's required access level.
5. If the condition is satisfied, access is granted. Otherwise, access is denied.
6. Every access attempt is recorded in the audit log, regardless of its outcome.

For example, if a cabinet requires an access level of 5, two personnel members with access levels of 3 and 2 can jointly satisfy the requirement.

This demonstrates how business requirements can be translated into data relationships, conditional logic and operational rules within a relational database.

📊 SQL Implementation and Analysis

After developing the relational structure, SQL was used to implement the model and retrieve information required to monitor the system.

The project includes queries for:

1. Personnel Eligibility Assessment

Identifies personnel combinations that satisfy the access requirements of different medication cabinets.

2. Access Control Verification

Evaluates whether a particular access attempt meets the established access conditions.

3. Access Attempt Auditing

Retrieves access records to establish:

- Personnel involved in each attempt.
- Medication cabinet targeted.
- Date and time of the attempt.
- Whether access was granted or denied.

4. Operational Monitoring

Uses query results to examine access patterns and identify attempts that do not satisfy the established access requirements.

🛠 Tools and Technical Skills

- MySQL: Database implementation, relational queries and business logic.
- Relational Data Modelling: Entity identification, attribute definition and relationship design.
- SQL: Joins, filtering, conditional expressions and data retrieval.
- Database Design: Primary keys, foreign keys and referential integrity.
- Business Rules Translation: Converting operational requirements into logical database conditions.
- Data Auditing: Maintaining and retrieving records of operational activities.

💡 What This Project Demonstrates

This project demonstrates my ability to approach data problems beyond writing SQL queries or creating database tables.

It highlights my understanding of how to:

- Analyse an operational problem and identify its data requirements.
- Translate business requirements into a relational data model.
- Identify entities, attributes and relationships.
- Structure data to support consistency and referential integrity.
- Implement business rules through SQL.
- Retrieve and analyse records for compliance monitoring and operational accountability.
- Design database structures that support practical workplace processes.

📥 How to Use

1. Clone or download this repository.
2. Open the SQL script in MySQL Workbench.
3. Execute the script to create and populate the database.
4. Run the eligibility and audit queries.
5. Modify the personnel, roles, cabinet requirements or access rules to test different scenarios.


Project Focus: Relational Data Modelling, SQL, Database Design, Business Rules Implementation and Data Auditing.
