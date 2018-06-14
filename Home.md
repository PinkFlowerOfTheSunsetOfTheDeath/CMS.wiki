# Myte

**Welcome to the Myte developer Wiki !**

Let's discover a freetool based on our contributor's will to transformthe most complicated ideas into an intuitive playground.  You can download the code and run these code at your machine.
This wiki will guide you to setup our framework and offers an overview on the main features.

**Questions ? please contacts us and write comments ! :-)**

ENJOY

---

## Try it 

### Requirements:
* [PHP >= 7](http://php.net/downloads.php)
* A Database server (MySQL, PostgresSQL... e.g.)
* A local server. You can use [MAMP](https://www.mamp.info/en/) or [WAMP](http://www.wampserver.com/)...
Or start a php server in command line, e.g.:

```
php -S localhost:<port>
```  

### Get our project:
* Download .zip file from our releases page 
* Extract folder and open it: you should see a public directory
* Start a php server pointing inside the public directory

E.g. in command line:

```
cd <path_to_folder>/public
```

Then

```
php -S localhost:<port>
``` 

### Config:

Follow different fields step by step to set your Database config and enter username, password... To create your first user !

---

Here is a list of our main features you can test now !

## Features List

### Back Office:

#### General:

- `Login`: As the website administrator I am able to log in to the back office of the website so I can manage many settings and content of the website.
- `Search`: As the website Administrator, I am able to search for content in the back office so I can find content / settings / taxonomies easily.
- `Disable comments on all posts`: As a Website Admin, I am able to disable comments from all posts of the website.

#### Website Configuration (at first start):

- `Configure database connexion`: As a website Admin, I am able to configure the website's database connexion (host, port, user, password) so the website can finish set up and use a datastore for website's content.
- `Configure locale (translations)`: As a website Admin, I am able to configure the website's locale so the back-office content is translated in the language I want and configure translations in the future.

#### Posts:

- `Visualize posts`: As the website Admin, I am able to view all posts created from back office on the website.
- `Filter visualized posts`: As the website Admin, I am able to filter visualized posts by different metrics (categories/taxonomies, date of publication, visibility).
- `Search a post`: As the website Admin, I am able to search for a post by title.
- `Create Posts`: As the website Administrator, I am able to create posts with a title, a content body (wysiwyg).
- `Manage post visibility`: As the website Administrator, I am able to manage a post's visibility (whether a post shows up in the front office).
- `Delete a post`: As the website Administrator, I am able to delete a Post so it no longer visible both in front and back office.
- `Update a Post`: As the website Administrator, I am able to update an existing post.
- `Previsualize a Post`: As the website Administrator, I am able to previsualize a post I am currently managing (creating / editing) in the back office so I can check how the post would look in the front office.
- `Schedule post publication`: As the website Administrator, I am able to schedule date when a post will be visible in the front office.
- `Disable comments on post`: As the website Admin, I am able to disable comments so users can not post comments from front office on given post.
- `See how many times a post has been viewed`: See Analytics.
- `Manage taxonomies`: As a website Admin, I am able to assign taxonomies to posts:
  - `At Post creation`: Website Admin is able to manage taxonomies on post creation screen.
  - `At Post update`: WebSite Admin is able to manage taxonomies on post update (form) screen.
  - `In Post listing`: Website Admin is able to manage taxonomies in post listing screen.

#### Taxonomies:

- `See taxonomies`: As the website Admin, I am able to visualize all taxonomies
- `Create taxonomies`: As the website Admin, I am able to create a taxonomy (title)
- `Edit a taxonomy`: As the website Admin, I am able to edit a taxonomy (change title)
- `Delete a taxonomy`: As the website Admin, I am able to delete a taxonomy

#### Comments:

- `See comments (by post)`: As the website Admin, I am able to visualize all comments on a given post posted by users from front-office.
- `Remove comment`: As the website Admin, I am able to remove comments from posts.

#### Pages:

- `Create Page`: As the website admin, I am able to create a custom page to display in front office
- `Delete Page`: As the website admin, I am able to delete a custom page
- `Edit Page`: as the website admin, I am able to edit a page
- `Customize Page's Slug`: As the website admin, I am able to create a custom slug to access a page from front-office.

#### Block Elements:

- `Create Header/Footer`: As the website admin, I am able to define a Header and a Footer component so I can display it on the website's pages.
- `Update Header/Footer`: As the website admin, I am able to update a Header / Footer component so I can update the way it is displayed from front office pages.

#### Display:

- `Set a custom theme`: As the website admin, I am able to use a custom theme for website display in front office.
- `Create a custom theme`: As the website admin/developer, I am able to create a custom theme for the website front-office.
- `Delete a custom theme`: As the website admin/developer, I am able to delete a custom theme for the website front-office

#### Analytics:

- `See global number of views`: As a website Admin, I am able to view how many times all posts have been viewed.
- `Filter number of views`: As a website Admin, I am able to filter the global number of views to get more specific analytics (by day, by week, by month).
- `See how many times a post has been viewed`: As a website Admin, I am able to view how many times a post has been viewed.

### Front Office


