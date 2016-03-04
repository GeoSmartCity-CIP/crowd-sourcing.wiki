# Crowd-Sourcing Service

Crowd-sourcing service enables 

**Work done**
Basic services implemented

**Work remaining**
Include request validation based on json-schema

**Current issues**
No issues


## Details
The list of available services:
1. List configuration
2. Create an event
3. List events
4. Upload comment
5. Change event status


### List configuration
Lists current service configuration

Request: `CrowdSourcing/config`

Response: `{"priorities":["normal","low","high"],"statuses":["submitted","assigned","solved","closed"],"mime_types":["image\/jpeg"],"tags":["water rupture","sewage obstruction"]}`

