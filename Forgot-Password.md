Name: Evans Omondi Odundo REG: SCII/01012/2020 Email: evansodundo46@gmail.com

FORGOT PASSWORD PAGE DOCUMENTATION

DESCRIPTION

This documentation provides an overview and explanation of the "Forgot Password" page. The page allows users to reset their password  when they forget their password by simply entering their email to receive a reset code which is used to verify before updating password.

 FEATURES

1.Email Validation: The page validates the entered email address to ensure it is in the correct format before proceeding with the password reset process. This helps prevent errors and ensures that the user provides a valid email address.

2.Step-by-Step Process: The page guides the user through a step-by-step process. Initially, the user is prompted to enter their email address. Once the email is validated, they are then prompted to enter the verification code and set a new password. This step-by-step approach provides clarity and ensures a smooth user experience

3.Password Confirmation: The page includes a password confirmation field to ensure that the user enters the correct password. This helps prevent errors and provides confidence that the user has set their desired password correctly.

4.Success Message: After successfully updating the password, the page displays a success message to inform the user that the password has been updated. This confirmation message reassures the user and provides a positive feedback.

5.Login Link: The success message includes a link to the login page, allowing the user to easily navigate back to the login screen and use their updated password to log in. This link enhances user convenience and provides a seamless transition to the login process

6.Error Handling: The page incorporates basic error handling, such as displaying an alert when invalid input is provided or passwords do not match. These error messages help users identify and correct their mistakes, promoting a smooth and error-free password recovery process.



 PROGRAM FLOW

1. The user opens the "Forgot Password" page.
2. The page is loaded, displaying an email input field and a "Send Code" button.
3. The user enters their email address and clicks the "Send Code" button.
4. The page captures the email address and calls the `submitForm()` JavaScript function.
5. The `submitForm()` function validates the email address. If it is valid, the function hides the email form and displays the password form.
6. The user is prompted to enter the verification code, new password, and confirm the new password.
7. After entering the necessary information, the user clicks the "Update Password" button.
8. The `updatePassword()` JavaScript function is called.
9. The `updatePassword()` function validates the password and password confirmation. If they match, the function hides the password form and displays the success message.
10. The user sees the success message, indicating that the password has been updated successfully.
11. The success message also includes a link to the login page.
12. If the user clicks the "LOGIN" link, they are redirected to the login page.

SEQUENCE DIAGRAM


![WhatsApp Image 2023-07-18 at 16 20 41](https://github.com/tuk-seed/seed-fe-client-web/assets/139465352/94102a1e-bb24-433d-b955-5a5df0f7e0d4)


FLOWCHART 



![IMG_20231114_172235_3](https://github.com/tuk-seed/seed-fe-client-web/assets/139465352/140964e4-e395-4a78-8dd8-ec0efc92d07c)


USE CASE DIAGRAM




![IMG_20231114_173639_2](https://github.com/tuk-seed/seed-fe-client-web/assets/139465352/4286970c-6fc8-4b08-aa50-f6ec88d212f8)


