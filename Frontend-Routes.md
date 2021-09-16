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



## `/app/#all`
This is the page where all tasks are compiled.
### All tasks page
* `GET /app/#all`
* `POST /app/#all`
* `DELETE /app/#all/:taskId`



## `/app/#today`
This is the page where all tasks due today are compiled.
### Today's tasks page
* `GET /app/#today`
* `POST /app/#today`
* `DELETE /app/#today/:taskId`



## `/app/#tomorrow`
This is the page where all tasks due tomorrow are compiled.
### Tomorrow's tasks page
* `GET /app/#tomorrow`
* `POST /app/#tomorrow`
* `DELETE /app/#tomorrow/:taskId`



## `/app/#week`
This is the page where all tasks due this week are compiled.
### This week's tasks page
* `GET /app/#week`
* `POST /app/#week`
* `DELETE /app/#week/:taskId`



## `/app/#trash`
This is the page where all deleted tasks are compiled.
### Trashed tasks page
* `GET /app/#trash`
* `DELETE /app/#trash/:taskId`



## `/app/#list`
This is the area where all custom list(s) are compiled.
### Creating custom lists page
* `GET /app/#list`
* `POST /app/#list`
* `DELETE /app/#list/:listId`



## `/app/#list/:id`
This is the area where all tasks within the custom list(s) are compiled.
### Custom lists' tasks page(s)
* `GET /app/#list/:taskId`
* `POST /app/#list/:taskId`
* `DELETE /app/#list/:taskId`