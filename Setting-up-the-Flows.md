If you wish to develop a private copy of the Node-RED code, i.e. not the current dashboard code running for Lancaster University on the VM. You will need to install Node.js, Node-RED, some Node packages, as well as set up the flows in a readable format. A guide of how to do so canbe found here:

## Installation

Full Node-RED 'Getting Started' Documentation can be found [here](https://nodered.org/#get-started). For most users, simply [installing Node.js](https://nodejs.org/en/) before running `npm install -g --unsafe-perm node-red` in the command line, will install Node-RED. Node-RED can be run by entering `node-red` into the command line, then navigating to [localhost:1880](http://127.0.0.1:1880) in your browser.

## Dependencies

EIS Dashboard is dependant on the following node red packages, which can be installed from the browser GUI through `Menu > Manage Palette > Install > <Insert-Package-Name> > Click Install` or through the command line via `npm insall <package-name>`.

- Node-RED Dashboard: [node-red-dashboard](https://www.npmjs.com/package/node-red-dashboard)
- MySQL for Node-RED: [node-red-node-mysql](https://www.npmjs.com/package/node-red-node-mysql)

## Readability: Setting up the UI

The Node-RED flows are primed for readability. In theory, every flow for the entire dashboard could exist on a single page or 'tab'. The flows in this project are designed to exist on a separate tab for each separate page of the EIS dashboard. For example, there are 5 dashboard tabs, therefore there should be 5 tabs on which code exist; also referred to as a 'flow'.

Before importing the Node-RED code, set up the tabs in the Node-RED interface. To do this, click on the '+' icon along the top of the interface. Tabs can be re-named by double clicking on the tab itself. I recommend naming them 'Quality Overview', 'All Errors', 'Error Details', 'All Sensors' and 'Sensor Details' like the image below:

<img height="300£ src="https://github.com/oscarechobravo/eis-dashboard/blob/master/wiki-images/tabs.PNG)

These names all relate to the JSON objects found here in github and make it easy to import the flows into your UI. Note that the Map tab provides exemplar code for Mapbox using a Node-RED dashboard template. The functionality has not been developed, therefore the tab is disabled.

## Importing Flows

To import the Node-RED flows from this git repository, copy the JSON text and import it into the GUI using `Menu > Import > Clipboard > Paste Text (Ctrl+V) > Click Import`. You will need to import each flow into its related tab.

![Flow Example](https://github.com/oscarechobravo/eis-dashboard/blob/master/wiki-images/flowExample.PNG)

Importing the Node-RED flows should create all the dashboard elements required, in their correct layout. The final dashboard layout can be seen and edited in the sidebar and should look like this:

![Dashboard Overview](https://github.com/oscarechobravo/eis-dashboard/blob/master/wiki-images/dashTab.PNG)

## HTTP and MySQL Details

Ensure all http request nodes are using basic authentication, these details will not be automatically added to the JSON dumps here and must be manually added. The CKAN basic authentication username and password can be found through lancaster EIS staff and the private project repository. Authentication credentials should not be shared or uploaded to the public repository. Editing the http nodes gives easy to use input fields:

![Basic Authentication](https://github.com/oscarechobravo/eis-dashboard/blob/master/wiki-images/basicAuth.PNG)

As well as ensuring HTTP details are correct, ensure that details in the mysql nodes on Quality Overview are accurate. The database should be the correct port on which the quality DB is running. The quality DB is created and maintained by the [Java Back-end](https://github.com/rossnewby/eis-dashboard-backend). The MySQL root password defaults to blank; "".

![MySQL Authentication](https://github.com/oscarechobravo/eis-dashboard/blob/master/wiki-images/mysqlAuth.PNG)

## Troubleshooting

If some of your nodes flag as 'unknown', they will appear in the window as `unknown: mysql` or something alike. EIS dashboard runs exclusively on native Node-RED packages, excluding node-red-node-mysql and node-red-dashboard. If you see this error, ensure both packages are installed (see dependencies).

If a http request fails, check its msg.payload output using a debug node. It is likely that the ckan request has returned a 401 or 403 error. Ensure your basic authentication details are correct (see HTTP and MySQL details). Another error could be that the API key used in the request header is incorrect; naviage to the very first 'Initialise Variables' node on the Quality Overview tab. the bloag 'apikey' variable should be your valid API key from CKAN. Your API key can be found through the [data portal](https://ckan.lancaster.ac.uk/), you must login or request an account through ISS.

If you fail to connect to the MySQL database, ensure that request to the database are not being sent too soon. This is a pitfall of the current node-red-ode-mysql code, where a request is received by the mysql from an inject node with 'inject once at start?' selected. To accommodate this, a one second delay is added before requests:

![1 Second Delay](https://github.com/oscarechobravo/eis-dashboard/blob/master/wiki-images/secDelay.PNG)

## Security / Authentication

Details on how to set up login credentials for your code can be found in the [Node-RED Documentation](https://nodered.org/docs/security). To specify credentials for the dashboard itself, see the section for [HTTP Node Security](https://nodered.org/docs/security#http-node-security).

Please note, to generate a password hash, node-red-admin will need to be installed. This can be done in the same way as installing dependencies through the command line via: `npm insall node-red-admin`.