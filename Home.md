# Crowd-Sourcing Service

Crowd-sourcing service enables 

**Work done**<br/>
Basic services implemented

**Work remaining**<br/>
Include request validation based on json-schema

**Current issues**<br/>
No issues


## Details

### Status Code
The services respond with standard HTTP/1.1 response codes. For example, 200 OK is reported if everything is fine. 4XX status codes are returned when an error occures, for example 417 Expectation Failed. In case of a problem message body contains problem description.

### Settings
Various settings can be applied ...
#### Login Required
Different pilots require different approach to user authentication and authorization. While some pilots allow annonymous users, other require authentication. Value `login-required` stored in table `property` decides if authentication is required. Note that default value is `false`, i.e. if the property isn't provided the authentiacation isn't required.


The list of available services:<br/>
[List configuration](list-configuration)

[User Registration](user-registration)

[Create event](create-event)

[List events](list-event)

[Upload comment](upload-comment)

[Change event status](change-event-status)

