**Users:**
* id: integer, not null, primary key
* username: string, not null
* email: string, not null
* password_digest: string, not null
* session_token: string, not null
* indexed on username, session_token, email, unique: true

**Questions:**
* id: integer, not null, primary key
* asker_id: integer, not null (foreign key pointing to users table)
* title: string, not null
* body/content: text, not null
* tag: string, not null
**Answers:**
* id: integer, not null, primary key
* question_id: integer, not null (foreign key pointing to questions table)
* answerer_id: integer, not null (foreign key pointing to users table)
* body: text, not null
* votes: integer, not null


**Votes:**
(Polymorphic associations)
* id: integer, not null, primary key
* votable_id: integer, not null 
* votable_type: string, not null 


**Tags:**
* id: integer, not null, primary key
* name: string, not null, primary key
* question_id: string, not null, primary key








