# Sign up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the /signup page:
  * I would like to be able to input my email, first name, last name and password into a user friendly form.
  * I would like the website to log me in upon successful completion of the sign-up form and redirect me to my profile/start page so I can begin using the app.
  * If I enter invalid data into the sign-up form:
  * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (minus my password).
  * So that I can conveniently try again without needing to refill the entire form.

# Log in
* As a registered and authorized user, I want to be able to log in to the website via a log in form.
  * When I'm on the /login page:
  * I would like to be able to input my email and password into a user friendly form.
  * I would like the website to log me in upon successful completion of the log in form and redirect me to my profile/start page so I can begin using the app.
  * If I enter invalid data into the log in form I want the form to repopulate the valid data I've already entered (Not the password).
So that I don't have to re-enter things that were correct.:
  * So that I can conveniently try again without needing to refill the entire form.

# Log out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
  * I can log out of my account and be redirected to the splash page
  * So I can easily log out and keep my information secure.

# Demo user
* As an unregistered and unauthorized user, I would like an easy to find button on both the sign up and log in pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the /signup or /login pages:
  * I can click on a Demo User button to log me in and allow me access as a normal user
  * So that I can test the site's features and functionality without needing to stop and enter credentials.

# Bets
## Create Bets
* As a logged in user, I want to be able to post a new bet.
  * When I'm on the /bets page:
  * I can click the "Create Bet" button, so I can dynamically create my own bets.

## View Bets
* As a logged in user, I want to be able to view all bets.
* When I'm on the /bets page:
    * I want to be able to view all bets available in my feed.

## Update Bets
* As a logged in user, I want to be able to edit a bet.
* When I'm on the /bets page:
  *I can click the "Edit" button that takes me to /bets/:id/update
* When I'm on the /bets/:id/update page:
  *I am able to revise the details of my bets.

## Delete Bets
* As a logged in user, I want to be able to delete a bet.
  * When I'm on the /bets page:
  * I can click the "Delete Bet" button, so I can dynamically delete my own bets.

# Reviews 
## Create Review
* As a logged in user, I want to be able to create a review on any bets available to me.
  * When I'm on the /bets/:id page:
  * I can add a comment in the input box so I can review that bet.  

## View Reviews
* As a logged in user, I want to be able to view all reviews.
* When I'm on the /bets/:id page:
    * I can view my reviews along with all reviews left by others for that bet. 

## Update Reviews
* As a logged in user, I want to be able to update any comments/reviews I left on a bet.
* When I'm on the /bets/:id page:
  *I can click the "Edit" button so I can update the comment/review.  

## Delete Reviews
* As a logged in user, I want to be able to delete a review.
  * When I'm on the /bets/:id page:
  * I can click the "Delete Review" button, so I can dynamically delete my own bets.

# Ratings 
## Create Rating
* As a logged in user, I want to be able to create a rating on any bets available to me.
  * When I'm on the /bets/:id page:
  * I can add a rating for a specific bet.  

## View Ratings
* As a logged in user, I want to be able to view a cumulative score/rating for any bets.
* When I'm on the /bets OR /bets/:id page:
    * I can view a cumulative score/rating for any bet. 

## Update Ratings
* As a logged in user, I want to be able to update any rating I left on a bet.
* When I'm on the /bets/:id page:
  *I can click the "Edit" button next to my comments so I can update the rating.  

## Delete Ratings
* As a logged in user, I want to be able to delete a rating.
  * When I'm on the /bets/:id page:
  * I can click the "Delete Rating" button, so I can dynamically delete my own rating.

# Search
## Read
* As a logged in or logged out user, I want to be able to search keywords, lists, or tags to find bets/games. 
  * When I'm on the /bets page: 
  * I can type a specific keyword so that I can view all bets in that category. 

# Live Scores
## Read
* As a logged in or logged out user, I want to be able to view live scores of sports games in progress. 
  * When I'm on the /bets page: 
  * I can see real-time scores for league(s). 
