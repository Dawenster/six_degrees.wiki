## Fetch user by authentication token

Url: **api/user**

Params (all required):

    authentication_token = <string>

Method: GET

Note: If there's an uploaded image or no image, the return is still an image url for small_avatar and large_avatar

Successful response:

    {
        "status": 200,
        "message": "User found!",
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
        },
        "small_avatar": "https://graph.facebook.com/10100939484582971/picture",
        "large_avatar": "https://graph.facebook.com/10100939484582971/picture?width=350&height=350"
    }

Failure response (sample):

    {
        "status": 400,
        "message": "User not found with that authentication_token..."
    }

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

## Login user by email

Url: **api/login_user**

Params (all required):

    email    = <string>
    password = <string>

Method: POST

Note: This sets a new authentication_token for the user, if the user logged out via the API

Successful response:

    {
        "status": 200,
        "message": "User logged in successfully!",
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

Failure response:

    {
        "status": 400,
        "message": "Wrong email or password."
    }

## Login user by Facebook

Url: **api/login_user**

Params (all required):

    uid = <integer>

Method: POST

Note: This sets a new authentication_token for the user, if the user logged out via the API

Successful response:

    {
        "status": 200,
        "message": "User logged in successfully!",
        "user": {
            "id": 38,
            "email": "vhdxfeq_mcdonaldsky_1432963728@tfbnw.net",
            "created_at": "2015-05-30T05:30:26.423Z",
            "updated_at": "2015-05-30T05:30:26.423Z",
            "provider": "facebook",
            "uid": "100009306268516",
            "name": "Carol Amicjfbfheaf McDonaldsky",
            "image": null,
            "authentication_token": "ccarTDyoRjsBTN_MXzYA",
            "first_name": "Carol",
            "last_name": "Carol McDonaldsky",
            "gender": "male",
            "timezone": -8,
            "avatar_file_name": null,
            "avatar_content_type": null,
            "avatar_file_size": null,
            "avatar_updated_at": null,
            "admin": false
        }
    }

Failure response:

    {
        "status": 400,
        "message": "User with ID 100009306268526 not found"
    }

## Logout user

Url: **api/logout_user**

Params (all required):

    authentication_token = <string>

Method: DELETE

Note: This deletes sets the user's authentication_token to nil on the server

Successful response:

    {
        "status": 200,
        "message": "User logged out successfully!"
    }

Failure response (sample):

    {
        "status": 401,
        "message": "Please sign in first."
    }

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