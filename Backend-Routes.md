# Backend Routes (subject to change)
***

### HTML
*  GET / StaticPagesController#root
***
### SESSION
* POST /api/session - login
* DELETE /api/session - logout
***
### USERS
* GET /api/users - gets the info of a user when we look @ their profile page
* POST /api/users - new user
* PATCH /api/users/:user_id - edit username (& other info but i think username will be the only one)
***
### Questions
* GET /api/questions/ - display page of top/hot/(all) questions
* GET /api/questions/:question_id - display page of 1 question
* POST /api/questions/ - user will post a new question
* PATCH /api/questions/:question_id - edit question text (only if current user is question asker)
* DELETE /api/questions/:question_id- delete question (only if current user is question asker)
***
### Answers
* GET /api/answers/:answer_id - displays 1 answer to a question (may not be needed unless the user "inspects" an answer)
* GET /api/questions/:question_id/answers - displays all questions where the question_id matches the wildcard
* POST /api/answers/ - user will answer (hard-code the question ID into the params)
* PATCH /api/answers/:answer_id - edit answer text (only if current user is answerer)
* DELETE /api/answers/:answer_id - delete answer (only if current user is answerer)
***
### Likes
* POST /api/questions/:question_id/likes - user can like a question
* DELETE /api/questions/:question_id/likes - user can dislike a question
* POST /api/answer/:answer_id/likes - user can like an answer
* DELETE /api/answer/:answer_id/likes - user can dislike an answer