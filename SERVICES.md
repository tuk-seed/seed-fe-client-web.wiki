**SCII/00615/2020 **
   
**MILKA MUCHIRI**

**email:6milkawanjiru@gmail.com**

Client                    Service Portal

  |                             |
  |     Request Login Page      |
  |---------------------------> |
  |                             |
  |     Render Login Page       |
  | <---------------------------|
  |                             |
  |      Submit Credentials     |
  |---------------------------> |
  |                             |
  |   Verify Credentials        |
  |---------------------------> |
  |                             |
  |    Authentication Result    |
  | <---------------------------|
  |                             |
  |   Render Dashboard Page     |
  | <---------------------------|
  |                             |
  |      Interact with Portal   |
  |---------------------------> |
  |                             |
  |      Perform Actions        |
  |---------------------------> |
  |                             |
  |    Process Action Requests  |
  |---------------------------> |
  |                             |
  |    Return Action Results    |
  | <---------------------------|
  |                             |
  |      Log Out                |
  |---------------------------> |
  |                             |
  |      Render Logout Page     |
  | <---------------------------|
  |                             |







program flow

1. The customer requests the login page from the customer care portal which acts as the service portal.
2. The customer care portal renders the login page and sends it back to the customer.
3. The customer submits their credentials which are username and passwords to the customer care portal
which verifies the provided credentials.
4. The authentication result that is success or failure is sent back to the customer.
5. If authentication is successful, the service portal renders the dashboard page for the customer.
6. The customer interacts with the service portal by performing various actions such as action request.
7. The service portal processes the action requests and returns the results of the actions back to the customer.
8. When the customer decides to log out, they send a logout request to the service portal which renders the logout page and sends it back to the client.