```blade
@extends('admin::layouts.admin')

@section('admin-content')
	<div class="admin-header">
		<h1>Page Name</h1>
		<span class="last-update"></span>
	</div>

	<div class="admin-content">
		{{-- Content --}}
	</div>
@stop
```
## Example with adding new one and list item

```blade
@extends('admin::layouts.admin')

@section('admin-content')

	<div class="admin-header">
		<h1>Page Name</h1>
		<span class="last-update"></span>
		<div class="button-wrap">
			<a href="link/to/new" class="button right">Add new</a>
		</div>
	</div>

	<div class="admin-content">
		<ul class="border">
			@foreach ($elements as &$element)
				<li><a href="link/to/edit/{{$element->id}}"><b>{{$element->title}}</a></li>
			@endforeach
		</ul>
	</div>
@stop
```