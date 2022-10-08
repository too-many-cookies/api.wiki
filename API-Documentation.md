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

Request
```bash
curl https://api.tmcgroup.site/v1/students/:classID
```

Response
```json
{
[
    {"name":"Wally Vaughan","username":"wv4674","password_changed":null,"last_sign_in":null},
    {"name":"Katherine Vincent","username":"kv3479","password_changed":null,"last_sign_in":null},
    {"name":"Gene Lin","username":"gl6382","password_changed":null,"last_sign_in":null},
    {"name":"Douglas Gallegos","username":"dg1591","password_changed":null,"last_sign_in":null},
    {"name":"Doris Beasley","username":"db1167","password_changed":null,"last_sign_in":null}
]
}
```
