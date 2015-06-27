## Fetch dreams helped by user provided

Url: **api/dreams_helped_by_user**

Params (all required):

    authentication_token = <string>

Method: GET

Successful response:

    {
        "status": 200,
        "message": "successful fetch of dreams",
        "dreams": [
            {
                "id": 18,
                "description": "Work at an E-Sports company (i.e. Twitch.tv, ESL, MLG, Valve Corporation, Riot Games) in an MBA-type role.",
                "dream_type": "Professional",
                "created_at": "2015-04-10T22:08:21.684Z",
                "updated_at": "2015-04-12T22:17:06.015Z",
                "user_id": 32
            },
            {
                "id": 25,
                "description": "Create a positive, lasting legacy within a corporation ",
                "dream_type": "Professional",
                "created_at": "2015-04-16T01:10:14.801Z",
                "updated_at": "2015-04-16T01:10:14.801Z",
                "user_id": 49
            },
            {
                "id": 23,
                "description": "To buy a small business and operate it. ",
                "dream_type": "Professional",
                "created_at": "2015-04-12T06:16:02.947Z",
                "updated_at": "2015-04-12T06:16:02.947Z",
                "user_id": 44
            }
        ]
    }

Nobody helped response:

    {
        "status": 200,
        "message": "has not helped anyone yet"
    }

Failure response (sample):

    {
        "status": 500,
        "message": "no user found"
    }