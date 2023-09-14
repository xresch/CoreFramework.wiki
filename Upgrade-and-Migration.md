The following guide helps you doing the right steps for upgrading/migrating to a newer version of a CFW application.

# Preparations
Take a snapshot of the database and export the database content as an SQL file to backup all you data:
![image](https://github.com/xresch/CoreFramework/assets/29665964/514123c9-fbcd-4120-b209-3785b4b0cb25)

# Upgrading to a newer Version
1. Download the binaries 
2. Unzip the new version to the target directory.
3. Copy from the old version:
    - **Config:** the "./config" directory
    - **Data:** the "./datastore" directory
    - **Extensions:** Any custom extensions you have placed yourself in the "./extensions" folder. Do not overwrite  the whole folder as it probably contains newer versions of application files.
4. Stop the old version in case it is running, and start the new version using "start.sh" or "start.cmd".
5. In case there is no error in the log file, check if you can login and the data of the application is fine. In case of errors its probably caused by the database file having to be migrated. Check the next section, else check the [Troubleshooting Guide](https://github.com/xresch/CoreFramework/wiki/Troubleshooting)

# Migrating the Database File


