This application uses a plugin system to connect neo4j transactions to runtime processes. In order to connect to the Neo4j DB, you must:

1. If the database you wish to work with is currently running, stop it
2. Obtain jar file from BlueWave_TX_Plugin 
3. Locate plug in folder on corresponding Neo4j DB

![](https://imgur.com/a/88KBKf2)

   a. Click on the triple dot (...) on the right of the Start and Open button for the corresponding database

![](https://imgur.com/a/LXaGlaw)

   b. Go to Open folder in the menu --> Plugins. This will open the location of the plugin for the selected database.

4. Copy paste the jar file from step 1 into the plugin folder
5. Start the database


This will allow for us to log all transaction events in neo4j. In neo4j, transaction events are defined as actions that create, delete, or modify contents within the database. A query to return results will not be saved as a transaction

-------------------------------------------------------------------------------------------------------------


To set up the H2 database, you must first install H2 into your system. Please be aware of the version being used, as we are using 1.4.199 for stability reasons. Once H2 is installed, locate the h2 jar and run the following command in the command prompt:

java -cp .\h2-1.4.199.jar org.h2.tools.Shell

This will start a process to create the database. Specify the location in the URL. The driver should be the standard org.h2.Driver.
Next, enter the username and password you desire.

Once the h2 database is setup, you need not create tables. The application will automatically check if the table exists, and create if necessary.
