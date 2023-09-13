# General
Here some tips for troubleshooting the application:

*   **Log Files:** Check the log files for WARNING or SEVERE messages.
*   **More Logs:** To get more detailed logs, adjust the log level in ./config/logging.properties, which is a confugration file for java.util.logging.
*   **CPU Sampling:** If you have performance issues, you can use "Menu Bar >> Admin >> System Analytics >> CPU Sampling" to get insights into what methods consume the most time in the application.
*   **DB Statistics:** You can see soem Database statistics under "Menu Bar >> Admin >> System Analytics >> DB Analytics".

# Known Issues
*   **JVM Bind Exception:** This issue is either caused by the ports defined in ./config/cfw.properties are already in use or are not available for other reasons.
*   **JavaC / DB Procedure not found:** H2 procedures need the javac executable in the PATH system variable in order to be compiled. Check if the javac is available from the command line by executing the command 'javac.exe' for windows or 'javac' for linux.
*   **Unsupported database file version or invalid file header in file:** H2 driver was updated, you need to migrate the database file
