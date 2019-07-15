### Request

```bash
curl --request POST \
  --url http://localhost:8004/admin/BrandNew/ \
  --header 'authorization: Token 208034f2fff23d78f9188bdf6db562c263b2eefc' \
  --header 'content-type: application/json' \
  --data '{
	"name": "ALL BASIC",
	"pic": "aliz@mail.com"
}'
```

### Response

```json
{
  "id": 2,
  "dtCreated": "2019-07-15T18:49:51.654588+07:00",
  "dtUpdated": "2019-07-15T18:49:51.654667+07:00",
  "dCreated": "2019-07-15",
  "dUpdated": "2019-07-15",
  "pic": "aliz@mail.com",
  "name": "ALL BASIC",
  "isActive": true
}
```