Welcome to the csc403-Temp_Name wiki!

> info, about the project, developers, responsibilities

# Getting Started.
## Hosting the Website.
Hosting the webserver is done through [Node.js](https://nodejs.org). Once installed, go to the `/web` directory and run these commands:

Install all dependencies (express and dotenv).
```
npm install
```

Launch the server (`http://localhost:3000` by default).
```
node server.js
```

> plans to configure port and database location

## Hosting the API.
Hosting the Spring Boot API is done through [Maven](https://maven.apache.org). You also need [Java](https://www.oracle.com/java/technologies/downloads/) (any JDK distribution) version 21 or newer. Once installed, go to the `/restservice` directory and run these commands:

Build the package (install dependencies and compile).
```
mvn clean install
```

Launch the spring boot application (`http://localhost:8080` by default)
```
mvn spring-boot:run
```


## Hosting Database.
The database can be hosted on a local or remote MySQL server. IP address and login credentials are stored and can be changed in restservice/src/main/java/com/example/restservice/User.java and restservice/src/main/java/com/example/restservice/Post.java
```
// default credentials
private static final String DB_URL = "jdbc:mysql://localhost:3306/lochyl";
private static final String DB_USERNAME = "root";
private static final String DB_PASSWORD = "password";
```
Note that accessing the database requires MySQL's JDBC connector, acquired [here](https://dev.mysql.com/downloads/connector/j/)