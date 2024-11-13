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
* /comment (POST) 
Web – contains all files related to the front-end of the application (html/javascript)
	Navigation:
	src\assets\images – contains images that the site will reference for different fields
src\components – contains the header and footer html files (header and footer overlay all other html files)
src\css – contains CSS file for all webpages, css files determine the layout/structure of the html files
src\js – contains all javascript files for the webpages, javascript handles the behaviors for the webpages, and the calling of developer defined API’s.
src\pages - contains the html files for the application, determines what is contained within each webpage
Tools – contains files used to tracking api usage


# Resources used:
- [spring initializr](https://start.spring.io)

