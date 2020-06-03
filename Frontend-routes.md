(Will ask a TA for clarification today, along with backend)

* Root
  * App
    * NavBar - Top
    * Main Component
    * NavBar - Left
    * Blog - Right-1
    * Custom Filters - Right-2
    * Watched Tags - Right-3
    * Ignored Tags - Right-4
    * Hot Network Questions - Right-5
    * Footer

* Routes
  * / 
     - Splash page 
  * /login 
     - Session_Form
  * /signup 
     - Session_Form
  * /users/:user_id 
     - ProfileComponent
     - QuestionsIndex, QuestionItem
  * /questions/:question_id
     - QuestionShow
  * /questions/new
     - QuestionForm