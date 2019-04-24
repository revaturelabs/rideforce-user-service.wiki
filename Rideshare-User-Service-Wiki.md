### Cognito Registration Details
When a request to register a user is received from the Rideshare Client, the request is mapped to the User Controller.  
The User Controller passes the specified user to AuthenticationService, where user gets registered within the AWS Cognito User Pool, and persisted to the database.