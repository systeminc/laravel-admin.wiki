You could access our package `Page` instance with `SLA::page()`.

i.e. `SLA::page()` we will return you appropriate `Query Builder`.


To generate nested menu from `Pages` use:

`SLA::page()->menu()`

This will generate your HTML. 

This is an example how you could style your menu:

```less
.nav-list{

	li > ul{
		padding-left: 20px;
		padding-right: 20px;
	}

}

```


Generate menu array from `Pages`, and output will be an array:

`SLA::page()->tree()`

# Elements

Get all page elements

`SLA::page()->find($page_id)->elements()` will return you a relationship `hasMany`.

Get single element

`SLA::element($element_key)`

If echoed as a string, this will return content of the element. Same like 

`SLA::element($element_key)->content`

SEO meta implementation. `getMeta()` returns array of meta keys and it can be sent directly to blade template. Use `$title`, `$description` and `$keywords` variables in your blade layouts.

```php
return view('about', SLA::page('about')->getMeta());
```