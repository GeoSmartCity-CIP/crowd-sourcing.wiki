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
1. 1. 1. List configuration
1. 1. 2. Create an event
1. 1. 3. List events
1. 1. 4. Upload comment
1. 1. 5. Change event status


### List configuration
Lists current service configuration

Request: `CrowdSourcing/config`

Response: `{"priorities":["normal","low","high"],"statuses":["submitted","assigned","solved","closed"],"mime_types":["image\/jpeg"],"tags":["water rupture","sewage obstruction"]}`

