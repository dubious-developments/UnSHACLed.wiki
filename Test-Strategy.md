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
This section specifies what is in the scope for the tests, based on the scope of the project.
## In Scope
As our entire project is a client-side web application, the whole front-end and all of it's functionalities should be tested. 

# Test Approach
## Test Types
This section describes the different test types and the tools used to execute them. A build will fail if one of the tests fails.

### Unit Testing
Unit tests are tests that verify the implementation of software elements in isolation. As TypeScript is our main language, we use JasmineJS as the framework and KarmaJS as the test runner. The unit tests are automatically run every time the project is built. Building will fail if a single unit test fails. 

### End-to-end Testing
End-to-end testing tests the application by automating front-e


### Summary
| **Type**     | **Definition**   | **Tools**  | **Execution/Timing** |
| ------------ |:----------------:| ----------:| --------------------:|
| **Unit** | Testing that verifies the implementation of software elements in isolation. | Framework: JasmineJS -- Runner: KarmaJS | Upon implementing new methods. |
| **End-to-end** |  Testing an integrated hardware and software system to verify that the system meets required functionality. | Selenium Webdriver | Upon implementing new functionalities. |
| **Acceptance** | Testing based on acceptance criteria to enable the customer to determine whether or not to accept the system. | User Acceptance Testing | In week 7 and 9 (more on this later) |
| **Performance** | Testing to confirm that the system meets required performance. | JMeter | Upon implementing new functionalities. |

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
| ------------ |:----------------|
| **Preconditions** | None |
| **Postconditions** | Contact information is displayed |
| **Normal flow** | <ol><li>User clicks on "Contact".</li><li>User sees contact information</li></ol>  |
| **Alternative flows** | -- | 

* **Link to gitHub repository**

| Description | Link to UnSHACLed GitHub repository |
| ------------ |:----------------|
| **Preconditions** | None |
| **Postconditions** | User has been referred to UnSHACLed Github repository. |
| **Normal flow** | <ol><li>User clicks on GitHub logo.</li><li>User is referred to UnSHACLed GitHub repository.</li></ol> |
| **Alternative flows** | -- | 

* **Link to latest release notes**

| Description | Link to latest release notes |
| ------------ |:----------------|
| **Preconditions** | None |
| **Postconditions** | User has been referred to latest release notes. |
| **Normal flow** | <ol><li>User clicks on release button (button that indicates the latest release version).</li><li>User is referred to latest release notes.</li></ol> |
| **Alternative flows** | -- | 

* **Login without authentication/authorization**

| Description | Login without authentication/authorization |
| ------------ |:----------------|
| **Preconditions** | None |
| **Postconditions** | User is "logged in", i.e. has loaded the visual editor. |
| **Normal flow** | <ol><li>User clicks on UnSHACLed symbol.</li><li>User sees login page.</li><li>User fills in random login information</li><li>User clicks on "Login".</li><li>User is "logged in".</li></ol> |
| **Alternative flows** | <ol><li>User clicks on UnSHACLed symbol.</li><li>User sees login page.</li><li>User forgets to fill in a field </li><li>User clicks on "Login".</li><li>An error message is displayed for the corresponding field.</li></ol> | 

* **Logout without authentication/authorization**

| Description | Logout without authentication/authorization |
| ------------ |:----------------|
| **Preconditions** | User is "logged in". |
| **Postconditions** | User is "logged out".  |
| **Normal flow** | <ol><li>User clicks on "Logout".</li><li>User sees login page.</li></ol> |
| **Alternative flows** | -- | 

* **Filter building blocks**

| Description | Filter building blocks |
| ------------ |:----------------|
| **Preconditions** | User is "logged in". |
| **Postconditions** | Building blocks have been filtered according to search string. |
| **Normal flow** | <ol><li>Enters a search string in search bar.</li><li>Building blocks are filtered according to search string, i.e. user sees filtered results.</li></ol> |
| **Alternative flows** | -- | 

* **Drag nodes**

| Description | Drag nodes |
| ------------ |:----------------|
| **Preconditions** | User is "logged in". |
| **Postconditions** | Node has been dragged. |
| **Normal flow** | <ol><li>User clicks on a node</li><li>User drags this node.</li></ol> |
| **Alternative flows** | -- | 

## Sprint 3

* Display information about app
* Display contact information
* Link to UnSHACLed GitHub repository
* Link to latest release notes
* Login without authentication/authorization
* Logout without authentication/authorization
* Filter building blocks
* Drag nodes

* **Import graph**

| Description | Import graph |
| ------------ |:----------------|
| **Preconditions** | User is "logged in". |
| **Postconditions** | Graph has been imported (and displayed). |
| **Normal flow** | <ol><li>User clicks on "Import Graph"</li><li>A file picker pops up.</li><li>User selects a file. </li><li>User opens the file.</li><li>The file is loaded.</li></ol> |
| **Alternative flows** | -- | 

* **Save graph**

| Description | Save graph |
| ------------ |:----------------|
| **Preconditions** | User is "logged in". |
| **Postconditions** | Graph has been downloaded as file. |
| **Normal flow** | <ol><li>User clicks on "Save Graph".</li><li>User selects graph from drop down menu.</li><li>User clicks save.</li><li>The file containing the encoded graph is downloaded.</li></ol> |
| **Alternative flows** | -- | 

* **Hide the sidebar**

| Description | Hide the sidebar |
| ------------ |:----------------|
| **Preconditions** | User is "logged in". |
| **Postconditions** | The sidebar has been hidden |
| **Normal flow** | <ol><li>User clicks on the sidebar icon.</li><li>The sidebar collapses.</li></ol> |
| **Alternative flows** | -- | 

* **Delete selected node**

| Description | Delete selected node |
| ------------ |:----------------|
| **Preconditions** | User is "logged in". |
| **Postconditions** | The selected node has been deleted. |
| **Normal flow** | <ol><li>User selects a node.</li><li>User clicks on the garbage can icon.</li><li>The selected node is deleted.</li></ol> |
| **Alternative flows** | <ol><li>User selects nothing.</li><li>User clicks on the garbage can icon.</li><li>Nothing happens.</li></ol> | 

* **Undo last change**

| Description | Undo last change |
| ------------ |:----------------|
| **Preconditions** | <ol><li>User is "logged in".</li><li>User has made a change to the graph structure (i.e. has created a new node or has changed the content of an existing node) since he/she has logged in that has not yet been undone.</li></ol> |
| **Postconditions** | The last change has been made undone. |
| **Normal flow** | <ol><li>User clicks on the undo button (arrow pointing left).</li><li>The most recent change made to the graph structure is undone.</li></ol> |
| **Alternative flows** | -- | 

* **Redo last change**

| Description | Redo last change |
| ------------ |:----------------|
| **Preconditions** | <ol><li>User is "logged in".</li><li>User has recently undone a change to the graph structure.</li></ol> |
| **Postconditions** | The change that was most recently undone has been redone. |
| **Normal flow** | <ol><li>User clicks on the redo button (arrow pointing right).</li><li>The change that was most recently undone is redone.</li></ol> |
| **Alternative flows** | <ol><li>User makes another change to the graph structure.</li><li>User clicks on the redo button (arrow pointing right).</li><li>Nothing happens as the change was overwritten.</li></ol> | 

* **Take snapshot**

| Description | Take snapshot |
| ------------ |:----------------|
| **Preconditions** | User is "logged in". |
| **Postconditions** | A new window has opened containing a snapshot of the graph structure. |
| **Normal flow** | <ol><li>User clicks on the camera icon.</li><li>A new window has opened containing a snapshot of the graph structure.</li></ol> |
| **Alternative flows** | -- | 

* **Zoom in**

| Description | Zoom in |
| ------------ |:----------------|
| **Preconditions** | User is "logged in". |
| **Postconditions** | The editor has zoomed in. |
| **Normal flow** | <ol><li>User clicks on the zoom-in button.</li><li>The editor zooms in where the canvas was previously focused.</li></ol> |
| **Alternative flows** | -- | 

* **Zoom out**

| Description | Zoom out |
| ------------ |:----------------|
| **Preconditions** | User is "logged in". |
| **Postconditions** | The editor has zoomed out. |
| **Normal flow** | <ol><li>User clicks on the zoom-out button.</li><li>The editor zooms out where the canvas was previously focused.</li></ol> |
| **Alternative flows** | -- | 

* **Fullscreen**

| Description | Fullscreen |
| ------------ |:----------------|
| **Preconditions** | User is "logged in". |
| **Postconditions** | The canvas view is zoomed out to contain the entire graph structure. |
| **Normal flow** | <ol><li>User clicks on the fullscreen icon.</li><li>The editor zooms so that the view now encompasses the entire graph structure.</li></ol> |
| **Alternative flows** | -- | 

* **Detail**

| Description | Detail |
| ------------ |:----------------|
| **Preconditions** | User is "logged in". |
| **Postconditions** | The canvas view has assumed its original depth. |
| **Normal flow** | <ol><li>User clicks on the small screen icon.</li><li>The editor assumes the depth at which the user first entered the editor; i.e. its standard depth.</li></ol> |
| **Alternative flows** | -- | 

* **Create node by dragging building block**

| Description | Create node by dragging building block |
| ------------ |:----------------|
| **Preconditions** | User is "logged in". |
| **Postconditions** | A new node of the respective type has been created. |
| **Normal flow** | <ol><li>User clicks on a building block and keeps the mouse button pressed down.</li><li>User drags the building block onto the canvas.</li><li>User releases the mouse button.</li><li>An empty node of the type represented by the building block has been created on the canvas.</li></ol> |
| **Alternative flows** | <ol><li>User clicks on a building block and keeps the mouse button pressed down.</li><li>User releases the building block before reaching the canvas.</li><li>No new node is created.</li></ol> | 

* **Edit node field**

| Description | Edit node field |
| ------------ |:----------------|
| **Preconditions** | <ol><li>User is "logged in".</li><li>At least one node is present on the canvas.</li></ol> |
| **Postconditions** | A node field has been altered (for this sprint, altered is synonymous with emptied). |
| **Normal flow** | <ol><li>User double clicks on a node field.</li><li>User types anything into the field.</li><li>User leaves the field.</li><li>The field is emptied.</li></ol> |
| **Alternative flows** | -- | 

## Sprint 4

* Display information about app
* Display contact information
* Link to UnSHACLed GitHub repository
* Link to latest release notes
* Login without authentication/authorization
* Logout without authentication/authorization
* Filter building blocks
* Drag nodes
* Save graph
* Hide the sidebar
* Delete selected node
* Undo last change
* Redo last change
* Take snapshot
* Zoom in
* Zoom out
* Fullscreen
* Detail
* Edit node field
* **Import data graph**

| Description | Import data graph |
| ------------ |:----------------|
| **Preconditions** | User is "logged in". |
| **Postconditions** | Data graph has been imported and displayed. |
| **Normal flow** | <ol><li>User clicks on "Import Data Graph"</li><li>A file picker pops up.</li><li>User selects a file. </li><li>User opens the file.</li><li>The file is loaded and displayed.</li></ol> |
| **Alternative flows** | -- | 

* **Import shapes graph**

| Description | Import shapes graph |
| ------------ |:----------------|
| **Preconditions** | User is "logged in". |
| **Postconditions** | Shapes graph has been imported and displayed. |
| **Normal flow** | <ol><li>User clicks on "Import Shapes Graph"</li><li>A file picker pops up.</li><li>User selects a file. </li><li>User opens the file.</li><li>The file is loaded and displayed.</li></ol> |
| **Alternative flows** | -- | 

* **Check conformance errors**

| Description | Check conformance errors |
| ------------ |:----------------|
| **Preconditions** | User is "logged in". |
| **Postconditions** | A message has been displayed containing active violations. |
| **Normal flow** | <ol><li>User clicks on "Check conformance errors" when a shapes graph and a non-conforming data graph have been loaded.</li><li>A message is displayed showing the active violations.</li></ol> |
| **Alternative flows** | <ol><li><ol><li>User clicks on "Check conformance errors" when no shapes graphs have been loaded.</li><li>A message is displayed showing "No conformance errors."</li></ol></li><li><ol><li>User clicks on "Check conformance errors" when a shapes graph and a conforming data graph have been loaded.</li><li>A message is displayed showing "No conformance errors."</li></ol></li></ol> | 
