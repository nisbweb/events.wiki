## GET
Get events
#### ARGS
1. after (optional)
#### Returns
Event JSON object (example below)
```
[{
    "id":"aaab867d14c44a598c15b7e797561898",
    "title":"Event 5ive",
    "image":"http://cdn.nisb.in/events/sample.png",
    "desc":"Some Nice Event",
    "register":"close",
    "group":1,
    "venue":"GJB,NIE",
    "timestamp":"2019-09-05T17:08:05.634+00:00",
    "fee":{
        "ieee" : 100,
        "non" : 150,
        "cs" : 50
    }
}]
```
#### example curl request
```
curl -i -X GET \
 'http://nisb-events.herokuapp.com/events'
```