# User-facing routes

## `/`
This is the home page for logged out users. This displays infographic and relevant links highlighting the features of the website. This log-in and signup buttons will be readily available.
### Home page
* `GET /`



## `/login/`
This page displays a log in form
### Login page
* `GET /login`
* `POST /login`



## `/signup/`
This page displays a signup form.
### Signup page
* `GET /signup`
* `POST /signup`


## `/app/lists/:listId`
This route leads to both predefined and custom lists
### Specific lists pages
* `GET /app/lists/:listId` *Renders tasks as well
* `POST /app/lists/:listId`
* `POST /app/lists/:listId/:taskId`
* `DELETE /app/lists/:listId`
* `DELETE /app/lists/:listId/:taskId`



## `/app/trash`
This is the page where all deleted tasks are compiled.
### Trashed tasks page
* `GET /app/trash`
* `DELETE /app/trash/:taskId`



## `/app/tasks`
This is the page where the task details are presented.
### Custom lists' tasks page(s)
* `GET /app/tasks/:taskId`
* `PATCH /app/tasks/:taskId`