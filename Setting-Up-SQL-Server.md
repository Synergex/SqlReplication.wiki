You will need administrative access to the SQL Server instance that you intend to use in order to complete the following initial setup tasks:

1. Create a SQL Server Login for use by the replicator and set the password to the account.
2. Allow the new login to perform bulk operations.
3. Create a new SQL Server database.
4. Set the owner of the new database to the name of the new login.

To assist with these steps you will find an SQL script in a file named ConfigureDatabase.sql in the root folder of the development environment. You can execute this script via SQL Server Management Studio in order to perform the steps listed above. Unless you edit it to do something different, the script creates a login called SqlReplicationUser with the password set to SqlReplicationPassword, and creates a database named SqlReplication.