## Requests & Responses Examples

### API Resources

  - [POST /createUser](#post-createuser)
  - [POST /loguin](#post-loguin)
  - [POST /createProduct](#post-createProduct)
  - [GET  /getProduct/[id]](#get-getProduct)
  
  
### POST /createUser
* There are 2 kinds of user:
  * Admin = 1
  * Registered = 2
  
Example: http://example.com/api/v1/createUser

Request body:

	{
	   "user" : "username",
	   "password" : "mypass",
	   "repeat" : "mypass",
	   "kind" : "1"
	}
  
 Good response: <br />
 
	{
	   "success": "User created successfully"
	}
  
> Code: `201 Created` <br />

### POST /loguin
Right response returns a token for authorization headers. The token was configured to expire in 30 minutes. <br/>
Example: http://example.com/api/v1/loguin


Request body:

	{
	   "user" : "username",
	   "password" : "mypass"
	}

Good response: <br />
 
	{
	    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VySWQiOjEsImV4cCI6MTUzNzAyODkwNH0.ttyFoOfY4MCQqcLsUjf-hkATulGXp81lJ4sXGZvCuQg"
	}
  
> Code: `202 Accepted` <br />

### POST /createProduct
Example: http://example.com/api/v1/createProduct

Request body:

	{
	   "name" : "iPhone X",
	   "npc" : "123456",
	   "stock" : "10",
	   "price" : "19900"
	}
> Authorization header: [token]
  
 Good response: <br />
 
	{
	   "success": "A new product has been created!"
	}
  
> Code: `201 Created` <br />

### GET  /getProduct/[id]
  
Example: http://example.com/api/v1/getProduct/[id]

  
 Good response: <br />
 
	{
	   "Name": "iPhone X",
	    "Price": "19900",
	    "NPC": "123456",
	    "last_update": "2018-09-15 17:21:12.907826+00:00",
	    "likes": 0,
	    "id": 1,
	    "Stock": "10"
	}
  
> Code: `200 OK` <br />