# Questions
* Will the user enter a username or an email address to login?
     * User will login via email and password
* What routes should we use for login?
     * User will login via /login route
* Where should the user be redirected after login?
     * User will be redirected to their /app homepage
* Will we allow OAuth authentication via a third party?
  * TBD
* What happens if the user doesn't exist yet?
  * Display the message Invalid Login :( please try again. Redirect to /create-user created account form
* What happens if the user enters the wrong password?
  * Picture of Upset monkey, Display the message Invalid Login :( please try again.
* Should this story include allowing a user to reset their password?
  * TBD
* Should logging in use session-based or use token-based authentication?
  * (TBD)We will use token-based auth for now 
# Acceptance Criteria
