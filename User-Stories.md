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
# Demo User
