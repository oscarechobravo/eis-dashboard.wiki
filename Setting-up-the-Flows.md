Guide to Setup Flows in Node-Red

## Installation

Full Node-RED 'Getting Started' Documentation can be found [here](https://nodered.org/#get-started). For most users, simply [installing Node.js](https://nodejs.org/en/) before running `npm install -g --unsafe-perm node-red` in the command line, will install Node-RED. Node-RED can be run by entering `node-red` into the command line, then navigating to [localhost:1880](http://127.0.0.1:1880) in your browser.

## Dependencies

EIS Dashboard is dependant on the following node red packages, which can be installed from the browser GUI through `Menu > Manage Palette > Install > <Insert-Package-Name> > Click Install` or through the command line via `npm insall <package-name>`.

- Node-RED Dashboard: [node-red-dashboard](https://www.npmjs.com/package/node-red-dashboard)
- MySQL for Node-RED: [node-red-node-mysql](https://www.npmjs.com/package/node-red-node-mysql)

## Readability: Setting up the UI

![Tabs](https://github.com/oscarechobravo/eis-dashboard/blob/master/wiki-images/tabs.PNG)

## Importing Flows

To import the Node-RED flows from this git repository copy the JSON text and import it into the GUI using `Menu > Import > Clipboard > Paste Text (Ctrl+V) > Click Import`.

![Dashboard Overview](https://github.com/oscarechobravo/eis-dashboard/blob/master/wiki-images/dashTab.PNG)

## Troubleshooting

![Basic Authentication](https://github.com/oscarechobravo/eis-dashboard/blob/master/wiki-images/basicAuth.PNG)

![MySQL Authentication](https://github.com/oscarechobravo/eis-dashboard/blob/master/wiki-images/mysqlAuth.PNG)

## Security / Authentication

Details on how to set up login credentials for the code can be found in the [Node-RED Documentation](https://nodered.org/docs/security). To specify credentials for the dashboard itself, see the section for [HTTP Node Security](https://nodered.org/docs/security#http-node-security).

Please note, to generate a password hash, node-red-admin will need to be installed. This can be done in the same way as installing dependencies through the command line via: `npm insall node-red-admin`.