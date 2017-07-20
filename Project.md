Web-Dev Summer 2 2017 Team:Joe Ravalese and Omkar Kakade

Our Project is a video game database providing similar functionality to other online media databases sites such as IMdB and Rotten Tomatos, however ours will be for video games. There will be two types of users for the website, anonymous and registered users who will be able to sign in through facebook, google, and other third party accounts. We are still determining whether or not we want to include a third user, which would be for game developers.

The anonymous user will be able to access the website and register if they wish to become a registered user, which will grant them more privileges and allow them to contribute more to the website. If they choose to remain anonymous the functionality for them will be limited to searching for different video games, checking the games information and review page, reading other users reviews, and reading other users comments. Anonymous users will not be able to contribute to the pages via comments or reviews.

The registered user will have all the same privileges as anonymous with the extra functionality of being able to comment and write reviews, "like" a video game or like a review or comment, and save a list of favorites.

The possible third user, the developer account, would be able to post updates regarding the games that particular developer is working on. Such updates could include media content such as screenshots, videos, and other information about the game.They will be able to create multiple game pages and update the content on these pages.

Alternatively we may implement a second API which would most likely be Amazon or some other e-commerce site. Using this we would implement buy it now links on user's profiles when they like, or favorite games.

The Game database will have a number of domain objects. Some ways the games will be categorized will be in Genres like, First Person Shooter, Horror, Platformer, RPG, Puzzle, etc. as well as by rating such as E,E10+ T, M.

As for the different types of relationships that our objects will have games will be able to many reviews and many likes, Users will be able to review, like and favorite many games, and Games can be categorized under multiple genres but only one rating.

More Info:

3 Potential Domain Objects-Reviews, Genres, Games

Potential Users- Admin, Anonymous, Registered User, Registered Developer User

Admin Privileges- CRUD

Anonymous Privileges- Search Games, Read Reviews, View comments, view media on Developer pages

Registered User- All Anonymous Privileges + Liking and Reviewing Games, Commenting and liking other user comments, creating favorites list

Registered Developer User- Create multiple game pages, update game pages, upload media content to game pages