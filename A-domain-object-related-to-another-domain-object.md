A domain object related to another domain object

* A movie is associated with a buying/selling link. Every seller creates a unique link for a particular movie when he wants to sell the movie to viewers. For example, amazon prime might want to sell the movie Avatar. So he would create a unique link which signifies the movie Avatar being sold by Amazon Prime.

**seller -> search movie -> craete buy link**

* There is one watchlist for every viewer. The watchlist contains the movie objects that a user likes or might want to watch in future.


* Critic can write a review for a movie. Thus every movie could have a set of reviews that are written by multiple critics.

* The movies in the watchlist are all associated with set of recommendations. Clicking on show recommendations would display the list of recommended movies based on that movie.

**Viewer -> My profile -> Watchlist -> Movie -> Show Recommendations -> list of recommended movies**