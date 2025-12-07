
This guide provides step-by-step instructions for setting up the WarrantyBee database on your local development machine.

## 1. Install MySQL Server

First, you need to have MySQL Server installed on your system.

- **Download:** You can download the MySQL Community Server from the official [MySQL website](https://dev.mysql.com/downloads/mysql/).
- **Installation:** Follow the installation instructions for your operating system. During the installation, you will be prompted to set a password for the `root` user.

### Set Root Password

During the MySQL setup, set the password for the `root` user to: `StrongPassw0rd@123`

This password is used by the migration scripts.

### How to Change the Root Password

If you need to change the root password later, you can do so by running the following command in the MySQL command line client or a query window:

```sql
ALTER USER 'root'@'localhost' IDENTIFIED BY 'YourNewPassword';
```

Remember to update the password in any configuration files or scripts that might be using the old password.

## 2. Install MySQL Workbench

MySQL Workbench is a visual tool for database architects, developers, and DBAs. It will help you to visualize the database and run scripts.

- **Download:** Download and install MySQL Workbench from the [official website](https://dev.mysql.com/downloads/workbench/).

## 3. Run the Migration Script

The `Run-Migration.ps1` script automates the process of creating the database schema.

1.  **Open PowerShell as Administrator:** Right-click on the PowerShell icon and select "Run as administrator".
2.  **Navigate to Project Root:** In the PowerShell window, navigate to the root directory of this project.
3.  **Execute the Script:** Run the following command:

    ```powershell
    powershell.exe -ExecutionPolicy Bypass -File .\Run-Migration.ps1 -skipdata -db warrantybeedev
    ```

    This command will generate an `output.sql` file in the project's root directory. This file contains all the SQL statements needed to create the database tables, stored procedures, and functions.

## 4. Execute the Output Script

Now, you will use MySQL Workbench to execute the generated `output.sql` script.

1.  **Open MySQL Workbench:** Launch MySQL Workbench and connect to your local MySQL server using the `root` user and the password you set earlier.
2.  **Open SQL Script:** In Workbench, go to `File > Open SQL Script...` and select the `output.sql` file from the root of the project.
3.  **Execute Script:** Execute the script by clicking the lightning bolt icon. This will create the `warrantybeedev` database and all its objects.

## 5. Seed the Database

The final step is to populate the database with initial data. You need to run the `data.sql` scripts from the `src/tables` directory in a specific order.

In MySQL Workbench, open and execute the following files one by one, in the exact order listed below:

1.  `src/tables/tblCurrencies/data.sql`
2.  `src/tables/tblTimeZones/data.sql`
3.  `src/tables/tblCountries/data.sql`
4.  `src/tables/tblStates/data.sql`
5.  `src/tables/tblLanguages/data.sql`
6.  `src/tables/tblCultures/data-sql`
7.  `src/tables/tblRoles/data.sql`
8.  `src/tables/tblPermissions/data.sql`
9.  `src/tables/tblRolePermissions/data.sql`

After running these scripts, your database will be fully set up and ready for development.