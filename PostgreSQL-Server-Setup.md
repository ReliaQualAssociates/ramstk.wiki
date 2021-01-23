Installing and configuring a postgresql server is really outside the scope of RAMSTK installation.  Your first resource should be the official postgresql documents.  Internet searches should provide you more assistance if needed.  This page contains instructions and hints for setting up a postgresql server to use with RAMSTK.  They may be helpful, but expect your mileage to vary.

# Creating the RAMSTK Site Database

The RAMSTK Site or Common database contains information that is not specific to a particular development program.  This includes such things as potential hazards, RPN definitions, component categories and subcategories, etc.  The following instructions should help you get a Site database setup with the user 'ramstk' as the owner.  The Site database should be installed on a machine that is accessible by all users rather than a local machine.  In the commands below, replace <SERVER> with the name of the central postgresql server housing the Site database.

1. First create the ramstk user.  In this example, the password for the ramstk user is also ramstk.

    `psql -h <SERVER> -U postgres template1 -c "CREATE USER ramstk WITH PASSWORD 'ramstk';"`

2. Create the Site database.  The Site database must be named ramstk_common_ramstk.

    `psql -h <SERVER> -U postgres template1 -c 'CREATE DATABASE ramstk_common_ramstk WITH OWNER postgres;'`

3. Load the data into the ramstk_common_ramstk tables.  This sql is installed to the system data directory when RAMSTK is installed.  It is assumed RAMSTK was installed in /usr/local for this example.

    `psql -h <SERVER> -U postgres ramstk_common_ramstk < /usr/local/share/RAMSTK/postgres_common_db.sql`

4. If RAMSTK is a new installation, launch RAMSTK.  You will be prompted to enter the Site database connection parameters.  Use the following:

>     Dialect: postgres
>     Server: <SERVER>
>     Port: 5432
>     Database: ramstk_common_ramstk
>     User: ramstk
>     Password: ramstk

5. Click 'OK' to connect to the Site database and save the connection parameters to the Site configuration file.
6. If this is **not** a new installation of RAMSTK, edit the Site.toml file found in /usr/local/share/RAMSTK with the information above.

>     title = "RAMSTK Site Configuration"
>
>     [backend]
>     dialect = "postgres"
>     host = "<SERVER>"
>     port = "5432"
>     database = "ramstk_common_ramstk"
>     user = "ramstk"
>     password = "ramstk"