## Unit Tests Overview

We use Mocha/Chai for creating our unit tests. You can invoke them all with ```npm test``` from the project's directory in a terminal window. Many of these tests require an internet connection as the tests fetch some data from Wikipedia. Below, the unit tests will be listed grouped by the Node module they belong to. A check mark next to the test case means it's passing.

### Test Passing of Total: <br>
27 passing out of 27 total.

## createGraph Module

This is a helper module that can generate a D3 compatible JSON graph.

### Unit Tests Location: <br>
```test/createGraph-test.js```

### Test Cases: <br>
createGraph <br>
✓ should create an appropriate JSON file <br>

## wikiData Module

WikiData is the class that gets data from the MediaWiki API. It's unit tests make sure that each call works as expected, using expect() to verify the correctness of the fetched data from Wikipedia.

### Unit Tests Location: <br>
```test/wikiData-test.js```

### Test Cases: <br>
wikiData <br>
✓ should run callback when call returns <br>
✓ should return 0 links <br>
✓ should return 1 link <br>
✓ should return 5 links <br>
✓ should return 500 links <br>
✓ should return 0 categories <br>
✓ should return 1 category <br>
✓ should return 5 categories <br>
✓ should return 50 categories <br>
✓ should return the correct description for the CS page <br>
✓ should return the correct URL for the CS page <br>

## wikiNode Module

WikiNode objects represent a Wikipedia node, i.e. a Wikipedia page.

### Unit Tests Location: <br>
```test/wikiNode-test.js```

### Test Cases: <br>
wikiNode <br>
✓ should construct a node with a given title, 0 branches, and empty attributes <br>
✓ should find its url <br>
✓ should be able to have its branch number changed <br>
✓ should find links when branches is set to non-0 <br>
✓ should be able to have its category number changed <br>
✓ should not find categories when categoryNum is set to 0 <br>
✓ should find categories when categoryNum is set to non-0 <br>
✓ should return a string when findDescription is called <br>
✓ should not find links when branches is set to 0 <br>
✓ should not crash when createIDArr is given an empty array <br>
✓ should create an array with the correct number of elements when createIDArr is given an empty array <br>
✓ should not crash when createLinksArr is given an empty array <br>
✓ should create an array with the correct number of elements when createLinksArr is given an empty array <br>
✓ should not crash when createLinksArr is given an empty array <br>
✓ should create an array with the correct number of elements when createLinksArr is given an empty array <br>