# Configuration Options

There are a number of `ComfyArchive::Configuration` options which you can override in your application's `config/initializers/comfy_archive.rb`, including:

* [`posts_per_page`](#posts_per_page)
* [`parameterize_category`](#parameterize_category)
* [`strict_categories`](#strict_categories)

## `posts_per_page`

The number of posts (i.e. child pages) to be displayed per page for on the index, category, and year/month archive pages. Default: `10`

## `parameterize_category`

Parameterize the category label in category archive page paths (e.g. "where-to-eat" instead of "Where+to+Eat" for a "Where to Eat" category). Default: `false`

## `strict_categories`

Show the 404 error page when visiting a category archive page for an invalid category. Default: `true`