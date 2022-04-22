## Dependencies

* Rails 5.2 or 6.0
* [Comfortable Mexican Sofa](https://github.com/comfy/comfortable-mexican-sofa) 2.x
* Pagination is handled by either [Kaminari](https://github.com/kaminari/kaminari) or [WillPaginate](https://github.com/mislav/will_paginate). Make sure you have one defined in your Gemfile. (This is a requirement of CMS which ComfyArchive utilizes.)

## Installation

Add the ComfyArchive gem definition to your Gemfile:

```
gem "comfy_archive", "~> 0.2.0"
```

Then from your Rails project's folder run these commands:

```
bundle install
rails generate comfy:archive
rake db:migrate
```

Next, add the following lines to your `config/routes.rb` file, after the "comfy_route :cms_admin" line and before the "comfy_route :cms" line:

```
comfy_route :archive_admin
comfy_route :archive
```

So you should have something similar to the following at the end of your `config/routes.rb` (the "comfy_route :cms" line should always be last):

```
comfy_route :cms_admin
comfy_route :archive_admin
comfy_route :archive
comfy_route :cms
```

Make sure that everything looks okay by running `rails routes` and confirming that `comfy_cms_render_page` appears last. See [Comfortable Mexican Sofa's Installation and Setup](https://github.com/comfy/comfortable-mexican-sofa/wiki/Docs:-Installation-and-Setup) documentation for further details.

Optionally, you may create a `config/initializers/comfy_archive.rb` file to override default [configuration options](//github.com/DiscoveryMap/comfy-archive/wiki/Docs:-Configuration-Options).

## Setup

Choose or create a page which will act as the index for your new archive section (you can add more later) and contains or will contain multiple child pages which will serve as the archived article content. This cannot be the root page due to limitations in Rails routing.

Edit the layout for the child pages of the aforementioned index page and add a new [`datetime` tag](https://github.com/comfy/comfortable-mexican-sofa/wiki/Docs:-Content-Tags#date-and-datetime) and name it appropriately, e.g. "publish_date". This will be used to order and group the child pages chronologically.

Click the "Archives" link in the sidebar of CMS's admin interface and create a new Archive Index. For the new Archive Index, enter a unique label (e.g. "News"), select the aforementioned index page, and enter the name of the aforementioned `datetime` tag/fragment (e.g. "publish_date"). Click "Create Index".

You will now be able to browse to the page and see the child pages browsable in chronological order, with archive links and all. You may edit the views in `app/views/comfy/archive` to change the formatting.