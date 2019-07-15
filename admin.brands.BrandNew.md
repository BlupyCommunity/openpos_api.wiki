### Request

```sh
curl --request POST \
  --url http://localhost:8004/admin/BrandNew/ \
  --header 'authorization: Token 208034f2fff23d78f9188bdf6db562c263b2eefc' \
  --header 'content-type: application/json' \
  --data '{
	"name": "EFG 567",
	"pic": "aliz@mail.com"
}'
```

### Response

```json
{
  "id": 1,
  "dtCreated": "2019-07-15T18:46:46.937731+07:00",
  "dCreated": "2019-07-15",
  "dtUpdated": "2019-07-15",
  "pic": "aliz@mail.com",
  "name": "EFG 567",
  "isActive": true
}
```