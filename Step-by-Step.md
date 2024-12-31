# SKOR INTEGRATION

### Get token 

1. The JWT will be provided through the "query params" in the url that will be placed in the "iframe" or wherever you indicate.

Only need execute this curl request

```bash

curl -X 'POST' \
  'https://api.neore.io/v1/auth/cookie/login' \
  -H 'accept: application/json' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  -d 'grant_type=password&username=skor_integracion%40gmail.com&password=Master1%40Password' | jq '.skor_token'

```

_Example response: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkIjoxMDQsImF1ZCI6InRlbmFudC1hcGk6c2tvciIsImV4cCI6MTczNTYwNzA5OX0.j5up7Jg1f4_sTIUDssPijmuCWGFr-lKor11otYUdQKs _

2. Now you should use this JWT in the next CURL request

```bash

curl -X 'GET' \
  'https://api.neore.io/v1/third_app/skor/?token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkIjoxMDQsImF1ZCI6InRlbmFudC1hcGk6c2tvciIsImV4cCI6MTczNTYwNzA5OX0.j5up7Jg1f4_sTIUDssPijmuCWGFr-lKor11otYUdQKs' \
  -H 'accept: application/json'

```

_ Expected response:
{
  "user": {
    "email": "skor_integracion@gmail.com",
    "tag": "USER_ROLE_1",
    "first_name": "Skor",
    "last_name": "Integración",
    "phone": "+34654654654",
    "dni": "6546548798",
    "address": "address integration",
    "picture_id": null,
    "language": "es"
  }
}_

