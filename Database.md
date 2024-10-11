# MySQL Version

The database requires MySQL version 8.0.38

# Format

Lochyl's database for accounts, posts, etc. is created using MySQL schema, to allow for easy insertion, modification, and access using MySQL's queries. This allows for flexibility and debugging without full overhauls of code.

## Accounts

Account information is stored in the 'users' table with the following data:

* A unique user ID, generated at account creation
* A username
* A password, encrypted using a SHA-256 algorithm.

## Posts

Posts and their related information is stored in the 'posts' table with the following data:

* A unique post ID, generated when the post is uploaded
* The username of the account the post is attributed to
* The location the post was made from
* The date the post was made
* Text content of the post, if applicable
* Like, dislike, and comment counts

There is a separate table to store the pictures that posts may have, 'post_pics', containing the following data:

* A unique ID for the photo(s)
* The post ID of the post it is tied to, inherited from the 'posts' table
* A list of URLs leading to the photos

