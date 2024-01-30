# Users
## Sign Up
* As an unregistered and unauthorized user I want them to be able to choose to sign up and optionally add an about section, a profile image, and a banner image.
* Sign-up should take email, password, and username


## Log in
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
* The login form should take email and password.
* Logging in should take user to their personal page.

### For both Sign Up and Log in
- Entering invalid data should show the failed validations (marking the invalid inputs).

## Logout
* The user should find a logout button in the navbar everywhere on the site and it should redirect them to the home page area

## Demo User 
* As an unregistered and unauthorized user there should be a button in the log-in/sign-up modal that logs you in as a demo user.

# Books/Albums
## Creating a book/album
* For logged-in users there should be an option in the user dropdown (visible on all pages) as well as on the user's page to make a new book
* Clicking that option should take them to the form page ```/books/new``` that contains a form with several fields and "publish" and "cancel" buttons
* The user should then be able to create their own book by providing a cover image, a synopsis/description, privacy status, and a title.
* Doing so should bring them to the newly created and empty book
## Viewing a book/album
* Logged out users should be welcomed by a welcoming page at ```/home``` that contains a welcome message, two tutorial books on how to get started, and a random sample book to read.
* Once logged in, the ```/home``` page should become a feed of newest books laid out top to bottom. 
* Only logged in users get the option to follow a book, others get told to sign-in.
## Updating a book/album
* Logged in users should have the ability to update their book by selecting the "edit" button beside their book on their personal page at '/user/:username'
* Logged in users should have the ability to provide a new image for their book's cover or change the synopsis/privacy status
## Deleting a book/album
* A logged in user should be able to burn/delete their own book from the user page ```/user/:username``` and its contents by hovering over the book and selecting the "delete" icon that would appear in the corner on hover. A modal should appear to confirm this action
* This should keep them on the user page
* (Potentially add burning sound effect)

# Pages/Posts
## Creating a page/post
* Next to your books on your ```/user/:username``` page should be a button to add a new page/post to the associated book
* The page/post modal or page (if page ```/books/:bookId/new``` would then pop up with fields for an image and caption as well as "publish" and "cancel" buttons
* Adding a page/post should require an image and a caption/description
## Viewing a page/post
* Logged out and logged in users should be able to view pages/posts by clicking the book from either a users ```/user/:username``` page or the home feed ```/home```.
* Only logged in users should have the option to make an annotation/comment but anyone can view annotations/comments
## Updating a page/post
* Logged in users should have the ability to change the image for a page or the text displayed when viewing the page at ```/books/:bookId/:pageId```.
* There should be a button to edit at the top of the page.
* Clicking the edit button should bring up the same post modal or page with the pages current information filled in for editing.
## Deleting a page/post
* Logged in users should be able to delete/tear out a page in the book by clicking a button in the corner of the page view at ```/books/:bookId/:pageId```.
* (Potentially add tearing sound effect)