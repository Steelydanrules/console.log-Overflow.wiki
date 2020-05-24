# User:
Name | Type | add'l info
------------ | ------------- | -------------
id | integer 
email | string
display_name | string
password_digest | string
session_token | string

# Questions
Name | Type | add'l info
------------ | ------------- | -------------
asker_id | integer | post_id (belongs to User)
title | text
body| text

# Answers
Name | Type | add'l info
------------ | ------------- | -------------
answerer_id | int | answer_id (belongs to User)
question_id | int | answer_id (belongs to Question)
body| text

# Likes - Polymorphic
Name | Type | add'l info
------------ | ------------- | -------------
id | integer
liker_id | integer | (belongs to User)
liked_id | integer | (belongs to question)

# Hates - Polymorphic
Name | Type | add'l info
------------ | ------------- | -------------
id | integer
hater_id | integer | (belongs to User)
hated_id | integer | (belongs to question)
