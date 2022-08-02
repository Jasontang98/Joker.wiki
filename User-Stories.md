# Users
### Sign Up
* As an unregistered user, I want to be able to sign up for the website so I can log in as an authorized user of the website.

   Acceptance Criteria:
   * There should be a form on the `/signup` page that allows me to enter a username, email, and password.
   * The sign-up form should display any errors upon submission if any form validations fail.
   * User should be logged into the website after completion of the sign-up form. 

### Log in
* As a registered user, I want to be able to log in to the website with my email so I can access the entire website's functionality.

   Acceptance Criteria:
   * There should be a form on the `/login` page that allows me to enter email and password.
   * User should be logged into the website after correct completion of the log in form.
   * The log in form should display any errors upon submission if any form validations fail.

### Demo User
* As an unregistered user and unauthorized user, I want to be able to log in as a guest so I can access the entire website's functionality.

   Acceptance Criteria:
   * There should be a `Demo User` button on the `/login` page.
   * The demo user should have access to all the website's features without needing any further credentials.

### Log out
* As a logged in user, I want to be able to log out on any page of the site so I can keep my information secure.

   Acceptance Criteria:
   * There should be a `Logout` button on the main page whenever the user is logged in. 
   * The user should be redirected to the login page upon logout.

### Jokes
* As a logged in user, I would like to be able to add a joke and also see other user's jokes.

   Acceptance Criteria:
   * There is a page with jokes from all users.
   * Jokes can be viewed individually and displays all comments.
   * Users can post a new joke that can be viewed on their profile page.
   * Users can edit a joke or delete it.

### Comments
* As a logged in user, I would like to be able to see comments on a joke and also comment on any joke.

   Acceptance Criteria:
   * Users can view jokes individually and see all comments on that jokes.
   * Users can add a comment on a joke.
   * Users can edit an existing comment or remove the comment.

### Follows
* As a logged in user, I can follow other users on there profile page.

   Acceptance Criteria:
   * Users can follow and unfollow other users.
   * Users will have a list in their profile listing all there followers.
   * Users will have a list in their profile listing who they follow.

### User Profile
* As a logged in user, I can view my profile page and change my own information.

   Acceptance Criteria:
   * Users can view each others profile page and information.
   * Users can view all the jokes of that profile.

### Messages
* As a logged in user, I can message other users.

   Acceptance Criteria:
   * Only I and the user I message can see the messages between us.