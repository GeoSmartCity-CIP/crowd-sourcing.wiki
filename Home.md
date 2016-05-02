# Crowd-Sourcing Service

Crowd-sourcing service enables 

**Work done**<br/>
Basic services implemented

cca 80%

**Work remaining**<br/>
Implement user management services, such as change password, ... Include request validation based on json-schema.

**Current issues**<br/>
Clarify if a global authentication and authorization service will be available or pilot specific service of that functionality wil be used for each pilot.


## Details
The service is in fact a set of HTTP (sub)services. Most of the services allow POST method only.

### Status Code
The services respond with standard HTTP/1.1 response codes. For example, 200 OK is reported if everything is fine. 4XX status codes are returned when an error occures, for example 417 Expectation Failed. In case of a problem message body contains problem description. 

### Settings
Different pilots require slightly different behaviour of tha service. For example, some pilots require user authentication while others do not. Table `property` contains predefined properties which may change how the service behave. Particular values and their meaning is described in the next sections.

### Security
As the authetication may be required (depends on configuration) it is stronly recommended to use secure verion of HTTP, HTTPS. 

### Available services

[Authentication](authentication)

[User Registration](user-registration)

[List configuration](list-configuration)

[Create event](create-event)

[List events](list-event)

[Upload comment](upload-comment)

[Change event](change-event)

