You can find an example project in the following GitHub repository: [CoreFramework_ExtensionExample](https://github.com/xresch/CoreFramework_ExtensionExample)

# Needed Tools

The following tools are needed to develop with the Core Framework:

*   Java OpenJDK 17 or higher
*   Eclipse IDE
*   Apache Maven
*   Git Client(e.g. Tortoise Git)

The following tools are optional or needed depending on what you are coding:

*   Database Tool that can access the H2 database (e.g. DBeaver)
*   LDAP Server (e.g. Apache Studio)
*   Mail Testing Tool (e.g. Papercut)

# Eclipse Setup and Running the Application

The following steps show how to setup a new Eclipse workspace with the aforementioned example project. You can as well add your own existing project or create a new project in the same workspace based on the sample project.

1.  Checkout the Sample Project: [https://github.com/xresch/CoreFramework_ExtensionExample.git](https://github.com/xresch/CoreFramework_ExtensionExample.git)
2.  Open Eclipse and create a new workspace.
3.  File >> Import... >> Existing project into workspace
4.  Select the folder of the sample project, select the checkbox in the Projects section.
5.  Make sure the following checkbox is **NOT** selected: "Copy project into workspace"
6.  Click Finish
7.  Right click on the Project >> Run As >> Maven install. If this fails, you need to check your maven is setup correctly.
8.  Navigate to the following class in the Project Explorer and choose "Right Click >> Run As >> Java Application": com.xresch.cfw.example._main._MainForTesting.

**Note: :** The same procedure applies when you create a fork of the Core Framework itself.

# Start Developing

You can now start developing based on the code you find in the sample project and the following development docs.