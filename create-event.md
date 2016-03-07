# Event Creation
Event is created 

Attribute `priority` is optional. If not presented value of property `priority-default` will be used.

If attribute `datetime` is not available, current time is used a creation time of the event. This is usually not a problem as client is in the most cases online. However, in case of offline mode, when the event is submitted to server after some time after its creation, creation time may be inacurate.


    {
       "id": "FB69EEF4-8FCB-4EFB-9F8A-EB6314B8A53B",
       "description": "Event with one attachment",
       "media": [{"mime-type": "image/jpeg", "uri": "part://1"}],
       "user": "mole",
       "location": {
          "lat": 23.43,
          "lon": 33.1,
          "crs": "epsg:4326"
       },
       "priority": "normal",
       "datetime": "2016-03-07T15:48:36Z"
    }
