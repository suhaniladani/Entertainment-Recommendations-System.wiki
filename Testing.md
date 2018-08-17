1. A user related to another user, e.g., a fan follows their favorite cricket player, a manager gives an employee a raise, an airbnb guest leaves a message for their host, etc.

*  A Viewer (or Normal user) can view the reviews of any movie. The review details card shows the writer of that review (i.e. the critic who has written that review). The viewer might want to follow his favorite critics. He can do so by going into his profile and clicking the follow button. As soon as the viewer starts following the critic, the list of critic that he follows is populated with the name of that critic.

**Viewer -> Search for a movie -> View Reviews -> Click on critic -> Follow**

* If at some point he no longer wishes to keep on following a particular critic, from the list of critics that he is following, he can just unfollow that particular critic by clicking the unfollow button next to the name of the critic that appears on the user profile.

**Viewer -> Profile -> list of critics I follow -> Unfollow**

2. A user searches for list of domain objects that match a criteria, e.g., search for movies with a title, search for events around boston, search for restaurants near me, etc.

* User can search for movies with title.

**Viewer/Critic/Seller -> search movie by title**

* Search for recommendations based on the movie in his watchlist (which gives 20 recommendations based on any particular movie)

**Viewer -> My profile -> Watchlist -> Movie -> Show Recommendations -> list of recommended movies**

3. A user views details of a particular domain object listed in the search results, e.g., clicking on a particular movie displays more details of the movie, clicking on a particular restaurant displays more details for that restaurant, etc.

* Clicking on show details would display the details of that particular movie.

**User -> Search movie by title -> show details -> details of the movie**

* By clicking on the ‘view Reviews’, the user can view the reviews written by the critics for that particular movie.

**User -> Search movie by title -> movie -> show reviews**

* User can view the buy links of the movie, in case he wishes to buy a movie. 

**User -> serch movie by title -> movie -> buy movie -> list of buy links -> buy movie from the seller(of choice)**

4. A user views all domain objects related to the user, e.g., a critic sees all their movie reviews listed in their profile page, a buyer sees all orders and/or items listed in their profile page, etc.

* A user can see the watchlist in his profile which includes list of all the movies that he likes or might want to watch in the future.
* A critic can see all the reviews written for respective movies in his profile.
* 3rd party sellers can view the list of all the movies that he is selling
* Admin can view all the critics, viewers, sellers

5. A user views all other users related to the user, e.g., a fan sees all their favorite football (soccer) players in their profile page, a social network user sees all other users they are following and sees users that are following them, etc.

* A user can view the list of the critics that he follows in his profile.
* A critic can see the list of users who are following him in his profile.


6. A user related to a domain object, e.g., a user bookmarks their favorite book, a user creates a playlist, a buyer buys a product

* A user adds a movie to his watchlist
* A user buys a movie from the seller
* Seller creates a selling link for the movie which he wants to sell to the viewers.

**User -> search movie by title -> movie -> add to watchlist**

* A seller selects a movie to be sold to other users, and creates a link for that movie.

7. A domain object related to another domain object, e.g., add a song to a playlist, an order that contains several products, a recipe that contains several ingredients, etc.

* A movie is associated with a buying/selling link. Every seller creates a unique link for a particular movie when he wants to sell the movie to viewers. For example, amazon prime might want to sell the movie Avatar. So he would create a unique link which signifies the movie Avatar being sold by Amazon Prime. 
* There is one watchlist for every viewer. The watchlist contains the movie objects that a user likes or might want to watch in future.
* Critic can write a review for a movie. Thus every movie could have a set of reviews that are written by multiple critics.
* The movies in the watchlist are all associated with set of recommendations. Clicking on show recommendations would display the list of recommended movies based on that movie. 

**Viewer -> My profile -> Watchlist -> Movie -> Show Recommendations -> list of recommended movies**

8. An admin creates a user

* Admin can create a viewer, critic or seller.
* Admin can create a movie.

9. An admin lists all users

* Admin can view all the users(including the viewers who have signed up, critics, and sellers)

10. An admin edits/updates a particular user

* Admin can edit the reviews written by the critics.

11. An admin removes a user

* Admin can remove any user. 
