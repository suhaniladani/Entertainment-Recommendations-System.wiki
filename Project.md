# **Project Description**

Movies and TV series are favorite pastimes of most people. This could be made more entertaining if a portal could be provided that makes the relevant searching easier. With vast choice available when it comes to movies, it is necessary to keep the quality of the entertainment above certain standard. A platform that enables the viewers and critics to share their reviews on a certain movie/TV show makes it possible to maintain the standard as well as help other people invest time wisely on the entertainment. 

It becomes convenient if one can get personalized recommendations and discover new movies and shows he/she will love. Adding the good movies to watchlist would enables fast search. Your ratings could contribute towards discovering your choice of movies and further recommend the right entertainment show according to your taste. The multiple filter based on multiple genres, actor/actress, etc. could help narrow down the choice. 

The movie database shall include the movies, TV series along with the details regarding the movie cast, ratings, genre, movie plot, etc. 

* The user would be able to get the following data:
* Find the top movies
* Given the actor/actress name, user might want to find the movies that the he/she acts in
* The awards won by the movie
* The cast of the movie
* Movie reviews viewing
* Write a movie review
* Movie ratings
* Most recent movies
* Movie filter on the basis of genre

The vendors selling feature would take the user to the 3rd party website selling the tickets of the on going movie. The viewers/users would be able to purchase the tickets from the vendors. 
				
The database shall include a tab of the news feed and the celebrity news which shall include all the old and new news of the film industry. The celebrity tab would show the information of all the actor/actress. 	
			
The posters, images, events to keep up with the latest film industry feed. Furthermore, future plan includes the movie recommendation based on the previous choice of the user. Movie polarity could also be recorded based on the tweets. 				
									
The essential human users of the database would be:
1. Admin: Perform the CRUD applications
2. Anonymous User: Performs the basic functionalities like searching. 
3. Viewer/login user: should be able to write the reviews, make a watchlist to save the movies, have list of recent searches, favourite movies, give ratings to the movie
4. Critics: The movie critics who would write the reviews of the movies, give ratings
5. 3rd party sellers (like the movie tickets from different theatres).

The users might have a favorite critic, celebrity, etc. The users would be able to follow the critics. This way they would be able to follow their comments on the movies that they review. If the user follows a particular cast member, he/she would get a continuous feed/news or updates on the cast member. The users can also follow other users which would enable them to get a continuous posts/reviews posted by the followed user.

The domain objects of the Database would be:
1.	Entertainment
2.	Cast members
3.	Viewer recommendation

The entertainment is the generalized class that has the specialization movies and TV shows. Every entertainment would have a set of cast members (director, producer, actor/actress, music director, writer, lyricist, etc.). The portal would provide recommendations for viewers based on the viewer reviews/ratings on different movies and watch list prepared by the user. In general, when a user checks out a certain movie, a list of movies which are similar to the movie would be displayed as well. 

We would be using the TMDB or OMDB API for the performing the required tasks. There are multiple tasks possible making use of the API calls. We would filter out based on our set of features. As given on the API site, the following features would be made possible with the API:

** General features**
* Top rated movies
* Upcoming movies
* Now playing movies
* Popular movies
* Popular TV shows
* Top rated TV shows
* On the air TV shows
* Airing today TV shows
* Popular people

**TV season features**
* Get details
* Primary info
* Cast
* Changes
* Crew
* Images (posters, backdrops)
* External IDs

**Movie features**
* Search: Search for movies with a text query.
* Discover: Search for movies based on data. Movies are queryable by fields like average rating, certifications, release dates and genres.
* Find: Find movies based on an external ID like an IMDB ID.
* Get details
* Primary info
* Alternative titles
* Cast
* Crew
* Images (posters, backdrops)
* Plot keywords
* Release information
* Trailers
* Translations
* Similiar movies
* Reviews
* Belongs to lists
* Changes

**References **

https://www.themoviedb.org/documentation/api?language=en

