# MANGO REST API

### Ресурсы

Адресация ресурсов: `/resources/{resourceId}/subresources/{subresourceId}`   
Префикс: `/api/v1`   
URL: `http://localhost:9000/api/v1/talents?offset=0&limit=20;`   
HTTP методы: `GET, POST, PUT, DELETE`   
Формат: `application/json; application/json;charset=utf-8`   

### Status codes   
200 – OK – Everything is working   
201 – OK – New resource has been created   
204 – OK – The resource was successfully deleted   
304 – Not Modified – The client can use cached data    
400 – Bad Request – The request was invalid or cannot be served. The exact error should be explained in the error payload.     E.g. „The JSON is not valid“
401 – Unauthorized – The request requires an user authentication    
403 – Forbidden – The server understood the request, but is refusing it or the access is not allowed.   
404 – Not found – There is no resource behind the URI.   
422 – Unprocessable Entity – Should be used if the server cannot process the entity, e.g. if an image cannot be formatted or mandatory fields are missing in the payload.   
500 – Internal Server Error – API developers should avoid this error. If an error occurs in the global catch blog, the stack trace should be logged and not returned as response.
   
Use error payloads
All exceptions should be mapped in an error payload. Here is an example how a JSON payload should look like.
{
  "errors": [
   {
    "userMessage": "Sorry, the requested resource does not exist",
    "internalMessage": "No talent found in the database",
    "code": 34,
    "more info": "http://dev.mwaysolutions.com/blog/api/v1/errors/12345"
   }
  ]
}`


### Rules   
Используйте существительные, но без глаголов
Метод GET и параметры запроса не должны изменять состояние
Используйте существительные во множественном числе
Используйте подресурсы для отношений
Используйте заголовки HTTP для форматов сериализации
Используйте HATEOAS
Обеспечить фильтрацию, сортировку, выбор полей и разбиение на страницы для коллекций
Версия вашего API
Обрабатывать ошибки с помощью HTTP-кодов состояния
Разрешить переопределение метода HTTP

## Таланты    
End point:   /talents
Ресурс содержит информацию об аккаунте таланта
GET /talents
Вернуть коллекцию талантов
Код статуса: 200
params:
page - страница с талантами (начиная с единицы)
limit - количество объектов в коллекции
GET /talents/{talentId}
Вернуть таланта по его идентификатору
Код статуса: 200

GET /talents/{talentId}/profile
Вернуть профиль таланта по его идентификатору таланта.
Код статуса: 200

POST /talents
Создать нового таланта
Код статуса: 201

PUT /talents/{talentId}
Обновить информацию о таланте
Код статуса: 200

DELETE /talents/{talentId}
Удалить таланта
Код статуса: 204

End point:   /me
Специальная конечная точка, действует как псевдоним для текущего авторизованного таланта, т.е. ассоциированного с bearer token.   

Исключение из правила: профиль таланта существует в одном единственном экземпляре, поэтому имеет название ресурса с именем существительным в единичном числе.

GET /me
Вернуть информацию о своем аккаунте.
Код статуса: 200

PUT /me
Обновить информацию о себе.
Код статуса: 200

DELETE /me
Удалить свой аккаунт.
Код статуса: 204

GET /me/profile
Вернуть свой профиль.
Код статуса: 200



PUT /me/profile
Обновить информацию в  своем профиле.
Код статуса: 200


Job Resource
Search for jobs

 GET   /api/v1/jobs

A client may request for Job resources by performing a GET and providing a filter query parameter, as described in the Searching section. Pagination parameters may also be provided. Query filter may provide search ability by few criteria, such as job role, city, industry, location.
The response is formatted as a list response containing zero or more Job resources in the content field. If the request was valid, then the response will always use a 200 status code, even if no matching resources are found.
Code status: 200 OK


Employer
Get a list of all employers
 GET   /api/v1/employers

A client may request for Employer resources by performing a GET and providing a filter query parameter, as described in the Searching section. Pagination parameters may also be provided.
The response is formatted as a list response containing zero or more Employer resources in the content field. If the request was valid, then the response will always use a 200 status code, even if no matching resources are found.
Code status: 200 OK
Retrieve a specific employer
 GET   /api/v1/employers/{id}

A resource may be retrieved using HTTP GET.

Code status: 200 OK    

Create a brand-new employer
 POST    /api/v1/employers
A new employer resource is created using the HTTP POST method, providing a complete representation of the resource in the request body. If the request is successful, the Mango Server will return a response with a status code of 201, with the resource’s canonical URI as the value of the Location header.
Code status: 201 CREATED
Replace all attributes of a specific employer
 PUT    /api/v1/employers/{id}

The HTTP PUT method can be used to do a full replace of an existing resource. Typically, you would first GET the resource, make any desired changes, then PUT the changed resource to the same URI.
Code status: 200 OK
Delete a specific employer
 DELETE   /api/v1/employers/{id}

A resource is deleted using the HTTP DELETE method. An empty response with the 204 status code is returned upon success.

NOTE: Deleting an employer account will delete all associated subresources (jobs, favorites, interviews)

Code status: 204 NO CONTENT






Employer Subresources (Jobs)
Search for a employer’s open jobs
 GET   /api/v1/employers/{id}/jobs

A client may request for Job subresources by performing a GET.
The response is formatted as a list response containing zero or more Job subresources in the content field. If the request was valid, then the response will always use a 200 status code, even if no matching resources are found.
Code status: 200 OK

Retrieve a specific employer’s job
 GET   /api/v1/employers/{id}/jobs/{id}

A Job subresource may be retrieved using HTTP GET by provided [employer id] and [job id].

Code status: 200 OK    

Create a job
 POST    /api/v1/employers/{id}/jobs
A new employer’s job subresource is created using the HTTP POST method, providing a complete representation of the resource in the request body. If the request is successful, the Mango Server will return a response with a status code of 201, with the resource’s canonical URI as the value of the Location header. The newly created job will be associated with employer resource and company resource.
Code status: 201 CREATED
Replace all attributes of a specified job for a specific employer
 PUT    /api/v1/employers/{id}/jobs/{id}

The HTTP PUT method can be used to do a full replace of an existing subresource. Typically, you would first GET the subresource, make any desired changes, then PUT the changed resource to the same URI.
Code status: 200 OK




Delete a specific employer’s job
 DELETE   /api/v1/employers/{id}/jobs/{id}

A subresource is deleted using the HTTP DELETE method with provided [employer id] and [job id]. An empty response with the 204 status code is returned upon success.

NOTE: Deleting a job will delete any matched talents associated with given job, but not talent resource itself.

Code status: 204 NO CONTENT


Employer Subresources (Bookmarked talents)
Add a matched talent to bookmarks for an employer 
 PUT    /api/v1/employers/{id}/bookmarked/{talentId}?set=[true|false]

The HTTP PUT method can be used to set a talent for proper association in employer. Note that the method is idempotent, etc. must return the same response for every the same request. Use the flag parameter with the value true to set association, and value false to delete the relationship. For this reason,
HTTP DELETE method is not used to delete the relationship, since this method implies that the resource has been deleted, therefore the PUT method is used here
 to update relationship between two resources.
NOTE: The endpoint with PUT method must be idempotent!!!
Code status: 200 OK


Employer Subresources (Matched talents)
Show matched talents to specific job for an employer 
 GET    /api/v1/employers/{id}/jobs/{id}/matched

The HTTP GET method can be used to get all the matched talents for this open position published by the employer. 
NOTE: The endpoint may be changed in future version.
Code status: 200 OK



Common resources
Get all available job roles 
 GET    Full URI: https://mangostart.com/api/v1/job-roles
The HTTP GET method can be used to get all full descriptable list of job roles.
Code status: 200 OK
Collection: List
Model: JobRole(id:int, name:string, imageUrl:string)

Properties
name
type
description
id
int
Unique integer id
name
string
Contains the name of the role, such as for example "Software Engineering", "Design" etc.
imageUrl (Optional)
string
URL to a JPEG image









Example
$ curl 'https://mangostart.com/api/v1/job-roles'

{
  "roles": [
    {
      "id": 1,
      "name": "Software Engineering",
      "imageUrl": "https://i1.sndcdn.com/art-1i-large.jpg?5e64f12"
    },
    {
      "id": 2,
      "name": "Engineering Management",
      "imageUrl": "https://i1.sndcdn.com/art-2y-large.jpg?9a1ashj"
    },
    ...
  ]
}

Get all available locations 
 GET    Full URL: https://mangostart.com/api/v1/locations
The GET method can be used to get all available locations.
Code status: 200 OK
Collection: List
Model: LocationResponse(id:int, city:string, country:string, isoCode:enumeration)
Search: Query ?q={“country” :”China”}
Which is the same as asking the database: fetch all locations in country CHINA

Properties
name
type
description
id
int
Unique integer id
city
string
City name (“London”) like so
country
string
Country, State or Province name (“Germany”)
isoCode (Optional)
enum
ISO code of country ex. (“UA”) for Ukraine
https://en.wikipedia.org/wiki/List_of_ISO_3166_country_codes




Example
$ curl 'https://mangostart.com/api/v1/locations'

{
  "locations": [
    {
      "id": 1,
      "city": "London",
      "country": "United Kingdom",
	"isoCode": "UK"
    },
    {
      "id": 2,
      "city": "Paris",
      "country": "France",
	"isoCode": "FR"
    },
    ...
  ]
}

Talent sub-resources
Get talent’s chat of questions and answers
 GET    URI: /api/v1/talents/{id}/chat
The GET method can be used to get anonymous question and answer inbox in talent profile.
Code status: 200 OK
Collection: List
Model: Dialog(question:Message, answer:Message)

Properties
name
type
description
question
Message
Question from Employer
answer
Message
Answer on question

Model: Message(id:int, text:String, createdDate: DateTime)
Properties
name
type
description
id
int
Message id
text
string
Body of the message
createdDate
DateTime
Date and time when message was created, representation as string in ISO-8601 format. For example, the date 30 Dec 2001 9:30:00AM UTC is formatted as 2001-12-30T09:30:00Z

Example
$ curl 'https://mangostart.com/api/v1/talents/46/chat'

{
  "chat": [
    {
      "question": {
	  "id": 1,
  "text": "Hello, How are your portfolio?",
  "createdDate": "2019-09-27T09:23:56Z" 
},
      "answer": {
	  "id": 4,
  "text": "Good, I’ve send it on your email.",
  "createdDate": "2019-09-28T11:45:07Z"
}
    },
    {
      "question": {
	  "id": 7,
  "text": "Where are you in the job search?",
  "createdDate": "2019-10-02T20:12:37Z" 
},
      "answer": {
	  "id": 12,
  "text": "I’m currently interviewing.",
  "createdDate": "2019-10-02T20:16:19Z"
}

    },
    ...
  ]
}


Create an question in the chat
 POST    URI: /api/v1/talents/{id}/chat/questions
The POST method can be used to create anonymous question inbox in talent profile.
Code status: 201 CREATED
Model: Question(text:string)

Properties
name
type
description
text
string
Body of the question

Example
$ curl 'https://mangostart.com/api/v1/talents/46/chat/questions'

{
  "text": "How long would it take you to move to another company?"
}
Create an answer in the chat
 POST    URI: /api/v1/talents/{id}/chat/answers
The POST method can be used to create an answer on the question inbox in talent profile.
Code status: 201 CREATED
Model: Answer(text:string, questionId:int)

Properties
name
type
description
text
string
Body of the answer
questionId
int
Question id to which answer is binded

Example
$ curl 'https://mangostart.com/api/v1/talents/46/chat/answers'

{
  "text": "Lastly, it took me a two weeks.",
  "questionId": 78
}

Employer sub-resources
Interview request for a talent
 POST    URI: /api/v1/employers/{id}/interview-requests
A new interview resource can be created using the HTTP POST method, providing a complete representation of the resource in the request body. If the request is successful, the Mango Server will return a response with a status code of 201, with the resource’s canonical URI as the value of the Location header.
Code status: 201 CREATED
Model: InterviewRequest(talentId:int, position:string, baseSalary:double, format:enum, message:string)

Properties
name
type
description
talentId
int
Talent id
position
string
Position name ex. (“Senior Backend Developer”)
baseSalary
double
Annual salary set for the selected position
format
enum
Interview format can be one of [“Office”, “Videocall”, “Phone”]
message
string
Personal message addressed to the interviewer

Response for interview request for a talent
 PUT    URI: /api/v1/employers/{id}/interview-requests/{id}

The HTTP PUT method can be used to do a full replace of an existing subresource. Typically, you would first GET the subresource, make any desired changes, then PUT the changed resource to the same URI.
Code status: 200 OK
Model: InterviewResponse(accepted:bool, message:string)
Options:
accepted = true (Talent confirms interview request)
accepted = false (Talent rejected interview request)



Properties
name
type
description
accepted
bool
Set response flag
message
string
Personal message attached to the response

