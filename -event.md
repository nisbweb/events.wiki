## GET
Get one event
#### ARGS
1. event_id 
#### Returns
Event JSON object (example below)
```
{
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
}
```
#### example curl request
```
curl -i -X GET \
 'http://nisb-events.herokuapp.com/event?event_id=d43b911d065141e4b1ef8939ab2aac6f'
```

## PUT
Update an event
#### BODY
```
{
    "title": "Event Two",
    "image": "link",
    "desc": "Some Nice Event",
    "register": "open",
    "group": 1,
    "fee": {
        "ieee": 100,
        "non": 150,
        "cs": 50
    }
}
```
#### Returns
`{status:ok}`
#### Example CURL request
```
curl -i -X PUT \
   -H "Content-Type:application/json" \
   -d \
'{
  "title": "Event Two",
  "image": "link",
  "desc": "Some Nice Event",
  "register": "open",
  "group": 1,
  "fee": {
    "ieee":100,
    "non":150,
    "cs":50
  }
}' \
 'http://nisb-events.herokuapp.com/event'
```

## POST
Create an event
#### BODY
```
{
    "title": "Event Two",
    "image": "link",
    "desc": "Some Nice Event",
    "register": "open",
    "group": 1,
    "fee": {
        "ieee": 100,
        "non": 150,
        "cs": 50
    }
}
```
#### Returns
`{status:ok}`
#### Example CURL request
```
curl -i -X POST \
   -H "Content-Type:application/json" \
   -d \
'{
  "title": "Event Two",
  "image": "link",
  "desc": "Some Nice Event",
  "register": "open",
  "group": 1,
  "fee": {
    "ieee":100,
    "non":150,
    "cs":50
  }
}' \
 'http://nisb-events.herokuapp.com/event'
```

## DELETE
Delete an event
#### ARGS
1. event_id
#### Returns
`{status:ok}`
#### Example CURL request
```
curl -i -X DELETE \
 'http://nisb-events.herokuapp.com/event?event_id=d43b911d065141e4b1ef8939ab2aac6f'
```