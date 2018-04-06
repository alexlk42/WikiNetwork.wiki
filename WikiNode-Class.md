# WikiNode

## Description

The WikiNode class acts as a bridge between the methods created in the WikiData class and the actual graph that will be displayed in the app.
Each instance of the class is a "node" in the graph.
It should therefore carry all the relevant information for a given Wikipedia page, which is retrieved using the WikiData class.
It was decided that the WikiNode class should generally be agnostic towards the Wikipedia API.
All data retrieval and parsing occurs in the WikiData class and the WikiNode class assumes that it will receive data in the proper format.

## Features

* Each WikiNode instance has the following attributes:
  * title - The name of the Wikipedia page, must be provided to create the instance (string)
  * branches - The number of edges that should be created when the node is expanded (int)
  * forwardLinks - An array of WikiNode instances that are connected to this instance (array)
  * categories - An array of categories that describe this node (array)
  * categoryNum - The number of categories that should be retrieved (int)
  * description - A short description of the Wikipedia page (string)
* The WikiNode class has various methods for updating the attributes, including one for generating the nodes of forwardLinks
* WikiNode has a method that takes an array of nodes and produces a JSON file that is usable by the graph.