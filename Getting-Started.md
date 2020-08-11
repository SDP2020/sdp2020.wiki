Getting Started:
Begin a session by providing either the login or registration endpoint with a person number and password combination. This will provide an authentication token if valid or return an error code otherwise.
The login endpoint cannot be used until the registration endpoint has been called for the specified person number.
The authentication token should then be stored on the client-side to allow for automatic logins and further validation.
The client can then send further requests to the API now that it has a valid session.
