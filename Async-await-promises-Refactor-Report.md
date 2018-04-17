
## Summary of Refactor

Initially, we decided that we would use callbacks throughout our backend NodeJS code. However, the code became difficult to manage and after seeing Dr. Anderson's lecture on async/await, it made sense to refactor. So, now we use Promises in WikiData, meaning when you make an API call to Wikipedia, you get a promise back. Now you can use await, which WikiNode does. This makes the backend code much easier to write and read. All unit tests have been fixed to reflect this refactor.

## Files most Changed

* WikiData &mdash; This class now returns Promises and does not use callbacks, with the exception of callAPI(), which should not be called directly anyway.

* WikiNode &mdash; This class now makes use of async/await when it makes calls with WikiData, which cleans it up quite a bit and makes it more readable.