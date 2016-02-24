## How to build a Simple Data Pipe connector using starter code

You want to build your own custom connector for the [Simple Data Pipe](https://github.com/ibm-cds-labs/simple-data-pipe)? Great!

>_**Tip:** Before you start, make sure nobody beat you to it, with a look at the [list of existing connectors](https://developer.ibm.com/clouddataservices/simple-data-pipe-connectors/)._

Get started by choosing which node.js starter code to use. The Simple Data Pipe application framework provides access to the Cloudant database that hosts the metadata repository and the staging databases that hold the loaded data.
* If your connector does not require access to any [additional Bluemix services](https://console.ng.bluemix.net/catalog/), such as _Watson Tone Analyzer_ or _Weather Insights_, download the starter code at https://github.com/ibm-cds-labs/simple-data-pipe-connector-template. 
* If your connector does require access to any additional Bluemix services, such as Watson Tone Analyzer or Insights for Weather, download the starter code at https://github.com/ibm-cds-labs/simple-data-pipe-connector-template-with-service-dependency.

To build your own connector 
1. Customize package.json (the connector metadata file)
2. Implement the connector logic
3. Update README.md (by adding connector specific quick start information)

#### Customizing package.json
To identify a module as a connector and understand its dependencies, the Simple Data Pipe application parses your `package.json` file. At a minimum, the following properties have to be defined:
 * `name` : GitHub repository name. We recommend using the `simple-data-pipe-connector-` prefix, followed by the data source name, e.g. `simple-data-pipe-connector-reddit`. (We like it neat!)
 * `version` : Connector version.
 * `description` : Connector description.
 * `repository` 
  * `url` : Github repository URL. This URL is used to link to your repository from various locations. 
 * `simple_data_pipe`
  * `name` : Unique internal connector ID. Use something descriptive, like `reddit`.
  * `service_dependencies`: If your connector requires additional Bluemix services to be bound to the Simple Data Pipe application you have to declare them. A connector is not loaded if one or more declared dependency is not met. If you've downloaded the [extended starter code](https://github.com/ibm-cds-labs/simple-data-pipe-connector-template-with-service-dependency), an example service dependency is already defined, which you can modify as needed.

    * `service_name` The Bluemix service name, as defined.  
    * `service_plan` The Bluemix service plan name, as defined.  
    * `instance_name` The Bluemix service instance name, as defined. 
    * `vcap_env_service_alias` By default Bluemix service bindings are looked up in `VCAP_SERVICES` using  the value of the `instance_name` property. To allow for the binding of a service instance with an arbitrary name, define property `vcap_env_service_alias` and provide the name of an environment variable as the value. Refer to the [extended starter code](https://github.com/ibm-cds-labs/simple-data-pipe-connector-template-with-service-dependency/blob/master/package.json) for an example.

    > To display a list of service instances (and their bindings) in your current Bluemix space, run the `services` Cloud Foundry command:
   ````
    $ cf services
    Getting services in org my_org / space my_space as my_email...
    OK
    name                   service           plan           bound apps         last operation
    sdp-cloudant-service   cloudantNoSQLDB   Shared         simple-data-pipe   create succeeded
    tone analyzer          tone_analyzer     beta           simple-data-pipe   create succeeded
    weather                weatherinsights   Free           simple-data-pipe   create succeeded
   ````

* `author` Your email address or contact information. 
* `license` Lawyers, lawyers, lawyers.
* `bugs`
  * `url` Github (or your public) issue tracking system URL. In case users of your connector want to share something with you.


An example of a customized `package.json` might look like this:

```json
{
  "name": "simple-data-pipe-connector-reddit",
  "version": "0.1.0",
  "description": "Reddit.com Simple Data Pipe connector",
  "repository": {
    "type": "git",
    "url": "https://github.com/ibm-cds-labs/simple-data-pipe-connector-reddit"
  },
  "simple_data_pipe" :
    {
      "name": "reddit",
      "service_dependencies" : [
                                {
                                  "service_name"  : "tone analyzer",
                                  "service_plan"  : "beta",
                                  "instance_name" : "tone analyzer"                               
                                }
                               ]
    },
  "author": "somebody@some.company",
  "license": "Apache-2.0",
  "bugs": { 
    "url" : "https://github.com/ibm-cds-labs/simple-data-pipe-connector-reddit/issues"
  },
  ...
}
```

An example of a customized connector `package.json` file can be found [here](https://github.com/ibm-cds-labs/simple-data-pipe-connector-reddit/blob/master/package.json). 

#### Customizing the connector code
Refer to [this tutorial](https://developer.ibm.com/clouddataservices/create-your-own-cloud-etl-connector-easy/), outlining how the [SugarCRM connector](https://github.com/ibm-cds-labs/simple-data-pipe-connector-sugarcrm) was implemented.

#### Updating README.md

The connector's [`README.md`](https://github.com/ibm-cds-labs/simple-data-pipe-connector-template/blob/initial/package.json) main purpose is to guide Simple Data Pipe users through the connector deployment process: 
 * Verify that the stated pre-requisites can be met.
 * Deploy the Simple Data Pipe application.
 * Provision Bluemix services that are required by the connector.
 * If required, outline how to configure OAuth access in the cloud data source.

You should also provide a short walk-through, summarizing how to use the connector, as shown in [this example]
(https://github.com/ibm-cds-labs/simple-data-pipe-connector-flightstats).