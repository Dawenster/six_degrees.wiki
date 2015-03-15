# Dreams API

## Fetch all dreams

URL: **/dreams**

Params: none

Response:

    [{
        "user": {
            "id": 6,
            "email": "dwen.fb@gmail.com",
            "created_at": "2014-11-01T01:08:12.418Z",
            "updated_at": "2014-11-01T01:08:12.418Z",
            "provider": "facebook",
            "uid": "10100939484582971",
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

URL: **/dreams/:id**

Params: none

Response:

    {
        "id": 1,
        "description": "To be president",
        "dream_type": "Professional",
        "created_at": "2014-11-16T18:37:24.536Z",
        "updated_at": "2014-11-16T18:37:24.536Z",
        "user_id": 6
    }