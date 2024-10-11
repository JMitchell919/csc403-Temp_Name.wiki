# Overview
Because our backend database is in java and our frontend website is in javascript, translation is needed. Our solution is to use an API. There are many ways to build an API but we chose to use [Spring Boot](https://spring.io/projects/spring-boot)'s framework to help with this process. 

# Under The Hood
There are two methods used when communicating with the website.
- GET : Website gets data from database.
- POST : Website posts data to database.

## Endpoints
Endpoints are the locations where the API can be accessed. Depending on the location, the API responds differently. Below are the current (and future?) endpoints and what they do.
- /posts
  - GET
    - Returns all posts in database. This method is used when loading the feed on the front page. (will eventually have requestParam to determine algorithm that determines a set length of chosen posts depending on the algorithm). Returns a list of post objects with the following attributes:
        ```json
        {
            "id": "integer",
            "username": "string",
            "profilePic": "string",
            "location": "string",
            "date": "string",
            "text": "string",
            "postPics": [
                "string"
            ],
            "likeCount": "number",
            "dislikeCount": "number",
            "commentCount": "number"
        }
        ```
  - POST
    - Submit a post to the database. This method is used when a user creates a post. Expects an object that contains the following attributes: 
        ```json
        {
            "username": "string",
            "location": "string",
            "date": "string",
            "text": "string",
            "postPics": [
                "string"
            ]
        }
        ```
- /login (WIP)
  - GET
    - Passes credentials as requestParams, responds with a success or fail depending on authorization
- /register (WIP)
  - GET
    - Passes credentials as requestParams, responds with a success or fail depending on authorization

There are plans to better design the endpoints, either separating functionality or including requestParams


# Resources used:
- [spring initializr](https://start.spring.io)