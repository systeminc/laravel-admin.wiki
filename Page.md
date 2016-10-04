You can access our package `Page` instance with `SLA::page()`.

i.e. `SLA::page()` we will return you appropriate `Query Builder`.


To generate nested menu from `Pages`, that will output raw `HTML`:

`SLA::page()->menu()`

This is an example how your can style your menu:

```less
.nav-list{

	li > ul{
		padding-left: 20px;
		padding-right: 20px;
	}

}

```


Generate menu array from `Pages`, that output will be a array:

`SLA::page()->tree()`

# Elements

Get all pages element

`SLA::page()->find($page_id)->elements()` return you a relationship `hasMany`.

Get single element

`SLA::element($element_key)`