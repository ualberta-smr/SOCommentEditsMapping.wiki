## SQL scripts

The `sql/` folder contains the following two sql scripts which are called by the main script to create the necessary tables:

* `EditHistory.sql`

    This script is used to create the EditHistory table. This table aggregates the events (the initial body, body edits, and comments) of every question and answer with the event's creation date. This tables allows us to see a chronological history of each question and answer. 

* `EditHistory_Code.sql`

    This script creates the EditHistory_Code table. This table is similar to the EditHistory table. However, it does not store questions and question history, it only stores answers and answer history, and comments. The answers and answer histories also only store the code changes for each edit.

## Importing

To import csvs into an sqlite3 database follow these steps:

1. Start sqlite3 with an empty database using `sqlite3 <database_name>.sqlite3`

2. Create tables to store the data in the csvs. You can write a *.sql file and run it in sqlite using `.read <path-to-script>`
    * The EditHistory and EditHistory_Code schemas are already provided in the `sql/EditHistory.sql` and `sql/EditHistory_Code.sql` files

3. Change the read mode of sqlite3 by using `.mode csv`

4. Import the csvs by runnning `.import <path-to-csv> <table-name>`