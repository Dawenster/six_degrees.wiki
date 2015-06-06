## Create message

Url: **/messages**

Params (all required):

    content      = <string>
    dream_id     = <integer>
    recipient_id = <integer> (this is whom the message is for)

Method: POST

Successful response:

        {
        "status": 200,
        "message": {
            "id": 36,
            "content": "I help you",
            "dream_id": 59,
            "user_id": 8,
            "created_at": "2015-06-06T21:33:27.412Z",
            "updated_at": "2015-06-06T21:33:27.412Z",
            "recipient_id": 56
        },
        "message_with_html": "<div class=\"message-holder\"><div class=\"message-creator\"><a href=\"/users/8-david-wen\"><img alt=\"Picture\" class=\"user-avatar\" src=\"https://graph.facebook.com/10100939484582971/picture\" /></a></div><div class=\"message-content\"><a href=\"/users/8-david-wen\">David Wen</a> I help you<div class=\"bottom-info\">Less than a minute ago</div></div></div>"
    }

Failure response (sample):

    {
        "status": 400,
        "message": "Please sign in first."
    }