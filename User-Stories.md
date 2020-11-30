# User Story 1: Signup / Login
### As an unauthorized user, I want to be able to login to the website via a form, so that I can access my personal tasks. 
## Acceptance Criteria
1.  Given that I'm a logged-out user and 
  * When I'm on the `/login` route
  * Then there will be a login form with an email and password field and a "Login" button to submit
2. Given that I don't yet have an account and
   * When I'm on the `/create-user` route
   * Then there will be a form with a `username`, `email`, `password` and `confirm password` fields
   * Then I will be directed upon submission to the `/app` route
3. Given that I have an account but enter invalid login credentials or the user doesn't exist
  * Then at the top of the form, I will see a green message `Invalid Login :( please try again or create an account`
  * Then there will be a link to redirect the user to `/create-user`
4. When I try to fill out the form with a valid email and password and press `Enter` or the `Login` button
  * Then I will be redirected to the `/app` route
5. Given that I am a logged-in user
  * When the homepage at the `/app` route
  * Then I will still be logged in

# User Story 2: Creating, editing, and deleting Tasks
### As a logged-in user, I want to see all of my current tasks as well as create new tasks through a text input field
## Acceptance criteria
1. Given that I have just logged into the app and am on the `/app` route
  * Then I will see a list of all my incomplete tasks on the right and a sidebar on the left
  * Then I will also see an `Add a task...` text input field
2. When I want to add a task
  * Then I can click on the `Add a task...` bar and enter the title of my task
  * Then I can click the `Add Task` button to add my new task to the bottom of the list of incomplete tasks
3. Given that I am currently looking at all my incomplete tasks and want to instead see my completed tasks
  * Then I can click the `Completed` tab in the upper-right hand corner of the page
4. When I want to view tasks by their due date
  * Then there will be a predefined list of options in the upper-left-hand corner of the page
  * Then I will be able to choose a due date of `Today`, `Tomorrow`, or `This Week`
5. When I want to mark a task(s) as completed
  * Then I will click the select check box next to the task name
  * Then I will click the green checkmark in the navigation bar above the `Add a task...` field
  * Then the task will be moved to the `Completed` tab
6. When I want to delete a task
  * Then I will click the select check box next to the task name
  * Then I will click the `Delete` button in the navigation bar above the `Add a task...` field
  * Then the task will be moved to the `Trash` section on the left sidebar
7. Given that I have marked a task as completed and now want to mark it as incomplete
  * Then I can click on the `Completed` tab
  * Then I will be redirected to `/app/#all/completed` and click the `Uncomplete` arrow in the nav bar
# User Story 3: Search 
### As a logged in user, based on given keywords display all tasks either matching or excluding the provided keywords from the user.
## Acceptance Criteria
1. Given that I just logged in and I am at `/app` route
  * Then I will see a blue search bar at the top of the page.
  * 
2. After clicking on the search bar
  * The search bar will highlight to white
  * The user will be able to input keywords in order to search matching tasks
3. When I click the drop down menu on the right of the search bar
  * A white popup window will appear with two input fields: `has words` and `does not have`. If not specified `has words` is the default search.
  * Then, a blue magnifying glass button will initiate the search
4. If keywords matching an existing task/s 
  * Tasks will appear on the screen for the `/app/#search/(keyword)` route
5. If keywords do not match any existing task
  * Placeholder will appear saying results were not found






