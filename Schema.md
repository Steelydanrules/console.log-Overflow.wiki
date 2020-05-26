# User:
Name | Type | add'l info
------------ | ------------- | -------------
id | integer 
email | string | | null_false, add_index (unique)
display_name | string | null_false, add_index (unique)
password_digest | string | null_false
session_token | string | null_false, add_index (unique)

# Questions
Name | Type | add'l info
------------ | ------------- | -------------
asker_id | integer | post_id (belongs to User), null_false, add_index
title | text | null_false
body| text

# Answers
Name | Type | add'l info
------------ | ------------- | -------------
answerer_id | int | answer_id (belongs to User), null_false, add_index
question_id | int | answer_id (belongs to Question), null_false, add_index
body| text
parent_answer_id | int | allow null (bonus)

# Likes - Polymorphic
Name | Type | add'l info
------------ | ------------- | -------------
id | integer
likable_type | integer | null_false, add_index
likable_id | integer | null_false, add_index
liked | boolean| (true means like, false means dislike)
