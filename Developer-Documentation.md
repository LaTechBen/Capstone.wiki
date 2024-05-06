## DOCUMENTATION

### Upon App start:
* initState: A listener is activated which will track changes in log-in status.
* loggedin: login status changed by listener. Used for determining home page routing to keep a logged-in user from having to log-in everytime.

### Login page:
* signUserIn: Handles request to Firebase to authenticate user sign-in information. 
* goToForgotPassword: Navigates user to the forgot password page. 
* signUserUp: Navigates user to the CreateAccount page. 
* signUserInWithGoolge: Handles request to Firebase/GoogleOauth sign-in. 

### Forgot Password: 
* submitForgotPassword: Handles request to Firebase to send the user an email to reset the password.

### Create Account:
* click: Pushes the HomePage onto the Navigator stack and (will) submit filled in information to Firebase to log the new user.
* FirebaseFirestore.instance.collection('users').doc(uid).set : Sends a request to Firebase to create a dataset attached to a unique user ID.

### Settings Page: 
* SettingsPage() function holds the page elements
* SettingsBody() function holds the page's buttons
* SettingsButton() function holds the button's logic
#### Account Information Page (accountinfo_page.dart)
* AccountInfoPage() holds all of the UI elements
* UI elements for Take Picture and Upload from Gallery
** Asks permissions to use Camera and Storage
##### Account Information Page (Database)
* Database has been configured with username, phone, email, and password elements
#### Personal Information Page (personalinfo_page.dart)
* PersonalInfoPage() holds all of the UI elements
* PersonalInfoList() holds the list of text boxes
* _fetchUserData() fetch user data from firestore
* _updateUserData() update user data in firestore

### Homepage:
* HomePage: the main class that contains containers for the users, stories, posts, and the navigation bar.
* MyHomePage: this class picks which class to run between the homepage, settings page and user profile. The navigation bar can be used to switch between the pages.
* profileImages: A list that stores user profile images. 
* posts: A list that stores user posts.
* likeCounts: A map that maps each post to the number of likes.
* commentsMap: A map that maps each post to the comments on it.
* getImageUrl: Fetches the reference of the image folder from the firebase storage and returns its url as a string.

### CreateOutfitPage: 
* getData: retrieves the currently logged in user's uid, display name, etc.
* selectedImages: take the selected images and adds them to a list for future manipulation.
* convertXFilesToFiles: converts the list of XFiles to a list of Files.
* convertXFiletoFile: converts the XFile to a  File.
* storeImages: takes the list of File (s) to be stored under the user's private or public posts.

### Search Page
* final snapshot = await _firebase.collection('posts').get(); Retrieve 'posts' from DB
* final snapshot = await _firebase.collection('users').get(); Retrieve 'users' from DB
* Algorithm to Sort Post According to the most 'Trending'
* Search Terms are compared and weighted to provided accurate suggestions

### Followers Page
* Displays all account's usernames that follow the account.
* This page is accessible by pressing on the Followers in the User Profile.

### Private Outfits Page
* Displays all of the private outfits a user creates. these outfits can be deleted or moved to public.

### Grid Image Page
* Displays all of the images from a post in a grid on the page.

### Firebase Auth Service:
* signUpWithEmailAndPassword: Creates firebase account with provided email and password.
* signInWithEmailAndPassword: Signs in user with provided email and password.

### Firebase Write Service:
* uploadImage: Function that create a new 'outfit' or 'post' under the user's database tree, specifically posts with a single image.
* storeImage: Function that a single images to Firebase Storage and returns the Url on its stored location.
* UploadImages: Function that create a new 'outfit' or 'post' under the user's database tree, specifically posts with multiple images.
* StoreImages: Function that uploads a list of images to Firebase Storage and returns the list of Urls on their stored location.
* uploadOutfit: Function that uploads a single outfit.
* deletePost: Function that removes a post from the database.
* moveOutfitToPublicOrPrivate: Function that moves a post to either public or private.

### FireStore Database:
* All data is stored in a collection called "users". Each user collection will hold all relevant information about that user. Other collections will branch off from inside the "users" collection like "posts" and "outfits". When wanting to create a new collection, always have it placed inside the "users" collection. Refrain from adding individual properties using firebase's UI, instead create the post and put requests inside of the app when adding data so every collection will look the same. If you are making additions to the "users" collection, make sure the field is generated on account creation and notify everyone so they can delete their account and create a new one.
* [How FireStore works](https://github.com/LaTechBen/Capstone/wiki/Firebase#firestore-database)