### Request

```curl
curl --request POST \
  --url http://localhost:8004/admin/UserLogin/ \
  --header 'content-type: application/json' \
  --data '{
	"username": "natasya",
	"password": "p@ssw0rd24"
}'
```

### Response
```json
{
  "id": 1,
  "authToken": {
    "key": "208034f2fff23d78f9188bdf6db562c263b2eefc",
    "created": "2019-07-15T11:35:50.809108+07:00",
    "user": 1
  },
  "lastLogin": null,
  "isSuperuser": false,
  "username": "natasya",
  "firstName": "",
  "lastName": "",
  "email": "natasya@gmail.com",
  "isStaff": true,
  "isActive": true,
  "dateJoined": "2019-07-15T11:35:50.569586+07:00",
  "groups": [],
  "userPermissions": []
}
```