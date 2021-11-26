`{
    "users":{
        "id":{
            "id": string,
            "firstname": string,
            "lastname": string,
            "username": string,
            "email": string,
            "password": string,
            "birthday": string,
            "profile_picture":{
                "url": string,
                "filepath": string,
            },
            "region": string,
            "active_streaming_services":[strings],
            "followers": [ints],
            "following": [ints],
            "watch_later": [ints], 
            "watched": [ints], 
            "hour_watched": {
                "action":{
                    "duration": int
                },
                "romance":{
                    "duration": int
                },
                "horror":{
                    "duration": int
                },
                "total": int
            },
            "reviewed": [ints],
            "stars_given": int, 
            "activities": [ints],
            "friends_activities": [ints], 
        }
    },
    "activities":{
        "act_id":{
            "id": string,
            "userID": string,
            "movieID": string,
            "type": string,
            "genre": string,
            "date": string,
            "comment": string, 
            "rate": string,
        }
    },
    "movie_reviews":{
        "movieID":{
            "userID":{
                "date": string,
                "comment": string, 
                "rate": string
            }
        }
    }
}`