
**Note:** This class had a major refactor so that it now returns Promises and does not use callbacks. callAPI() is the only method that uses a callback in this class, and it should stay that way. If JS classes supported private, callAPI() would probably be private.

**Note:** This class had a minor refactor involving the Promises it returns. The Promises now will call their reject() function if there is an error. We use try/catch to detect any errors and then call reject(err) in the catch. This is an effort to reduce the number of uncaught exceptions. WikiNode can catch these rejects and report them to the console.

## Overview of this Class

An important design choice we have made is to create a class called WikiData that will interface with the MediaWiki API (that's the API Wikipedia uses). This class will be a collection of static methods that make https GET calls to the MediaWiki API and provide an asynchronous means of handling the output from the API.

## Design Choices for this Class:

**Design Choice:** Should this class use the new ES6 class syntax? I think it should because the new syntax is more readable.

**Design Choice:** Will this class be its own Node module? Yes, this class is important and may also be large, so it should have its own source file and be its own Node module that the rest of the app can require in.

**Design Choice:** How should WikiData make https calls? Right now we are using the standard *https* Node module to make the calls. This seems reasonable, as this class only fetches data from MediaWiki (it only needs to use GET, which is simple). If we discover we need something more robust, we can look into the *request* module.

**Design Choice:** Should WikiData use callbacks or Promises? We switched from using callbacks to using Promises. This is because the callbacks where getting out of hand and things that should have been simple to write were becoming difficult. We are using Promises so that we can use async/await in our backend code. This makes the same code much easier to express.