# Login
As an unauthorized user, I want to be able to login to the webside so that I can access my projects.
## Questions
  - What information will I need to login?
    - Users will need a username and password to login.
  - What routes should we use for login?
    - Users will login via /login route.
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
    - TBD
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
