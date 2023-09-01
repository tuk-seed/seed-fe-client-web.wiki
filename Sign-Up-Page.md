 SIGN UP PAGE DOCUMENTATION

Esther Akoth
SCII/00646/2020

DESCRIPTION

This documentation provides an overview and explanation of the "Sign Up" page. The page allows new users to create an account by providing their name, email, mobile number, and password. It also offers options for users who already have an account to sign in. Additionally, there is a checkbox for accepting the terms and conditions during the registration process.


FEATURES

1. User Registration: The primary purpose of this page is to facilitate user registration. Users are required to fill out essential information, including their name, email, mobile number, and password.

2. Existing User Sign-In: To cater to existing users, the page includes an option or link for users to sign in if they already have an account. This simplifies the navigation for returning users.

3. Email Validation: The page validates the entered email address to ensure it is in the correct format and not already associated with an existing account. This validation helps prevent duplicate accounts and ensures data accuracy.

4. Password Strength: The page enforces password strength requirements to enhance security. Users are encouraged to create strong passwords by including a combination of uppercase and lowercase letters, numbers, and special characters.

5. Mobile Number Verification: To enhance security and user verification, the page may send a verification code to the provided mobile number. Users need to enter this code to confirm their mobile number's accuracy.

6. Terms and Conditions: Users are presented with a checkbox to accept the terms and conditions of the service. This is a legal requirement and ensures users are aware of and agree to the platform's terms.

7. Error Handling: The page incorporates error handling mechanisms to display appropriate error messages when users provide invalid information or encounter registration issues. This helps users identify and correct their mistakes.


PROGRAM FLOW

1. The user navigates to the "Sign Up" page.
2. The page loads, displaying input fields for name, email, mobile number, password, and the terms and conditions checkbox.
3. The user enters their registration information into the respective fields.
4. If the user selects the "Sign In" option for existing users, they are redirected to the sign-in page.
5. The user checks the "Accept Terms and Conditions" checkbox.
6. The page validates the email address to ensure it is unique and in the correct format.
7. If the email is valid and not already registered, the page proceeds to validate the password and mobile number (if applicable).
8. If all information is valid, the user clicks the "Sign Up" button.
9. The registration data is submitted to the server for account creation.
10. If successful, a success message is displayed, indicating that the registration is complete.
11. If there are any errors or issues, appropriate error messages are displayed to the user.
12. The user can then choose to sign in or continue using their newly created account.

SEQUENCE DIAGRAM

![S](https://i.stack.imgur.com/eI9Vm.png)