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

There are Three methods used when communicating with the website.
- GET:  
Website gets data from database. Preceded by `@GetMapping` in controller.
- POST:  
Website posts data to database. Preceded by `@PostMapping` in controller.
- REQUESTt:  
Website posts data to database. Preceded by `@RequestMapping` in controller.

## Endpoints
- /post (GET)
  Get a post given the post's id.
  - Expects:  
    `id`
    - any `int`

    Example: `/post?id=42`
  - Returns:  
    `Post`  
    ```json
    {
        "id": "int",
        "username": "String",
        "profilePic": "String",
        "location": "String",
        "latitude": "Double",
        "longitude": "Double",
        "date": "Date",
        "text": "String",
        "postPics": [
            "String"
        ],
        "likeCount": "int",
        "dislikeCount": "int",
        "commentCount": "int"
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
    `Post[]`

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

    Example: `/interaction?userId=42&postId=1337&method=add&type=like`
  - Returns:  
    `HttpStatus`
    

- /upload (POST)  
  Upload a post.  
  - Expects:  
    `FormData`
    ```json
    {
        "username": "String",
        "location": "String",
        "latitude": "Double",
        "longitude": "Double",
        "text": "String",
        "files": "MultipartFile[]"
    }
    ```

  - Returns  
    `HttpStatus`

- /comment (POST)  
  Upload a comment.  
  - Expects:  
    `ComentRequestDTO`
    
  - Expects:  
    `postId`
    - any `int`

    `ParentId`
    - any `int`

    `Username`
    - any `String`

    `Text`
    - any `String`

  - Returns:  
    `HttpStatus`

- /comments (GET)  
  Get a comment.
    
  - Expects:  
    `postId`
    - any `int`

  - Returns:  
    `List of Comments`

- /zone(REQUEST)  
  Upload a comment.  
  - Expects:  
    `ComentRequestDTO`
    
  - Expects:  
    `Latitude`
    - any `double`

    `Longitude`
    - any `double`
  - Returns:  
    `Current Zone`

- /register(POST)  
  Create new User.  
    
  - Expects:  
    `username`
    - any `String`

    `password`
    - any `String`

    `email`
    - any `String`

  - Returns:  
    `HttpStatus`

- /getUset(POST)  
  Get User.  
    
  - Expects:  
    `username`
    - any `String`

    `id`
    - any `int`

  - Returns:  
    `User[]`

# Resources used:
- [spring initializr](https://start.spring.io)

