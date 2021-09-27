# API-Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Tasks
* A logged in user may create a task that will show up on the task page they are on without causing a refresh/redirect.
  * `POST /tasks/:taskId`
* A logged in user may edit a task's details on the task's page
  * `POST /tasks/:taskId/edit`
* A logged in user may search for a term and tasks matching that term will be displayed. 
  * `GET /tasks/search/:searchTerm` 
* Upon logging in, lists and tasks pertaining to that user will load.
  * `GET /tasks/task-list` 
  * `GET /tasks/list-list` 
* A logged in user can add a task from the task-list. 
  * `POST /tasks/add-task`
* A logged in user can delete a task from the task-list. 
  * `POST /tasks/delete/:taskId`
* A logged in user can add a list. 
  * `POST /add-list`
* A logged in user can delete a list. 
  * `POST /tasks/lists/delete/:listId`
