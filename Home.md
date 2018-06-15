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

**UML class diagram**

![UML class diagram](https://www.draw.io/?lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=class%20diagram.html#R7V1bk5s4Fv41ftmq7kKI62Onc9uqZCeVTmVmHmlbbbPByCtwX%2BbXrwTCBh3h0Da3BFKpxAgBQt%2FRueocFvh2%2B%2FyBBbvNZ7oi0cI0Vs8L%2FHZhmr7l8n9Fw0veYLk4b1izcJU3oWPDXfgPkY2GbN2HK5JUOqaURmm4qzYuaRyTZVppCxijT9VuDzSqPnUXrAlouFsGEWz9M1ylG9mKDON44iMJ1xv5aM%2BWJ7ZB0Vk2JJtgRZ9KTfjdAt8yStP81%2Fb5lkRi7op5ya97X3P2MDBG4rTJBRKIxyDay3f7QlhCYzm69KV45eQp3EZBzI%2FePNA4vZNnDH683ITR6lPwQvfikUkaLH8UR282lIX%2F8P5BxE8h3sBPs1QiajribmEU3dKIMt4Q0%2BwBx4vuxM3kYxhJ%2BGVfildDStPn4LnS8VOQpMUAaRQFuyS8z4YsLtwGbB3Gb2ia0q3sVLzg%2B9J4FiZ%2ByP6I8wVSWeeU0R8H7JGclNJlRvZHvEu6jeRFcqoJS8lzLVzoQAR88RC6JSl74V2KC1xJN3LhIEve4qlEhpbssylR4IE0A0n668O9j9TBf0gC0ROLB4jlSqyekCXpf4Itb7rhh3cpC%2BP1gmNrYiRe%2ByoKTp%2FfJ4TFJ87vgiR5omxVcx6QKp%2Fe9ICRQloaaguicB3zw4g8iMsEPiFf6jeyOaU7cbNdsOSP%2FZT1eWsdW77KORZNlF%2F7EGVEsglXKxILYqRpkAb3h8Wyo2GcZhjYb%2FhfjsqtcW0vbD7wW36Mjsf8r%2BjOOFnF%2FF2CMCMRwifziQjSbkZPrp6eJP2IWWxCPq51OfUgBMjne0ieCJt5zSh5Da6yGtNrzGraIBYT8poo%2FCGEvmAC%2F45TstZQzrz0y%2FDW4PvKtV%2F0uwhOrIMzSf94uNtk2pgA9Yax4GWG9AJIbbNHSC29NsD534xoa4i6Xn%2BIOmhprTzf8S07WLr39pUNIS7gVTEl8epGGFYlwZoLo1PyijyH6V9i3q8N15LHf4trrpFjZtjs4xVZSWT4lLGXvLvl4KJB9seoaOD2S8hfnbDiMn5TtS0fPlkBK0%2FFhb8j3bNl0U3OB1cr1iQtt0H8SoDZGryKNkaiIA0fq%2BPQgSif8EWQ51FGm1ZVSGNFy89HLy8qm4HKfZBrVu5z5brVG%2BWvDG4kF%2Fihm1w9teNFivni%2ByeH5dinuvMf%2BfOP1H0AoBkL8wF936y24Wz8%2FhIKaUH6P2ONhVC8hDUW7pqysNux8DGMBBNJqpbpLO5OIOyPRic1oU76nYsxyqB0m9f%2FGNa%2F6akWaUMOUChRF1GLRt2dLZjXM4B81Y2DAdgaps71pU2QkD92achfc4a1HVj7NEw1MY3P9DEkM1sfJ1u3LTWm0YxWkGrsnEUs%2BpgG28ffwiIikf2aV%2F%2Bp1d9OlKGV1Q9tOgHolw%2BM29lcO6%2BLIR3DTeLd6G4fBSxMXxr05yY8ny%2FyNkglvWS%2FZno5n16aSos29DoMo1LfvgvINzo31ywxxiAxXFsxBNwe6UUTmBI0wpfAQV%2Bco1MNIMbjiU5hTXRK%2BId3YUJXc8ixPVD7NAOw4%2FoPvsX5z9J3kbu8wtCCvxXc0TQ%2Bk%2B09md0%2BI%2BX2nuL3xWZDt08rGxEgGWm8BvwQbmCa%2BcQJPqFfnOOQBmBsjhZxRqMZ8c4QH1ZUQBdSpuTRZRiICz%2BF8Y856NMZ9n1uegBjs2CobxM81hr0pW0OmQyunWYxk8E%2BpUmuB6BXov5NHLy9sk6I3RZkresosraIwJeg0CLRgisOIgFN8%2BkggXwl2o39a8Tvjh2HKzY%2BdocEBmrS7ITP6%2FcCxlK24JvYujZ833dt27MHxgU6s5PskvfZy00DHrAjCloLTkeAgA10GpPzXZzy1%2BOCdKuDZLY4x2BxOooURE5D8wM5nVCRxuKczc3XKKA1C3MU5iYcm8bcXJOYSbw%2FZD9nuFuEu09bE45NY2vmscqkQfBxF4lM0Z924yx3vc%2BSWmeW0Q0NNbVZPbMLGoKKX5FaZ3wlS7rlysYqEDuaFrfm4sYA0M96xxj0DlMxLSwb6q7I0xBVG1ucIVFpdlKwCjHN2%2BPO5ybeqxUQHfCdSCTLBMADdM%2FL9yll8FjOopLBY7ju4kQGz1%2Bl339nd7AXaoJQPsjTWT3yRUpJPfD1ZTS4nOVTqs0wQJYPUtJmTDWZv3Gaj5pCodJPS2k%2Bvll5DJJCr628nVrITlEs13m4EiSO3jxtwpTccc4hTj2xYFcl35%2FJAsi8uvQDqrZokalVZg19%2BTMsaIm2xBnkEkf9LHFck4XSz3J27Gpam6Vi1XQ5u4ZXuRFWd8S2tJzV51heu3l4kM6g6tG2BCpLn5zSjtmodpkKW6JBUyNVYMKtMyRdHnjGQQlRbtFYzBT6aMGzbGUjRkt0idV9gMjrli5tGJFqmS7RCbrsiTe6kFDNUSU5HyqRXJrljNSyNi3Rpa0uJM8%2BOS61P0Yd81e7gRz%2FTfQl3rAYTF%2ByoSt3FPO8Crkhn7mD%2BHNek717cuoxMFM0PrHeph66VSc09YNaCQ6GQpFLpcKpSFm6oWsaB9G7Y6siy0pTXy%2F%2BSu4EG1uKO%2BHoXwDuBCCgeYvwC8rz%2FyVp%2BiJ9mCLcLVxKhyF%2FolkU%2B5Qsb0kO2zU5MhcKU6wYHz5uJALbkDqO1T9dVNSpXwh8GyphdZWCGhPE%2BQv691UXHNWEKG4xCONsoC60bvaea0ScNGRzihnMwWIo0tA%2B08HiGEoBIlPJIGvJYFAHXGQldmYAOJPSjjx1eodc5C4CM921FPRsd1HVjrD3i2tHjsZLgWtqUHQvIAttu8uImWP6VRDzGnlaEJXCeQfHpqWU2TMX59fHgyDVplGMp16erwTAbO9MyaDszrY78rxzIqs%2BR3o3aj1cyDvVv31B4navsly7NlIp369lX8eSkgau8ETkuTXU3qEbdSg6t4Bn%2FEw6x55iLnYTMFYfY3ZOt1ABykubQjVodLvky0oSx1GQUys751EVA1tTYFFHst1oSXBH232Q8EU6fnhagMJWlq%2Bl2YDeHxQwGBsm4iHTwMJTy1PZsNoI7guLQl2ZKBaOgapYOOaAWEClf0pYYDXIiSGP6g8LuAFsSlgg1eFVVCsdBAuY9DYlLNR1gTTOpv6wgJ77KWGhrotDtbdBsGhgKrMN3d7vk1ZdrvdRlmXR5TyrO3QsTUZVf%2FPsg2nt2sHqqpvZf3n%2FakGsTVx33ftXfaj29rJ0uo8%2FqqEJXf0A3copPl3R7jR3tb2x%2FkMunvIhF8Oqde01p%2ByToclhHXMA70JCv3rvd1Ho9lDnoBvPnGt62gF35pkrckdKRAgjZpPQVrAH98%2BZfUlRH1pU6Pr6X9NAwlIzNDT%2Bt970GR%2FaUxyJqUDh4qrLBxcFeHsosAOhgObUVHiTWlZnUN4ELamJwICVuDMyoEHbHwwwhjYRGCzFx4OL7K5BYIChsqnAYI2IJ8EomTEdKQ2%2BzedChak3KX3Qo6eJha%2BYEVZhKQ6DBfQpTAgLRzHSNRyqRyg0lvV0kADhygFDZMiYsnXtmMpmL82q6BEKrXk9FSiUilMYQ0W2Ryg05vV0ZIWrVnzW2HY9CgtdtNKJxFztKmA4%2F9uLEoSy6FpeEczYPfN%2Fs2kx8varbELFOat0TuB4JZEQ55ZEVMc93pP%2FWsv%2FsyeHpYZgKxCK4BGJ91vC8mp3xYnqRZV78qkJ1efcM9BSNMjym4dr79WevG2ntm2YmLKc%2BI5vh%2Bpf9Kwpzkn5MMfqvcUXDG45aaxeTg21kyd%2F27AwijJk%2B33wV7oN4iXp%2Fbn8BH80n%2B0hnvyRMkb7n2t%2B4m4ZZoup9we%2FD%2BI0SGoIWxEeelavyINSEcGHLDif18WU8sOUx%2B%2BDbRgJdv2RRI9E3HVxYai5DftPrQVgQU0XaWPKapmeliQJdBPespBPFkBmrkI6iiqknko%2FkHy6%2BrqihnpqPtBLHkNSfHZ9rmf8c8zr1iUkgzHUQEeGpvisgF1XGHuGvUXYB62Ffih02lmBSbiNr3ZvkkwgPFZLEPLx4r1J5V13qElNwFrA%2BtmwpDj2TfULF033KylCBSQktrRdSdF9sOWcHJVasarSu%2F29TQhBb%2FjU0w7VmsQwu6q3TDeEoIe8JfbToO4orH17JlcxIVcZtoCj%2Bi0zfC4TUfeZ44ZcpJ21C332Oz7sTZAQ%2BOng8S3fNpaqrzjufei4d%2FtbrFN23JvKDkXdR5H7c9wjreN%2BIlAgNYYyLBTQb59bykCOXZ4TAyXWOLNbLk5c0Usj9TNxTcuv%2F1wa8UNGhZPz2J0Fu81nuiKix%2F8B)

**References **

https://www.themoviedb.org/documentation/api?language=en

