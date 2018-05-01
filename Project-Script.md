~~Wikipedia's blue links are an iconic feature of the website. Hyperlinks are hardly unique to the site, but Wikipedia's use of them is particularly famous in that each link corresponds to a different Wikipedia entry. It is a common experience to travel from one page to another, following a winding path of unlikely connections between seemingly incompatible topics. While we informally experience this network all the time as users, it can be difficult to visualize more than a single link or chain at a time. Our project aims at visualizing how various Wikipedia topics connect and link to each other.~~

~~WikiNetwork, was developed by Allison Morgan Alex Killian, Avery Shiff and Kristopher Neilsen.~~
The WikiNetwork project is a web application that is currently hosted on Amazon Web Services. We’ve implemented the front-end with HTML/CSS which is served by a node module called Express, which handles the requests to our web app. Additionally we’ve used a Javascript library called D3 to implement the data visualization. NodeJS acts as the middleware and the main platform for developing our application. We used MediaWiki to talk to Wikipedia by sending REStful API requests to obtain data for our application. We also use the node modules Mocha and Chai to write and run our unit tests of our javascript. 

The first feature, at the top of the webpage, a user would enter a Wikipedia page title that they would want to be the center node of the visualization. The user can also specify branches, which is the number of edges from each Wikipedia topic, and the number of hops, which determines how many levels out from the search topic that the visualization should display. Keep in mind the more branches and hops that are requested, the more complex the visualization will be, and this would also generate more requests from the Wikipedia API. Therefore we’ve imposed some limits on the number of branches and hops. After entering a topic and setting the branches and hops, click ‘Search’ to load the visualization. 

Each node within the graph represents a Wikipedia entry, with the searched topic being the center node.  The branches indicate that the Wikipedia entry is referenced by the attached node.  Selecting the node with a mouse click will highlight the node,  highlight the branches from that node, and display metadata about the node in the left sidebar. 

The left sidebar is a feature that allows the user to explore and interact with the initial visualization, which could be helpful when studying the relationships and wanting to infer further. 

Within the metadata, the name of the Wikipedia entry is displayed along with a direct link to the Wikipedia page. The metadata also contains the Categories from the Wikipedia entry, as well as a description if one exists. Additionally under Node Actions, a user can interact with the selected node within the visualization. 

Suppose a user traverses the graph and finds a node about a topic they originally wanted to search. The ‘Center Node’ button allows a user to basically treat the selected node as the ‘center’ node, and re-draw the visualization as if the user had searched for that node. 

Suppose the user does not wish to view a particular node within the visualization,  then the ‘Delete Node’ button allows a user to remove the highlighted node, along with the highlighted branches, from the visualization. 

Lastly, suppose a user traverses the graph and finds a node that they wish to expand on, yet they want to keep the existing nodes that they had searched. The ‘Expand Node’ button is a cool feature which ‘expands’ the visualization and displays the relationships for the node you had selected while expanding. 

These features should give a good overall sense of our WikiNetwork project. Thank you for watching. 
