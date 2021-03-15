## Introduction
The todo app was tested by using Jasmine.
Jasmine is an open-source testing framework for JavaScript.
To start the test simply start the SpecRunner.html file located in the application main directory in the test folder.
To create or modify tests open and modify the ControllerSpec.js file located in the same directory.


## New Features Tested
In order to carry out automatic Jasmine testing, writing additional tests to already existing ones was necessary. Based on existing test strategies new tests were added. The newly written test was to check the following.

* should show entries on start-up
* should show active entries
* should show completed entries
* should highlight "All" filter by default
* should highlight "Active" filter when switching to the active view
* should toggle all todos to completed
* should update the view
* should add a new todo to the model
* should remove an entry from the model

## Stages of Carrying out the Test
* **arrange** Setting up some data to test against
* **act** - Take action base on my data
* **assert** - Expectation of the test

## Screenshot of the Successful test

![screenshot of test](https://github.com/Ojay-webspecialist/Todo-List-App/blob/master/screenshots/testing_screenshots.png)