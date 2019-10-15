# Guide on how to test

## Infrastructure around testing
We use [Jest](https://jestjs.io) as our test runner.

## How to run tests
Generally speaking, if you you made changes to your code/tests, you will have to feed `Jest` the `-u` option. 

So, instead of running `yarn test`, you will have to run `yarn test:update`