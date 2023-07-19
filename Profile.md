**# 1. My Profile Introduction**
My Profile is a web application that allows users to create and manage their personal profile. It provides various features to customize profile information, such as setting a profile picture, editing the name and email, changing the password, and saving the changes. Users can also log out from their account when needed.
**# 2. Features**
The My Profile web application offers the following features:
_**Profile Picture:**_
Set or change the profile picture.
Display the current profile picture.
Upload/select a new picture from the device.
Save the selected picture as the new profile picture.
_**Edit Name:**_
* View the current name.
* Enter edit mode for the name.
* Modify the name in an input field.
* Save the changes to the name.
_**Edit Email:**_
* View the current email address.
* Enter edit mode for the email.
* Update the email address in an input field.
* Save the changes to the email.
_**Change Password:**_
* Enter the current password for verification.
* Specify a new password.
* Confirm the new password.
* Save the updated password.
_**Save Changes:**_
* Save all modifications made to the profile (picture, name, email, and password).
_**Logout:**_
* Terminate the current session and log out from the account.
**# 3. Program Flow**
The program flow of the My Profile web application is as follows:
1.	User visits the My Profile webpage and logs in to their account.
2.	The profile information (picture, name, email, and password) is fetched and displayed.
3.	User can:
4.	Set or change the profile picture by uploading/selecting an image.
5.	Edit the name by entering edit mode and modifying the name in an input field.
6.	Update the email address by entering edit mode and modifying the email in an input field.
7.	Change the password by entering the current password, specifying a new password, and confirming it.
8.	Save the changes made to the profile.
9.	Log out from the account.
10.	If the user saves the changes, the modified profile information is updated and saved in the backend.
11.	If the user logs out, the session is terminated, and the user is redirected to the logout page or login screen.
**# 4. Sequence Diagram**
Here's a simplified sequence diagram illustrating the interactions between the user and the My Profile web application:
User                       Web Application                  Backend Server

  |                                |                                |
  |       Log in to account        |                                |
  |------------------------------>|                                |
  |                                |    Fetch profile information    |
  |                                |------------------------------->|
  |                                |                                |
  |         Display profile        |                                |
  |<-------------------------------|                                |
  |                                |                                |
  |   Modify profile picture       |                                |
  |--------------------------------|                                |
  |                                |   Upload/Select picture dialog  |
  |                                |<-------------------------------|
  |                                |                                |
  |      Save profile picture      |                                |
  |--------------------------------|                                |
  |                                |        Update profile picture   |
  |                                |------------------------------->|
  |                                |                                |
  |       Edit name                |                                |
  |--------------------------------|                                |
  |                                |          Enter edit mode        |
  |                                |------------------------------->|
  |                                |                                |
  |   Modify name                   |                                |
  |--------------------------------|                                |
  |                                |          Save name changes      |
  |                                |------------------------------->|
  |                                |                                |
  |   Edit email                   |                                |
  |--------------------------------|                                |
  |                                |          Enter edit mode        |
  |                                |------------------------------->|
  |                                |                                |
  |   Modify email                  |                                |
  |--------------------------------|                                |
  |                                |         Save email changes      |
  |                                |------------------------------->|
  |                                |                                |
  |   Change password              |                                |
  |--------------------------------|                                |
  |                                |     Enter current password      |
  |                                |------------------------------->|
  |                                |                                |
  |   Specify new password          |                                |
  |--------------------------------|                                |
  |                                |         Confirm password        |
  |                                |------------------------------->|
  |                                |                                |
  |   Save new password             |                                |
  |--------------------------------|                                |
  |                                |      Update password in backend |
  |                                |------------------------------->|
  |                                |                                |
  |   Save profile changes          |                                |
  |--------------------------------|                                |
  |                                |     Update profile in backend   |
  |                                |------------------------------->|
  |                                |                                |
  |     Log out                     |                                |
  |--------------------------------|                                |
  |                                |        Terminate session        |
  |                                |------------------------------->|
  |                                |                                |
  |    Redirect to logout page      |                                |
  |<-------------------------------|                                |
  |                                |                                |


