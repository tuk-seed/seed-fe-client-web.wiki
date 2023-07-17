Reg No:SCII 00822 2019 
Name:Hadija Suleiman Mahmoud
Email: hadijasuleiman@students.tukenya.ac.ke

**About Us Page Documentation by Hadija_S_Mahmoud**
---

**Program Flow:**

1. The user accesses the website and navigates to the "About Us" page.
2. The server receives the request and sends the "About Us" page HTML document to the user's browser.
3. The browser renders the HTML document and displays the "About Us" page to the user.
4. The user can read the information and view any images or media content on the page.
5. Optionally, the user can interact with the page by clicking on links or buttons to perform additional actions.
6. If the user clicks on a link, the browser sends a new request to the server to fetch the linked content.
7. The server processes the request and sends the requested content back to the browser.
8. The browser renders the new content and displays it to the user.
9. The user continues to interact with the page as desired.

**Sequence Diagram:**

```plaintext
User Browser            Server
      |                      |
      |----(1) Request------>|
      |                      |
      |<---(2) HTML Document-|
      |                      |
      |----(6) Request------>|
      |                      |
      |<---(7) Content-------|
      |                      |
```

Explanation:
1. The user's browser sends an HTTP request to the server for the "About Us" page.
2. The server processes the request and responds with the "About Us" page HTML document.
6. If the user interacts with the page and clicks on a link, the browser sends another HTTP request to the server.
7. The server processes the request and responds with the requested content.


