## GET
Get events
#### ARGS
1. after (optional)
#### Returns
Event JSON object (example below)
```
[{
    "desc": "Some Nice Event",
    "fee": {
        "cs": 50,
        "ieee": 100,
        "non": 150
    },
    "group": 1,
    "id": "d43b911d065141e4b1ef8939ab2aac6f",
    "image": "link",
    "register": "open",
    "title": "Event Two"
}]
```
#### example curl request
```
curl -i -X GET \
 'http://nisb-events.herokuapp.com/events'
```