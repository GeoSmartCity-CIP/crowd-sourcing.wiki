# Crowd-Sourcing Service

Crowd-sourcing service enables 

**Work done**<br/>
Basic services implemented

**Work remaining**<br/>
Implement user management services, such as change password, ... Include request validation based on json-schema.

**Current issues**<br/>
No issues


## Details

### Status Code
The services respond with standard HTTP/1.1 response codes. For example, 200 OK is reported if everything is fine. 4XX status codes are returned when an error occures, for example 417 Expectation Failed. In case of a problem message body contains problem description. 

### Settings
Different pilots require slightly different behaviour of tha service. For example, some pilots require user authentication while others do not. Table `property` contains predefined properties which may change how the service behave. Particular values and their meaning is described in the next sections.

#### Login Required
Different pilots require different approach to user authentication and authorization. While some pilots allow annonymous users, other require authentication. Value `login-required` stored in table `property` decides if authentication is required. Note that default value is `false`, i.e. if the property isn't provided the authentiacation isn't required.


The list of available services:<br/>
[List configuration](list-configuration)

[User Registration](user-registration)

[Create event](create-event)

[List events](list-event)

[Upload comment](upload-comment)

[Change event status](change-event-status)

