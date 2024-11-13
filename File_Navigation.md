>#  File Structure/Navigation

> The application is split into 3 main File paths: Database, restservice, and web.

> ## database - Contains MySQL database code, and java code used for interaction testing.

> 	### Navigation:
> 		**Accounts** – contains files specifically related to the user table and testing.
> 		**Lily’s code** – contains files used to test encryption of sensitive information
> 		**Posts** - contains files specifically related to the posts table and testing.

> 	Note*: Of the files contained within the database path the most important is initialization.sql, this file contains the setup for all tables used in the application.

> ## restservice – Contains all files related to API setup and execution
> 	### Navigation: 
>      **Mvn\wrapper** – contains files related to Maven, dependency used in hosting the application
>      **Src\main\java\com\example\restservice** – contains classes controllers and services for API calls

> 	Note*: API usage has gone through several implementations, API files found under the depreciated path and no longer in use. The current version of the application will utilize files under the new path.

> ## Web – contains all files related to the front-end of the application (html/javascript)
> 	### Navigation:
> 	   **src\assets\images** – contains images that the site will reference for different fields
>      **src\components** – contains the header and footer html files (header and footer overlay all other html files)
>      **src\css** – contains CSS file for all webpages, css files determine the layout/structure of the html files
>      **src\js** – contains all javascript files for the webpages, javascript handles the behaviors for the webpages, and the calling of developer defined API’s.
>      **src\pages** - contains the html files for the application, determines what is contained within each webpage
>      **tools **– contains files used to tracking api usage


