![Hat-Trick](https://github.com/bson18/Hat-Trick/assets/125405173/02195ec7-e410-4413-99ff-50c819569219)


# Backend Routes

## Users
`GET /api/users/`
* Returns info for all users

`GET /api/users/:id`
* Returns info for one user

## Sessions
`GET /api/auth/`
* Returns the info for the logged in user

`POST /api/auth/signup`
* Signs up a new user

`POST /api/auth/login`
* Logs in a user

`DELETE /api/auth/`
* Logs out a user

## Posts
`GET /api/posts/`
* Returns all info for all posts

`GET /api/posts/:id`
* Returns all info for one post

`POST /api/posts/`
* Creates a new post

`PUT /api/posts/:id`
* Edits the info for one post

`DELETE /api/posts/:id`
* Deletes a post

`GET /api/posts/:id/comments/`
* Returns all comments for a specific post

`POST /api/posts/:id/comments/`
* Creates a new comment for a specific post

`POST /api/posts/:id/images/`
* Creates and returns an image for a post specified by id

`DELETE /api/posts/:id/images/`
* Deletes an existing image for a post

## Comments
`PUT /api/comments/:id`
* Edits a comment

`DELETE /api/comments/:id`
* Deletes a comment