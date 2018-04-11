# createGraph.js

createGraph.js is the main file used to generate the JSON file that can be read by force_directed_network.js to generate the graph.

## Inputs

The file can be imported into another file or executed from the command line.
If executed from the command line, the call should be of the form
```Bash
node createGraph.js <titles> <branches>
```
where <titles> is any number of Wikipedia article titles to make up central nodes and <branches> is a single int describing how many branches each central node should have.
Branches must be the final argument.
Later work may allow multiple values of branches to be given, one for each central node.

If the file is imported, the available function is genGraphJSON.
The function takes three parameters:
1. titles - An array of Wikipedia article titles to act as center nodes
2. branches - An int describing the number of branches each central node should have
3. callback - The callback to be executed with the resulting JSON at the end of the method call

## Outputs
The file is setup so that calls from the terminal save the resulting JSON as graph.json in the working directory.
This action is performed as the callback of genGraphJSON and will not occur unless executed from the terminal.
Other programs calling the file need to handle the output in the given callback.