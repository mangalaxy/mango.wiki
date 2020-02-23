# Basic definition

The following are tables for defining object schemes.
 
Some notes: 

int64 - Long (Java)     
string - String (Java)

### Talent

| Property | Type      | Description                 | Required |
|----------|-----------|-----------------------------|----------|
| id       | int64     | Unique identifier of talent | true     |
| fullName | string    | Talent full name            | true     |
| email    | string    | Registered talent email     | true     |
| location | Location  | Selected location           | true     |

- Representation (JSON)

```json
{
   "id": 3256,   
   "fullName": "Arthur van Hoff", 
   "email": "arthur12.vhoff@gmail.com",  
   "location": {
      "id": 5,  
      "city": "Hamburg",  
      "country": "Germany"  
   }   
}
```

### Talent Profile

| Property             | Type     | Description                               | Required |
|----------------------|----------|-------------------------------------------|----------|
| id                   | int64    | Profile id (same as talent)               | true     |
| talent               | Talent   | Talent reference                          |          |
| photoURL             | string   | Talent profile photo                      |          |
| jobRole              | string   | Selected job role                         | true     |
| jobTitle             | string   | Talent job title                          | true     |
| status               | string   | Working status                            | true     |
| phone                | format   | Talent's phone                            |          |
| employmentType       | string   | Type of employment                        | true     |
| prefferedLocation    | Location | Work prefference location                 |          |
| salary               | double   | Preffered annual salary                   |          |
| links                | Links    | Social links                              |          |
| expectations         | array    | Talent expectations                       |          |
| experience           | array    | Work experience (at least once)           | true     | 
| education            | array    | Full education history (at least once)    | true     |
| specialitiesLadder   | array    | Specialities experience ladder            | true     |
| techstack            | array    | Set of selected skills                    | true     |
| languages            | Language | Set of languages                          |          |
| licences             | array    | Talents's licences                        |          |
| certificates         | array    | Talents's certificates                    |          |
| generalInfo          | string   | General information                       |          |
| objective            | string   | Objective why talent looking for job      |          |

- Representation (JSON)

```json
{
   "id": 3256,
   "talent": {
      "id": 3256,   
      "fullName": "Arthur van Hoff", 
      "email": "arthur12.vhoff@gmail.com",  
      "location": {
         "id": 5,  
         "city": "Hamburg",  
         "country": "Germany"  
      }   
   },
   "photoURL": "https://randomuser.me/api/portraits/men/32.jpg",
   "jobRole": "Software Engineering",
   "jobTitle": "Senior Python Developer",
   "status": "Open for new job offers",
   "phone": "+49 30 462988844",
   "employmentType": "Full-time",
   "prefferedLocation": {
      "id": 7,
      "city": "Berlin",
      "country": "Germany"
   },
   "salary": 150 000.00,
   "links": {
      "portfolio": "www.example.portfolio.org",
      "blog": "www.example.org/blog",
      "personal": "www.personal.info",
      "linkedIn": "www.linkedin.org/arthur-van-hoff"
   },
   "expectations": ["Start-up company","Outsourcing company","Product company"],
   "experience": [
      {
         "company": "Spikework",
         "position": "Senior Python Engineer",
         "startDate": 2017-03-01,
         "endDate": 2019-07-01,
         "description": "I've developed a backend part of our commercial product."
      }
   ],
   "educations": [
      {
         "institution": "Univeritat der Kunste Berlin",
         "specialization": "Art Director",
         "degree": "Associate",
         "startDate": 2016-03-01,
         "endDate": 2017-07-01
      }
   ]
}
```