# MVP List
Flo Overflow, a Stack Overflow clone, is a website where users can ask questions related to music and can respond to other users' questions.

## New account creation, login, and guest/demo login
* Users can sign up, log in, and log out.
* Users can use a demo log in to try the site.
* Users can't use certain features without logging in (like responding to a question and voting).
* Logged in users are directed to recent activity questions page based on newest created at time.
* Logged out users are directed to the main page with a quick pitch/catchphrase, login/sign-up, and search bar 
* Profile page for each user with username and questions they've asked+

## A production README file for your GitHub repository containing
* Brief explanation of what the app is and does
* Link to live site
* Link to wiki docs
* Discussion of technologies used
* Discussion of two features that show off the team’s technical abilities
* Discussion of both challenges faced and the way the team solved them
* Code snippets to highlight the best code

## Hosting on Heroku

## Ask Questions (CRUD)
* Button to direct user to a post page 
* Question box, description box, submit button, cancel button 
* Submitting will redirect to that specific question's page 
* User without an account does not have access

## Answer Questions (CRUD)
* On the specific question's page, have an answer box at the bottom with a submit button
* User without an account do not have access 

## Search for Questions
* Searches based on question title
* Upon submitting, user is redirected to a page with all matching questions

## Upvote / Downvote Answer
* Upvotes and downvotes are separate values
* If user is not logged in, buttons should not work; redirect to log in
* User can only click up/down once (validator) (query under database- if they already did it, no clicky)
* If a button has been clicked, there should be color indication.
* Pressing the button again will undo it
* Pressing the opposite button will undo the previous button

## Bonuses
* Recent Activity
* View posts you've answered to on main page
* Bonus: Question Categories
* Bonus: Comment on Questions / Answers
* Bonus: Polymorphic Up/Down Votes: Questions, Answers, Comments
* Bonus: Code Snippets in Answers
