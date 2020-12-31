# Login

As an unauthorized user, I want to be able to login to the webside so that I can access my projects.

## Questions

- What information will I need to login?
  - Users will need a username and password to login.
- What routes should we use for login?
  - Users will login via user/login route.
- Where should the user be redirected after login?
  -Users will be redirected to "/" after logging in.
- Will we allow OAuth authentication via a third party?
  - Maybe in the future.
- What will happen if the user doesn't exist yet?
  - Users will receive a login failed message.
- What happens if the user enters the wrong password?
  - Users will receive a login failed message.
- Should this story include allowing a user to reset their password?
  - Maybe in the future.
- Should logging in use session-based or use token-based authentication?
  - Will we use session-based authentication.
- Will the user enter a username or an email address to login as a demo user?
  - User will click a "Login as Demo" button that will enter predefined credentials for a demo user

## Login Acceptance Criteria

1. **Given** that I'm a logged-out user
   - **When** I'm on the /login route
   - **Then** there will be a form with fields for me to enter my username and passowrd, and a login button.
2. **When** I try to fill out the form with an invald email and password combination and press enter or press the login button
   - **Then** at the top of the form, I will see a message that I entered an incorrect username or password.
3. **When** I try to fill out the form with a username that doesn't exist and press enter or press the login button
   - **Then** at the top of the form, I will see a message that I entered an incorrect username or password.
4. **When** I try to fill out the form with a valid email and password and press enter or the login button
   - **Then** I will be redirected to the "/" route.
5. **Given** that I am a logged-in user
   - **When** I refresh the homepage at the "/" route
   - **Then** I will still be logged in.

# Signup

As an unauthorized user, I want to be able to create an account, so that I can access Blueprint.

## Signup Questions

- What information will I need to provide for an account?
  - Users will need to provide a username, email, and password.
- What kind of characters need to be in a password?
  - The password will need to contain upper and lower case letters, at least one number, and a special character.
- How long of a password will users need to provide?
  - Users will need to choose a password at least 8 characters long.
- What route will the user signup at?
  - We will use "user/signup"
- Will users be logged in after registering?
  - Users will be logged in and redirected to the "/" route.
- What will happen if a user tries to sign up with a username or email that is already in use?
  - The user will be displayed a list of errors.
- What will happen if the confirmed password does not match?
  - The user will be displayed a message that says their passwords do not match.

## Signup Acceptance Critera

1. **Given** that I'm user who has signed up yet and
   - **When** I'm on the "/signup" route
   - **Then** there will be a signup form with email, username, and password fields and a signup button to sign up for the app.
2. **When** I try to fill out the form with an email or username that already exists
   - **Then** I will see a message that a user with that email or username already exists.
3. **When** I try to fill out a password that is shorter than 8 characters
   - **Then** I will see a message that my password needs to be longer than 8 characters.
4. **When** If I try to choose a password that does not have uppercase characters, numbers, or special characters
   - **Then** I will see a message that describes the password rules for cased characters, numbers, and special characters.
5. **Given** that I am a user that just signed up
   - **Then** I will be redirected to the "/" route.
   - **Then** I will be logged in.

# Logout

---

As a logged-in user, I want to logout via a button on the navigation bar, so that I can hide my account information to the rest of the users on this device.

## Logout Questions

- How will the user logout?
  - By clicking a logout button.
- Where will the user redirect after logging out?
  - Redirect to the '/' route as an unauthorized user.

## Logout Acceptance Criteria

1. **Given** that im a logged-in user
   - **When** I hit the logout button
   - **Then** the server will activate the '/logout' path and redirect to home page as unauthorized user
2. **Given** that im a logged-in user
   - **When** I hit the logout button
   - **Then** the server will redirect to the root '/' route

# Groups

---

As a logged-in user, I want to add my team members to a group so that we can callaborate.

## Group Questions
- How will users create groups?
  - There will be a button in the side bar to create a group, which will bring up a group information pane to be filled out.
- How will users add each other to groups?
  - Users will open the group page, and there will be a field to add someone else by username.
- What will users be able to do on shared projects?
  - Users will be able to edit them just the same as their own projects.

## Groups Acceptance Criteria

1. **Given** that I'm a logged-in user
    - **When** I want to create a group
    - **Then** I will click the create group button. I will be displayed a form to fill out my group information.
2. **Given** that I'm a member of a group
    - **When** I want to add a user to one of my groups
    - **Then** there will be a search bar for me to search for my teammtes by username.

# Projects

---

As a logged-in user, I want to be able to create, modify, and delete projects to organize my tasks.

## Project Questions

- What details about my project will the home page show?
  - Grid of cards that display project name, category, and deadlines
- How can I view the tasks for a given project?
  - Click on the card for your intended project to view all additional information
- How do I create a new project?
  - User will click a "+" button that will bring up a form to enter new project info and will submit from there
- How do I delete an existing project?
  - User will click a red "X" button tied to a specific project that will delete the selected project
- How do I edit an existing project?
  - User will click an "edit" button tied to a specific project that will delete the selected project
- How can I view projects I've already completed?
  - Completed projects will be hidden by default but users will have the option to filter them in
- How can I set a deadline for my project?
  - Users will have the option to set deadlines when creating or editing a project

## Project Acceptance Criteria

1. **Given** that I'm a logged in user
    - **When** I land on the projects page
    - **Then** I can see my projects
2. **When** I click on one of my projects
   - **Then** I'll be taken to a page that shows the specifics of the project
3. **When** I click on the "Create Project" button
   - **Then** I'll be shown a form that will let me fill in the details of my new project
4. **When** I click on the "Edit Project" button
   - **Then** I'll be shown a form that will let me edit the details of my project
5. **When** I enter my project information in the wrong format
   - **Then** the page will display a helpful list of errors to guide me

# Tasks

---

As a logged-in user, I want to be able to create, modify, and delete my tasks within each of my projects.

## Questions

- How will I create a new task?
  - Users will click a button with a plus sign to add a new task. A form will be revealed for me to fill in the required task information.
- What information will I need to provide for a task?
  - Task name, deadline, importance, status, tags(optional)
- How will I delete a task?
  - User will click a button next to the task with a red x to delete the task.
- How will I edit a task?
  - User will click a button next to the task that says edit to edit the task.
- What will the task list look like?
  - The task list will be a filterable list that can be sorted with columns displaying task information.
- How will users search for task?
  - There will be a dropdown field with tags next to a search button.

## Tasks Acceptance

1.  **Given** that I'm a logged in user
    - **When** I want to create a task
    - **Then** I will click the create task button and fill out a form.
2.  **When** I want to delete a task
    - **Then** I will click a delete button and my task will be deleted.
3.  **When** I want to edit a task
    - **Then** I will click the edit button, and I will edit fields in the form and click submit.

# Project Summary

- Where will I see my project summary?
  - When a user clicks on a project they will see the project summary on the right.
- What information will be displayed about my project?
  - Users will be shown a text description of the project(if they entered one), number of tasks, and number of completed tasks.

## Project Summary Acceptance Criteria

1. **Given** That I'm a logged-in user
    - **When** I'm on the /project/:id route
    - **Then** there will be a container that shows the summary for that project.

# Search

---

As a logged-in user, I want to be able to search through my existing projects and the tasks they contain.

## Search Questions

- How can I use the search feature?
  - Each page will have a searchbar at the top that will accept text queries
- What will happen when I hit the search button?
  - The app will display a list of tasks that match the search query

## Search Acceptance Criteria

1.  **Given** That I'm a logged-in user
    - **When** I'm on any route of the app
    - **Then** there will be a searchbar that allows me to quickly find any task I'm looking for.
2. **When** I submit my search query
   - **Then** I will be shown a list of tasks that match my search.
