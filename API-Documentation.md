# API-Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Tasks
* A logged in user may create a task that will show up on the task page they are on without causing a refresh/redirect.
  * `POST /tasks/:taskId`
* A logged in user may edit a task's details on the task's page
  * `PATCH /tasks/:taskId/edit`
* A logged in user may search for a term and tasks matching that term will be displayed. 
  * `GET /tasks/search/:searchTerm` 


