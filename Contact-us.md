Reg: SCII/02819/2020
Name: Edina Valence
Email: edinavalence@gmail.com

1. The user accesses the website and navigates to the "Contact Us" page.
2. The server receives the request and sends the "Contact Us" page HTML document to the user's browser.
3. The browser renders the HTML document and displays the "Contact Us" page to the user.
4. The user fills out the contact form with their name, email address, and message.
5. The user submits the form by clicking the "Submit" button.
6. The browser validates the form data and sends an HTTP POST request to the server.
7. The server receives the request and processes the form data.
8. The server may perform additional validation or processing of the submitted data.
9. The server may store the contact information in a database or send it via email to the appropriate recipient.
10. The server sends a response back to the browser indicating the success or failure of the form submission.
11. The browser displays a confirmation message to the user based on the server's response.

**Diagram:**

```plaintext
User Browser          Server
      |                    |
      |----(1) Request---->|
      |                    |
      |<---(2) HTML Doc----|
      |                    |
      |---(5) Form Submit->|
      |                    |
      |<---(6) POST Req----|
      |                    |
      |----(7) Data Proc-->|
      |                    |
      |<---(10) Response---|
      |                    |
```

