# URLs
* __/api/{VERSION}/__ - base url
Further all links should be used with BASE URL.
## Authentication
* __/auth/__
    * __GET__ - Get all users.
    * __POST__ - Create user.
* __/auth/login/__ post- login user
* __/auth/logout/__ post - logout user
## School
* __/school/__ get - get all schools
* __/school/<int>__
    * __GET__ - get info school by ID
    * __PUT__ - update school by ID
    * **DELETE** - delete school by id
* __/school/<int>/team/__ get - get all teachers in school
* __/bind/__ post - binding school and teacher

## Class
* __/school/<int>/class/__
    * **GET** - get all classes in school
    * **POST** - create class in school
* **/school/<int>/class/<int>/**
    * **GET ** - get info class
    * **PUT ** - update class
    * **DELETE** - delete class
* **/school/<int>/class/<int>/send/** post - send message all students.
## Invites
* **/invite/send/** post - send invite
* **/invite/list/** get - get all invites sent by me
* **/invite/answer/**
    * **POST**  - answer by invite
    * **GET**  - get answers sent by me

