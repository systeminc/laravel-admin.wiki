You can access our package `Blog` instance simply typing build in `SLA` facade accelerator

It is so simple when you type `SLA::blog()->posts()` or `SLA::blog()->categories()` or `SLA::blog()->comments()` we will return you a `Query Builder`.

If you don't send brackets at the end of the method we are returning you a Collection.

# Posts
`SLA::blog()->posts()` you get `Query Builder` so you have a basic idea how it works.

In case you writing a `Post` outside our panel, here is the list of available columns:

```php
SLA::blog()->posts()->create([
    'blog_category_id', (int default(null))
    'uri_id', (string)
    'title', (string)
    'thumb', (string)
    'content', (string)
    'excerpt', (string)
    'visible', (int default(0))
    'meta_title', (string)
    'meta_description', (text)
    'meta_keywords', (string)
]);
```

Get all comments for single post

`SLA::blog()->posts()->find($post_id)->comments` return you a relationship `hasMany`.

Get Category for single post

`SLA::blog()->posts()->find($post_id)->categories` return you a relationship `belongsTo`.


# Comments

`SLA::blog()->comments()` you get `Query Builder` same as `SLA::blog()->posts()`

Get post for single comment

`SLA::blog()->comments()->find($comment_id)->article` return you a relationship `belongsTo`.

Write comment to post

```php
SLA::blog()->comments()->create([
    'blog_post_id', (int)
    'name', (string)
    'email', (string)
    'content', (text)
    'approved', (int) (default 0)
});
```

# Category

`SLA::blog()->categories()` your get `Query Builder` same as `SLA::blog()->posts()`