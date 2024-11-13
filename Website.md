# Overview
The frontend of choice is a website so that the application can be used on any smartphone, laptop, or desktop that can access the internet. Hosting is 'currently' done through Node.js (see the [Hosting Website](https://github.com/JMitchell919/csc403-Temp_Name/wiki#hosting-website) page). Our current deployment is only on a local network, but given the size of our campus's network, this isn't a problem for development. Publicly hosting the site to be available for anyone on the internet 'should' be possible, but we cannot test this since none of us can publicly host.

The website currently consists of 9 pages:
- Index / Home (`/`)  
  The landing page and where the user's feed we be served. The user also has access buttons in the header to register, log in, log out, and create a post.
- Post view (`/view`)  
  A larger view of the selected post. Access to the same options for a post from the home page but with the ability to create and see comments.
- Register (register)  
  The user can enter their username, password, and email to create an account.
- Log in (`/login`)  
  The user can enter their username and password to log into their account. Users will be alerted upon entering invalid credentials.
- Logout (`/logout`)  
  This page only exists to make sure the user has logged out. It redirects the user back to the home page after 3 seconds.
- Post (`/post`)  
  Create a post containing text and optional pictures (not yet supported). This will be sent to the database along with other information (user info, location) and will be available to be seen in other users' feed. 
- Profile (`/profile`)  
  Displays the user information of the currently logged in profile, as well as the posts that the user has created
- Confirm (`/confirm`)  
  Works in tandem with register, the user can input a code to verify their account.
- Settings (wip)  
  ...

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
A color palette needs to be decided to tie the different elements together across the different page in order to achieve a premium and satisfying feel. [coolers](https://coolors.co) was used for this purpose (discussed later). The color palette chosen is the following along with where each color is used:

- Background  
  #2D3142 (Gunmetal)

- Header, Sections, Footer  
  #4F5D75 (Payne's gray)

- Location outline, Input fields  
  #7E8695 (Slate gray)

- Text  
  #FFFFFF (White)

- Buttons, Footer categories  
  #EF8354 (Choral)

- Hovered buttons, Links  
  #FFA680 (Atomic tangerine)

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
- [coolors](https://coolors.co) for color palette.
  - As mentioned before, the colors that are used throughout the site were selected from a palette generated with coolers. [Here](https://coolors.co/2d3142-4f5d75-7e8695-ffffff-ef8354-ffa680) is the specific palette.
- [Brand Mark](https://app.brandmark.io/v3/) for logo.
  - The logo on the right side of the header was generated and edited in Brand Mark, then cleaned up in Photoshop. [Here](https://app.brandmark.io/v3/#logo_data=%7B%22id%22%3A%22logo-45dde796-695b-4351-9a49-d2269f60c0a0%22%2C%22layout%22%3A1%2C%22title%22%3A%22Lochyl%22%2C%22titleFamily%22%3A%22Brandmark%20Sans%2050%20Spectrum%22%2C%22titleVariant%22%3A%22regular%22%2C%22titleColor%22%3A%5B%7B%22hex%22%3A%22%23ffffff%22%2C%22location%22%3A0%7D%2C%7B%22hex%22%3A%22%23ffa680%22%2C%22location%22%3A0.5%7D%2C%7B%22hex%22%3A%22%23ef8354%22%2C%22location%22%3A1%7D%5D%2C%22titleScale%22%3A%223.5%22%2C%22titleLetterSpace%22%3A%22-0.5%22%2C%22titleLineSpace%22%3A%221.1%22%2C%22titleBoldness%22%3A0%2C%22titleX%22%3A%220%22%2C%22titleY%22%3A0%2C%22titleAlign%22%3A%22center%22%2C%22slogan%22%3A%22%22%2C%22sloganFamily%22%3A%22Karla%22%2C%22sloganVariant%22%3A%22400%22%2C%22sloganColor%22%3A%5B%7B%22hex%22%3A%22%233a5f9c%22%7D%5D%2C%22sloganScale%22%3A1.67%2C%22sloganLetterSpace%22%3A0%2C%22sloganLineSpace%22%3A1.1%2C%22sloganBoldness%22%3A0%2C%22sloganAlign%22%3A%22center%22%2C%22sloganX%22%3A0%2C%22sloganY%22%3A0%2C%22icon%22%3A%7B%22id%22%3A%22247%22%2C%22type%22%3A%22noun%22%2C%22preview%22%3A%22https%3A%2F%2Fapp.brandmark.io%2Fnounpreview%2F247.png%22%7D%2C%22showIcon%22%3Afalse%2C%22iconScale%22%3A1.13%2C%22iconColor%22%3A%5B%7B%22hex%22%3A%22%23ffffff%22%2C%22location%22%3A0%7D%5D%2C%22iconContainer%22%3Anull%2C%22showIconContainer%22%3Afalse%2C%22iconContainerScale%22%3A1%2C%22iconContainerColor%22%3A%5B%7B%22hex%22%3A%22%23dfe7ee%22%7D%5D%2C%22iconSpace%22%3A1%2C%22iconX%22%3A%22-284%22%2C%22iconY%22%3A%22252%22%2C%22nthChar%22%3A0%2C%22container%22%3Anull%2C%22showContainer%22%3Afalse%2C%22containerScale%22%3A1%2C%22containerColor%22%3A%5B%7B%22hex%22%3A%22%23dfe7ee%22%7D%5D%2C%22containerX%22%3A0%2C%22containerY%22%3A0%2C%22backgroundColor%22%3A%5B%7B%22hex%22%3A%22%234f5d75%22%2C%22location%22%3A0%7D%5D%2C%22palette%22%3A%5B%22%23fcfcfc%22%2C%22%233a5f9c%22%2C%22%235e7eae%22%2C%22%23829ec1%22%2C%22%23a6bed4%22%5D%2C%22keywords%22%3A%5B%22circle%22%2C%22globe%20%20%22%2C%22badge%20%22%5D%7D) is the specific configuration.
- [Font Awsome](https://fontawesome.com) for icons.
  - Like, dislike, comment icons for the buttons under each post. (Found in the template of the `createPost()` function in `index.js`)
- [Transparent Textures](transparenttextures.com) for background.
  - The background that is consistent through out each page. (Found in the `body` element of `styles.css`)

## .js design
### Index / Home (`/`)
Because the Lochyl is a social media site, users must have the ability to see others' posts and create their own. In order for each post to appear on the home page, a template must be used so that each post's data can be inserted into the template to form a valid html element to be displayed on the home page.

This process is done in `index.js`, specifically in the `constructPost(postData)` function. It creates a new div element, `postDiv`, and assigns it a 'post' class. It also attaches a 'data-post-id' attribute that stores the post's id. 
```javascript
const postDiv = document.createElement('div');
postDiv.classList.add('post');
postDiv.setAttribute('data-post-id', postData.id);
```
Immediately after, `postDiv`'s inner html is set to the html template and is filled out with `postData`'s properties using template literals. The template is too large to put here but can be found in `index.js`.

`createPost(postData)` requires that `postData` be an object with the following schema:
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
This data is obtaining using the /feed API endpoint in the `constructFeed()` method. The endpoint returns a list of posts, thus `constructPost(postData)` is looped for each post in the list of posts.
```javascript
async function constructFeed() {
    ...
    fetch('${apiDomain}:${apiPort}/feed?algorithm=${feedAlgorithm}')
        .then(response => response.json())
        .then(posts => {
           posts.forEach(post => {
                constructPost(post)
            });
        })
    ...
}
```
Notice that the API request requires a parameter `feedAlgorithm`. This is sent to the API that uses that parameter to derive a score for each post to order by when sending posts back to the client. Higher scores are prioritized. Generalized, the algorithms are:
- popular  
  score = (likes - dislikes) / (current_date - post_date)
- hot
  score = comments / (current_date - post_date)
- near
  score = 1 / sqrt((current_latitude - post_latitude)^2 + (current_longitude - post_longitude)^2)
- recent
  score = 1 / (current_date - post_date)

### Post view (`/view`)
The view page constructs a single post in a very similar way to the index page. In addition, it also features a comment section capable of submitting a comment and seeing others' comments.

### Register (`/register`) 
User accounts can be created through registration.
registration consists of 2 parts: First the getUser api willl query the database to see if the username already exists within the system. If it does not, the username, password, and email will be passed into the /register api with will return an HTTPStatus response upon success or failure.

### Login in (`/login`) 
User accounts can be accessed through logging in.
When logging in the /getUser api will query the user database to see if the user exists in the system. If they do it will then compare the password associated with the user to the one that was input. Upon successfully clearing both requirements, the LoggedIn status is set to True with the Username displayed for the user.

### Logout (`/logout`)
Because the user login status is maintained in the browser's localStorage, all the necessary fields are cleared when the user logs out. They are also redirected to the home page after 3 seconds of logging out. 

### Post (`/post`)
The post page allows the user to submit information to be constructed into a post to then be sent to the API which stores it in the database. When the user submits their post information, the fields (and some other information such as current location and date) are appended to a new `FormData` object.

### Profile (`/profile`)
The profile page allows the user to view their current user information: Display name, user name, email, profile picture, follower count, following count, total posts count, total like count, total dislike count, this is accomplished via the /getUser endpoint. It also constructs a modified feed using 
the user's username, using the /feed endpoint.

### Confirm (`/confirm`) (WIP)
Functionality for confirm has been temporality removed due to a network issue on LATech campus. 
```javascript
const formData = new FormData();
formData.append('username', localStorage.getItem('username'));
formData.append('text', input);
...
```
Then this `formData` object is POSTed to the `/upload` endpoint.
```javascript
fetch(`${apiDomain}:${apiPort}/upload`, {
    method: 'POST',
    body: formData,
})
```