## problem statement
Currently, I found that there are missing an one-stop-shop online platform that is specifically purposed for movie lovers or movie reviews to share their insight or comments about the movie that they have watched, and provide helpful information for movie goers or buyers to choice the perfect movie for them.

## proposed solution
My solution is to create a website that allows movie reviewers to score and write reviews for movie that they interest in, and allow registered users to leave their comments and share their opinions with the writer. Hopefully through this online platform, the users can get a deeper insight into the movie from others reviews and comments, find someone who shared the same interests and provided helpful information for those who want to pick a perfect movie for the weekend.

### 3 potential movie domain objects
Movie
-	This object can provide basic information about a movie, e.g. title, plot, casts. And has a list of sound tracks.
Movie Reviews
-	This object provides the reviewers’ scoring and review about a specific movie, and contains a comment section for user to leave their comments about the review.
Sound Tracks
-	This object is mainly a playlist of music that are used in a specific movie. For each music in the playlist, there will some basic information provided about them, e.g. title,duration.

### 3 potential users
Normal user
-	Can register
-	Can login in and login out
-	Can search for a movie for details
-	Can follow a reviewer
-	Can send message to seller
-	Can rate a seller
-	Can buy movies from seller
-	Can leave a comment on movie reviews
-	Can send message to reviewer
-	Can rate Sound Tracks
-	Can rate movies

Movie reviewer
-	Can login in and login out as reviewer
-	Can reply message send by other user
-	Can block out a user
-	Can write movie reviews
-	Can delete the movie reviews write by them self

Movie Seller
-	Can login in and login out as movie seller
-	Can sell movie to normal user
-	Can send message to normal user
-	Can add movie to their sell list
-	Can remove movie from their sell list, if it’s no longer available
-	Can add sound track to their sell list
-	Can remove sound track from their sell list, if it’s no longer available

### API
For this object, I will mainly using API from http://www.omdbapi.com/. In my design, the API will using to populate the movie information whenever a normal user clicks a specific movie for details or a seller want to add more information about the movie that they are selling. The other way to use it is to use it for normal user to search for a movie. From the API, the user can get results from a much larger database, and increase the chances of finding want they have in mind. Besides, I can load poster from the API. It is one way of trying to beautify my website application.
