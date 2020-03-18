## Multicraft API functions
Multicraft API has a lot of different functions. This page describes them and their arguments.

Array arguments are explained below the list.
(b) after an argument means it's either 0 or 1.

### User functions:
* listUsers | No arguments |  Lists users.
* findUsers | Array arguments (field, value) | Finds users based on the passed arguments.
* getUser | id | Gets user info based on id.
* updateUser | id, Array arguments (field, value), send_mail (b) | Updates user info based on id and passed arguments. If send_mail is 1 the user is notified by mail, default is 0.
* createUser | name, email, password, lang, send_mail (b) | Creates a user with passed credentials. Lang sets the Language, default is ''. If send_mail is 1 the user is notified by mail, default is 0.
* deleteUser | id | Deletes a user based on id.
* getUserRole | user_id, server_id | Returns the role of a user on a server.
* setUserRole | user_id, server_id, role | Sets the role of a user on a server.
* getUserFtpAccess | user_id, server_id | ---
* setUserFtpAccess | user_id, server_id, mode | ---
* getUserId | name | Returns user's id based on username.
* validateUser | name, password | Validates user.
* generateUserApiKey | user_id | Generates an API key for the user.
* getUserApiKey | user_id | Returns an existing API key for the user.
* removeUserApiKey | user_id | Removes the API key of a user.
* getOwnApiKey | password, generate (b), gauth_code | gauth_code is '' by default.