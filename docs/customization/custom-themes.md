# Custom Themes

> [!DANGER]
> Custom themes are a _work-in-progress_ and not finalized. Things may change
> and/or break with updates _without warning_. If there's something you would
> like to see changed about custom themes, open a feature request.

## Using a Custom Theme

Add your theme to the `themes` directory.

```text{3}
/path/to/breve
├── themes
│   └── [custom themes will go here]
└── docker-compose.yaml
```

Enable your theme by setting the `THEME` environment variable to the name of the
theme (i.e. the folder name) you would like to use. When `THEME` is unset, the
built-in default theme is used.

::: code-group
```dotenv [.env]
# SITE_TITLE="Yet another amazing blog"
# META_DESCRIPTION="Yet another amazing blog, published with Breve."

THEME=hyperspace #[!code focus]

# POSTS_PER_PAGE=10
```
:::

> [!WARNING]
> There is no validation or fallback for custom themes. If the configured theme
> directory or any required view or asset is missing, an error will occur when
> that page or asset is requested.

If you are running Breve with Docker, make sure the `themes` directory is
mounted into the container as described in the
[installation documentation](../installation.md#docker-compose).

## Custom Theme Development

A theme is a folder that consists of the views, icons, styles and scripts needed
to render the theme. These files are nested in separate, top-level folders within
the theme directory.

```text{5-8}
/path/to/breve
├── data
├── themes
│   └── some-theme
│       ├── css
│       ├── icons
│       ├── js
│       └── views
└── docker-compose.yaml
```

Only the `views` directory is always required. The `css`, `icons`, and `js`
directories are only needed if your theme uses the corresponding helper
functions described below.

### Views

```text{9}
/path/to/breve
├── data
├── themes
│   └── some-theme
│       ├── css
│       ├── icons
│       ├── js
│       └── views
│           └── [Theme view files go here]
└── docker-compose.yaml
```

Every theme is composed of several view files that each handle a specific page
of the application. The view files are loaded from
`themes/{theme}/views`, with no fallback to the built-in theme's views. A
missing view file will cause an error when the corresponding page is rendered.

The following table lists the page entry point views and when each is required.

| View file      | Required when                                      |
| -------------- | -------------------------------------------------- |
| `index.twig`   | Always                                             |
| `post.twig`    | Always                                             |
| `page.twig`    | Always                                             |
| `feed.twig`    | Always                                             |
| `error.twig`   | Always                                             |
| `tags.twig`    | `TAGS_LINK=true` (default)                         |
| `authors.twig` | `AUTHORS_LINK=true`                                |
| `posts.twig`   | `POSTS_LIST_LINK=true`                             |

These files are the page entry points, not the entire view tree. A theme may
also contain arbitrary subdirectories and partial templates, such as
`layouts/app.twig` and `components/header.twig`, and use Twig's `extends` and
`include` tags relative to the theme's `views` directory.

The purpose of and data available to each page is documented below.

#### `authors.twig` <badge type="info" text="/authors" />

Displays the list of authors and a count of their posts. Only available when
`AUTHORS_LINK=true`.

##### Data

- `authors`: An iterable keyed by author name, alphabetically sorted by author
  name, where each value is the number of published articles by that author.
  Draft and future-dated posts are excluded.

  ```php
  [
      'Arthur Dent' => 42,
      'Ford Prefect' => 13,
      'Tricia McMillan' => 27,
  ]
  ```

#### `error.twig`

Shows an error message when an error occurs. For example, shows a "Page not
found" error for `404` errors. Also used when a requested theme CSS or JS asset
does not exist.

##### Data

- `message`: A string message describing the error that occurred.

Some errors (such as an empty post, author, or tag list) are rendered through
`error.twig` with a `200` status, while missing posts, pages, authors, tags, and
asset files use a `404` status.

#### `feed.twig` <badge type="info" text="/feed" />

Renders the RSS feed of all published posts, ordered newest first. The response
is served with a `Content-Type: application/rss+xml` header.

##### Data

- `title`: The site title
- `description`: The site meta description
- `posts`: An iterable of [`Post`](https://github.com/PHLAK/Breve/blob/master/app/Data/Post.php)
  objects keyed by post slug, with the same properties as those listed for
  `index.twig` below

#### `index.twig` <badge type="info" text="/" /> <badge type="info" text="/{page}" /> <badge type="info" text="/author/{author}" /> <badge type="info" text="/author/{author}/{page}" /> <badge type="info" text="/tag/{tag}" /> <badge type="info" text="/tag/{tag}/{page}" />

Displays a paginated list of posts. Used for the home page, posts by a specific
author, and posts with a specific tag. Pagination is currently always applied
using the `POSTS_PER_PAGE` configuration value.

##### Data

- `posts`: An iterable of [`Post`](https://github.com/PHLAK/Breve/blob/master/app/Data/Post.php)
  objects for the current page, keyed by post slug.
  - `Post`: An individual [`Post`](https://github.com/PHLAK/Breve/blob/master/app/Data/Post.php)
    object with following properties
    - `title`: The post title (string)
    - `body`: The rendered post contents (HTML string)
    - `published`: The post publish date (a Carbon date object)
    - `author`: The post author's name (string or `null`)
    - `tags`: A list of post tags (array of strings)
    - `image`: A [`PostImage`](https://github.com/PHLAK/Breve/blob/master/app/Data/PostImage.php)
      object or `null` with the following properties
        - `url`: The post image URL (string)
        - `caption`: The raw post image caption (Markdown string or `null`)
    - `canonical`: The canonical post link (string or `null`)
    - `draft`: Post draft status (boolean; always `false` for publicly listed posts)
    - `excerpt`: The post excerpt (rendered HTML, from the `excerpt()` method).
      Returns the full `body` when the post has no excerpt markers.

- `paginator`: A [`Paginator`](https://github.com/PHLAK/Breve/blob/master/app/Utilities/Paginator.php)
  object with the following properties
  - `pages`: Total number of pages
  - `previous`: The previous page number (or `null` if on the first page)
  - `next`: The next page number (or `null` if on the last page)

#### `page.twig` <badge type="info" text="/page/{slug}" />

Displays a user-generated page.

##### Data

- `page`: A [`Page`](https://github.com/PHLAK/Breve/blob/master/app/Data/Page.php)
  object with the following properties
  - `title`: The page title
  - `link`: The link text
  - `body`: The rendered page contents (HTML)
  - `weight`: The sort weight
  - `bodyForIndex()`: A plain-text version of the page body used internally for
    search indexing

#### `post.twig` <badge type="info" text="/post/{slug}" />

Displays a single blog post. Draft and future-dated posts return a `404` error
and are never rendered with this view.

##### Data

- `post`: A [`Post`](https://github.com/PHLAK/Breve/blob/master/app/Data/Post.php)
  object with the following properties
  - `title`: The post title (string)
  - `body`: The rendered post contents (HTML string)
  - `published`: The post publish date (a Carbon date object)
  - `author`: The author's name (string or `null`)
  - `tags`: A list of tags (array of strings)
  - `image`: A [`PostImage`](https://github.com/PHLAK/Breve/blob/master/app/Data/PostImage.php)
    object or `null` with the following properties
    - `url`: The post image URL (string)
    - `caption`: The raw post image caption (Markdown string or `null`)
  - `canonical`: A canonical URL (string or `null`)
  - `draft`: Whether the post is a draft (boolean)
  - `excerpt`: The post excerpt (rendered HTML, from the `excerpt()` method).
    Returns the full `body` when the post has no excerpt markers.

#### `posts.twig` <badge type="info" text="/posts" />

Displays a list of all published posts grouped by publication year. Only
available when `POSTS_LIST_LINK=true`.

##### Data

- `posts`: An iterable of posts grouped by publication year where the key is the
  four-digit year and the value is an iterable of
  [`Post`](https://github.com/PHLAK/Breve/blob/master/app/Data/Post.php) objects
  keyed by post slug, with the same properties as those listed for `index.twig`
  above. Years and posts are ordered newest first.

  ```php
  [
      2026 => [
          'some-post' => Post,
          'another-post' => Post,
      ],
      2025 => [
          'an-older-post' => Post,
      ],
  ]
  ```

- `count`: The total number of published posts.

#### `tags.twig` <badge type="info" text="/tags" />

Displays a list of all tags and a count of posts for each. Only available when
`TAGS_LINK=true` (the default).

##### Data

- `tags`: An iterable keyed by tag name, alphabetically sorted by tag name, where
  each value is the number of published posts with that tag. Draft and
  future-dated posts are excluded.

  ```php
  [
      'adventure' => 5,
      'coding' => 12,
      'php' => 8,
      'tutorial' => 3,
  ]
  ```

### Template Helpers and Globals

The following Twig functions, filters, and globals are available to all theme
views in addition to Twig's built-in features.

#### Functions

- `config(key, default = null)`: Returns an application configuration value, or
  `default` if the key does not exist. For example, `config('site_title')`
  returns the site title and `config('posts_show_title') | boolean` returns a
  boolean display setting.

  Display options such as `POSTS_SHOW_TITLE`, `POSTS_SHOW_METADATA`,
  `POSTS_SHOW_IMAGE`, `POSTS_SHOW_EXCERPT`, `POSTS_SHOW_READ_MORE`, and
  `FEATURED_IMAGE_HEIGHT` are conventions used by the built-in views and are not
  enforced by the application. `DATE_FORMAT` and `TIMEZONE` are applied globally
  to Twig's date formatting.

- `pages()`: Returns an iterable of page slugs mapped to their link text, ordered
  by page weight. Useful for building page navigation.
- `customizations()`: Outputs the contents of `data/customizations.html` when
  present, or nothing when the file does not exist. A theme must call this
  function if it wants to support the customizations feature.
- `css(name)`: Outputs a `<link>` tag for `themes/{theme}/css/{name}.css`.
- `js(name, modifiers = {'type': 'module'})`: Outputs a `<script>` tag for
  `themes/{theme}/js/{name}.js`. By default the script has a `type="module"`
  attribute; passing `modifiers` replaces the default attributes. The array
  accepts associative entries rendered as `key="value"` attributes and numeric
  entries rendered as bare attributes.
- `svg(icon, classes = [])`: Inlines an SVG file from the theme's icons
  directory. See [Icons](#icons).
- `vite(assets)`: Outputs CSS/JS tags for the built-in Vite assets. Primarily
  used by the built-in theme and generally not needed by custom themes.

#### Filters

- `boolean`: Converts a value to a boolean using PHP's boolean filtering rules.
  Useful for configuration values that may be stored as strings.
- `markdown`: Renders Markdown text to HTML.

#### Globals

- `authors_enabled`: Whether `AUTHORS_LINK` is enabled.
- `tags_enabled`: Whether `TAGS_LINK` is enabled.
- `posts_list_enabled`: Whether `POSTS_LIST_LINK` is enabled.
- `current_url`: The URL of the current request.

#### Route Helpers

Slim's Twig extension provides `url_for()` and `full_url_for()` for generating
relative and absolute application URLs. Commonly used route names include
`index`, `post`, `page`, `author`, `tag`, `feed`, `posts`, `authors`, and `tags`.

```twig
<a href="{{ url_for('post', { slug: slug }) }}">{{ post.title }}</a>
<a href="{{ full_url_for('author', { author: post.author }) }}">{{ post.author }}</a>
```

### Search

Search results are served by the `/search?q=...` endpoint as JSON; there is no
`search.twig` view. A custom theme that wants to provide search must implement
its own client-side interface and request results from this endpoint. The
built-in implementation can be used as a reference in
`resources/views/components/search-modal.twig` and
`resources/js/components/SearchModal.js`.

### Icons

```text{7}
/path/to/breve
├── data
├── themes
│   └── some-theme
│       ├── css
│       ├── icons
│       │   └── [Theme icon files go here]
│       ├── js
│       └── views
└── docker-compose.yaml
```

Icons are stored in `/path/to/breve/themes/{theme}/icons` and are embedded
inline using the `svg()` Twig function.

```twig
{{ svg('light/arrow-right', ['fill-current', 'size-5']) }}
```

This reads the SVG file at
`themes/{theme}/icons/light/arrow-right.svg`. The `.svg` extension is appended
automatically, so it must be omitted from the icon name. Subdirectories are
supported, and the optional second argument is an array of CSS classes added to
the root `<svg>` element.

Themes do not inherit icons from the built-in theme's `resources/icons`
directory. Every icon referenced by a theme must be provided within that theme's
`icons` directory.

### Styles

```text{6}
/path/to/breve
├── data
├── themes
│   └── some-theme
│       ├── css
│       │   └── [Theme stylesheets go here]
│       ├── icons
│       ├── js
│       └── views
└── docker-compose.yaml
```

Stylesheets are stored in `/path/to/breve/themes/{theme}/css` and included using
the `css()` Twig function.

```twig
{{ css('plain') }}
```

This outputs:

```html
<link rel="stylesheet" href="/theme/css/plain.css">
```

which serves the file `themes/{theme}/css/plain.css`. The `.css` extension is
appended automatically and must be omitted from the name. Stylesheets must be
placed directly in the `css` directory. Requesting a missing stylesheet renders
`error.twig` with a `404` status.

### Scripts

```text{8}
/path/to/breve
├── data
├── themes
│   └── some-theme
│       ├── css
│       ├── icons
│       ├── js
│       │   └── [Theme scripts go here]
│       └── views
└── docker-compose.yaml
```

Scripts are stored in `/path/to/breve/themes/{theme}/js` and included using the
`js()` Twig function.

```twig
{{ js('plain') }}
```

This outputs:

```html
<script src="/theme/js/plain.js" type="module"></script>
```

which serves the file `themes/{theme}/js/plain.js`. The `.js` extension is
appended automatically and must be omitted from the name. Scripts must be placed
directly in the `js` directory. Requesting a missing script renders `error.twig`
with a `404` status.

The optional second argument accepts HTML attribute modifiers. Associative
entries are rendered as `key="value"` attributes and numeric entries as bare
attributes:

```twig
{{ js('plain', { type: 'text/javascript', 0: 'async' }) }}
```

```html
<script src="/theme/js/plain.js" type="text/javascript" async></script>
```
