## Unit Tests Overview

We use Mocha/Chai for creating our unit tests. You can invoke them all with ```npm test``` from the project's directory in a terminal window. Many of these tests require an internet connection as the tests fetch some data from Wikipedia. Below, the unit tests will be listed grouped by the Node module they belong to. A check mark next to the test case means it's passing.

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