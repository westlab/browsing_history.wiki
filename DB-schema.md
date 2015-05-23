wordcount

| field | type | null | unique | idx | description |
| --- | --- | --- | --- | --- | --- |
| email | string | false | true | index_users_on_email | The user's e-mail address |
| crypted_password | string |  |  | | encrypted password |
| salt | string | | | | password salt |
| username | string | | |index_users_on_username | username (for url)
| fullname | string | | | | full name 
| created_at | datetime 
| updated_at | datetime