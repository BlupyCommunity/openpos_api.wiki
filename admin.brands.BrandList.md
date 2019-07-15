### Request

```bash
curl --request GET \
  --url 'http://localhost:8004/admin/BrandList/?qName=EFG&qPic=aliz%40mail.com' \
  --header 'authorization: Token 208034f2fff23d78f9188bdf6db562c263b2eefc' \
  --header 'content-type: application/json'
```

### Response

```json
{
  "count": 2,
  "next": null,
  "previous": null,
  "results": [
    {
      "id": 1,
      "dtCreated": "2019-07-15T18:46:46.937731+07:00",
      "dtUpdated": null,
      "dCreated": "2019-07-15",
      "dUpdated": "2019-07-15",
      "pic": "aliz@mail.com",
      "name": "EFG 567",
      "isActive": true
    },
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
  ]
}
```