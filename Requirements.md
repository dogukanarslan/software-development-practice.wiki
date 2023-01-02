# Requirements
## Functional
### Authentication
1. If the current authentication token is not valid, the system shall redirect the user to the login
page.
2. The system shall prevent registering with an existing email.
3. The system shall require user password at least 6 characters.
### Create
1. When a user saves a pin, the system shall add it to pins page.
2. When a user creates a to-do, the system shall add it to the to-dos page.
3. When a user creates an account, the system shall validate if it is a valid email address.
4. The system shall store references of contents from different resources.
5. When a user saves content from any source, the system shall create a reference to the
database.
### List
1. The system shall sort records by descending order.
2. The system shall sort records by created at column.
3. The system shall list current user pins and all user pins separately.
4. The system shall allow the user to search for pins by title and description.
5. The system shall allow users to search for other users by name and surname.
6. The system shall allow the user to list all pins or pins that he/she follows.
### Interaction
1. When a user likes a pin, the system shall check if that post is previously disliked.
2. The system shall allow users to follow other users.
3. The system shall allow the user to add to-do on the existing pin.
4. The system shall have like and dislike functions for pins.
5. The system shall allow each post to be liked once by each user.
6. When a user deletes a to-do, the system shall redirect him to the to-dos page.
## Non-Functional
The system shall have reusable components.
1. The system shall have reusable components.
2. The request shall return a response in maximum 5 seconds.
3. The password of user accounts shall be hashed.
4. The authentication token shall be valid for 3 days