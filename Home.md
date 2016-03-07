# Crowd-Sourcing Service

Crowd-sourcing service enables 

**Work done**<br/>
Basic services implemented

**Work remaining**<br/>
Include request validation based on json-schema

**Current issues**<br/>
No issues


## Details
### Settings
Various settings can be applied ...
#### Login Required
Different pilots require different approach to user authentication and authorization. While some pilots allow annonymous users, other require authentication. Value `login-required` stored in table `property` decides if authentication is required. Note that default value is `false`, i.e. if the property isn't provided the authentiacation isn't required.


The list of available services:<br/>
[List configuration](list-configuration)

[Create event](create-event)

[List events](list-event)

[Upload comment](upload-comment)

[Change event status](change-event-status)

### Status Code
The services respond with standard HTTP/1.1 response codes. For example, 200 OK is reported if everything is fine. 4XX status codes are returned when an error occures, for example 417 Expectation Failed. In case of a problem message body contains problem description.

### List configuration
Lists current service configuration. The configuration contains allowed values of the following properties: priority, status, mime_type and tag. The values should be offered to user via GUI.

Request URL: `config`

Response example

    {
       "priorities":["normal","low","high"],
       "statuses":["submitted","assigned","solved","closed"],
       "mime_types":["image/jpeg"],
       "tags":["water rupture","sewage obstruction"]
    }


### User Registration
Registers a new user. 

Request URL: `user/register`

Request body example:

    {
       "id": "mole",
       "email": "mole@molehill.garden",
       "role": "driller",
       "organization": "Earth Moving",
       "password": "tunnel"
    }

### Event Creation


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
       "datetime": "2016-03-07T15:48:36Z",
       "status": "submitted"
    }
