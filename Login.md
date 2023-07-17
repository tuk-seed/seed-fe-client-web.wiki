SCII/00643/2020 
IVY NAGIDE 
ivynagi28@gmail.com


**Program Flow:**

1. The user accesses the website and navigates to the "Login" page.
2. The server receives the request and sends the "Login" page HTML document to the user's browser.
3. The browser renders the HTML document and displays the "Login" page to the user.
4. The user enters their username and password into the login form.
5. The user submits the form by clicking the "Login" button.
6. The browser validates the form data and sends an HTTP POST request to the server.
7. The server receives the request and processes the form data.
8. The server verifies the user's credentials by checking against a database or other authentication mechanism.
9. If the credentials are valid, the server creates a session for the user and sends a success response back to the browser.
10. The browser updates the user interface to reflect that the user is logged in.
11. If the credentials are invalid, the server sends an error response back to the browser.
12. The browser displays an error message to the user indicating that the login attempt failed.

**Diagram:**

```plaintext
User Browser         Server
      |                   |
      |---(1) Request---->|
      |                   |
      |<--(2) HTML Doc----|
      |                   |
      |---(5) Form Submit>|
      |                   |
      |<--(6) POST Req----|
      |                   |
      |---(7) Data Proc-->|
      |                   |
      |---(8) Auth Check->|
      |                   |
      |<--(9) Success-----|
      |                   |
```

