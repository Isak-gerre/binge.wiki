| **Function Name**|**Parameters**|**Return type**|Description|
| ------------- |:-------------:|:-------------|:-------------|
| createUser| GET|Object|Returns the user with relevant keys|
| addFollower| userID, followerID|()|Updates the current array follower array of userID |
| removeFollower| userID, followerID|()|Updates the current array follower array of userID |
| follow| userID, followID|()|Updates the current array following array of userID |
| removeFollow| userID, followID|()|Updates the current array following array of userID |
| getFriendsActivities| userID|Array|Returns an array with all of my friends activites|
| getActivityFeed| friendsActivities[]|Array|Sorts and filters an array with all relevant posts|
| getFriendsRecentlyWatched| friendsActivities[]|Array|Sorts and filters an array with all relevant posts|
| getMovie| movieID|Object|Returns an object with all the information about a movie|
| getMovieReviews| movieID, friendsActivities[]|Array|Returns an array with all the reviews about the movie|
| getMovieRecommended|friendsActivities[]|Array|Returns an array with all the recommended movies|
| getSimilarMovies| movieID|Array|Returns an array with all (selection of) movies that fit the criteria|
| getGenre| GET|Array|Returns an array with all (selection of) movies that fit the criteria|
| getTrending| GET|Array|Returns an array with all (selection of) movies that fit the criteria|
| search| GET|Array|Returns an array with all searches|
| searchFilter| GET|Array|Returns an array with a filtered search|
| createActivite| GET|Object|Returns an actvitvite and adds it to the activitie array|







