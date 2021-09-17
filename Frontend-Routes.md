# User-facing routes

## `/`
This is the home page for logged out users. This displays infographic and relevant links highlighting the features of the website. This log-in and signup buttons will be readily available.
### Home page
* `GET /`



## `/login`
This page displays a log in form
### Login page
* `GET /login`
* `POST /login`
* `POST /demo`



## `/signup`
This page displays a signup form.
### Signup page
* `GET /signup`
* `POST /signup`
* `POST /demo`



## `/lists`
This route leads to both predefined and custom lists
### Specific lists pages
* `GET /lists/:listId` *Renders tasks as well
* `POST /lists`
* `POST /lists/:listId/tasks`
* `DELETE /lists/:listId`
* `PATCH /tasks/:taskId`
  *This moves any task to any list, including trash 



## `/:trashListId`
This is the page where all deleted tasks are compiled.
### Trashed tasks page
* `GET /trash`
* `DELETE /tasks/:taskId`



## `/tasks`
This is the page where the task details are presented.
### Custom lists' tasks page(s)
* `GET /tasks/:taskId`
* `PATCH /tasks/:taskId` 
  *This can move any task to any list, excluding trash, in addition to other details about the task