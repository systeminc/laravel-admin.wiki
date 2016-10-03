Your can access our package `Page` instance simple typing build in `SLA` facade accelerator.

So simple when your type `SLA::page()` we while returning you a `Query Builder`.


To generate nested menu from `Pages`, that will output raw `HTML`, simple call:

`SLA::page()->menu()`

and this is an example how your can style your menu, we do that via `Less`

```less
.nav-list{

	li > ul{
		padding-left: 20px;
		padding-right: 20px;
	}

}

```


Generate array menu from `Pages`, that output will be a array, call:

`SLA::page()->tree()`

# Elements

Get all pages element

`SLA::page()->find($page_id)->elements()` return you a relationship `hasMany`.

Get single element

`SLA::element($element_key)`