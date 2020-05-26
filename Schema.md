# User:
Name | Type | add'l info
------------ | ------------- | -------------
id | integer 
email | string | null_false, add_index (unique)
display_name | string | null_false, add_index (unique)
password_digest | string | null_false
session_token | string | null_false, add_index (unique)

password will be included, but not at the time of initialization (we don't want to store this data on the d/b)

# Questions
Name | Type | add'l info
------------ | ------------- | -------------
asker_id | integer | null_false, add_index
title | text | null_false
body| text | users can ask 1-liners.  not ideal, but i'll allow it.
tag | integer| allow_null (bonus) (will select from drop-down list)

asker_id will belong to the user

# Answers
Name | Type | add'l info
------------ | ------------- | -------------
answerer_id | int | answer_id (belongs to User), null_false, add_index
question_id | int | answer_id (belongs to Question), null_false, add_index
body| text|  users can answer with 1-liners.  not ideal, but i'll allow it.
parent_answer_id | int | allow null (bonus)

answerer_id will belong to the user who answered the question originally
question_id will belong to the question asked (and a user will have many answers to questions through questions asked)
parent_answer_id will belong to the answer on the original question (and a question will have answers to answers)

# Likes - Polymorphic
Name | Type | add'l info
------------ | ------------- | -------------
id | integer
likable_type | integer | null_false, add_index
likable_id | integer | null_false, add_index
liked | boolean| (true means like, false means dislike)
