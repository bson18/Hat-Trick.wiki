# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, first name, last name, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-in form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on the `/login` page to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on the `/login` page:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the home page.
      * So that I can easily log out to keep my information secure.

## Posts/Articles

### Create Article

* As a logged in user, I want to be able to write new articles.
  * When I'm on the `/new-post` page:
    * I can write and submit a new article.
      * So that I can write news for this site.

### Viewing Articles

* As a logged in _or_ logged out user, I want to be able to view a selection of the most recent articles.
  * When I'm on the `/` page:
    * I can view the ten most recently posted articles.
      * So that I can read and interact with the news posted.

* As a logged in _or_ logged out user, I want to be able to view a specific article and its associated comments.
  * When I'm on the `/posts/:id` page:
    * I can view the content of the article, as well as the associated comments.
      * So that I can read and interact with the news, and add my own comments.

### Updating Articles

* As a logged in user, I want to be able to edit my articles by clicking an Edit button associated with the article anywhere that article appears.
  * When I'm on the `/`, `/posts/:id`, or `/users/:id/posts` pages:
    * I can click "Edit" to make permanent changes to an article I have posted.
      * So that I can fix any errors I make in my article.

### Deleting Articles

* As a logged in user, I want to be able to delete my articles by clicking a Delete button associated with the article anywhere that article appears.
  * When I'm on the `/`, `/posts/:id`, or `/users/:id/posts` pages:
    * I can click "Delete" to permanently delete an article I have posted.
      * So that when I realize the news I posted was wrong, I can easily remove it.

## Comments

### Create Comment

* As a logged in user, I want to be able to write new comments on articles.
  * When I'm on the `/posts/:id` page:
    * I can write and submit a new comment.
      * So that I can comment on an article.

### Viewing Comments

* As a logged in _or_ logged out user, I want to be able to view a specific article and its associated comments.
  * When I'm on the `/posts/:id` page:
    * I can view the content of the article, as well as the associated comments.
      * So that I can read and interact with the news, and add my own comments.

### Updating Comments

* As a logged in user, I want to be able to edit my comments by clicking an Edit button associated with the comment anywhere that article appears.
  * When I'm on the `/posts/:id` or `/users/:id/comments` pages:
    * I can click "Edit" to make permanent changes to a comment I have posted.
      * So that I can fix any errors I make in my comment.

### Deleting Comments

* As a logged in user, I want to be able to delete my comments by clicking a Delete button associated with the comment anywhere that comment appears.
  * When I'm on the `/posts/:id` or `/users/:id/comments` pages:
    * I can click "Delete" to permanently delete a comment I have posted.
      * So that when I realize I didn't want to actually comment on that article, I can easily remove it.