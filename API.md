# Api http://apigpsocial.tk

### POST: `/user/register?email=etest@gmail.com&profilepiclink=''&username=etest&password=1234`
`Description: Register a new user`<br>
```json
Result
{
    "error": 0,
    "message": "",
    "data": {}
}
```

### POST: `/user/login?email=atest@gmail.com&password=1234`
`Description: Login App`<br>
```json
Result
{
    "error": 0,
    "message": "",
    "data": {
        "locationinfo": {
            "country_code": "620000",
            "country_name": "VN",
            "city": "Tuy Hoa",
            "postal": null,
            "latitude": 13.08333,
            "longitude": 109.3,
            "state": "",
            "ipv4": "27.65.196.72"
        },
        "ip": "27.65.196.72",
        "user": {
            "_id": "EAUkP97n5DRyhj8oPEYI",
            "email": "atest@gmail.com",
            "profilePicLink": "https://s120-ava-talk.zadn.vn/5/2/8/8/6/120/26499c69033910855599f9a359ee8386.jpg",
            "username": "atest",
            "id": "EAUkP97n5DRyhj8oPEYI"
        },
        "token": "YXRlc3RAZ21haWwuY29t"
    }
}
```

### POST: `/user/logout?email=etest@gmail.com`
`Description: Logout App`<br>
```json
Result
{
    "error": 0,
    "message": "",
    "data": {}
}
```
### GET: `/user/onlineusers?email=atest@gmail.com`  or

### GET: `/user/online`


`Description: Get all user active`<br>
```json
Result
{
    "error": 0,
    "message": "",
    "data": {
        "onlineUsers": {
            "nhat@gmail.com": {
                "user": {
                    "_id": "deaae085-7873-48cf-8244-82690fac393a",
                    "email": "nhat@gmail.com",
                    "profilePicLink": "https://previews.123rf.com/images/meysye/meysye1904/meysye190400002/121250278-female-silhoutte-avatar-default-avatar-profile-picture-photo-placeholder.jpg",
                    "username": "nhat",
                    "id": "deaae085-7873-48cf-8244-82690fac393a"
                },
                "lastPing": 1601187163689,
                "ip": "10.115.430.26",
                "locationInfo": {
                    "country_code": "100000",
                    "country_name": "VN",
                    "city": "Hanoi",
                    "postal": null,
                    "latitude": 21.0245,
                    "longitude": 105.84117,
                    "state": "",
                    "ipv4": "10.115.430.26"
                },
                "extenInfo": {}
            },
            "atest@gmail.com": {
                "user": {
                    "_id": "EAUkP97n5DRyhj8oPEYI",
                    "email": "atest@gmail.com",
                    "profilePicLink": "https://static1.squarespace.com/static/54b7b93ce4b0a3e130d5d232/54e20ebce4b014cdbc3fd71b/5a992947e2c48320418ae5e0/1519987239570/icon.png?format=1500w",
                    "username": "atest",
                    "id": "EAUkP97n5DRyhj8oPEYI"
                },
                "lastPing": 1601187294686,
                "ip": "10.114.430.26",
                "locationInfo": {
                    "country_code": "-",
                    "country_name": "-",
                    "city": "-",
                    "postal": null,
                    "latitude": 0.0,
                    "longitude": 0.0,
                    "state": "",
                    "ipv4": "10.11.230.26"
                },
                "extenInfo": {}
            }
        }
    }
}
```

### GET: `/ip`
`Description: Show access info device as IP, location, ... which send this request`<br>
```json
Result
{
    "error": 0,
    "message": "",
    "data": {
        "ip": "27.65.196.72",
        "info": {
            "country_code": "620000",
            "country_name": "VN",
            "city": "Tuy Hoa",
            "postal": null,
            "latitude": 13.08333,
            "longitude": 109.3,
            "state": "",
            "ipv4": "27.65.196.72"
        }
    }
}
```

### POST: `/user/info?token=YXRlc3RAZ21haWwuY29t`
`Description: Show profile and info device as IP, location, ... of user token in param`<br>
```json
Result
{
    "error": 0,
    "message": "",
    "data": {
        "ip": "27.65.196.72",
        "info": {
            "country_code": "620000",
            "country_name": "VN",
            "city": "Tuy Hoa",
            "postal": null,
            "latitude": 13.08333,
            "longitude": 109.3,
            "state": "",
            "ipv4": "27.65.196.72"
        }
    }
}
```

### GET: `/user/email?email=atest@gamil.com`
`Description: Show user info of user email in param`<br>
```json
Result
{
  "error": 0,
  "message": "",
  "data": {
    "user": {
      "_id": "EAUkP97n5DRyhj8oPEYI",
      "email": "atest@gmail.com",
      "profilePicLink": "https://s120-ava-talk.zadn.vn/5/2/8/8/6/120/26499c69033910855599f9a359ee8386.jpg",
      "username": "atest",
      "id": "EAUkP97n5DRyhj8oPEYI"
    }
  }
}
```


### GET: `/user/id?id=EAUkP97n5DRyhj8oPEYI`
`Description: Show user info of user email in param`<br>
```json
Result
{
  "error": 0,
  "message": "",
  "data": {
    "user": {
      "_id": "EAUkP97n5DRyhj8oPEYI",
      "email": "atest@gmail.com",
      "profilePicLink": "https://s120-ava-talk.zadn.vn/5/2/8/8/6/120/26499c69033910855599f9a359ee8386.jpg",
      "username": "atest",
      "id": "EAUkP97n5DRyhj8oPEYI"
    }
  }
}
```

