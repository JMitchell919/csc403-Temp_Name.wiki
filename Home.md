Welcome to the csc403-Temp_Name wiki!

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
The database of choice is MySQL 8.0.38 or newer. Create an instance, note the username and password, and run initialization.sql in `/database` to initialize the database and tables.

## Configuration.
Configuration project-wide is handled through a .env file in the main directory. Configure the variables for the hosted locations for the website, api, and database. Default values should work without changes.
