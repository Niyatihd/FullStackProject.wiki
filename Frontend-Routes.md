# Frontend Routes and Components

### Our components are organized as follows:

* Root
  * App
    * NavBar
    * (main component goes here)
    * Footer

### The following routes, defined in App, will render components between NavBar and Footer.

* `/`
  * intro

* `/login`
  * SessionForm

* `/signup`
  * SessionForm

* `/projects`
  * ProjectIndex
    * ProjectIndexItem

* `/projects/:project_id`
  * ProjectShow
  * ProjectDestroy
  * `/comments` 
    * CommentIndex
      * CommentIndexItem
    * CommentDestroy

* `/projects/new`
  * ProjectNewForm

* `/projects/:projectId`
  * ProjectEditForm

### comments - NEEDS REVIEW
* `/comments/:projectId`
  * CommentNewForm

* `/comments/:projectId`
  * CommentEditForm
