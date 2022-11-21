# API v1 Documentation

Our v1 endpoints and how to make use of them!

The API is built with Express, a web framework built on top of Node.js. Express provides mechanisms to handle different HTTP verbs at different URL paths, use ports for connecting to different services, and add middleware to process requests. We have leveraged Express to send and retrieve data to and from our MySql database.

## Server health check

```GET /v1/healthz```

Check the status of the server

### Request

```bash
curl https://api.tmcgroup.site/v1/healthz
```

### Response

```json
{
    "message": "OK"
}
```

## Log in
```POST /v1/login```
**Note:** Username and password must be sent in the request body.
Returns the username and id of the user if successful

### Request

```bash
curl -H "Content-Type: application/json" -d '{"username": "cbbics", "password": "student"}' https://api.tmcgroup.site/v1/login
```


### Response
```json
{
    "message": {
        "user": "cbbics",
        "userId": 3,
        "admin": "N",
        "active": "Y"
    }
}
```

## Get Students by class ID

```POST /v1/students/:classID```

Returns the information of all students enrolled in a class section

### Request

```bash
curl --request POST https://api.tmcgroup.site/v1/students/:classID
```

### Response

```json
{
    "message": [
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
}

```

## Get professors active classes

```POST /v1/classes```

**Note:** professor ID must be passed in the body of the request as `professorID` returns a list of currently active classes for a professor.

### Request

```bash
curl -H "Content-Type: application/json" -d '{"professorID": 1}' https://api.tmcgroup.site/v1/classes
```

### Response

```json
{
    "message": [
        {
            "total_student_count": 5
            "class_id": 1,
            "name": "Odd Number Students",
            "class_code": "ODDS-1357",
            "class_section_number": 1,
            "students_instantiated": 1,
            "logins": 0
        }
    ]
}
```

## Get all classes
```POST /V1/admin/classes```

Get all active classes

### Request

```bash
curl --request POST https://api.tmcgroup.site/v1/admin/classes
```

### Response

```json
{
    "message": [
        {
            "total_student_count": 5,
            "class_id": 1,
            "name": "Odd Number Students",
            "class_code": "ODDS-1357",
            "class_section_number": 1,
            "students_instantiated": 0
        },
        {
            "total_student_count": 24,
            "class_id": 3,
            "name": "Senior Project Development II",
            "class_code": "ISTE-501",
            "class_section_number": 1,
            "students_instantiated": 0
        },
        {
            "total_student_count": 24,
            "class_id": 4,
            "name": "Web & Mobile I",
            "class_code": "ISTE-140",
            "class_section_number": 4,
            "students_instantiated": 0
        },
        {
            "total_student_count": 22,
            "class_id": 5,
            "name": "Database Application Development",
            "class_code": "ISTE-432",
            "class_section_number": 2,
            "students_instantiated": 0
        }
    ]
}
```

## Get class by ID

```POST /v1/classes/:classID```
**Note:** professor ID must be passed in the body of the request as `professorID` returns information about a specific class.

### Request

```bash
curl -H "Content-Type: application/json" -d '{"professorID": 1}' https://api.tmcgroup.site/v1/classes/:classID
```

### Response

```json
{
    "message": {
        "class_id": 1,
        "name": "Odd Number Students",
        "class_code": "ODDS-1357",
        "class_section_number": 1,
    }
}
```

## Get both total successful logins and total failed logins

```POST /v1/logins```

**Note:** Professor ID must be passed in the body of the request as `professorID`.
**Note:** An array of dates (yyyy-mm-dd) can be sent in the request body as "dates" for specific data collection. Otherwise, information for the last 5 days will be returned.


Gets the total number of successful logins and failed logins

### Request

```bash
curl -H "Content-Type: application/json" -d '{"professorID": 3}' https://api.tmcgroup.site/v1/logins
```

### Response

```json
{
    "message": {
        "totals": {
            "successful": 7,
            "failed": 3
        },
        "days": [
            {
                "day": "2022-11-16",
                "successful": 2,
                "failed": 1
            },
            {
                "day": "2022-11-17",
                "successful": 2,
                "failed": 0
            },
            {
                "day": "2022-11-18",
                "successful": 1,
                "failed": 2
            },
            {
                "day": "2022-11-19",
                "successful": 0,
                "failed": 0
            },
            {
                "day": "2022-11-20",
                "successful": 2,
                "failed": 0
            }
        ],
        "recent": [
            {
                "log_id": 28,
                "username": "kc3456",
                "successful": "Y",
                "student_id": 20,
                "name": "Kevin Clay",
                "timestamp": "2022-11-20T07:02:34.000Z"
            },
            {
                "log_id": 49,
                "username": "rs6644",
                "successful": "Y",
                "student_id": 18,
                "name": "Rich Show",
                "timestamp": "2022-11-20T06:41:59.000Z"
            },
            {
                "log_id": 37,
                "username": "mn5466",
                "successful": "Y",
                "student_id": 12,
                "name": "Max Nash",
                "timestamp": "2022-11-18T21:11:22.000Z"
            },
            {
                "log_id": 60,
                "username": "rb5565",
                "successful": "N",
                "student_id": 21,
                "name": "Ryan Beach",
                "timestamp": "2022-11-18T14:58:56.000Z"
            },
            {
                "log_id": 24,
                "username": "sh1938",
                "successful": "N",
                "student_id": 14,
                "name": "Steve Hutchins",
                "timestamp": "2022-11-18T03:26:25.000Z"
            },
            {
                "log_id": 30,
                "username": "rb5565",
                "successful": "Y",
                "student_id": 21,
                "name": "Ryan Beach",
                "timestamp": "2022-11-17T21:24:32.000Z"
            },
            {
                "log_id": 54,
                "username": "sw3377",
                "successful": "Y",
                "student_id": 29,
                "name": "Sean Wine",
                "timestamp": "2022-11-17T05:58:19.000Z"
            },
            {
                "log_id": 51,
                "username": "sh1938",
                "successful": "Y",
                "student_id": 14,
                "name": "Steve Hutchins",
                "timestamp": "2022-11-16T19:03:23.000Z"
            },
            {
                "log_id": 14,
                "username": "sw3377",
                "successful": "Y",
                "student_id": 29,
                "name": "Sean Wine",
                "timestamp": "2022-11-16T14:30:37.000Z"
            },
            {
                "log_id": 35,
                "username": "rr2234",
                "successful": "N",
                "student_id": 11,
                "name": "Ralph Richards",
                "timestamp": "2022-11-16T12:26:34.000Z"
            }
        ]
    }
}
```

## Get failed and total logins by class

```POST /v1/logins/:classID```

**Note:** An array of dates (yyyy-mm-dd) can be sent in the request body as `dates` for specific data collection. Otherwise, information for the last 5 days will be returned.


Gets the total number of successful logins and failed logins per class

### Request

```bash
curl --request POST https://api.tmcgroup.site/v1/logins/:classID
```

### Response

```json
{
    "message": {
        "totals": {
            "successful": 7,
            "failed": 3
        },
        "days": [
            {
                "day": "2022-11-16",
                "successful": 2,
                "failed": 1
            },
            {
                "day": "2022-11-17",
                "successful": 2,
                "failed": 0
            },
            {
                "day": "2022-11-18",
                "successful": 1,
                "failed": 2
            },
            {
                "day": "2022-11-19",
                "successful": 0,
                "failed": 0
            },
            {
                "day": "2022-11-20",
                "successful": 2,
                "failed": 0
            }
        ],
        "recent": [
            {
                "log_id": 14,
                "username": "sw3377",
                "successful": "Y",
                "student_id": 29,
                "timestamp": "2022-11-16T14:30:37.000Z"
            },
            {
                "log_id": 24,
                "username": "sh1938",
                "successful": "N",
                "student_id": 14,
                "timestamp": "2022-11-18T03:26:25.000Z"
            },
            {
                "log_id": 28,
                "username": "kc3456",
                "successful": "Y",
                "student_id": 20,
                "timestamp": "2022-11-20T07:02:34.000Z"
            },
            {
                "log_id": 30,
                "username": "rb5565",
                "successful": "Y",
                "student_id": 21,
                "timestamp": "2022-11-17T21:24:32.000Z"
            },
            {
                "log_id": 35,
                "username": "rr2234",
                "successful": "N",
                "student_id": 11,
                "timestamp": "2022-11-16T12:26:34.000Z"
            },
            {
                "log_id": 37,
                "username": "mn5466",
                "successful": "Y",
                "student_id": 12,
                "timestamp": "2022-11-18T21:11:22.000Z"
            },
            {
                "log_id": 49,
                "username": "rs6644",
                "successful": "Y",
                "student_id": 18,
                "timestamp": "2022-11-20T06:41:59.000Z"
            },
            {
                "log_id": 51,
                "username": "sh1938",
                "successful": "Y",
                "student_id": 14,
                "timestamp": "2022-11-16T19:03:23.000Z"
            },
            {
                "log_id": 54,
                "username": "sw3377",
                "successful": "Y",
                "student_id": 29,
                "timestamp": "2022-11-17T05:58:19.000Z"
            },
            {
                "log_id": 60,
                "username": "rb5565",
                "successful": "N",
                "student_id": 21,
                "timestamp": "2022-11-18T14:58:56.000Z"
            }
        ]
    }
}
```

## Get all class logins (Admin view)

```POST /v1/admin/logins```

**Note:** An array of dates (yyyy-mm-dd) can be sent in the request body as `dates` for specific data collection. Otherwise, information for the last 5 days will be returned.

Gets the successful and failed logins for all currently active class sections. This is used for admin view.

### Request

```bash
curl --request POST https://api.tmcgroup.site/v1/admin/logins/
```

### Response
```json
{
    "message": {
        "totals": {
            "successful": 7,
            "failed": 3
        },
        "days": [
            {
                "day": "2022-11-16",
                "successful": 2,
                "failed": 1
            },
            {
                "day": "2022-11-17",
                "successful": 2,
                "failed": 0
            },
            {
                "day": "2022-11-18",
                "successful": 1,
                "failed": 2
            },
            {
                "day": "2022-11-19",
                "successful": 0,
                "failed": 0
            },
            {
                "day": "2022-11-20",
                "successful": 2,
                "failed": 0
            }
        ],
        "recent": [
            {
                "log_id": 28,
                "username": "kc3456",
                "successful": "Y",
                "student_id": 20,
                "name": "Kevin Clay",
                "timestamp": "2022-11-20T07:02:34.000Z"
            },
            {
                "log_id": 49,
                "username": "rs6644",
                "successful": "Y",
                "student_id": 18,
                "name": "Rich Show",
                "timestamp": "2022-11-20T06:41:59.000Z"
            },
            {
                "log_id": 37,
                "username": "mn5466",
                "successful": "Y",
                "student_id": 12,
                "name": "Max Nash",
                "timestamp": "2022-11-18T21:11:22.000Z"
            },
            {
                "log_id": 60,
                "username": "rb5565",
                "successful": "N",
                "student_id": 21,
                "name": "Ryan Beach",
                "timestamp": "2022-11-18T14:58:56.000Z"
            },
            {
                "log_id": 24,
                "username": "sh1938",
                "successful": "N",
                "student_id": 14,
                "name": "Steve Hutchins",
                "timestamp": "2022-11-18T03:26:25.000Z"
            },
            {
                "log_id": 30,
                "username": "rb5565",
                "successful": "Y",
                "student_id": 21,
                "name": "Ryan Beach",
                "timestamp": "2022-11-17T21:24:32.000Z"
            },
            {
                "log_id": 54,
                "username": "sw3377",
                "successful": "Y",
                "student_id": 29,
                "name": "Sean Wine",
                "timestamp": "2022-11-17T05:58:19.000Z"
            },
            {
                "log_id": 51,
                "username": "sh1938",
                "successful": "Y",
                "student_id": 14,
                "name": "Steve Hutchins",
                "timestamp": "2022-11-16T19:03:23.000Z"
            },
            {
                "log_id": 14,
                "username": "sw3377",
                "successful": "Y",
                "student_id": 29,
                "name": "Sean Wine",
                "timestamp": "2022-11-16T14:30:37.000Z"
            },
            {
                "log_id": 35,
                "username": "rr2234",
                "successful": "N",
                "student_id": 11,
                "name": "Ralph Richards",
                "timestamp": "2022-11-16T12:26:34.000Z"
            }
        ]
    }
}
```

## Get logins organized by class

```POST /v1/classes/logins```

**Note:** Professor ID must be passed in the body of the request as `professorID`.
**Note:** An array of dates (yyyy-mm-dd) can be sent in the request body as "dates" for specific data collection. Otherwise, information for the last 5 days will be returned.

Gets all logins for a professor's active classes. The logins organized by the classes they are associated with.

### Request

```bash
curl -H "Content-Type: application/json" -d '{"professorID": 3}' https://api.tmcgroup.site/v1/classes/logins
```

### Response
```json
{
    "message": [
        {
            "classSection": "ISTE.501.1",
            "classId": 3,
            "days": [
                {
                    "day": "2022-11-16",
                    "successful": 2,
                    "failed": 1
                },
                {
                    "day": "2022-11-17",
                    "successful": 2,
                    "failed": 0
                },
                {
                    "day": "2022-11-18",
                    "successful": 1,
                    "failed": 2
                },
                {
                    "day": "2022-11-19",
                    "successful": 0,
                    "failed": 0
                },
                {
                    "day": "2022-11-20",
                    "successful": 2,
                    "failed": 0
                }
            ]
        },
        {
            "classSection": "ISTE.432.2",
            "classId": 5,
            "days": [
                {
                    "day": "2022-11-16",
                    "successful": 1,
                    "failed": 1
                },
                {
                    "day": "2022-11-17",
                    "successful": 2,
                    "failed": 0
                },
                {
                    "day": "2022-11-18",
                    "successful": 0,
                    "failed": 1
                },
                {
                    "day": "2022-11-19",
                    "successful": 0,
                    "failed": 0
                },
                {
                    "day": "2022-11-20",
                    "successful": 2,
                    "failed": 0
                }
            ]
        },
        {
            "classSection": "ISTE.140.4",
            "classId": 4,
            "days": [
                {
                    "day": "2022-11-16",
                    "successful": 1,
                    "failed": 1
                },
                {
                    "day": "2022-11-17",
                    "successful": 2,
                    "failed": 0
                },
                {
                    "day": "2022-11-18",
                    "successful": 0,
                    "failed": 1
                },
                {
                    "day": "2022-11-19",
                    "successful": 0,
                    "failed": 0
                },
                {
                    "day": "2022-11-20",
                    "successful": 0,
                    "failed": 0
                }
            ]
        }
    ]
}
```

## Post user feedback

```POST /v1/feedback```

Sends user feedback to the database to be viewed by site admins

### Request 
```bash
curl -H "Content-Type: application/json" -d '{"professorID": 3, "feedback": "this is test feedback"}' https://api.tmcgroup.site/v1/feedback
```

### Response
```json
{
    "message": {
        "fieldCount": 0,
        "affectedRows": 1,
        "insertId": 3,
        "info": "",
        "serverStatus": 2,
        "warningStatus": 0
    }
}
```

## Get user feedback

```GET /v1/feedback```

Retrieves all user feedback

### Request

```bash
curl --request GET https://api.tmcgroup.site/v1/feedback
```

### Response
```json
{
    "message": [
        {
            "professor_id": 3,
            "name": "Charles Border",
            "feedback": "This site looks great!\n",
            "timestamp": "2022-11-21T14:50:20.000Z"
        },
        {
            "professor_id": 3,
            "name": "Charles Border",
            "feedback": "Keep up the good work",
            "timestamp": "2022-11-21T14:53:09.000Z"
        },
        {
            "professor_id": 1,
            "name": "Ethan Ruszanowski",
            "feedback": "This site is slow",
            "timestamp": "2022-11-21T15:28:20.000Z"
        }
    ]
}
```

## Get notifications

```POST /v1/notifications```

**Note:** Professor ID must be passed in the body of the request as `professorID`.

Get all of a professor's unviewed notifications

### Request

```bash
curl -H "Content-Type: application/json" -d '{"professorID": 3}' https://api.tmcgroup.site/v1/notifications
```

### Response

```json
{
    "message": [
        {
            "username": "mn5466",
            "date": "2022-11-17T00:00:00.000Z",
            "failed_count": 4,
            "sections": "ISTE.501.1, ISTE.501.1",
            "read_flag": "N"
        },
        {
            "username": "mn5466",
            "date": "2022-11-17T00:00:00.000Z",
            "failed_count": 5,
            "sections": "ISTE.501.1",
            "read_flag": "N"
        }
    ]
}
```