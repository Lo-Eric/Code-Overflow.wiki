## (work in progress)

## **HTML:**
* Get => StaticPagesController#root

## **Questions:**
* GET => /api/questions, shows all questions
* POST => /api/questions, create questions
* GET => /api/questions/:question_id, show a specific question
* PATCH => /api/questions/:question_id, edit a specific question
* DELETE => /api/questions/question_id, delete a specific question

## **Users:**
* GET => /api/users/:user_id, shows a specific user
* POST => /api/users/:user_id, create a new user
* PATCH => /api/users/:user_id, edit user information 
* DELETE => /api/users/:user_id, delete an account

## **Answers:**
* GET => /api/questions/:question_id/answers, shows all answers for a specific question
* POST => /api/questions/:question_id/answers, create answer for a question 
* PATCH => /api/questions/:question_id/answers, edit an answer 
* DELETE => /api/questions/:question_id/answers, delete an answer

## **Votes:**
* PATCH => /api/questions/:question_id/votes, add or remove votes to a question
* PATCH => /api/questions/:answer_id/vote, add or remove votes to an answer

## **Tags:**
* GET => /api/tags/:tag_id, shows all questions for a specific tag
* POST => /api/tags, create a new tag
* DELETE => /api/tags/:tag_id, delete a specific tag

## **Session:** 
* POST => /api/session, log in
* DELETE => /api/session, log out 



