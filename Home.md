# Crowd-Sourcing Service

Crowd-sourcing service enables 

**Work done**<br/>
Basic services implemented

**Work remaining**<br/>
Include request validation based on json-schema

**Current issues**<br/>
No issues


## Details
The list of available services:<br/>
1. List configuration<br/>
2. Create an event<br/>
3. List events<br/>
4. Upload comment<br/>
5. Change event status<br/>


### List configuration
Lists current service configuration

Request: `CrowdSourcing/config`

Response: `{"priorities":["normal","low","high"],"statuses":["submitted","assigned","solved","closed"],"mime_types":["image\/jpeg"],"tags":["water rupture","sewage obstruction"]}`