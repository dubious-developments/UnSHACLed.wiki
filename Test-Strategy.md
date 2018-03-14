# Purpose
This document details our testing approach. It's aim is to create a shared understanding of the approach and tools we are going to use with respect to testing. 

# Guiding Principles
The main principle of our testing strategy is shared responsibility. As everybody is going to write code at some point, it's important everybody not only writes testable code but also writes test for them. All types of tests (unit, integration, acceptance, regression, performance) should be automated. Manual testing will of course also play an important role in that your tests can not cover every possibility, and it will allow programmers to come up with new tests and improve their work. 

In order not to fall behind on testing, tests should be implemented as soon as possible, which would make implementing new stuff easier without 'breaking' previously written code. Apart from testing as early as possible, it also needs to be done as often as possible, in order to find as much defects before continuing development. In general, the test cases and testing code should have the same priority as 'normal' code. This is summarized down below. 

* Shared Responsibility
* Test Automation
* Test Often and Early

# Quality and Test Objectives
| Attribute     | Description   | Measure and Target  | Priority |
| ------------- |:-------------:| -------------------:| --------:|
| **Correctness**     | All implemented features and functions work as intended. | 100% completion of all features. |               Very High |          |
| **Integrity**     | Prevent unauthorized access, protect privacy of entered data, prevent information loss     |   All access will be via HTTPS over a secured connection.   | Very High |
| **Maintainability** | How easy it is to add features, release changes or repair defects. |  Code Duplication < 7% *** Unit Test Coverage > 80% *** Method Length < 20 lines | Very High | 
|**Availability** | Percentage of planned-up time that the system should be operational. | 99.99% availability of web application | High |
|**Performance**| Expected performance of a general user request | Response Time < 200ms | High |

# Test Scope

# Test Approach
## Test Types
| **Type**     | **Definition**   | **Tools**  | **Execution/Timing** |
| ------------ |:----------------:| ----------:| --------------------:|
| **Unit** | Testing that verifies the implementation of software elements in isolation. | Framework: JasmineJS -- Runner: KarmaJS | Upon implementing new methods. |
| **Integration/Functional** |  Testing an integrated hardware and software system to verify that the system meets required functionality. | Selenium Webdriver | Upon implementing new functionalities. |
| **Acceptance** | Testing based on acceptance criteria to enable the customer to determine whether or not to accept the system. | User Acceptance Testing | In week 7 and 9 (more on this later) |
| **Performance** | Testing confirm that the system meets required performance. | 

# Functional Tests

## Sprint 1
## Sprint 2

* **Display information about app**

| Description | Display information about app |
| ------------ |:----------------|
| **Preconditions** | None |
| **Postconditions** | Information is displayed |
| **Normal flow** | <ol><li>User clicks on "About".</li><li>User sees information about app.</li></ol> |
| **Alternative flows** | -- | 

* **Display contact information**

| Description | Display contact information |
| ------------ |:----------------:|
| **Preconditions** | None |
| **Postconditions** | Contact information is displayed |
| **Normal flow** | <ol><li>User clicks on "Contact".</li><li>User sees contact information</li></ol>  |
| **Alternative flows** | -- | 

* **Link to gitHub repository**

| Description | Link to UnSHACLed GitHub repository |
| ------------ |:----------------:|
| **Preconditions** | None |
| **Postconditions** | User has been referred to UnSHACLed Github repository. |
| **Normal flow** | <ol><li>User clicks on GitHub logo.</li><li>User is referred to UnSHACLed GitHub repository.</li></ol> |
| **Alternative flows** | -- | 

* **Link to latest release notes**

| Description | Link to latest release notes |
| ------------ |:----------------:|
| **Preconditions** | None |
| **Postconditions** | User has been referred to latest release notes. |
| **Normal flow** | <ol><li>User clicks on release button (button that indicates the latest release version).</li><li>User is referred to latest release notes.</li></ol> |
| **Alternative flows** | -- | 

* **Login without authentication/authorization**

| Description | Login without authentication/authorization |
| ------------ |:----------------:|
| **Preconditions** | -- |
| **Postconditions** | -- |
| **Normal flow** | -- |
| **Alternative flows** | -- | 

* **Logout without authentication/authorization**

| Description | Logout without authentication/authorization |
| ------------ |:----------------:|
| **Preconditions** | -- |
| **Postconditions** | -- |
| **Normal flow** | -- |
| **Alternative flows** | -- | 

* **Filter building blocks**

| Description | Filter building blocks |
| ------------ |:----------------:|
| **Preconditions** | -- |
| **Postconditions** | -- |
| **Normal flow** | -- |
| **Alternative flows** | -- | 

* **Drag nodes**

| Description | Drag nodes |
| ------------ |:----------------:|
| **Preconditions** | -- |
| **Postconditions** | -- |
| **Normal flow** | -- |
| **Alternative flows** | -- | 

* **Import graph**

| Description | Import graph |
| ------------ |:----------------:|
| **Preconditions** | -- |
| **Postconditions** | -- |
| **Normal flow** | -- |
| **Alternative flows** | -- | 

* **Save graph**

| Description | Save graph |
| ------------ |:----------------:|
| **Preconditions** | -- |
| **Postconditions** | -- |
| **Normal flow** | -- |
| **Alternative flows** | -- | 
