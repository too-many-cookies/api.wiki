# Endpoint Documentation


## Sample Endpoint
```GET /v1/endpoint```

Write a brief explanation of what this endpoint does

Request
```bash
curl https://api.tmcgroup.site/v1/endpoint
```

Response
```json
{
}
```
## Server health check
```GET /v1/healthz```

Check the status of the server

Request
```bash
curl https://api.tmcgroup.site/v1/healthz
```

Response
```json
{
    "message": "OK"
}
```
## Get Students by class ID
```GET /v1/students/:classID```
Returns the information of all students enrolled in a class section

Request
```bash
curl https://api.tmcgroup.site/v1/students/:classID
```

Response
```json

[
    {
     "name":"Wally Vaughan",
     "username":"wv4674",
     "password_changed":null,
     "last_sign_in":null
    },
    {
     "name":"Katherine Vincent",
     "username":"kv3479",
     "password_changed":null,
     "last_sign_in":null
    }
]

```

## Get professors active classes
```GET /v1/classes```
### Note - professor ID must be passed in the body of the request as professorID
Returns a list of currently active classes for a professor

Request
```bash
curl -H "Content-Type: multipart/form-data" -d 'professerID: 1' https://api.tmcgroup.site/v1/classes
```


Response
```json
{
    "message": [
        {
            "class_id": 1,
            "name": "Odd Number Students",
            "class_code": "ODDS-1357",
            "class_section_number": 1,
            "student_signin_count": null,
            "total_student_count": null
        }
    ]
}
```

## Get class by ID
```GET /v1/classes/:classID```
### Note - professor ID must be passed in the body of the request as professorID
Returns information about a specific class

Request
```bash
curl -H "Content-Type: multipart/form-data" -d 'professerID: 1' https://api.tmcgroup.site/v1/classes/:classID
```

Response
```json
{
    "message": {
        "class_id": 1,
        "name": "Odd Number Students",
        "class_code": "ODDS-1357",
        "class_section_number": 1,
        "student_signin_count": null,
        "total_student_count": null
    }
}
```

## Get both total successful logins and total failed logins
```GET /v1/logins```
### Note - Professor ID must be passed in the body of the request as "professorID"
### Note - An array of dates (yyyy-mm-dd) can be sent in the request body as "dates" for specific data collection. Otherwise information for the last 5 days will be returned

Gets the total number of successful logins and failed logins

Request
```bash
curl -H "Content-Type: multipart/form-data" -d 'professerID: 1' https://api.tmcgroup.site/v1/logins
```

Response
```json
{
    "message": {
        "totals": {
            "successful": 4,
            "failed": 4
        },
        "days": [
            {
                "day": "2022-10-09",
                "succesful": 2,
                "failed": 1
            },
            {
                "day": "2022-10-10",
                "succesful": 0,
                "failed": 1
            },
            {
                "day": "2022-10-08",
                "succesful": 1,
                "failed": 1
            },
            {
                "day": "2022-10-07",
                "succesful": 1,
                "failed": 1
            }
        ],
        "recent": [
            {
                "log_id": 17,
                "username": "kv3479",
                "successful": "Y",
                "student_id": 1,
                "timestamp": "2022-10-09T04:00:00.000Z"
            },
            {
                "log_id": 18,
                "username": "kv3479",
                "successful": "N",
                "student_id": 1,
                "timestamp": "2022-10-10T04:00:00.000Z"
            },
            {
                "log_id": 19,
                "username": "bp1923",
                "successful": "Y",
                "student_id": 2,
                "timestamp": "2022-10-08T04:00:00.000Z"
            },
            {
                "log_id": 20,
                "username": "bp1923",
                "successful": "N",
                "student_id": 2,
                "timestamp": "2022-10-09T04:00:00.000Z"
            },
            {
                "log_id": 21,
                "username": "gl6382",
                "successful": "Y",
                "student_id": 3,
                "timestamp": "2022-10-07T04:00:00.000Z"
            },
            {
                "log_id": 22,
                "username": "gl6382",
                "successful": "N",
                "student_id": 3,
                "timestamp": "2022-10-07T04:00:00.000Z"
            },
            {
                "log_id": 23,
                "username": "dm3227",
                "successful": "Y",
                "student_id": 4,
                "timestamp": "2022-10-09T04:00:00.000Z"
            },
            {
                "log_id": 24,
                "username": "dm3227",
                "successful": "N",
                "student_id": 4,
                "timestamp": "2022-10-08T04:00:00.000Z"
            }
        ]
    }
}
```

## Get failed and total logins by class
```GET /v1/logins/:classID```
### Note - An array of dates (yyyy-mm-dd) can be sent in the request body as "dates" for specific data collection. Otherwise information for the last 5 days will be returned

Gets the total number of successful logins and failed logins per class

Request
```bash
curl -H "Content-Type: multipart/form-data" -d 'classID: 1' https://api.tmcgroup.site/v1/logins
```

Response
```json
{
    "message": {
        "totals": {
            "successful": 2,
            "failed": 2
        },
        "days": [
            {
                "day": "2022-10-09",
                "succesful": 1,
                "failed": 0
            },
            {
                "day": "2022-10-10",
                "succesful": 0,
                "failed": 1
            },
            {
                "day": "2022-10-07",
                "succesful": 1,
                "failed": 1
            }
        ],
        "recent": [
            {
                "successful": "Y",
                "username": "kv3479",
                "timestamp": "2022-10-09T04:00:00.000Z"
            },
            {
                "successful": "N",
                "username": "kv3479",
                "timestamp": "2022-10-10T04:00:00.000Z"
            },
            {
                "successful": "Y",
                "username": "gl6382",
                "timestamp": "2022-10-07T04:00:00.000Z"
            },
            {
                "successful": "N",
                "username": "gl6382",
                "timestamp": "2022-10-07T04:00:00.000Z"
            }
        ]
    }
}
```