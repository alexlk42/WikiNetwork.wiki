# createGraph.js

createGraph.js is the main file used to generate the JSON file that can be read by force_directed_network.js to generate the graph.

## Inputs

The file can be imported into another file or executed from the command line.
If executed from the command line, the call should be of the form
```Bash
node createGraph.js <titles> <branches> <numHops>
```
where <titles> is any number of Wikipedia article titles to make up central nodes, <branches> is a single int describing how many branches each central node should have, and <numHops> is the maximum number of hops the graph should extend from the central node.
NumHops must be the final argument.

If the file is imported, the available function is genGraphJSON.
The function takes three parameters:
1. titles - An array of Wikipedia article titles to act as center nodes
2. branches - An int describing the number of branches each non-edge node should have
3. numHops - An int describing the number of hops away from the central node

## Outputs
The file is setup so that calls from the terminal save the resulting JSON as graph.json in the working directory.
This action will not occur unless executed from the terminal.
Other programs calling the file need to handle the output.