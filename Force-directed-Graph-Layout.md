## Overview

This document describes design choices for our network visualization -- from the JSON input to the graph layout chosen. This prototype currently lives on the [`graph_vis`](https://github.com/alexlk42/WikiNetwork/tree/graph_vis) branch. 

To run this prototype, pull down the branch. If you have python installed, you can run `python -m SimpleHTTPServer`. Then on your browser, navigate to the location your server has been initialized at, and load the `force_directed.html` file.

## Design Choices:

* **Design Choice #1**: JSON (`example.json` in the branch above) is currently lightweight just containing `nodes`, an array of JSON objects each with the single attribute "id", and `links`, an array of JSON objects containing "source" and "target" attributes that describe the links between nodes.
  * Benefits of this approach: it's relatively easy to understand, and additional attribute can be added to each object within `nodes` and `links` to be used int he future for tool tips, node color, link strength, etc.

* **Design Choice #2**: We chose D3 for our graph visualization since it is familiar to me, and relatively popular for web-based visualizations. It may not scale well if our networks grow quite large, and we may want to consider another framework like [Sigma.js](http://thewhyaxis.info/hairball/).

* **Design Choice #3**: Our graph layout is the [force-directed](https://bl.ocks.org/mbostock/4062045). This was our idea from our team discussions early on. 
  * There are some cons to this design choice, particularly as the number of nodes and edges increases, our visualization will become less understandable. This means we will have to think about limits to the number of nodes observed, possibly via filters by node attribute.
  * This is a traditional way of viewing the graph though, and because of this might me more user-friendly and understandable at first. 
  * Also, any type of tree visualization (e.g. [Circular Packing](http://mbostock.github.io/d3/talk/20111116/pack-hierarchy.html), [Radial Tree](https://bl.ocks.org/mbostock/4063550), or [Collapsible Tree](https://bl.ocks.org/mbostock/4063570)) would not be appropriate for us since loops may be present in our data (page `A` references `B`, which references `A`). 
  * Possible other layouts could include: [Hierarchical Edge Bundling](http://mbostock.github.io/d3/talk/20111116/bundle.html) which would potentially help us with our large network, but impacts future user stories such as centering the view on a particular node. Also, ["Fruchterman Reingold"](http://allthingsgraphed.com/2014/08/28/facebook-friends-network/), is not (I believe?) implemented in D3, but would help with readability at scale.


