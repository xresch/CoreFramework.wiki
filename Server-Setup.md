The following is a general setup guide for the server and applications using the Core Framework(CFW). Depending on the application there might be additional steps needed to make the system fully functional.

# System Requirements
*   **Java:** JDK 1.8 or higher. JRE is not enough, The H2 database needs the javac executable on the classpath to be able to compile database procedures.
*   **OS:** Operating systems that support Java. Some applications might have limited support for operating systems.
*   **Capacity:** Depends on the implementations used and the load on the system, a minimum of 4GB RAM and 4 x 1.6 GHz Cores is recommended.

# Setup Guide

1.  **Install JDK:** Install JDK 1.8 or higher. The /bin-Folder has to be added to the PATH environment variable so that the javac executable can be found.
2.  **Download:** Get the .zip-File with the application binaries.
3.  **Unzip:** Unzip the files to the folder where the application should be located.
4.  **Configuration:** Open ./config/cfw.properties and adjust the properties to fit your needs.
5.  **Start:** Start the application using the start script in the root folder.
6.  **Default Login:** Use http://localhost:{port}/ (if port was not changed: http://localhost:8888) to access the application. Use the default user 'admin' with password 'admin'.
7.  **Change Default Password:** Change the default password of the admin user using "Menu Bar >> Username >> Change Password".
8.  **Configuration(Optional):** Go to "Menu Bar >> Admin >> Configuration" to adjust the configuration of your application.
9.  **Context Settings(Optional):** If your application provides Context Settings, you might need to add such settings before you can make use of certain features. Go to "Menubar >> Admin >> Context Settings" to add context settings for your needs.
10.  **Restart:** Stop the application, delete the log files, start the application to see if restarts properly and no major issues are present in the logs.
11.  **System Startup:** Add the application to your system startup to make sure it runs after the machine gets restarted.
12.  **Manual:** After your application is running you can access the other manual pages directly in the application under "Menu Bar >> Manual".
13.  **Application Setup Guides:** The application built on the Core Framework might ship with additional setup steps you might want to follow.
