# User-facing routes

## `/`
This page displays the ten most recent Flo questions that they've posted, as well as a navigation bar with login/signup or logout buttons. Each Flo question can be clicked on to redirect the user to that question's page.
* `GET /`
* `GET /questions/:id`

## `/login`
This page displays a log in form
* `GET /login`
* `GET /signup`
* `POST /login`

## `/signup`
This page displays a signup form.
* `GET /signup`
* `GET /login`
* `POST /signup`

## `/questions`
This page displays a form with which a logged in user can write their question, as well as a navigation bar with login/signup or logout buttons.
* `GET /questions/new`
* `GET /questions/:id`
* `POST /questions`


## `/questions/:id`
This page displays individual FauxTweets with associated FauxComments and FauxLikes, as well as a navigation bar with login/signup or logout buttons. If the logged in user owns the FauxTweet, this page also displays an update and delete button. Logged in users can FauxLike the FauxTweet and FauxComments on this page, and can post FauxComments. The logged in owners of those FauxComments can update or delete them.
* `POST /questions/:id/votes`
* `POST /answers/:id/votes`
* `PUT /questions/:id`
* `POST /answers`
* `PUT /answers/:id`
* `DELETE /answers/:id`

