# Overview
The frontend of choice is a website so that the application can be used on any smartphone, laptop, or desktop that can access the internet. Hosting is 'currently' done through Node.js (see the [Hosting Website](https://github.com/JMitchell919/csc403-Temp_Name/wiki#hosting-website) page). Our current deployment is only on a local network, but given the size of our campus's network, this isn't a problem for development. Publicly hosting the site to be available for anyone on the internet 'should' be possible, but we cannot test this since none of us can publicly host.

The website currently consists of 7 pages:
- Home
  - The landing page and where the user's feed we be served. The user also has access buttons in the header to register, log in, log out, and create a post.
- Register (register)
  - Currently not functional as of writing, the user can enter their username, password, and phone number to create an account.
- Log in
  - Currently not functional as of writing, the user can enter their username and password to log into their account. Users will be alerted upon entering invalid credentials. The default account for testing has the credentials 'user' and 'password' for the respective username and password.
- Logout
  - This page only exists to make sure the user has logged out. It redirects the user back to the home page after 3 seconds.
- Post
  - Create a post containing text and optional pictures (not yet supported). This will be sent to the database along with other information (user info, location) and will be available to be seen in other users' feed. 
- Profile (wip)
  - ...
- Settings (wip)
  - ...

# Under the hood
The site is constructed from three different files types: .html, .css, and .js.
### .html
- Hypertext Markup Language. html is what makes up the structure of the website. Elements are created and structured here. 
### .css
- Cascading Style Sheets. css makes the elements created in html look good. Elements are positioned, colored and styled 
here.
### .js
- Javascript. js is what does the logic behind the website's functions. It's responsible for multiple things from getting text from inputs, keeping track of log in status, to serving the posts on the home page.

The files required for the website are located within the `/web` directory. The source files are in the `/src` directory, which contains the pages, css, and js directories for holding the respective pages, styles and scripts that each page needs. Each page's styles and scripts are named the same. Ex: index.html's styles are in `/css/index.css` and its scripts are in `/js/index.js`.
```
/web
├── server.js                     # Main server file
├── package.json                  # Package configuration
├── /node_modules                 # Installed Node.js packages
|   └── ...
│
└── /src                          # Source files
    ├── /pages                    # HTML pages
    │   ├── index.html
    │   └── ...
    │
    ├── /css                      # Stylesheets
    │   ├── styles.css
    │   ├── index.css
    │   └── ...
    │
    ├── /js                       # JavaScript files
    │   ├── index.js 
    │   └── ...
    │
    ├── /components               # Reusable UI components (header, footer)
    │   ├── header.html
    │   ├── footer.html
    │   └── ...
    │
    └── /assets                   # Static assets like images, fonts, and icons
        ├── /images
        ├── /fonts
        └── /icons
```

## .html design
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
This is so that the body element takes up 100% of the content within it, the wrapper element is always at least 1 screen height in height, and the main element will vertically stretch to make that possible. This creates an effect where the header is always at the top and the footer is at the bottom, even in the absence of content in the main since it will stretch to satisfy the minimum screen height of the wrapper.
```css
body {
    height: 100%;
}

.wrapper {
    min-height: 100vh;
}

main {
    flex: 1;
}
```
Because the pages share some similar elements (such as the header and footer), they require similar code. Instead of duplicating this across each instance these elements are needed, these elements are stored in separate files which can be used (and overwritten if needed) in any page they are needed. This cuts down on project size and allows for a single change to these files for it to take effect anywhere where this method is used. The only .html file used in this way is footer.html and can be found in `components/pages`. The header would be another good candidate to use this method but since the header changes from page to page, it is more complex and not as needed.

## .css design
A color palette needs to be decided to tie the different elements together across the different page in order to achieve a premium and satisfying feel. [coolers](https://coolors.co) was used for this purpose. The color palette chosen is the following along with where each color is used:

#2D3142 (Gunmetal)
- Background

#4F5D75 (Payne's gray)
- Header, Sections, Footer

#7E8695 (Slate gray)
- Location outline, Input fields

#FFFFFF (White)
- Text

#EF8354 (Choral)
- Buttons, Footer categories

#FFA680 (Atomic tangerine)
- Hovered buttons, Links

> This palette on coolers can be found [here](https://coolors.co/2d3142-4f5d75-7e8695-ffffff-ef8354-ffa680)

Since this palette and other styles are used throughout the site are consistent, a styles.css is used and shared between the pages, similar to the same method for shared html components. These are equivalently found in `/components/css`. The `:root` selector is used to declare global variables.

```css
:root {
    --bg-color: #2D3142;
    --header-color: #4F5D75;
    --section-color: #7E8695;
    --text-color: #FFFFFF;
    --button-color: #EF8354;
    --highlight-color: #FFA680;
}
```
> The variable names were chosen before their use was finalized.

Some outside resources are used:
- [Brand Mark](https://app.brandmark.io/v3/) for logo.
  - The logo on the right side of the header was generated and edited in Brand Mark, then cleaned up in Photoshop.
- [Font Awsome](https://fontawesome.com) for icons.
  - Like, dislike, comment icons for the buttons under each post. (Found in the template of the `createPost()` function in `index.js`)
- [Transparent Textures](transparenttextures.com) for background.
  - The background that is consistent through out each page. (Found in the `body` element of `styles.css`)

## .js design
Post
    template
    required data


Because the Lochyl is a social media site, users must have the ability to see others' posts and create their own. In order for each post to appear on the home page, a template must be used so that each post's data can be inserted into the template to form a valid html element to be displayed on the home page.

This process is done in `index.js`, specifically in the `createPost(postData)` function. It creates a new div element, `postDiv`, and assigns it a 'post' class. It also attaches a 'data-post-id' attribute that stores the post's id. 
```javascript
const postDiv = document.createElement('div');
postDiv.classList.add('post');
postDiv.setAttribute('data-post-id', postData.id);
```
Immediately after, `postDiv`'s inner html is set to the following html template and is filled out with `postData`'s properties using template literals. 

`createPost(postData)` requires that `postData` be an object with the following schema:
```json
{
    "id": "integer",
    "username": "string",
    "profilePic": "string",  // URL
    "location": "string",
    "date": "string",  // Typically in YYYY-MM-DD format
    "text": "string",
    "postPics": [
        "string"  // Array of strings (URLs)
    ],
    "likeCount": "number",
    "dislikeCount": "number",
    "commentCount": "number"
}
```


Login
    default

Register