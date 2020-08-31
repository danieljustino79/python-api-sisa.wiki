# Server Requirements

This document describes the back-end technology and requirements used on the project CAPTO, version 1.0.

### Fundamentals
* [HTTP Status on responses][fundamentals-01]
* [Immutable PostgreSQL tables][fundamentals-02]
* [User session][fundamentals-03]


### API Routes

| Method | Route                                         |
| ------ | --------------------------------------------- |
| POST   | [/api/v1/signin][routes-01]                   |
| GET    | [/api/v1/signout][routes-02]                  |
| POST   | [/api/v1/signup][routes-03]                   |
| POST   | [/api/v1/forgot-password][routes-04]          |
| POST   | [/api/v1/update-password/{hash}][routes-05]   |
| POST   | [/api/v1/publication][routes-06]


### Attachments
* [001 - An Enum called OperationStatus][attachment-01]


[fundamentals-01]: ServerRequirements_Fundamentals_HTTP_Status_on_responses

[routes-01]: ServerRequirements_Routes_POST_api_v1_signin
[routes-02]: ServerRequirements_Routes_GET_api_v1_signout
[routes-03]: ServerRequirements_Routes_POST_api_v1_signup
[routes-04]: ServerRequirements_Routes_POST_api_v1_forgot-password
[routes-05]: ServerRequirements_Routes_POST_api_v1_update-password_hash
[routes-06]: ServerRequirements_Routes_GET_api_v1_publication
