# User Stories
## Users
### Home page
* As a user visiting the website for the first time, I want to clearly understand the services the website provides.
  * When I'm on the `/` page:
    * I would like to see an infographic and relevant links highlighting the features of the website.
    * So that I can quickly decide if I want to sign up. 
   
* As a user visiting the website for the first time, I want to easily locate the sign up button. 
  * When I'm on the `/` page:
    * I would like to see sign-up button on the navigation bar.
      * So that I can easily register as a user on the website.

### Sign up
* As an unregistered user, I want to quickly sign up for the website through a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to enter my first name, last name, email, username, and password in a simple, clearly laid-out form.
    * Upon successful completion of the form, I would like the website to display a page indicating successful signup (or) I would like the website to take me to my account dashboard.
      * So that I can seamlessly start using the website.
    * When I enter invalid information in the sign up form:
      *  I would like the website to inform me of the errors but display all form entries except the password
         * So that I can easily correct the invalid data without needing to refill the valid entries.
* As a registered user, I would like the website to inform me that I have already signed up with the given email.
  * I can log in via the Log in button in the navigation bar or on the sign up page.

### Log in
* As a registered and an unauthorized user, I want to log in to the website through a login form.
  * When I'm on the `/login` page:
    * I would like to enter my email or username, and password in a login form.
      * Upon successful completion of the form, I would like the website to take me to my account hub/dashboard.
    * When I enter invalid credentials:
      * I want the website to display an error message without repopulating the form fields.
        * So that I can enter the correct credentials and log in
* As an unregistered and an unauthorized user, I can access the sign up form via the sign up button on the navigation bar or on the log in page.

### Log out
* As a logged in user, I want to log out through a log out button on the navigation bar.
  * When I click on the logout button, I want to be redirected to the `\` page (or) a `\logout` page.
    * So that my information stays secure from other users.
    * I can log back in if necessary.

### Demo user
* As an unregistered and an unauthorized user, I would like to test the features of the website as a guest user without having to sign up or log in.
  * When I'm on the `/` or `/signup` or `/login` page:
    * I can temporarily login to the website like a normal user through the `Demo User` button.
      * The `Demo User` account will have a prepopulated set of tasks and lists that I can use to test the functionality of the website.

## Tasks
### Create tasks
* As a logged in user, I want to be able to create new tasks through a form field in the `Incomplete` tab.
    * I should be able to select a list, a due date, and a priority for the task
    * Upon successful addition, the task should appear in the `All task` view and in the assigned list view.

### View tasks
* As a logged in user, I can view all the incomplete and complete tasks.
  * When I click on a category in the `Inbox` or `Lists` , I can view the tasks assigned to that category.
    * I can view the new and ongoing tasks in the `Incomplete` tab.
    * I can view the finished tasks in the `Completed` tab.
    * I can change the priority of the tasks.

### Task details
* As a logged in user, I would like to see a detailed view of the tasks.
  * When I click on a task , a window displaying the task details appears on the right.
    * I can view or edit the task name, due date, list, time estimate, and task description.

### Update tasks
* As a logged in user, I would like to update the details of the tasks.
  * When I click on a task , a window displaying the task details appears on the right.
    * I can edit the task name, due date, list, and time estimate.
    * I can add additional details for the task in a description box.
    * I can click on `Save` button to save the changes or the `Cancel` button to discard the changes (or)
    * I can click outside the respective fields to automatically save the changes.

### Task status
* As a logged in user, I want to be able to mark a task as complete and revert the status to incomplete if desired.
  * When I click on a task in the default `Incomplete` tab:
    * I can access the button with a tick mark at the top to move the task from the `Incomplete` tab to the `Completed` tab.
    * So that my default view always lists the tasks that are yet to be done.
  * When I click on a task in the `Completed` tab:
    * I can access the button with a undo sign at the top to move the task from the `Completed` tab to the `Incomplete` tab.
      * So that I can continue working on the task.

### Delete tasks
* As a logged in user, I want to delete the tasks that are no longer relevant.
  * When I click on the `delete icon` located at the right end of the task name:
    * The task is removed from the central task pane and moved to the trash (or)
    *  A modal/pop-up window asks confirmation for permanent deletion of the task.
       * So that I don't accidentally delete the task.

### Inbox/Overview
* As a logged in user, I want to see a list of all my tasks.
  * So that I can edit or delete or mark them as complete.
* As a logged in user, I want to see a list of all the tasks that are due today, tomorrow, and this week.

### Lists
* As a logged in user, I want to group my tasks into different custom lists (categories).
  * I can add a list, rename a list, and delete a list.
   * When I delete a list:
     * The incomplete and completed tasks in the list are moved to the trash (or) 
     * A modal/pop-up window shows the number of tasks in the list and asks confirmation for permanent deletion of the tasks.
       * So that I can verify the tasks and don't accidentally delete them.

### List summary
* As a logged in user, I want to see a summary of the tasks in my lists.
  * When I click on a list, the summary shows the total number of tasks, number of completed tasks, and the total time estimate
    * So that I'm cognizant of the tasks status and time requirement in each list
  * When I add, remove, or edit a task:
    * The list summary updates to reflect the changes.

### Search
* As a logged in user, I want to be able to search for tasks using keywords typed into a search bar in the navigation at the top of the hub.
  * When I enter the search term in the search bar and press enter (or) click the search button:
    * The task(s) containing the keywords is displayed in the central tasks pane.
    * When no tasks match the search term, a message 'Sorry! No results found.' is displayed in the central tasks pane.
