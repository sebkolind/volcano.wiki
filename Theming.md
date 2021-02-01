> This is a work in progress. More information will arrive soon!

To start working with Volcano you need a theme. A theme in Volcano is at it's simplest just a `index.php` file in the
`/site/theme` directory.

Volcano will now serve your app from `/site/theme/index.php` which at it's lightest can be as slim as:

```php
<?php
use Volcano\Volcano;

# Spin up Volcano by creating an instance of the Volcano class.
$app = new Volcano();

# `Render` takes care of rendering the Page, Post or Template matching the current route. This is essential for Volcano to do it's work.
echo $app->render();
```

## Templates

A template is a file that lets you create a custom layout for a specific page on your site. Let's say that you want your `/about-me` page to look in a certain way, you simply just add an `about-me.php` file in `/site/templates` and make it look exactly how you want it to look.

An example could be a page which lists all your Posts:

```php
# site/theme/templates/posts.php
<?php
$app = require __DIR__ . '/../app.php';

foreach ($app->getEntries('posts') as $post) {
    # posts/hello-world.md -> <a href="/hello-world">Hello World</a>
    echo '<a href="' . $post->link() . '">' . $post->getMeta('title') . '</a>';
}
```
