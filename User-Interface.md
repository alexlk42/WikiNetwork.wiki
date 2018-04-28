**Note: ** Some of the front-end code was refactored and the CSS updated so that our application has a nice look for our demo.

### Overview
For this project we are using HTML and CSS, in combination with using Express for our web application framework which will serve the HTML. We are also using [d3](d3js.org) for displaying of the wikinode graph, and can embed the visualization within our html page using SVG. We have also started using [jQuery](https://jquery.com) for its .ajax() method that makes AJAX calls to our application a bit easier. In addition, we are using jQuery for DOM operations to allow for a more dynamic front-end.

### Design Choices
Design choice: The first UI design choice was how to configure our middleware to respond to HTTP requests. We decided to use Express since it is a popular web framework to use with node and was easy to get configured(having a node package). 

Design choice: From a UI standpoint, we decided to implement a sidebar within our application, to allow the user to view additional information and interact with the visualization. 

### How to access
* Get latest version of develop branch from GitHub
* Open node command line and type `node index.js` in root folder and you should receive message 'Listening on port 3000!'
* Open a web browser and navigate to http://localhost:3000/wikinetwork.htm
* Also, we now redirect http://localhost:3000/ to http://localhost:3000/wikinetwork.htm, so you can just use http://localhost:3000/ now.