Link to Project Heroku App: https://omkar-joe-project-webdev.herokuapp.com  
Link to Google Doc with Testing Instructions (Easier to read than wiki instructions): https://docs.google.com/a/husky.neu.edu/document/d/1n0obACWRhuE_qr-N39kPYD56bsmchMVSVdF8r1I6MzY/edit?usp=sharing


Webdev Project: Testing
Joe Ravalese, Omkar Kakade



*****For search function in chrome you must enable insecure scripts in the top right corner of the search bar*****

alice - User 1 (regular user)
bob - User 1 (regular user)
charlie -User 2 (Critic)
dan - User 2 (Critic) 


******Added specialty features********
JQuery Movie image carousel on search page
Fade animation added to alerts (update alert, added movie to favorites etc.)


****To test back button state requirement click on project from homepage you will be navigated to the project homepage. Search a movie by typing in the title and clicking search, click the movie title to navigate to details page. Click back button in top left corner to navigate back to search page where the previous search results will be listed****

A user related to another user, e.g., a fan follows their favorite cricket player, a manager gives an employee a raise, an airbnb guest leaves a message for their host, etc.
Login as alice (User 1)
Navigate to Followed Critics page by clicking light blue “Followed Critics” button
Click plus glyphicon in top right corner to add new critic
Search critic in the search bar (list of all known critics is below) after you type in the exact name and click search a green button should appear with the critic’s name, click the green button to add the critic to followed critics. 
Navigate back using back arrow in top left to the followed critics page and the followed critic will appear in the list. Clicking on the critic name brings up the reviews associated with the critic.

A user searches for list of domain objects that match a criteria, e.g., search for movies with a title, search for events around boston, search for restaurants near me, etc.
Login as alice 
Click blue search movies button
Type in movie title and click search ***make sure browser has unsecure scripts enabled***
Movies should populate below 

A user views details of a particular domain object listed in the search results, e.g., clicking on a particular movie displays more details of the movie, clicking on a particular restaurant displays more details for that restaurant, etc.
After following the instructions for requirement ii click on the movie title to redirect to movie details page

A user views all domain objects related to the user, e.g., a critic sees all their movie reviews listed in their profile page, a buyer sees all orders and/or items listed in their profile page, etc.
Login as alice
Search for a movie
Click on movie name to go to details page 
On details page click on orange like button in top right corner to add to favorites page
Navigate back to user profile using profile glyphicon in bottom right corner
Click green favorites button to navigate to favorites page
Liked movies will be listed
A user views all other users related to the user, e.g., a fan sees all their favorite football (soccer) players in their profile page, a social network user sees all other users they are following and sees users that are following them, etc.
Log in as alice
After following the steps for requirement i, navigate to followed critics page by clicking light blue followed critics button on profile page
Followed critics will be listed

A user related to a domain object, e.g., a user bookmarks their favorite book, a user creates a playlist, a buyer buys a product
Same as in requirement iv
Additionally you could log in as dan (Critic) and click on reviews button
Click plus glyphicon to write new review
Search for movie to review
Click title of movie to navigate to new review page
Write new review and click check glyphicon to save
Navigate back to profile page and click reviews to see list of reviews

A domain object related to another domain object, e.g., add a song to a playlist, an order that contains several products, a recipe that contains several ingredients, etc.
Movie ID is tied to the review and is stored in the review schema
If you try to write a new review for the same movie it will redirect you to the already existing review you created (i.e. dan creates a review for titanic. If dan tries to create a new review for titanic it will bring him to his already existing review for titanic. A critic cannot write multiple reviews for the same movie)


An admin creates a user
An admin lists all users
An admin edits/updates a particular user
An admin removes a user


Instructions for admin tests (requirements viii, ix, x, xi)
Go to login and login as admin using username and password “admin”
Admin hompage is a list of all users
Click on plus glyphicon to create new user


Click on cog glyphicon next to user name within the user list
You will be navigated to that particular user profile page where you can edit/update the user information
Click on the green update button to update the user
Click on user name and click red delete user button within the user profile page to delete the user


Instructions for user to user relations test: (i, v)
1.)	Go to register and create user with username: user, password: user, do not check the Critic checkbox. This is our user 1. Then logout 
2.)	Go to register and create user with username: critic, password: critic, check the Critic checkbox. This is our user 2. Logout again 
3.)	Login as user 1 and navigate to Search Critic Page by clicking orange search critic button 
4.)	Type in the username of user 2 (critic) into the search critic search bar. Click search, the critic username should show up in the green button beneath the search bar 
5.)	Click the green button to add the critic to followed critics. 
6.)	Navigate back to profile page of user 1
 7.)	Click on light blue followed critics button 
8.)	Critic username should appear in list


Instructions for user to domain object relations test: (requirements ii, iii, iv, vi)
1.)	Login as user 1 (user 2 doesn’t have the capabilities to like movies, only to review them) 
2.)	Click blue search movies button
 3.)	Search for movie
 4.)	Click movie title to navigate to movie details page 
5.)	Click orange like button in top right corner to like the movie 
6.)	Navigate back to user 1 profile page using profile glyphicon in bottom right corner 
7.)	Click green favorites button 
8.)	The liked movie should appear in the favorites page
