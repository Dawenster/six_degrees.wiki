## Fetch all dreams - not logged in

Url: **/dreams**

Params: [none]

Method: GET

Response:

    [
        {
            "user": {
                "id": 6,
                "email": "big.dreamer@gmail.com",
                "created_at": "2014-11-01T01:08:12.418Z",
                "updated_at": "2014-11-01T01:08:12.418Z",
                "provider": "facebook",
                "uid": "10100939484582999",
                "name": "David Wen",
                "image": "https://fbcdn-profile-a.akamaihd.net/...",
                "first_name": "David",
                "last_name": "Wen",
                "gender": "male",
                "timezone": -7
            },
            "content": {
                "id": 1,
                "description": "To be president",
                "dream_type": "Professional",
                "created_at": "2014-11-16T18:37:24.536Z",
                "updated_at": "2014-11-16T18:37:24.536Z",
                "user_id": 6
            }
        },
        ....
    ]

## Fetch all dreams - logged in

Url: **/dreams**

Params (required):

    authentication_token = <string>

Method: GET

Note: All messages associated with a dream will be returned - parse through who is talking to whom on the client side by looking at a message's user_id and recipient_id. E.g. in the sample response below, there are two conversations - one between users 8 and 10 and another between users 8 and 20.

Response:

    [
        {
            "user": {
                "id": 8,
                "email": "dwen.fb@gmail.com",
                "created_at": "2015-03-22T01:07:32.755Z",
                "updated_at": "2015-06-13T19:33:38.933Z",
                "provider": "facebook",
                "uid": "10100939484582971",
                "name": "David Wen",
                "image": "http://graph.facebook.com/10100939484582971/picture",
                "authentication_token": "ckYV_bVzmsq_c7j-gz7u",
                "first_name": "David",
                "last_name": "Wen",
                "gender": null,
                "timezone": null,
                "avatar_file_name": null,
                "avatar_content_type": null,
                "avatar_file_size": null,
                "avatar_updated_at": null,
                "admin": true,
                "message_notification": false
            },
            "content": {
                "dream": {
                    "id": 1,
                    "description": "I want to climb Mount Everest",
                    "dream_type": "Personal",
                    "created_at": "2014-11-16T22:12:51.374Z",
                    "updated_at": "2015-03-22T01:07:49.530Z",
                    "user_id": 8
                },
                "messages": [
                    {
                        "id": 5,
                        "content": "I know someone who's climbed kilimanjaro. Isn't a mountain a mountain a mountain?",
                        "dream_id": 1,
                        "user_id": 20,
                        "created_at": "2015-06-06T20:08:17.565Z",
                        "updated_at": "2015-06-06T20:08:17.565Z",
                        "recipient_id": 8
                    },
                    {
                        "id": 25,
                        "content": "Thanks man!",
                        "dream_id": 1,
                        "user_id": 8,
                        "created_at": "2015-06-06T20:13:08.341Z",
                        "updated_at": "2015-06-06T20:13:08.341Z",
                        "recipient_id": 20
                    },
                    {
                        "id": 26,
                        "content": "I owe you...",
                        "dream_id": 1,
                        "user_id": 8,
                        "created_at": "2015-06-06T20:16:17.520Z",
                        "updated_at": "2015-06-06T20:16:17.520Z",
                        "recipient_id": 20
                    },
                    {
                        "id": 29,
                        "content": "Hey, I big strong man",
                        "dream_id": 1,
                        "user_id": 10,
                        "created_at": "2015-06-06T20:20:24.941Z",
                        "updated_at": "2015-06-06T20:20:24.941Z",
                        "recipient_id": 8
                    },
                    {
                        "id": 30,
                        "content": "Oh ya??",
                        "dream_id": 1,
                        "user_id": 8,
                        "created_at": "2015-06-06T20:21:45.002Z",
                        "updated_at": "2015-06-06T20:21:45.002Z",
                        "recipient_id": 10
                    },
                    {
                        "id": 31,
                        "content": "Ya. I so sexy",
                        "dream_id": 1,
                        "user_id": 10,
                        "created_at": "2015-06-06T20:23:22.750Z",
                        "updated_at": "2015-06-06T20:23:22.750Z",
                        "recipient_id": 8
                    }
                ]
            }
        },
        ....
    ]

## Fetch one dream - not logged in

Url: **/dreams/:id** (ID is the dream ID)

Params: [none]

Method: GET

Response:

    {
        "id": 1,
        "description": "To be president",
        "dream_type": "Professional",
        "created_at": "2014-11-16T18:37:24.536Z",
        "updated_at": "2014-11-16T18:37:24.536Z",
        "user_id": 6
    }

## Fetch one dream - logged in

Url: **/dreams/:id** (ID is the dream ID)

Params (required):

    authentication_token = <string>

Method: GET

Note: All messages associated with a dream will be returned - parse through who is talking to whom on the client side by looking at a message's user_id and recipient_id. E.g. in the sample response below, there are two conversations - one between users 8 and 10 and another between users 8 and 20.

Response:

    {
        "dream": {
            "id": 1,
            "description": "I want to climb Mount Everest",
            "dream_type": "Personal",
            "created_at": "2014-11-16T22:12:51.374Z",
            "updated_at": "2015-03-22T01:07:49.530Z",
            "user_id": 8
        },
        "messages": [
            {
                "id": 5,
                "content": "I know someone who's climbed kilimanjaro. Isn't a mountain a mountain a mountain?",
                "dream_id": 1,
                "user_id": 20,
                "created_at": "2015-06-06T20:08:17.565Z",
                "updated_at": "2015-06-06T20:08:17.565Z",
                "recipient_id": 8
            },
            {
                "id": 25,
                "content": "Thanks man!",
                "dream_id": 1,
                "user_id": 8,
                "created_at": "2015-06-06T20:13:08.341Z",
                "updated_at": "2015-06-06T20:13:08.341Z",
                "recipient_id": 20
            },
            {
                "id": 26,
                "content": "I owe you...",
                "dream_id": 1,
                "user_id": 8,
                "created_at": "2015-06-06T20:16:17.520Z",
                "updated_at": "2015-06-06T20:16:17.520Z",
                "recipient_id": 20
            },
            {
                "id": 29,
                "content": "Hey, I big strong man",
                "dream_id": 1,
                "user_id": 10,
                "created_at": "2015-06-06T20:20:24.941Z",
                "updated_at": "2015-06-06T20:20:24.941Z",
                "recipient_id": 8
            },
            {
                "id": 30,
                "content": "Oh ya??",
                "dream_id": 1,
                "user_id": 8,
                "created_at": "2015-06-06T20:21:45.002Z",
                "updated_at": "2015-06-06T20:21:45.002Z",
                "recipient_id": 10
            },
            {
                "id": 31,
                "content": "Ya. I so sexy",
                "dream_id": 1,
                "user_id": 10,
                "created_at": "2015-06-06T20:23:22.750Z",
                "updated_at": "2015-06-06T20:23:22.750Z",
                "recipient_id": 8
            }
        ]
    }

## Create dream

Url: **/dreams**

Params (all required):

    [dream][description] = <string>
    [dream][dream_type]  = <string: use either "Personal" or "Professional">
    authentication_token = <string: passed back upon signup / login; should be stored locally>

Method: POST

Successful response:

    {
        "status": 200,
        "message": "dream created successfully",
        "dream": {
            "id": 3,
            "description": "I will climb Mt. Fuji",
            "dream_type": "Personal",
            "created_at": "2015-03-15T03:30:34.488Z",
            "updated_at": "2015-03-15T03:30:34.488Z",
            "user_id": 1
        }
    }

Failure response:

    {
        "status": 500,
        "message": "Description can't be blank."
    }

## Update dream

Url: **/dreams/:id** (ID is the dream ID)

Params (optional, can't be nil; authentication_token required):

    [dream][description] = <string>
    [dream][dream_type]  = <string: use either "Personal" or "Professional"
    authentication_token = <string: passed back upon signup / login; should be stored locally>

Method: PUT

Successful response:

    {
        "status": 200,
        "message": "dream updated successfully",
        "dream": {
            "id": 3,
            "description": "I will climb Mt. Kilimanjaro",
            "dream_type": "Personal",
            "created_at": "2015-03-15T03:30:34.488Z",
            "updated_at": "2015-03-15T03:30:34.488Z",
            "user_id": 1
        }
    }

Failure response:

    {
        "status": 500,
        "message": "Description can't be blank."
    }

## Delete dream

Url: **/dreams/:id** (ID is the dream ID)

Params:

    authentication_token = <string: passed back upon signup / login; should be stored locally>

Method: DELETE

Response:

    {
        "status": 200,
        "message": "dream destroyed successfully",
        "dream": {
            "id": 3,
            "description": "I will climb Mt. Kilimanjaro",
            "dream_type": "Personal",
            "created_at": "2015-03-15T03:30:34.488Z",
            "updated_at": "2015-03-15T03:30:34.488Z",
            "user_id": 1
        }
    }
