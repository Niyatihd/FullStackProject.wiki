## HTML
* GET `/` StaticPagesController#root

## API Endpoints
### users
* POST `/api/users` - sign up

### session
* POST `/api/session` - login
* DELETE `/api/session` - log out

### projects
* GET `/api/projects` - returns all projects (project_index)
* GET `/api/projects/:id` - returns a specific project (project_show) and it's comments(comment_show)
* POST `/api/projects` - create a project (project_new/create)
* PATCH `/api/projects/:id` - edit a project (project_edit/update)
* DELETE `/api/projects/:id` - remove a project (project_destroy)

### comments - NEED REVIEW
* POST `/api/projects/comments/project_id` - comment on the project (comment_new/create)
* DELETE `/api/projects/comments/project_id` - delete a comment (comment_destroy)
* Note: comments does not include a GET route because we will have these routes render the 
  `api/projects/show.json.jbuilder` view. See [Sample State Shape](https://github.com/Niyatihd/FullStackProject/wiki/Sample-State-Shape).

### search by keywords
* GET `/api/projects/:keyword` - returns the projects that matches the keyword