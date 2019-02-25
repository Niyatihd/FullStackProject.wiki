## Frontend Routes and Components

Our components are organized as follows:

* Root
  * App
    * NavBar
    * (main component goes here)
    * Footer

The following routes, defined in App, will render components between NavBar and Footer.

* /
  * intro
* /login
  * SessionForm
* /signup
  * SessionForm
* /projects
  * ProjectIndex
    * ProjectIndexItem
* /projects/:project_id
  * ProjectShow / ProjectDestroy
* /projects/new
  * ProjectForm
* /projects/:projectId
  * ProjectEdit

* comments - NEED REVIEW

