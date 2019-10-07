Structure
```json
{
    "id":"419734cc80004549a251de514861b34d",
    "event_id":"d43b911d065141e4b1ef8939ab2aac6f",
    "email":"mridul.kepler@gmail.com",
    "mobile":"9916385511",
    "amount":400,
    "people":[
        "mridul.kepler@gmail.com",
    ],
    "status":"registered"
}
```


GET: Get Reg
```bash
curl -i -X GET \
 'https://nisb-events.herokuapp.com/reg?reg_id=29348e9490244d2b8ec5170d7f0d95b9'
```

POST: Create Reg
```bash
curl -i -X POST \
   -H "Content-Type:application/json" \
   -d \
'{
    "event_id":"d43b911d065141e4b1ef8939ab2aac6f",
    "email":"mridul.kepler@gmail.com",
    "mobile":"9916385511",
    "amount":400,
    "people":[
        "mridul.kepler@gmail.com"
    ]
}' \
 'https://nisb-events.herokuapp.com/reg'
```

PUT: Update Reg Status
```bash
curl -i -X PUT \
   -H "Content-Type:application/json" \
   -d \
'{
  "status":"paid"
}' \
 'https://nisb-events.herokuapp.com/reg?reg_id=29348e9490244d2b8ec5170d7f0d95b9'
```

DELETE: Remove Reg
```bash
curl -i -X DELETE \
 'https://nisb-events.herokuapp.com/reg?reg_id=ac07393726cc4ad4b3e69a54db09cc87'
```