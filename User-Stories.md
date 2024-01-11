## **Feature: Application Header**
* As a site visitor or authenticated user, I want to see a logo in the upper left of every page so that I know which site I'm on.
* As a site visitor or authenticated user, when I click the logo, I want to return to the home page.
* As a site visitor or authenticated user, I want to see the name of the application in the browser tab so that I can quickly find this app when I have other tabs open.
* As a site visitor, I want quick access to the "Log In" or "Sign Up" button in the upper right of every page (actions/flow are in a separate feature).
* As an authenticated user, I want quick access to a button to open the User Menu (menu/actions are in a separate feature).

## **Feature: Log In**
* As a site visitor (when not signed in). I want to be able to sign in from any page.
* I want to be able to press a single button to successfully log in to a "demo" account.
* As an authenticated user, I want to refresh any page I'm on and stay signed in.

## **Feature: User Menu and Log Out**
* As an authenticated user (signed in), I want to be able to sign out from any page.
* As an authenticated user, I want to be able to view my account information from any page.

## **Feature: Sign Up**
* As a site visitor, I want to quickly create an account from any page.
* As a new user, I want to be able to automatically sign in when I create a new account.
* As a site visitor, if I make a mistake while creating my account, I want to be able to see messages notifying me of what is wrong (could be one or more errors).

## **Feature: Landing Page - List of All Albums**
* As a site visitor or authenticated user, I want to see a list of albums with a thumbnail image, artist, title, release date, reviews

## **Feature: View Album Details**
* As a site visitor or authenticated user, I want to see a minimum of 1 image on the album’s details page with:
    * Title
    * Artist
    * Description
    * Release date
    * Likes

## **Feature: View Ratings and Reviews**
* As a site visitor or authenticated user, when viewing the home page, I want to see the rating of each album (average rounded to 1 decimal place).
* As a site visitor or authenticated user, when viewing an album's details, I want to see the reviews posted for that album. Starting with the most recent.
* As an authenticated user, if there are no reviews yet, I should see a prompt encouraging me to leave the first review.
* As a site visitor or authenticated user, I want to see the average rating for the album rounded to the nearest single decimal place, followed by the number of reviews posted for that album.

## **Feature: Create a New Album**
* As an authenticated user, I want to create an album to include in the directory.
* As an authenticated user, if I make a mistake while creating an album, I want useful error messages (a.k.a. validation).
* As an authenticated user, when I successfully create an album, I want to see its details immediately.
    * Page should redirect to album details page. 

## **Feature: Post a Review**
* As an authenticated user, when viewing an album's details, I want to leave a review about that album.
* As an authenticated user, when posting a review, I want to set a star rating from 1 to 5.
* As an authenticated user, when posting a review, if I forgot to enter text or a rating for the message, I want to see a friendly error.

## **Feature: Update an Album**
* As an authenticated user, I want to update an album I created.
    * I want to be able to update as many/few features as I would like while all other information remains.


## **Feature: Delete an Album**
* As an authenticated user, I want to delete an album I created.
* As an authenticated user, I want to be prompted to confirm deleting an album before it happens.
  * Page should automatically reload with deleted album removed

## **Feature: Delete a Review**
* As an authenticated user, I want to be able to delete a review I posted.
  * Page should automatically reload with deleted review removed

## **Feature: Like an Album**
* As an authenticated user, I want to be able to like an album. 
* Liked album should appear on Like detailed page. 

## **Feature: Delete an Album Like**
* As an authenticated user, I want to delete a like of an album.
    * Page should automatically reload with deleted "like" removed


***
