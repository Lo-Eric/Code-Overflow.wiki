**Users:**
* id: integer, not null
* username: string, not null
* email: string, not null
* password_digest: string, not null
* session_token: string, not null
* indexed on username, session_token, email, unique: true
* timestamps

**Questions:**
* asker_id: integer, not null (foreign key pointing to Users table)
* title: string, not null
* body/content: text, not null
* tag: string, not null
* votes: integer, not null
* answers: integer, not null
* views: integer, not null
* timestamps

**Answers:**
* answerer_id: integer, not null (foreign key pointing to Users table)
* body: text, not null
* votes: integer, not null
* timestamps 









