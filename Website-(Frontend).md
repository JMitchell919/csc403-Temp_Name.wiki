# Overview
The front end of choice is a website so that the application can be used on any smartphone, laptop, or desktop that can access the internet. I (Caleb) decided against using Node.js to avoid potentially confusing my teammates even though the environment that comes with it would be much more convenient for server hosting and development. 

On the topic of server hosting, the current (and foreseeable) versions of this project will only work on a local network, otherwise publicly hosting both the website and the backend would be a necessity to access them from anywhere, which is something we cannot do at the moment.

The website currently consists of 4 pages:
- Home (index)
  - The landing page and where the user's feed we be served. The user also has access buttons in the header to register, log in, log out, and create a post.
- Register (register)
  - Currently not functional as of writing, the user can enter their username, password, and phone number to create an account.
- Log in (login)
  - Currently not functional as of writing, the user can enter their username and password to log into their account. Users will be alerted upon entering invalid credentials. The default account for testing has the credentials 'user' and 'password' for the respective username and password.
- Post (post)
  - Create a post containing text and optional pictures (not yet supported). This will be sent to the database along with other information (user info, location) and will be available to be seen in other users' feed. 