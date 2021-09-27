# User-facing routes

## `/`
This is the home page for logged out users. This displays site details and relevant links highlighting the features of the website. This log-in and signup buttons will be readily available.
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
* `POST /tasks/lists/:listId/`


## `/tasks`
This is the page where the task details are presented.
### Custom lists' tasks page(s)
* `GET /tasks/:taskId`
* `GET /tasks/:taskId/edit`