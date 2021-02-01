The lifecycle of Volcano is pretty straightforward yet very important.

When a page is requested the following happens in Volcano:

**The Route resolves to:**

- A custom home page.
  - Loads `site/templates/home.php`
- A custom template.
  - Loads `site/templates/X.php`
- An Entry.
  - Loads `site/theme/index.php`
  - **Note:** Pages takes precedence over Posts.
- Nothing.
  - This is typically due to an error in your setup.

These can be found in the `resolvedRoute()` method in Volcano.php.
