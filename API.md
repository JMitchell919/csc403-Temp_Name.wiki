# Overview
Because our backend database is in java and our frontend website is in javascript, translation is needed. Our solution is to use an API. There are many ways to build an API but we chose to use [Spring Boot](https://spring.io/projects/spring-boot)'s framework to help with this process. 

# Under The Hood
Spring Boot uses a format for certain files to carry out API operations. Files are split into 3 types:
- Controllers:  
Responsible for creating the endpoint and executing the appropriate method. Preceded by `@RestController`.
- Services:  
Creates the method that the controller uses. Responsible for manipulating the objects and handling logic. Preceded by `@Service`.
- Objects
The class for the object which are manipulated by the services. Standard java objects.

There are two methods used when communicating with the website.
- GET:  
Website gets data from database. Preceded by `@GetMapping` in controller.
- POST:  
Website posts data to database. Preceded by `@PostMapping` in controller.

## Endpoints
Endpoints are the locations where the API can be accessed. Depending on the location, the API responds differently. Below are the current (and future?) endpoints and what they do.
### Old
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


### new
- feed (GET)



There are plans to better design the endpoints, either separating functionality or including requestParams


# Resources used:
- [spring initializr](https://start.spring.io)









- Post object
```json
{
    "id": "int",
    "username": "String",
    "profilePic": "String",
    "location": "String",
    "latitude": "Double",
    "longitude": "Double",
    "date": Timestamp,
    "text": "String",
    "postPics": [
        "String"
    ],
    "likeCount": "number",
    "dislikeCount": "number",
    "commentCount": "number"
}
```


- /feed (GET)  
  Get a feed depending on the given algorithm.  
  - Expects:  
    `algorithm`  
    - `popular`
    - `hot`
    - `near`
    - `recent`

    `userLat` (optional)
    - any `Double`

    `userLon` (optional)
    - any `Double`

    Example: `/feed?algorithm=near&userLat=30&userLon=-90`  
  - Returns:  
`List<Post>`

- /post (GET)
  Get a post given the post's id.
  - Expects:  
    `id`
    - any `int`

    Example: `/post?id=42`
  - Returns:  
    `Post`

- /interaction (POST)  
  Like or dislike a post.
  - Expects:  
    `userId`
    - any `int`

    `postId`
    - any `int`

    `method`
    - `add`
    - `remove`

    `type`
    - `like`
    - `dislike`

    Example: uh
  - Returns:  
    idk
    

- /upload (POST)  
  Upload a post.  
  - Expects:  
    `username`
    - any `String`

    `location`
    - any `String`

    `latitude`
    - any `Double`

    `longitude`
    - any `Double`

    `text`
    - any `String`

    `files` (optional)
    - any MultipartFile[]