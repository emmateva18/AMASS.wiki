## Contents:
1. [Introduction](#introduction)
2. [Definitions](#definitions)
3. [Entry and exit criteria](#criteria)
4. [Objectives and tasks](#objandtasks)
5. [Approach](#approach)
6. [Testing process](#testingprocess)
7. [Estimation](#estimation)
***
<a name="introduction"></a>
## 1. Introduction
This document provides a plan to test a console-based application. The project is a C++ application used by schools mostly. The application enables users to:
* To create and organise school projects
* To manage teams consinting of students
* To store the data on a separate server

<a name="definitions"></a>
## 2. Definitions
### AMASS: Accumulated Management Area for Safe Storage

<a name="criteria"></a>
## 3. Entry and exit criteria
* ### Entry criteria
  * Software requirements are provided
  * Functionality is deployed on environment
  * Required access is provided
  * Test procedures defined
  * Completion of Unit testing
  * Code freeze
* ### Exit criteria
  * All happy paths are covered
  * All prio1 test cases are executed and pass
  * There are no blocking or critical severity defects
  * When Issue checklist is 90% covered
  * When time runs out

<a name="objandtasks"></a>
## 4. Objectives and tasks
* ### Objectives
The test objectives are to verify the functionalities of the game to guarantee all of them in a real business environment.<br>
The test plan aims to define entry and exit criteria, time constraints, role responsibilities, problem reporting and coordinating all necessary testing and control activities.
* ### Tasks
The main tasks that will be completed in accordance with the test objectives will be:
  * Performing a detailed analysis of the application functionalities
  * Setting the appropriate testing levels and types\
  * Executing Unit tests

<a name="approach"></a>
## 5. Approach
This section describes all of the major activities and techniques that are used to test.
  * Functional testing
  * Usability testing

<a name="testingprocess"></a>
## 6. Testing process
#### Unit Testing- We used Visual Studio 2019 for the unit testing of our project. This allowed us to test our functions automatically. <br>
  * Example of Unit testing: <br>
![unitTesting](https://user-images.githubusercontent.com/58329141/110242319-32bf8e00-7f5e-11eb-811b-a69f5e3a4126.png)

#### Manual testing
  * Here you can see our test suites: [Manual tests](https://codingburgas-my.sharepoint.com/:x:/g/personal/emmateva18_codingburgas_bg/EX0m1Ka9b9xLqE4xhD4aZCUBXDdlQumLKcP2LIt_CZW1aQ?e=46tdfQ)

<a name="estimation"></a>
## 7. Estimation
Task|Type|Complexity|Order|Days
------------ | ------------- | ------------- | ------------- | -------------
Test plan | Independent| 3| 1| 1
Test Report | Independent| 4| During the whole process| -
Bug Report | Independent| 4| During the whole process| -
Manual Testing | Dependent| 4| During the whole process| -
Unit Testing | Dependent| 3| During the whole process| -
#### Total count of days: 6