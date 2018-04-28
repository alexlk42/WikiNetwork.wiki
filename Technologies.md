## Overview

This page lists the technologies we have chosen to use and what we will be using them for.

## Technologies
* **NodeJS:** We will use NodeJS as our main platform for developing our application.
* **AWS:** We will use AWS for hosting our application.
* **Express:** We will use this Node module for serving our HTML and handling requests to our web app.
* **Mocha/Chai:** We will use these Node modules for writing our unit tests.
* **PM2:** We will use this Node module for more easily starting up and shutting down our Node server. This can also start up the Node server after an AWS restart. Another important thing it can do for us is restart our application if it crashes. In general, it's a bad idea to run a Node app from the node command directly because if it goes down, you have to manually bring it back up.
* **D3:** We will use this Javascript library to implement our data visualization.
* **jQuery:** We use jQuery to issue AJAX calls to our application from the front-end. We also use it for easier DOM manipulation in the front-end code.
* **HTML/CSS:** We will use straightforward HTML/CSS to implement our application's front-end, which will be served by Express. We are not worrying too much about being compatible with old browsers, since this is a prototype application.
* **MediaWiki:** We will use MediaWiki to talk to Wikipedia. MediaWiki is the RESTful API Wikipedia and other wiki sites use.
* **https:** We will use the https Node module for doing GET calls to MediaWiki.