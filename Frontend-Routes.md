# Frontend Routes and Components

## Components tree:

* Root
  * App
    * NavBar
      * logout
      * search bar
      * link to projects
    * (main component goes here)
    * Footer
      * github
      * linkedIn
      * AboutUS, etc.,

### Routes to be render components between NavBar and Footer.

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
