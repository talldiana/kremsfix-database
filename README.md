# KremsFix Phone Repair: SQLite database

A university team project (Database Systems, IMC Krems): a complete database for a fictional phone repair shop, from the ER model all the way to SQL queries that answer the owner's business questions.

## What we built

- **ER model → relational schema:** revised our ER diagram and mapped it to tables using standard mapping rules (entities, associative tables, weak entities with composite keys, 1:N relationships through foreign keys).
- **SQLite database:** every table created with `CREATE TABLE`, including primary keys, foreign keys and `CHECK` constraints for fixed values such as ticket status and customer type.
- **Test data:** filled with realistic random data using Python's `random` and the `Faker` library (about 50 customers, 200 repair tickets, 30 parts). All inserts use parameterised queries to avoid SQL injection.
- **15 business questions:** SQL queries (joins, aggregation, grouping) that answer the owner's questions, each displayed with pandas and explained in plain English.
- **Management summary:** key insights from the data and concrete recommendations for the business.

## Tech

Python 3 · SQLite (`sqlite3`) · SQL · pandas · Faker · Jupyter Notebook · draw.io (ER model)

## Run it

Open `kremsfix.ipynb` in Jupyter and choose **Kernel → Restart & Run All**. It creates `kremsfix.db` and runs all queries.

## Team

Diana Tall and Jasmine Rutherford (team project, IMC Krems, summer 2026).
