## Hello
Hello dear candidate,

We hope you are doing well; as you know we selected you as a candidate for first step of technical evaluation process, so please read this
document carefully and complete the steps required for this process.

## Evaluation Objectives
We designed this process to evaluate your technical skills and also your UI/UX creativity, both are important to us. Please use Angular as your base JS framework but every thing else is up to you!

Please create a public git repository (Github or Gitlab) and push your source code into that repository. This is a really important requirement, because we want to examine your task management, tooling skills, work fellow and finally your mindset.

## The Task
We are going to implement a Ticketing Service for our `support team` and `customers`; your task is to design a simple web page that can be used by a person. This web page only calls three different REST endpoints as follow

 - Ticket creation
 - Responding to open tickets by creating comments on it
 - Tickets filtering

## REST API Documentation
Ticketing Service’s base URL has been sent to your email already, please check your email.

#### Error Handling Mechanism
In any unsuccessful endpoint call (4xx and 5xx http status codes) the response is a JSON content with the form of

```json
{
  "fingerprint": "79d4215f-deba-4f3c-8024-839448bcfaa0",
  "errors": [
    {
      "code": "invalid.json.format",
      "message": "Invalid JSON request body."
    }
  ]
}
```

#### Create Ticket Request
**`POST /v1/tickets`**

###### Request Headers
Content-Type: application/json

###### Request Body
| Field | Type | Note |
| ------------- | ------------- | ------------- |
| issuer | string | The name of a service who is issuing this ticket. For example micro service `ticketing` |
| owner | string | Who is this ticket for? For example customer `customer@example.com` |
| subject | string | The subject of ticket, typed by customer |
| content | string | The ticket content |
| metadata | string | Any extra information for user (Better to be store in JSON format) |
| importanceLevel | string | One of LOW, MEDIUM, HIGH, CRITICAL selected by user|

###### Response
An empty body, with 204 as status code.

###### Possible Status and Error Codes:
400
 - invalid.json.format
 - issuer.is_required
 - owner.is_required
 - subject.is_required
 - content.is_required
 - importanceLevel.not_valid

500
 - unknown

#### Create Comment Request (Conversation between support team member and a customer about a ticket)
**`POST /v1/comments`**

###### Request Headers
Content-Type: application/json

###### Request Body
| Field | Type | Note |
| ------------- | ------------- | ------------- |
| ticketID | integer | The id of ticket that this comment should insert for. |
| owner | string | Who is this comment for? For example our support team member `support1@example.com` |
| content | string | The comment content |
| metadata | string | Any extra information for user (Better to be store in JSON format) |

###### Response
An empty body, with 204 as status code.

###### Possible Status and Error Codes:
400
 - invalid.json.format
 - owner.is_required
 - content.is_required

412
 - ticket.not_exists

500
 - unknown

#### Tickets Filtering
**`GET /v1/tickets`**

###### Query Parameters in URL
| Field | Note |
| ------------- | ------------- |
| owner | Filter by owner |
| importanceLevel | Filter by importance level |
| fromDate | In standard 2020-08-04T11:33:02.000000Z format, however the user in UI selects date and time in Shamsi |
| toDate | In standard 2020-08-04T11:33:02.000000Z format, however the user in UI selects date and time in Shamsi |
| pageNumber | Page number greater than or equal to 1 |
| pageSize | Page size greater than or equal to 1 |

###### Response Body
| Field | Note |
| ------------- | ------------- |
| tickets | An array of Ticket model |
| hasNextPage | true or false |

Ticket Model
| Field | Note |
| ------------- | ------------- |
| ID | The ticket ID |
| issuer ||
| owner ||
| subject ||
| content ||
| metadata ||
| importanceLevel ||
| status | Ignore this field |
| comments |An array of Comment model |
| createdAt ||
| modifiedAt ||

Comment Model
| Field | Note |
| ------------- | ------------- |
| ID | The comment ID |
| ticketID ||
| owner ||
| content ||
| metadata ||
| createdAt ||
| modifiedAt ||

###### Possible Status and Error Codes:
400
 - pageNumber.not_valid
 - pageSize.not_valid

500
 - unknown
