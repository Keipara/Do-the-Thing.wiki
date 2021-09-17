# API-Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Tasks
* A logged in user may create a task that will show up on the list page they are on without causing a refresh/redirect.
  * `POST /api/lists/:listId/tasks`
* A logged in user may edit a task's details on the task's page
  * `PATCH /tasks/:taskId`


