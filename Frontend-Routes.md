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
* `GET /demo`



## `/signup`
This page displays a signup form.
### Signup page
* `GET /signup`
* `POST /signup`
* `POST /demo`



## `/tasks/lists`
This route leads to both predefined and custom lists
### Specific lists pages
* `GET /tasks/:listId` *Renders tasks as well
* `GET /tasks/list-list` *Renders lists of particular user
* `POST /tasks/add-list` 
* `POST /tasks/add-tasks` 
* `POST /lists/:listId/tasks`
* `DELETE /tasks/lists/delete/:listId`



## `/tasks`
This is the page where the task details are presented.
### Custom lists' tasks page(s)
* `GET /:taskId`
* `GET /tasks/search/:searchTerm` 
* `GET /tasks/:taskId/edit` 
* `POST /tasks/:taskId/edit` 
* `POST /tasks/:taskId`
* `PATCH /tasks/:taskId` 
* `POST /tasks/delete/:taskId` 