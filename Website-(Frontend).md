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

# Under the hood.
The site is constructed from three different files types: .html, .css, and .js.
### .html
- Hypertext Markup Language. html is what makes up the structure of the website. Elements are created and structured here.
### .css
- Cascading Style Sheets. css makes the elements created in html look good. Elements are positioned, colored and styled 
here.
### .js
- Javascript. js is what does the logic behind the website's functions. It's responsible for multiple things from getting text from inputs, keeping track of log in status, to serving the posts on the home page.

The file structure for the website is located within the src directory. In it is the .html for each page along with a css and js directory for holding the styles and scripts that each page needs. Each page's styles and scripts are named the same. Ex: index.html's styles are in css/index.css and its scripts are in js/index.js.

Because the pages share some similar elements (such as the header and footer), they require similar code. Instead of duplicating this across each instance these elements are needed, these elements are stored in separate .html and .css files which can be used (and overwritten if needed) in any page they are needed. This cuts down on project size and allows for a single change to these files for it to take effect anywhere where this method is used.

The only .html file used in this way is footer.html. The header would be another good candidate to use this method but since the header changes from page to page, it is more complex and not as needed. However, the styles used throughout the site for the header (and footer) are consistent, a styles.css is used.

# Design
Each page is in three parts; the header, the main, and the footer, all of which are contained in a wrapper that make up the body of the html.
```html
<body>
    <div class="wrapper">
        <header>
            ...
        </header>
        <main>
            ...
        </main>
        <footer>
            ...
        </footer>
    </div>
</body>
```
This is so that the body (and html) element takes up 100% of the content within it, the wrapper element is always at least 1 screen height in height, and the main element will vertically stretch to make that possible. 
```css
html, body {
    height: 100%;
}

.wrapper {
    min-height: 100vh;
}

main {
    flex: 1;
}
```