# ## Users:
* id: integer, not null
* username: string, not null
* email: string, not null
* password_digest: string, not null
* session_token: string, not null
* indexed on username, session_token, email, unique: true
* timestamps





