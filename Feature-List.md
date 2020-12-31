# User Auth

- Login
  - Display HTML form to user allowing them to enter account info and register.
  - Make POST request with newly acquired info, send to DB to create new row on Users table.
  - Utilize csurf protection when making POST request.
- Logout
  - If user is logged in, display simple button allowing users to log out.
  - Delete session token that contains the info on currently logged in user.
- Demo User
  - Display "Demo User" button, sends POST request containing pre-defined info for a sample user
  - Send request to specific server route that contains hardcoded info for the pre-defined Demo User

# Groups
- Users will be able to add other users to groups.
- All users in a group will be able to see and edit all of the projects associated with that group.
- Every user will be associated with their own group by default for individual projects.

# Projects

- Add/Remove/Edit projects
  - Display several buttons to allow users to create/remove/edit specific projects
  - Display by default incomplete projects, give users the option to filter in completed projects
- Project Category
  - Categories will be color coded based on type of project (ex: school project, home improvement project, etc.)
  - Bonus feature: allow users to implement their own categories
- Deadline
  - Allow users to input desired project completion date
  - Items will be highlighted red to indicate urgency if deadline is passed
  - Bonus: display additional info or reminders if deadline is less than a certain amount of time away

# Tasks

- Add/Remove/Edit tasks
  - Display button within blank project template to allow users to create new tasks
  - Display remove and edit buttons next to each created task to allow quick modification
  - Upon edit, display form to allow users to modify all aspects of selected task
  - Display checkbox to indicate to users whether each project is completed or not
- Task Properties
  - See tasks table schema for further detail

# Project Summary (num tasks, num completed)

- Displays a text description of the project
- Displays the total number of tasks associated with the project.
- Displays the number of completed tasks on the project.

# Search

- Users will be able to type in a search box and display all tasks that match the search string.
