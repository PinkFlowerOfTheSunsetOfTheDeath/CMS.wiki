# Create a custom Theme

This Tool allows you to design, create and set up a custom theme for your website.

In order to do that, you might have to go through multiple steps:

- Create required `pages` for your theme to work properly
- Use custom helper functions at your disposal to manage your content however you like
- Place your theme at the right place for the CMS to find it
- Set up your theme in the back office for end users to see

### Create Required Pages

The following pages are necessary (with the exact same name as the one provided bellow) in order for your theme to work properly:

- `404.php` - custom 404 error page in case some content is not found (pages, posts)
- `article.php` - Page a single article, a variable `$data` (array) is at free to use (containing the current post under `$data['post']`).
- `home.php` - custom Home Page
- `page.php` - Custom page, to be use content set in back office, usually used for static content such as `about me` 
- `screenshot.jpg` - Image representation of your theme, is displayed in theme selection page in back office

### Use Custom Helper Functions to manage your content

In order to properly customize the use of your content for your theme, you may use following functions:

- `get_posts(array: $where): Post[]` - takes an associative array of conditions ('parameter' => 'condition') that will be executed in SQL Query.
Example:
```php
# retrieve posts with id > 5
$posts = get_posts(['id' => '> 5']);
```

### Place your theme at the right place

In order for the program to find your theme, you have to place it under `public/content/themes/yourThemeName` (yourThemeName represents the directory containing all required files cited above).
Our system will scan the `themes` directory in order to retrieve your theme and make it available in `themes` page in back office.

### Set up theme in back office

Now, you may go to your back office's `themes` Page to select the theme you want to use on your web site.