# GET-Functions
| **Function Name**|**Parameters**|**Return type**|Description|
| ------------- |:-------------:|:-------------|:-------------|
| createUser| POST|Object|Returns the user with relevant keys|
| loginVerifaction| POST|()|Check if the user password i correct and existing|
| addFollower| userID, followerID|()|Updates the current array follower array of userID |
| removeFollower| userID, followerID|()|Updates the current array follower array of userID |
| follow| userID, followID|()|Updates the current array following array of userID |
| removeFollow| userID, followID|()|Updates the current array following array of userID |
| getFriendsActivitieIDs| userID|Array|Returns an array with all of my friends activites|
| getActivityFeed| friendsActivities[]|Array|Sorts and filters an array with all relevant posts|
| getFriendsRecentlyWatched| friendsActivities[]|Array|Sorts and filters an array with all relevant posts|
| getMovie| movieID|Object|Returns an object with all the information about a movie OBS: saves movie to session storage|
| getMovieReviews| movieID, friendsActivities[]|Array|Returns an array with all the reviews about the movie|
| getMovieRecommended|friendsActivities[]|Array|Returns an array with all the recommended movies|
| getSimilarMovies| movieID|Array|Returns an array with all (selection of) movies that fit the criteria|
| getGenre| GET|Array|Returns an array with all (selection of) movies that fit the criteria|
| getTrending| GET|Array|Returns an array with all (selection of) movies that fit the criteria|
| search| GET|Array|Returns an array with all searches|
| searchFilter| GET|Array|Returns an array with a filtered search|
| createActivite| POST|Object|Returns an actvitvite and adds it to the activitie array|
| addActiviteInArray| POST|()|Adds the activite to the activite array|
| clickToGo| GET|()|Sends you to the right adress|
| slideTrending/Show| uncertain|()|Slides the trending tab and a slideshow|
| slideRecentlyWatched| uncertain|()|Slides the friends watched|
| makeMovieBanner| movieID[]|Object|Creates a movie banner|
| makeMovieProfile| movieID[]|Object|Creates a movie profile|
| isMethodAllowed| SERVER_METHOD|String|Returns an string and either let's you use the selected method or not|
| editReview| |String|Returns an string and either let's you use the selected method or not|








