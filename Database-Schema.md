## User
The user schema defines everything that we need to know about the user.  It contains:

1. A first name
2. A last name
3. An email (username)
4. A password


*  "User": {
*       "id": "/User",
*       "type": "object",
*       "properties": {
*         "firstName": {
*           "id": "/User/firstName",
*           "type": "string"
*         },
*         "lastName": {
*           "id": "/User/lastName",
*           "type": "string"
*         },
*         "password": {
*           "id": "/User/password",
*           "type": "string"
*         },
*         "email": {
*           "id": "/User/email",
*           "type": "string"

## Emails
The email schema defines everything we store about an email.  It contains:

1. A unique id
2. An author/sender name (to be displayed on a button on the get started page)
3. A subject (to be displayed on a button so that the user can choose a specific email)
4. A html of the sent email (stored as a string) (to be displayed in the webpage when the subject button is hit)


*  "emails": {
*       "id": "/emails",
*       "type": "array",
*       "items": {
*         "id": "/emails/0",
*         "type": "object",
*         "properties": {
*           "author": {
*             "id": "/emails/0/author",
*             "type": "string"
*           },
*           "id": {
*             "id": "/emails/0/id",
*             "type": "string"
*           },
*           "subject": {
*             "id": "/emails/0/subject",
*             "type": "string"
*           },
*           "html": {
*             "id": "/emails/0/html",
*             "type": "string"
*           }