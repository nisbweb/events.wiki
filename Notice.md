Basic Structure
```json
{
    "id":"2b554c5032e14f6fb94c47821a01a4df",
    "topic":"general",
    "topicid" : "general",
    "message":"some more message",
    "data":{},
    "timestamp":"2019-09-06T17:09:37.540+00:00"
}

```

GET: Get one notice
```bash
curl -i -X GET \
 'https://nisb-events.herokuapp.com/notice?notice_id=c6e82777d30547ae9771704ac2c2c5ed'
```

PUT: Update notice
```bash
curl -i -X PUT \
   -H "Content-Type:application/json" \
   -d \
'{
    "id":"44547cba47044128b5bde8b3294893ae",
    "topic":"general",
    "topicid":"general",
    "message":"no more message",
    "data":{},
    "timestamp":"2019-09-06T17:09:37.540+00:00"
}
' \
 'https://nisb-events.herokuapp.com/notice'
```

POST: Create Notice
```bash
curl -i -X POST \
   -H "Content-Type:application/json" \
   -d \
'{
    "topic":"general",
    "topicid" : "general",
    "message":"some more message",
    "data":{}
}
' \
 'https://nisb-events.herokuapp.com/notice'
```

DELETE: Delete Notice
```bash
curl -i -X DELETE \
 'https://nisb-events.herokuapp.com/notice?notice_id=c6e82777d30547ae9771704ac2c2c5ed'
```
