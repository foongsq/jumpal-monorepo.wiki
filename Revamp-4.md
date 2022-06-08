Goals for this revamp:

- refactor css files to use emotion styled to combine all the view components together
- abstract out business logic from react components using hooks (to be the controller)

- add a data processing layer with defined schema for input and output of the layer
- review database schema and design a ui-agnostic model
- abstract out the use of tables to be cleaner and less duplicate of code
- abstract out the use of modals also
- use a dataloader-like construct for organizing fetching of data.
- figure out how to handle authentication, how to make sure user is logged in at every page.
- abstract out callbacks into delegates (objects or functions)
- separate out 2 different environments for testing and actual data
- plan a release cycle so that only after feature has been sufficiently tested, then release to actual
- abstract common ui components into ui package in monorepo
- add system testcases for frontend
- firebase unit tests
- add CICD pipeline for running tests and compiling before deploying to firebase
