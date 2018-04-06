# WikiNetwork: About

## Motivation
Wikipedia's blue links are an iconic feature of the website. 
Hyperlinks are hardly unique to the site, but Wikipedia's use of them is particularly famous in that each link corresponds to a different Wikipedia entry. 
It is a common experience to travel from one page to another, following a winding path of unlikely connections between seemingly incompatible topics.
The feature is indicative of a *network* of Wikipedia entries with each topic connecting countless others, forming chains, loops, and [spirals towards the "Philosophy" entry](https://en.wikipedia.org/wiki/Wikipedia:Getting_to_Philosophy).
While we informally experience this network all the time as users, it can be difficult to visualize more than a 
single link or chain at a time.
Our project hopes to present the meta-data of Wikipedia in such a way that the user can easily visualize how various topics connect and link to each other.

## Goals
The current vision of the project to create a web app that allows the user to begin by searching for a Wikipedia entry, creating a central node of a graph.
From there, the user should be able to add some number of edges to the graph connecting other nodes representing pages linked by the original page.
This can be continued ad infinitum on other nodes, building a massive graph of the underlying Wikipedia network of pages.

Some of the key features include:
* The user can set the number of edges generated when a node is expanded, with priority given to pages with more similar themes.
* The user can select a node to see basic information about the page.
* The user can easily access the Wikipedia page represented by each node.
* The user can navigate, zoom, and generally adjust the presentation of the data.
* Several other features described in our user stories.

## Uses
The primary use of this app would be purely for satisfying curiosity.
Wikipedia covers a seemingly unlimited number of topics and it is an interesting question to ask how everything is connected.
Some research might actually benefit from this project as well.
It could be easier to explore Wikipedia at a very high level, visual representation. 
Finally, it is possible that the app might be valuable for research on Wikipedia itself.
An efficient representation of Wikipedia meta-data could be valuable in describing the structure and scope of Wikipedia.