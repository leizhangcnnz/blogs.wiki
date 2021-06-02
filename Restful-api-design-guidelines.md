# Resource

## Naming

### Plural

The resource names MUST always use the plural form. If the term doesn't have a suitable plural form, such as "consumption", the singular form should be used. 

- `/api/v1/material-consumption`
- `/api/v1/item-transactions`

If you mix singular and plural forms, your clients will have to deal with odd pluralization (for example, person/people) which is bad for uniformity and accessibility.

### Noun

RESTful APIs SHOULD use nouns for resource names.

If you use verbs for resources, you'll create a bad Remote Procedure Call RPC-style API. You'll end up with way too many operations and it'll make your API much harder to understand, use, or maintain.

Good example

- `/api/v1/material-consumption`

Bad example

- `/api/v1/consume-material`

### Kebab case

Resource names should be written using kebab-case (separate words by hyphens).

Good example:

- `/api/v1/material-consumption`

Bad example:

- `/api/v1/materialConsumption`

Why? To more easily distinguish between the URI path elements and query parameters (which should use camel case)

### Concrete

Resources SHOULD have concrete names.

Besides the importance of clarity, choosing concrete names mean that you map resources to fine-grained concepts and that you limit the abstraction level.

Good example:

- `/api/v1/material-consumption`

Bad example:

- `/api/v1/consumption`

Overly general terms should be avoided or qualified. For example, `rowValues` is preferred to `values`. The following terms should be avoided without qualification:

- elements
- entries
- instances
- items
- objects
- resources
- types
- values

## URI

**Structure**

`URI = scheme "://" authority "/" path [ "? query ] [ "#" fragment ]`

**Example**

`http://avengers.kiwiplan.com/pic/api/v1/material-consumption?orderNumber=13811`

In the above example:

- protocol/scheme: `http://`
- sub-domain: `avengers`
- domain: `kiwiplan.com`
- path: `/pic/v1/material-consumption`
- query string: `?orderNumber=13811`
- query parameters
  - orderNumber: 13811

### Lowercase path

The path should be completely in lowercase

### Camel case query parameters

Query parameters should be camel case

### No trailing forward slash ( / )

### No underscores ( _ )

## Parameters

### Path

To identify a resource, you should use path parameters only if the key identifier should be used

Path parameters should be written in kebab case

Good example

-  `/pic/v1/plants/1`

Bad example

- `/pic/v1/plants?plantCode=1`

### Query

Use for options

Query parameters should be written in camel case

- `/pic/v1/purchase-orders?plantCode=1&sort=-updated` - Retrieve recently updated purchase orders
- `/pic/v1/purchase-orders?plantCode=1&status=complete&sort=-updated` - Retrieve recently completed purchase orders

#### Paging

#### Filtering

Use a unique query parameter for each field that implements filtering. For example, when requesting a list of tickets from the /tickets endpoint, you may want to limit these to only those in the open state. This could be accomplished with a request like GET `/pic/v1/purchase-orders?plantCode=1&status=complete`. Here, status is a query parameter that implements a filter.

#### Sorting

Similar to filtering, a generic parameter sort can be used to describe sorting rules. Accommodate complex sorting requirements by letting the sort parameter take in a list of comma-separated fields, each with a possible unary negative to imply descending sort order. Let's look at some examples:

- `/pic/v1/purchase-orders?plantCode=1&sort=-updated` - Retrieve recently updated purchase orders
- `/pic/v1/purchase-orders?plantCode=1&status=complete&sort=-updated` - Retrieve recently completed purchase orders

### Body

Use for actual contents and for complex search queries (query by example)

### Headers

Use for global values (For example, API keys, cookies, tokens, ...)

## JSON

### Camel case for field names

If you're using JSON (*JavaScript* Object Notation) as your primary representation format, the "right" thing to do is to follow JavaScript naming conventions - and that means camelCase for field names

### Root should be an object

A collection representation is an object with a *data* array property instead of just an array of objects. This is for future API evolution (e.g. pagination, links).

Good example

```json
{
   "data" : [
      {
        "plantCode": "string",
        "orderNumber": "string",
        "machineNumber": 0,
        "jobNumber": 0,
        "stepNumber": 0,
        "itemCode": "string",
        "quantity": 0,
        "totalActualCost": "0.00"
      }
    ]
}

```

Bad example

```json
[
  {
    "plantCode": "string",
    "orderNumber": "string",
    "machineNumber": 0,
    "jobNumber": 0,
    "stepNumber": 0,
    "itemCode": "string",
    "quantity": 0,
    "totalActualCost": "0.00"
  }
]
```

### Float or double fields

Float or double fields should be a string. A dot(.) is the decimal point regardless of Locale
We currently do not have full currency support (which requires quite a bit to get correct) - Money is used in ESP, MicroMoney in PIC .... but for transport via JSON we are going to used decimal representation.

```
{
   "value": "100.00",
    "biggerValue": "10324.500",
    "negativeValue":"-549.00"
}
```
Rules for Kiwiplan decimal:
* The only valid characters are digits 0-1, dot, and minus
* When sending decimals - strip all other characters, and the value can contain only a single decimal point
* Never send dollar signs
* Send as a string not a decimal in JSON (Javascript will do the wrong thing - i.e make it a double which will loose precision)

### Time
- Time should be in UTC confirming to ISO8601
- Naming does not need "UTC", as that is redundant information.
  - e.g. creationTime instead of creationTimeUTC

```
Example:
2012-04-23T18:25:43.511Z
```

### Enumerated fields

- Should be string type, not an integer
- Uppercase letters only
- Snake case

### Error body

A JSON error body should provide a few things for the developer - a human-readable `logMessage` for logging purpose, a unique error `code` (that can be looked up for more details in the docs, and possibly for language translation lookups) and optionally additional `parameters` 

In reality, there may be a single error or multiple errors for the same API request depending on the payload sent through. It will be a pain if the error format is different for one single request so that the same error format below applies to all the error response scenarios.  

- **code** should be UPPERCASE_SNAKE_CASE. Messages to customers *could* be based on this code. Allows the software to process this code and response appropriately. (NOTE: This need not correspond to a key for preferences lookup)
- **parameters** (Optional) provide extra info for the software to process, e.g. for Internationalization and localization purpose if needed, such as replacing a place-holder in the preferences file
- **logMessage** NZ English only, for internal logging. Not for customers.

- **details**(Optional & Rare) is an array of errors and should be provided if the consumer *needs* the information for the business requirements or for diagnosing/debug purposes. Usage of this should be rare. Avoid providing additional information if the consumer does not need it. If you need it for debug purposes, consider including in the logMessage.


In a typical scenario, our software will encounter the first error and return an error response:

```json
{
  "error": {
    "code": "PLANT_NOT_FOUND",
    "parameters": {
      "plantCode": "1"
    },
    "logMessage": "Plant (plantCode=1) not found",
  }
}
```

In a complex scenario where we could have multiple failures, e.g. validation for registration

```json
{
  "error": {
    "code": "VALIDATION_FAILS",
    "logMessage": "Validation fails for your registration",
  }
  "details": [{
    "code": "VALIDATION_FAIL_FIRST_NAME",
    "parameters": {
      "firstName": "1"
    },
    "logMessage": "Invalid first name, no fancy letters allowed",
    "field": "firstName",
  },
  {
    "code": "VALIDATION_FAIL_PASSWORD",
    "logMessage": "Invalid password, at least 7 characters [a-zA-Z0-9!@#$]",
    "field": "password",
  }]
}
```

> The example provided above is just a simple illustration of what the structure of the error looks like for a complex scenario. However, it is unlikely you will include the details in practice for registration, as the consumer (front end) should have dealt with these simple validation. Failure of these simple validation would indicate a programming error. 

> `field` does not refer to the front end field. It refers to the field of the payload. UI implementation should not be tied to the backend logic.

In most cases, there might be no need to return the details with validation errors because the front-end should have done the validation such as length validation before sending the request to the server. However, the front-end sometimes may not be able to do the validation such as plant code validation (e.g. must be a unique plant code, so you need to hit the server's database), so that the error response may include the validation errors.

> Note that password is sensitive, so it is not returned

There might be cases where we want to group similar error code together, e.g. all the errors related to Downtime. In which case we could prefix our error code, e.g. "DOWNTIME_", so they can be easily identified.

# Standards that require further discussions

### Part of URL vs Query Parameter

Consider the following:
```
/app/v1/plant/{plantCode}/do-something
```
vs
```
/app/v1/do-something?plantCode={plantCode}
```

Query string is usually for filtering, sorting, pagination and projection (filtering which fields to return). But, as URI specification (rfc3986) said, it is not forbidden to be used for resource identification: 

> "The query component contains non-hierarchical data that, along with data in the path component (Section 3.3), serves to identify a resource within the scope of the URI's scheme and naming authority (if any).". 

While do-something might be part of plant's hierarchy, but where do you draw the line?
```
/app/v1/plant/{plantCode}/machine/{x}/job/{y}/do-something
```

If the absence of the paramQuery result in a different resource being returned, then it should be a different URL. 

E.g:
Lets's say the response for `pic/v1/item-types` is this:
```
{
  "data": [
    {
      "code": "IN",
      "description": "Inks" //enterprise
    },
    {
      "code": "MI",
      "description": "Manufacturing items"
    }
}
```
The response for `pic/v1/item-types?plantCode=1` is this:
```
{
  "data": [
    {
      "code": "IN",
      "localDescription": "encres" //plant local
    },
    {
      "code": "MI",
      "localDescription": "articles pour fabrication"
    }
}
```
The resource being query is changed. In this case it will be better to have 2 URLs
- Enterprise: `pic/v1/item-types`
- Plant Local: `pic/v1/plant/{plantCode}/item-types`

### Internal vs External API
- Internal API should never be used for External and vice versa.
- Internal API can have grain amount for quantity
  - Naming? foobarGrain?
> Q: How do we differentiate between internal and public API?

### Long vs Integer
- Js implementation of Long is floating point, should we pass as String for grains?

### Naming ambiguity
- order refers to purchase orders or production orders?



# HTTP status codes

## Success (2XX)

### 200 OK 

- Response to a successful GET, PUT, PATCH or DELETE. It can also be used for a POST that doesn't result in creation.

- Use cases:

  - update/retrieve data
  - bulk creation
  - bulk update

  You MUST NOT use 200 OK for everything!

### 201 Created

- Response to a POST that results in a creation. Should be combined with a [Location header](http://www.w3.org/Protocols/rfc2616/rfc2616-sec14.html#sec14.30) pointing to the location of the new resource
- Use cases:
  - create resources (single items)

### 202 Accepted

- Response to a POST, PUT or DELETE that is queued for processing. The body of the response should contain enough information so that the client can poll for the status of the operation.
- Use cases:
  - asynchronous tasks (e.g., report generation)
  - batch processing
  - delete data asynchronously (e.g. purging old data)

### 204 No Content

- Response to a successful request that won't be returning a body (like a DELETE or PUT request)
- Use cases:
  - successful deletion
  - successful update

## Client Error (4xx)

- 400 Bad Request - The request is malformed, such as if the body does not parse
- 401 Unauthorized - When no or invalid authentication details are provided. Also useful to trigger an auth pop up if the API is used from a browser
- 403 Forbidden - When authentication succeeded but authenticated user doesn't have access to the resource
- 404 Not Found - When a non-existent resource is requested
- 405 Method Not Allowed - When an HTTP method is being requested that isn't allowed for the authenticated user
- 410 Gone - Indicates that the resource at this endpoint is no longer available. Useful as a blanket response for old API versions

# API Version

## Basic rules

- The API version MUST be specified in the URI
- The API version MUST always be present
- The API version MUST be specified as 'v'
- NOT use semver or similar versioning schemes (e.g., do NOT use v1.x or v1.x.y) as that would just mean that you create too many versions.

## When to create a new version

- SHOULD NOT create a new API version when you add fields/attributes to existing resources if clients can simply ignore those (i.e., if clients MUST NOT add those in their requests)
- SHOULD NOT create a new API version if you add new resources that clients don't necessarily need to interact with      

- MUST create a new API version if you modify existing resources in a way that will impact clients (e.g., new mandatory field, removal of a field, ...)
- MUST create a new API version if you introduce new resources that clients MUST interact with
- MUST create a new API version if you create new error types
- The behavior of the service has been changed

## Examples

- .../pic/v1
- .../pic/v2