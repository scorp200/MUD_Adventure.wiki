### **Make sure you have node.js installed and npm properly setup.**

https://nodejs.org/en/download/package-manager

_*Important note, in windows your npm local folder can be different from your project, for a linux machine first navigate to_
`/mud_advanture/server` which is your working path

### once you have node.js ready (open up cmd in windows) run these commands:

`npm i ws` for a websocket server.
https://www.npmjs.com/package/ws

`npm i pouchdb` to install pouchDB which is used to store all the world data.
https://pouchdb.com

_***In Linux system create a folder `worlds` in `/mud_advanture/server`**_

### next navigate to 
`/mud_advanture/server`
### and run the command
`node mud_server.js`

### if done correctly the server should generate necessary files and you are ready to connect.