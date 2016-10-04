Your can access our package `Shop` instance simple typing build in `SLA` facade accelerator

So simple when your type `SLA::shop()->products()` or `SLA::shop()->categories()` or `SLA::shop()->comments()` or `SLA::shop()->orders()` we while return you a `Query Builder`.

If you don't send brackets at the end of the method we while returning you Collection.

# Products

`SLA::shop()->products()` will return you `Query Builder`, without brackets `products` return Collection.

For single product `SLA::shop()->products()->find($product_id)` we provide you few methods:

Every product `belongsTo` single category on `category()` method,

Every product have Gallery that `belongsTo` on method `gallery()`,

Every product have multiple comments on relatioship `hasMany` on method `comments()`

Every product can have multiple similar products on method `similar()`


# Product categories

`SLA::shop()->categories()` will return you `Query Builder`, without brackets `categories` return Collection.

Single product categories have `hasMany` relationship on method `products()`.

```php
SLA::shop()->categories()->find($category_id)->products()
```


# Product comments
`SLA::shop()->comments()` will return you `Query Builder`, without brackets `comments` return Collection.

Single comments have `belongsTo` relationship on method `product()`.

```php
SLA::shop()->comments()->find($category_id)->product()
```

Add comment on product:

```php
SLA::shop()->comments()->create([
	'product_id', (int)
	'name', (string)
	'email', (string)
	'message', (text)
	'approved', (int) (default 0)
]);
```

# Orders

`SLA::shop()->orders()` will return you `Query Builder`, without brackets `orders` return Collection.

Place order:

```php
SLA::shop()->orders()->create([
	'billing_name'=> 'John Doe',
	'billing_email' => 'johndoe@example.com',
	'total_price' => 100,
	'shipment_price' => 100,
	'valid_until' => 2016-31-8,
	'invoice_number' => 123456,
	]);

Avaible fields:
	'invoice_number', (int)
	'order_status_id', (int)
	'shipment_price', (int)
	'total_price', (int)
	'valid_until', (data)
	'date_of_purchase', (data)
	'currency', (enum)
	'note', (text)
	'billing_name', (string)
	'billing_email', (string)
	'billing_telephone', (string)
	'billing_address', (string)
	'billing_city', (string)
	'billing_country', (string)
	'billing_postcode', (string)
	'billing_contact_person', (string)
	'shipping_name', (string)
	'shipping_email', (string)
	'shipping_telephone', (string)
	'shipping_address', (string)
	'shipping_city', (string)
	'shipping_country', (string)
	'shipping_postcode', (string)
	'shipping_contact_person',
	'parity', (string)
	'term_of_payment', (string)
	'footnote', (text)
	'show_shipping_address', (int)
```