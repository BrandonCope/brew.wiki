User Stories for Brew

# Users

## Sign up
 - As a new user, I would like to be able to sign up and create a new account, so I can start hosting my brewery or writing reviews.

### Acceptance Criteria:
 - When I open the app, I am greeted by a splash page with a signup button at the top-right of the site that redirects me to a sign up page.
 - When I click the signup link, I am brought to a signup form with fields for email, first name, last name, and password.
 - When I submit the form with valid data, a new account is created and I am redirected to a public feed showing possible breweries.
 - When I submit the form with invalid data, I will receive one or more error messages indicating why the data is invalid, and the form will be populated with my previous entries, except for the password field.

## Log In 
 - As a registered user, I want to be able to log in to my account, so I can start hosting my brewery or writing reviews.
### Acceptance Criteria:
  - When I open the app, I am greeted by a splash page with a login button at the top-right of the site that redirects me to a login page.
 - If I am not logged in, I can look at brewery details, but if I attempt to review, a modal will appear prompting me to log in or sign up.
On the modal, there will be a link that brings me to the login form, or sign up form.
 - The login form will have fields for a credential (email or username) and a password.
 - When I submit the form with valid data, I will be logged in to my account and returned to the splash page with a new navbar.
 - When I submit the form with invalid data, I will receive one or more error messages indicating why the data is invalid, and the form will be populated with my previous entries, except for the password field.

## Log Out
 - As a registered and logged-in user, I want to be able to log out of my account, so that no one else with access to the device I am using can use my account.

### Acceptance Criteria:
 - In the nav bar, there will be a dropdown menu, with an option to log out.
 - When I click the logout button, I will be logged out of my account, remain on the current page, hosting a brewery or leaving reviews will not be available.
---------------------------------------------------------------------------------------------------------------------------------------------------------

# Breweries

## Post Image/Post
 - As a user I want to be able to host breweries, I want to be able to share my business to the masses.

### Acceptance Criteria:
 - There will be a button on the nav bar so when I click it, it will bring me to the form component that will have the necessary inputs for me to make a page.
 - In the modal or component there will be a inputs for me to submit my breweries name, location, time of operation.
 - The inputs will be required, if they are left empty error message will appear above the form stating if there are form errors.
 - To exit out of the form page without submitting there will be a home button for me to exit out of the form component.

## View Breweries
 - As a user I want to be able to see my own brewery as well as other users' breweries.

### Acceptance Criteria: 

 - When I am on the splash page I will have possible breweries listed to visit displayed. Clicking the boxed brewery item will take the user to the breweries detail page.

## Edit Breweries
 - As a user I want to be able to edit my own Breweries details for any changes.

### Acceptance Criteria:
 - On the brewery detail page, there will be a settings button where it will open a menu with a button to edit.
 - Once clicked on edit it should show up a form that's similar to adding a brewery, but will have the already stored information filled out.
 - It will have the same error handling as posting a brewery.
 - If you no longer want to edit you will click outside of the modal to cancel.

## Delete Brewery
 - As a user I want to be able to delete a Brewery I have made in case I decide to close my business or just no longer want to host on Brew.

### Acceptance Criteria:

 - On the details image page, there will be a settings button when opened there will be a button to delete.
 - When the delete button is clicked a confirm modal will pop up with a button to confirm. 
 - If a user decides to no longer delete a Brewery after clicking on the delete button there will be a button to cancel or a user can click outside of the modal to cancel the confirm modal.
---------------------------------------------------------------------------------------------------------------------------------------------------------
# Review/rating

## Post review/rating on a brewery page

 - As a logged in user, I would like to leave a review on a breweries page.

### Acceptance Criteria:
 - When clicking the leave a review button from the brewery detail page, I will be given a modal that will have rating input, a text field, and a button to submit

## Read review/rating on a brewery
 - As a logged-in user, I would like to be able to view the reviews/ratings that people leave on my brewery and other users’ breweries, so that I can see their reactions and opinions.

### Acceptance Criteria:

 - Underneath a breweries details, there is a section for reviews, where I can read the reviews/ratings left by other users.

## Edit review/rating on a brewery

 - As a registered and logged-in user, I want to be able to edit a review that I previously created, so that I can correct any mistakes, clarify what I wrote, or changes in opinion.

### Acceptance Criteria:

 - There will be an edit button near the review that I wrote.
 - When I click the edit button, a modal form will appear, prepopulated with the text of my review and rating.
 - I can edit the content of my review/rating and click submit to update it.

## Delete review/rating on a brewery

 - As a logged in user, I would like to delete reviews that I have posted.

### Acceptance Criteria:
 - I can see a delete button that is clearly associated with my posted review/rating.
 - When I click the button to delete, I should be prompted with a modal form to confirm I want to delete.
 - The confirm modal will ask me if I want to delete, along with buttons that confirm delete, or cancel.
 - If I confirm the delete, my specified review/rating will be deleted, and dynamically removed from the feed.
 - If I click cancel or click outside of the modal, the modal closes and the review/rating is not deleted.

---------------------------------------------------------------------------------------------------------------------------------------------------------
# Search

## Search for breweries

 - As a logged in user, I would like to search for breweries by name or city.

### Acceptance Criteria:
 - I should see a search bar that I can input my search into.
 - searches should take me to a list of possible search findings.



 