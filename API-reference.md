#Welcome to the binWatch wiki!


**Web URL** : http://binwatch-ghci.rhcloud.com/

**Requirements Doc** : http://www.acehacker.com/ghci2015/project3.pdf


## API REFERENCE

### 1. GET all bins  

**URL** : http://binwatch-ghci.rhcloud.com/get/bins

**METHOD** : GET

Response Format : 

    [
    {
       "_id": "5603a582990b1b67be000002",
       "fill": "70",
       "humidity": 14,
       "isActive": false,
        "address": {
              "area": "Sadduguntepalya",
             "city": "Bengaluru"
        },
       "latitude": 12.927991,
       "longitude": 77.603817,
       "name": "1/0, Bismillahnagar, Sadduguntepalya, Bengaluru, Karnataka 560029, India",
       "temperature": 26.2627,
      "type": "dry"
    },
    ...
    ]

### 2. GET a bin detail  

**URL** : http://binwatch-ghci.rhcloud.com/get/bin/:id

**METHOD** : GET

Response Format : 

    [
     {
      "_id": "5603a582990b1b67be000002",
       "fill": "70",
       "humidity": 14,
       "isActive": false,
        "address": {
              "area": "Sadduguntepalya",
             "city": "Bengaluru"
        },
       "latitude": 12.927991,
       "longitude": 77.603817,
       "name": "1/0, Bismillahnagar, Sadduguntepalya, Bengaluru, Karnataka 560029, India",
       "temperature": 26.2627,
      "type": "dry"
     }
    ]

### 3. GET bins near a location

**URL** : http://binwatch-ghci.rhcloud.com/get/bin/:id/:latitude/:longitude

**METHOD** : GET

### 4. GET bin sensor activity

**URL** : http://binwatch-ghci.rhcloud.com/get/bin/:id/activity

**METHOD** : GET

### 5. GET bin sensor activity over a time range

**URL** : http://binwatch-ghci.rhcloud.com/get/bin/:id/activity

**METHOD** : POST

**PARAMS** : 

     `start`: Start Date

     `end`: End Date

     `param`: bin attribute (humidity|temperature) `Optional`
