The following guide helps you doing the right steps for upgrading/migrating to a newer version of a CFW application.

# Preparations
1. Login with an admin user (needs the permission 'System Analytics').
2. Navigate to "Admin >> System Analytics >> DB Analytics".
3. Take a snapshot of the database and export the database content as an SQL file to backup all you data using the follwoing two buttons:
![image](https://github.com/xresch/CoreFramework/assets/29665964/514123c9-fbcd-4120-b209-3785b4b0cb25)

# Upgrading to a Newer Version
1. Download the binaries 
2. Unzip the new version to the target directory.
3. Copy from the old version:
    - **Config:** the "./config" directory
    - **Data:** the "./datastore" directory
    - **Extensions:** Any custom extensions you have placed yourself in the "./extensions" folder. Do not overwrite  the whole folder as it probably contains newer versions of application files.
4. Stop the old version in case it is running, and start the new version using "start.sh" or "start.cmd".
5. In case there is no error in the log file, check if you can login and the data of the application is fine. In case of errors its probably caused by the database file having to be migrated. Check the next section, else check the [Troubleshooting Guide](https://github.com/xresch/CoreFramework/wiki/Troubleshooting)

# Migrating the Database File
EMP is using an integrated H2 Database to store data.
In recent versions of H2 upgrades, it happened more often that the database file cannot be accessed with a new H2 driver version without migration.
When you have an incompatibility of a old database file and a newer driver, you will get an error message "Unsupported database file version or invalid file header" like the following log statement:

```
{"time":"2023-09-13T11:15:36.884"
, "level":"SEVERE"
, "class":"com.xresch.cfw.db.DBInterface"
, "method":"createDBInterface"
, "message":"Exception occured initializing DBInterface."
, "exception":"class java.sql.SQLException: Cannot create PoolableConnectionFactory (Unsupported database file version or invalid file header in file \"C:/Data/Apps/EMP/EMP_current/datastore/h2database.mv.db\"
[90048-222]) <br/>  at
org.apache.commons.dbcp2.BasicDataSource.createPoolableConnectionFactory(BasicDataSource.java:656)
  at org.apache.commons.dbcp2.BasicDataSource.createDataSource(BasicDataSource.java:534)
  at org.apache.commons.dbcp2.BasicDataSource.getConnection(BasicDataSource.java:734)
  at com.xresch.cfw.db.DBInterface.createDBInterface(DBInterface.java:827)
  at com.xresch.cfw.db.DBInterface.createDBInterface(DBInterface.java:786)
  at com.xresch.cfw.db.DBInterface.createDBInterfaceH2(DBInterface.java:678)
  at com.xresch.cfw.db.CFWDB.initializeDB(CFWDB.java:112)
  at com.xresch.cfw._main.CFW.initializeApp(CFW.java:336)
  at com.xresch.emp._main.Main.main(Main.java:31)"
}
 
Exception in thread "main" java.lang.NullPointerException at
com.xresch.cfw.db.CFWDBCustomH2Functions.initialize(CFWDBCustomH2Functions.java:31)
     at com.xresch.cfw.db.CFWDB.initializeDB(CFWDB.java:114)
     at com.xresch.cfw._main.CFW.initializeApp(CFW.java:336)
     at com.xresch.emp._main.Main.main(Main.java:31)
```

To migrate to a newer database file version, do the following:
1. Stop the application.
2. Rename the file "datastore/h2database.mv.db" to "h2database.mv.db.backup"
3. Start the application. This will create a new empty database file "h2database.mv.db".
4. Login with the default credentials admin/admin
5. Navigate to "Admin >> System Analytics >> DB Analytics".
6. Click Import and paste the path to the SQL-script file into the field and click import
7. After getting a success message, you should be able to see all your data again. 
8. Restart the application to make sure all the data caches are properly loaded.
9. Login again with the admin account, but don't use the default password but your own from the imported database.

