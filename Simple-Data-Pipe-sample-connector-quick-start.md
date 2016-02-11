This connector works out of the box; there are no dependencies on external data sources. You can use it to explore the Simple Data Pipe application and learn about connector implementation basics. Ready for a quick test drive? Read on ...

### Deploying the Sample connector
To get ready:

1. [Deploy the Simple Data Pipe to Bluemix](https://github.com/ibm-cds-labs/simple-data-pipe).
2. [Deploy the Sample Connector](https://github.com/ibm-cds-labs/simple-data-pipe/wiki/Installing-a-Simple-Data-Pipe-Connector).

All set? Then let's move some data to Cloudant.

### Running a data pipe

A data pipe describes how to connect to a cloud data source and what data to load. When a pipe run is started (ad-hoc or via a schedule) the appropriate connector processes this information and performs the necessary tasks, while you take care of -- whatever is on your mind:

1. Open the Simple Data Pipe web console.
2. Click __Create a New Pipe__.
3. Select __Sample data source__ as _Type_.
4. Name the data pipe.
5. In the data source connection page enter any strings as _consumer key_ and _consumer secret_. 

 > To keep it simple, this connector uses the Simple Data Pipe's default oAuth client implementation that doesn't do anything, eliminating the need for you to configure an external data source for demonstration purposes.

6. Connect to the sample data source and advance to the next page of the wizard (_Filter data_), where you select the data to be loaded.
7. Advance to the next page (_Schedule_), where you can optionally schedule a data pipe run.
8. The _Activity_ page provides you with the option to run a data pipe now or review the status of current or past data pipe runs.

 > It is up to the data source connector developer to decide whether a data pipe run overwrites the results of a previous run.

### Exploring the data pipe run results

After the data has landed in Cloudant you can sample it using the Cloudant web console, move it to another data store, (like dashDB) or process it using your favorite applications. 

1. Drill into the _Details_ to review the data in the Cloudant staging database.
2. If prompted by Cloudant to authenticate, enter the password for the displayed user. 

 > When a Cloudant service instance is bound to an application in Bluemix the default admin user credentials are stored in the VCAP_SERVICES environment variable (to make them programmatically available to the application). 

 > To access this information:
 >  * Open the [BlueMix Web console](https://console.ng.bluemix.net/) and navigate to the _DASHBOARD_.
 >  * Locate the Simple Data Pipe application tile and click it. 
 >  * In the _Cloudant NoSQL DB_ tile open the __Show Credentials__ link.

