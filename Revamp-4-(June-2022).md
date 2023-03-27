What was done in this revamp
- [Done] refactor css files to use emotion styled to combine all the view components together
- [Done] abstract out business logic from react components using hooks (to be the controller)
- [Done] add a data processing layer with defined schema for input and output of the layer
- [Done] review database schema and design a ui-agnostic model
- [Done] abstract out the use of modals also
- [Done] separate out 2 different environments for testing and actual data
- [Done] add CICD pipeline for running tests and compiling before deploying to firebase
- [Done] caching of data from previous fetches to improve page performance
- [Done] Add admin scripts to alter database whenever making changes to API

- [won't fix] abstract out the use of tables to be cleaner and less duplicate of code
- [won't fix] use a dataloader-like construct for organizing fetching of data.
- [Wont fix] abstract out callbacks into delegates (objects or functions)

Backlog for next iteration:
- [] Add UI screen diffing tests for react components
- [] plan a release cycle so that only after feature has been sufficiently tested, then release to actual
- [] abstract common ui components into ui package in monorepo
- [] add system testcases for frontend
- [] firebase unit tests
- [] figure out how to handle authentication, how to make sure user is logged in at every page.

