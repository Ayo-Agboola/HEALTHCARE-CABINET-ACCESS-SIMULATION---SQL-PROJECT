🏥 Medication Cabinet Access Control System (SQL Project)

This project simulates how a hospital can regulate and audit access to restricted medication cabinets using SQL. It focuses on roles, access levels, and security rules that determine which personnel can open which cabinet. It also includes an audit log to track all access attempts.

The goal is to show how SQL can be used for data modeling, compliance, logic-based authorization, and data auditing in a real-world workplace scenario.


📌 Project Overview

In many hospitals. access to medication cabinets must follow strict rules. Only specific roles, such as paramedics. doctors. or pharmacists, are allowed to open certain cabinets. Some cabinets require two authorized personnel to open them for safety and accountability.

This project recreates that environment by building a simple SQL database that:

Stores staff information and their roles

Stores cabinet types and the required access levels

Pairs personnel based on their eligibility

Logs every attempt to open a cabinet

Flags whether access was granted or denied


The project demonstrates how SQL can enforce workplace compliance and how audit queries can be used to monitor sensitive operations.


🗂 Database Structure

The system contains the following main tables:

1. roles

Defines each job role and its access level.

role_id

role_name

access_level


2. personnel

Contains all workers in the hospital and the cabinet access level tied to their role.

person_id

first_name

last_name

role_id


3. cabinets

Defines each cabinet and the minimum access level needed.

cabinet_id

cabinet_name

required_access_level


4. cabinet_log

Tracks access attempts.

log_id

cabinet_id

person1_id

person2_id

opened_at

was_opened


🔐 Access Logic

The rules used in this system:

A cabinet has a required access level (e.g.. 3 for highly restricted medication).

The combined access level of two personnel must meet or exceed the cabinet requirement.

If the requirement is met → Access Granted

If not → Access Denied


This mirrors real workplace access restrictions and ensures medication safety and accountability.



📊 Key Queries Included

✔ Eligibility Check

Determines which personnel can jointly access each cabinet.

✔ Access Attempt Audit

Shows:

Who attempted to open a cabinet

Which cabinet it was

Time of attempt

Whether access was granted or denied



🎯 What This Project Demonstrates

This project is a strong example of real-world Data Analytics and SQL skills, showing your ability to:

Design relational databases

Apply logic to solve operational problems

Perform compliance monitoring

Use SQL joins. conditions. and constraints

Create audit-ready datasets


It is a practical. portfolio-ready demonstration that you can think analytically and build structured solutions using SQL.



📥 How to Use

1. Clone or download the repository


2. Run the SQL script in MySQL


3. View the output of the eligibility and audit queries


4. Modify access rules or add new personnel to test different scenarios
