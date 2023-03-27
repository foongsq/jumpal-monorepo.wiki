**What was done in this revamp:**
* Frontend:
  * Refactor CSS files to use emotion styled to combine all the view components together
  * Abstract out business logic from react components using hooks (to be the controller)
  * Abstract out the use of modals into hooks
  * Show/Hide components using CSS to optimize number of re-renders
* Backend:
  * Add a data processing layer with defined schema for input and output of the layer
  * Review database schema and design a ui-agnostic model
  * Caching results of get requests into localStorage to improve page performance
  * Add admin scripts to alter database whenever making changes to API
* Release:
  * Separate out 2 different environments for testing and actual data
  * Add CICD pipeline for running tests and compiling before deploying to firebase

**High level architecture diagram:**
![IMG_2499BE9C463D-1](https://user-images.githubusercontent.com/65641198/227892448-92a6a3e7-23d2-4622-b2cc-140f5471c431.jpeg)


**Backlog for next iteration:**
* Add UI screen diffing tests for react components
* Abstract common ui components into ui package in monorepo
* Add system testcases for frontend
* Firebase unit tests
* Figure out how to handle authentication, how to make sure user is logged in at every page.

