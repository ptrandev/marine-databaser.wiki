The database is stored in a sqlite file. This ensures that the actual metadata is portable. Also, if you want to migrate away from this tool for whatever reason, you won’t lose all your data.

As long as you know SQL or have a team member that understands SQL, it will be easy to view this data, even without Marine Databaser.
<img width="1840" alt="Screenshot 2024-04-24 at 8 57 46 PM" src="https://github.com/ptrandev/marine-databaser/assets/15660380/2a387db0-6f29-401b-ae72-ebe9cb60e8e3">

The database settings contain 3 main functions:

1. Reset Database - This is useful if you need a clean slate to work from again. It deletes all information tracked by the database. It would be best to export the database before doing this since this action is irreversible.
2. Export Database - This will export the current database to a sqlite file. This is good to do when you need to create a backup of the database. Since the database file is relatively small, it is good to do this every time you're done using the database. Every lab has different needs, so some backup strategies might be to export every day, week, etc. You can store the exported sqlite file in a safe place, such as a cloud storage provider or external hard drive. Also, if you want to move away from Marine Databaser entirely, you can read the sqlite file using SQL commands or use it in a third-party program.
3. Import Database - This will completely override the current database with a previously exported sqlite file. This is useful for rolling back to a known good version of the database after a database corruption or after you've an errant database transaction.