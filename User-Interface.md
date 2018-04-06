### Overview
For this project we are using HTML and CSS, in combination with using Express for our web application framework which will serve the HTML. We are also using [d3](d3js.org) for displaying of the wikinode graph, and can embed the visualization within our html page using SVG.

### Design Choices
Design choice: The first UI design choice was how to configure our middleware to respond to HTTP requests. We decided to use Express since it is a popular web framework to use with node and was easy to get configured(having a node package). 

Design choice: From a UI standpoint, we decided to implement a sidebar within our application, to allow the user to view additional information and interact with the visualization. 

### How to access
* Get latest version of develop branch from GitHub
* Open node command line and type `node index.js` in root folder and you should receive message 'Listening on port 3000!'
* Open a web browser and navigate to http://localhost:3000/wikinetwork.htm