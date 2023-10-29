# Jest Unit Testing Documentation

## Introduction

This document provides an overview of the unit testing setup using Jest for our project. Jest is a popular JavaScript testing framework that helps us write and run unit tests efficiently.

## Prerequisites

Before you start running Jest unit tests, make sure you have the following prerequisites installed:

- Node.js: Ensure Node.js is installed on your system. You can download it from [nodejs.org](https://nodejs.org/).
Getting Started
- Clone the Repository: If you haven't already, clone the project repository to your local machine.



## shell

- cd your-project-directory 
- `npm i jest-cli -g` and `npm install`

## Running Unit Tests

We use Jest to run unit tests. To run the tests, use the following command:

## shell

`jest index.test.js`

- This command will start Jest, testing your index.test.js file in root directory. You can test any test file with this `jest` command followed by your file name.

## Writing Unit Tests

- The naming convention for test files is as follows: `test.js` or `spec.js.` For example, `index.test.js` contains tests for `index.js.`

## Creating a Test

- In the test file, import the module you want to test and Jest functions.

`const myFunction = require('./myFunction');`
- Write test cases using Jest's testing functions. Example:

`test('Addition function adds two numbers correctly', () => {
  expect(myFunction.add(2, 3)).toBe(5);
});`

![code4](https://github.com/khalidhasananik/CSE327-Group-7/assets/83982215/65701e22-c87a-40db-bf8f-124d78e0edcd)

## Running Tests

Once you've written your tests, you can run them using the `jest` command, as mentioned earlier.

![image](https://github.com/khalidhasananik/CSE327-Group-7/assets/83982215/fee86245-cde5-4e32-adf2-12f21f360442)

## Conclusion

Unit testing is a crucial part of our development process, and Jest makes it easy to write and run tests. Ensure you maintain and update your tests as the codebase evolves to ensure reliable and maintainable software. For more information on `Jest` and its capabilities, refer to the `[official Jest documentation]` `(https://jestjs.io/).`
Please follow these guidelines to ensure that your Jest unit tests are well-documented and easily accessible to all team members working on the project.