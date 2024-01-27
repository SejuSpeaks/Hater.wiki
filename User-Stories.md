## **Feature: Application Header**
* As a site visitor or authenticated user, I want to see a logo in the upper middle of every page so that I know which site I'm on.
* As a site visitor or authenticated user, when I click the logo, I want to return to the home page.
* As a site visitor or authenticated user, I want to see the name of the application in the browser tab so that I can quickly find this app when I have other tabs open.
* As a site visitor, I want quick access to the "Log In" or "Sign Up" button in the upper right of every page (actions/flow are in a separate feature).
* As an authenticated user, I want quick access to a button to open the User Menu (menu/actions are in a separate feature).

## **Feature: Log In**
* As a site visitor (when not signed in). I want to be able to sign in from any page.
* As an authenticated user, I want to refresh any page I'm on and stay signed in.

## **Feature: User Menu and Log Out**
* As an authenticated user (signed in), I want to be able to sign out from any page.
* As an authenticated user, I want to be able to view my account information from any page.

## **Feature: Sign Up**
* As a site visitor, I want to quickly create an account from any page.
* As a new user, I want to be able to automatically sign in when I create a new account.
* As a site visitor, if I make a mistake while creating my account, I want to be able to see messages notifying me of what is wrong (could be one or more errors).

## **Feature: Landing Page - List of All Albums**
* As a site visitor or authenticated user, I want to see a list of albums ordered by average rating with a thumbnail image, artist, title, release date, average rating.
* As a site visitor or authenticated user, I want to be able to click any of these albums and be taken to the album's detail page.


## **Feature: Landing Page Search Bar**
* As a site visitor or authenticated user, I want to be able to search for any album based on the title, artist Name, Genre, or description 


## **Feature: View Album Details**
* As a site visitor or authenticated user, I want to see an album cover image on the album’s details page with:
    * Title
    * Artist
    * Description
    * Genre
    * Release date
    * Likes

## **Feature: View Ratings and Reviews**
* As a site visitor or authenticated user, when viewing the home page, I want to see the rating of each album.
* As a site visitor or authenticated user, when viewing an album's details, I want to see the reviews posted for that album.
* As an authenticated user, if there are no reviews yet, I should see a prompt encouraging me to leave the first review.
* As a site visitor or authenticated user, I want to see the average rating for the album.

## **Feature: Create a New Album**
* As an authenticated user, I want to be able to create an album.
   * So that I can share albums to be rated by other users.
* As an authenticated user, if I make a mistake while creating an album, I want useful error messages (a.k.a. validation).
   * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries.
      * So that I can try again without needing to refill forms I entered valid data into.
* As an authenticated user, when I successfully create an album, I want to see its details immediately.
    * Page should redirect to album details page.

## **Feature: Post a Review**
* As an authenticated user, when viewing an album's details, I want to leave a review about that album.
   * So that I can share my opinion on the album with other users.
* As an authenticated user, when posting a review, I want to set a star rating from 1 to 5.
   * So that I can express my opinion on the album in a concise way.
* As an authenticated user, when posting a review, if I forgot to enter text or a rating for the message, I want to see a friendly error message.
   * So that I can easily and quickly fix these errors before reattempting to post a review.
* As an authenticated user, I should not be able to review my own album.

## **Feature: Update an Album**
* As an authenticated user, I want to update an album I created.
  * So that I can fix any errors I made when initially creating the album.
* When updating an album, I want to be able to update as many/few features as I would like while all other information remains.
  * So that I don't need to re-enter any information which is already correct.


## **Feature: Delete an Album**
* As an authenticated user, I want to delete an album I created.
  * I would like to be able to do this from the My Albums tab on my profile page.
* As an authenticated user, I want to be prompted to confirm deleting an album before it happens.
  * Page should automatically reload with deleted album removed.

## **Feature: Delete a Review**
* As an authenticated user, I want to be able to delete a review I posted.
  * I would like to be able to do this from the review album's detail page.
* As an authenticated user, I want to be prompted to confirm deleting a review before it happens.
  * Page should automatically reload with deleted review removed.

## **Feature: Like an Album**
* As an authenticated user, I want to be able to "like" an album. 
  * I want to be able to do this from the album's detail page.
  * I want to be able to do this by clicking an icon/button on or near the album.
  * Page should automatically update with created "like" added.
* Liked album should appear on Like detail page, which includes artist, album, and title.
* As an authenticated user, I should not be able to like my own album.

## **Feature: Delete an Album Like**
* As an authenticated user, I want to delete a "like" of an album.
  * I want to be able to do this from the album's detail page.
  * I want to be able to do this by clicking an icon/button on or near the album.
    * Page should automatically update with deleted "like" removed.

## **Feature: Profile Page**
* As an authenticated user, I can view my profile page
* As an authenticated user, I should be able to see a list of my Reviewed Albums which shows Album image, artist, title and rating we gave it, 
* As an authenticated user, I should be able to see a list of my Liked Albums which shows Album image, artist name, title, and release date,
* As an authenticated user, I should be able to see a list of my Albums, which shows albums we created alongside an update and delete button to manage album 

***