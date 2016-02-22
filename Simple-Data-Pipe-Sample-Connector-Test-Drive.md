This template repo contains a sample connector that works out-of-the-box; there are no dependencies on external data sources (a few records live in the repo's code). Use this sample to explore the Simple Data Pipe app and learn about connector implementation basics. Ready for a quick test drive? Read on ...

### Deploy and install the sample connector

First, get the app and sample connector working:

1. [Deploy the Simple Data Pipe to Bluemix](https://github.com/ibm-cds-labs/simple-data-pipe)
2. [Install the sample connector](https://github.com/ibm-cds-labs/simple-data-pipe/wiki/Installing-a-Simple-Data-Pipe-Connector)


### Run a data pipe

With setup done, let's move some data to Cloudant! 

When you use the Simple Data Pipe app, you create one or more **_data pipe(s)_**. A data pipe describes how to connect to a cloud data source and what data to load. When you start a pipe run (ad-hoc or by schedule), the appropriate connector processes this information and performs the necessary tasks (while you sit back, check your horoscope, or solve for world peace).

To run a data pipe using the sample connector:

1. Launch your Simple Data Pipe app.
2. Click __Create a New Pipe__.
3. Under **Type**, choose __Sample data source__.
4. Name the data pipe.
5. In the **Connect to Sample data source via OAuth** screen, enter any random string of letters in _consumer key_ and _consumer secret_. 

 > To keep things simple, this connector uses the Simple Data Pipe's default oAuth client implementation that doesn't do anything, eliminating the need for you to configure an external data source for demonstration purposes.

6. Connect to the sample data source and advance to the next step, **Filter data**, where you select the data to be loaded. Choose **All data sets** to load all data or either **sample data set 1** or  **sample data set 2** to load a subset of the data.
7. Advance to the next screen, **Schedule**, and click **Skip** (or you can optionally schedule a data pipe run).
8. On the **Activity** screen, click **Run Now**. 
9. When the run finishes, click **View details**.

   The number of records stored depends on the selected data set: *7*, *3* or *4* if you've loaded _all data sets_, _data set 1_ or _data set 2_, respectively. Here you can also see the status of current or past data pipe runs.


### Explore the data pipe run results

After the data has landed in Cloudant, you can sample it using the Cloudant web console, move it to another data store, (like dashDB), or process it using your favorite applications. 

1. On the Activity screen, locate your run and click its _Details_ link, then click the table name, like **sample data set 1** to review the data in the Cloudant staging database.
2. If prompted by Cloudant to authenticate, enter the password for the displayed user, which you can find under your Cloudant Service tile in Bluemix. 

   When a Cloudant service instance is bound to an application in Bluemix the default admin user credentials are stored in the VCAP_SERVICES environment variable (to make them programmatically available to the application). 

   To find the password:
   1. Open the [BlueMix Web console](https://console.ng.bluemix.net/) and navigate to the _DASHBOARD_.
   2. Locate the Simple Data Pipe application tile and click it. 
   3. In the _Cloudant NoSQL DB_ tile open the __Show Credentials__ link.

