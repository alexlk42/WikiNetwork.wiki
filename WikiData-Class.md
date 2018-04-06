
## Overview of this Class

An important design choice we have made is to create a class called WikiData that will interface with the MediaWiki API (that's the API Wikipedia uses). This class will be a collection of static methods that make https GET calls to the MediaWiki API and provide an asynchronous means of handling the output from the API.

## Design Choices for this Class:

**Design Choice:** Should this class use the new ES6 class syntax? I think it should because the new syntax is more readable.

**Design Choice:** Will this class be its own Node module? Yes, this class is important and may also be large, so it should have its own source file and be its own Node module that the rest of the app can require in.

**Design Choice:** How should WikiData make https calls? Right now we are using the standard *https* Node module to make the calls. This seems reasonable, as this class only fetches data from MediaWiki (it only needs to use GET, which is simple). If we discover we need something more robust, we can look into the *request* module.

**Design Choice:** Should WikiData use callbacks or Promises? For now we are using callbacks because it's the most intuitive approach. We may iterate on this and arrive at Promises if it turns out that that's the better solution.