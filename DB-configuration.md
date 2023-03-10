

The application is using FlyWay to migrate the database. When you start the application for the first time, it is assumed that you must already have a DBINT database and a user staffapp (password staffapp). In application.properties only for the first time set next props:  spring.jpa.hibernate.ddl-auto=create run application.

After that and all other the time:  spring.jpa.hibernate.ddl-auto=validate

If smth goes wrong, go to table 'flyway_schema_history' and delete from where all records and run the application again.

DB migration files are located: classpath/resources/db/migration
