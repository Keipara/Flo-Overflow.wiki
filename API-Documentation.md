# API-Routes
This web app uses the following API routes to interact with the webpage without the need to refresh.

## FloQuestions
* As a logged in user, I want to be able to edit my posts through an edit button on the post's page.
* * `PUT /api/questions/:id`

## FloAnswers
* As a logged in user, I want to be able to respond to any specific question by going on to the post's specific page.
* * `PUT /api/answers/:id`
* * `POST /api/questions/:id/answers`