## Current domain

    http://six-degrees-app.herokuapp.com/

## Fetch all dreams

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

## Fetch one dream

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
