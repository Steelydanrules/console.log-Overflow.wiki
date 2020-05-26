**Answer Questions**
_approx 2 days_
Questions will be asked by the users and any user (including the asker) will be able to comment on the question.  The responses will be associated with the question from the question_id and the user from the user_id in the answers table.

**Search for Questions**
_approx 2 days_
Not only can the user search for questions, they will be able to search for user/author/question/answer.
Will have to add an onSubmit event listener to the search feature which will query the DB based on what was selected.  

**Upvote / Downvote Answer**
_approx 1 day_
This feature will have to display the karma of a question based on users' votes.  Each question will have likes/hates associated with it from users.  It will query the D/b to figure out karma.  The upvote/downvote from the user's perspective will have am onClick event listener which will send the +1 or -1 to the D/b.  The user will only be able to vote once and and the button will be lit once the button has been clicked/recorded.  

**Bonus: Question Categories**
_approx 1 day_
Each question will have a category (language) as an attribute.  The user will have an option in a drop-down list (ul) to add the category when selecting a question.  In the search feature, I'll add the option to filter by tag/category  

**Bonus: Comment on Questions / Answers**
_approx 2 days_
Similar to the answers to questions, I'll have to update the schema (5/26/20) to have an optional (allow_null) ultimate_parent_question/ultimate_parent_answer.  The user will have an option to add the response to the question being asked, or an answer to the question.

**Bonus: Polymorphic Up/Down Votes: Questions, Answers, Comments**
_approx 2 days_
each answer/question will have a likable_type and likable_id.  I will delete the dislikes table and merge it into one.  There, the user can just click like (+1) or dislike(-1) for any question/answer.

**Bonus: Code Snippets in Answers**
_approx 1 day_
make a new CSS format and render the text box when the user clicks "add code".  It will ultimately be nested in the user's answer/comment

**Bonus: Dropdown has extra space for links to my questions/answers**
_approx 1 day_
Make a u/l of links to my questions, my answers, etc.