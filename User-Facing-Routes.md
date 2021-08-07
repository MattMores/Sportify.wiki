## /
**Navigation Page**

This page is the splash page for the site. It includes a login/signup modal which will only redirect users to a Spotify Auth page if they are authenticated on the site's backend. The Spotify Auth page is the second step in the Navigation process - where users can either log into their Spotify account, or skip and be sent to the home page. 

* GET /
* POST /

## /bets
**Home Page**

This is where the magic happens. After authentication, the user will be sent to the home page which displays all the bets made by the user and their friends. A side navigation bar houses betting references and other useful information. The center of the page displays all the bets that users can comment on, and delete/update only if they were the creator of the bet.  

* GET /bets

## /bets:id
**Home Page**

If a user clicks "comment" on a bet (from the route described above) - they will be sent to page of that individual bet, where they can view everyone's comments, ratings and reviews for that specific bet. 

* GET /bets:id
