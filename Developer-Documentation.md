## DOCUMENTATION

### Login page:
* signUserIn: Handles request to Firebase to authenticate user sign-in information. 
* goToForgotPassword: Navigates user to the forgot password page. 
* signUserUp: Navigates user to the CreateAccount page. 
* signUserInWithGoolge: Handles request to Firebase/GoogleOauth sign-in. 

### Forgot Password: 
* submitForgotPassword: Handles request to Firebase to send the user an email to reset the password.

### Create Account:
* click: Pushes the HomePage onto the Navigator stack and (will) submit filled in information to Firebase to log the new user.


### Settings Page: 
* Account Information Page (accountinfo_page.dart)
* Personal Information Page (personalinfo_page.dart)

### Homepage:
* HomePage: the main class that contains containers for the users, stories, posts, and the navigation bar.
