Een visitor kan expliciet aangemaakt worden door json in een POST-request te sturen naar /api/visitors.

(Als een bezoeker nog niet bestaat en er wordt een actie gelogd voor die bezoeker, wordt de bezoeker impliciet aangemaakt.)

Verplichte velden:

* rfid

Optionele velden:

* fullname
* facebook
* info
* email
* cell

Request:

    POST /api/visitors
    Content-type: application/json
    Body:
    {
      "rfid": "de:ca:fb:ad:27:08", 
      "fullname": "Michel Vuijlsteke", 
      "facebook": {
        "id": "10153612815125802",
        "name": "Michel Vuijlsteke",
        "birthday": "08/27/1970",
        "hometown": {
          "id": "102155463159279",
          "name": "Gent, Belgium"
        },
        "gender": "male",
        "significant_other": {
          "name": "Sandra Pattyn",
          "id": "10155352801469120"
        },
        "relationship_status": "In a relationship",
        "Friends": {
          "Summary": {
            "Total_count": 488
          }
        }
      }, 
      "info": [
        { 
          "t": "2017-07-21 15:29:27",
          "info": "Hij was hier vandaag met zijn kinderen."
        },
        { 
          "t": "2017-07-23 18:48:13",
          "info": "Zeer rare schoenen aan."
        }
      ],
      "email": "michel@zog.org", 
      "cell": "+32 73 444 182" 
    }

**NB** info staat er op 22/6 nog niet in!

Respons bij succes:

    Status: 201 Created
    Content-Type: application/json
    Body: 
    {
    "rfid": "de:ca:fb:ad:27:08", 
    "fullname": "Michel Vuijlsteke", 
    ...
    }
