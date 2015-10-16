#Welcome to the binWatch wiki!


**Web URL** : http://binwatch-ghci.rhcloud.com/

**Requirements Doc** : http://www.acehacker.com/ghci2015/project3.pdf


## API REFERENCE

### 1. GET all bins  

**URL** : http://binwatch-ghci.rhcloud.com/get/bins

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