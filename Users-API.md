## Create user by email

Url: **api/create_user**

Params (all required):

    email       = <string>
    password    = <string>
    first_name  = <string>
    last_name   = <string>

Method: POST

Successful response:

    {
        "status": 200,
        "message": "User successfully created!",
        "user": {
            "id": 36,
            "email": "david@wen.com",
            "created_at": "2015-05-30T05:08:08.925Z",
            "updated_at": "2015-05-30T05:08:08.925Z",
            "provider": null,
            "uid": null,
            "name": null,
            "image": null,
            "authentication_token": "PxMv_NAP5f8abhWng3ag",
            "first_name": "David",
            "last_name": "Wen",
            "gender": null,
            "timezone": null,
            "avatar_file_name": null,
            "avatar_content_type": null,
            "avatar_file_size": null,
            "avatar_updated_at": null,
            "admin": false
        }
    }

Failure response (sample):

    {
        "status": 400,
        "message": "Email has already been taken."
    }

## Create user by Facebook

Url: **api/create_user**

Params (should send all data that Facebook gives back - may be more than shown below):

    uid        = <integer>
    email      = <string>
    name       = <string>
    first_name = <string>
    last_name  = <string>
    gender     = <string>
    timezone   = <integer>

Method: POST

Successful response:

    {
        "status": 200,
        "message": "User successfully created!",
        "user": {
            "id": 38,
            "email": "david_facebook@wen.com",
            "created_at": "2015-05-30T05:30:26.423Z",
            "updated_at": "2015-05-30T05:30:26.423Z",
            "provider": "facebook",
            "uid": "100009306268516",
            "name": "David Wen",
            "image": null,
            "authentication_token": "ccarTDyoRjsBTN_MXzYA",
            "first_name": "David",
            "last_name": "Wen",
            "gender": "male",
            "timezone": -8,
            "avatar_file_name": null,
            "avatar_content_type": null,
            "avatar_file_size": null,
            "avatar_updated_at": null,
            "admin": false
        }
    }

Failure response (sample):

    {
        "status": 400,
        "message": "Email has already been taken."
    }