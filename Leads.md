Your can access our package `Leads` instance simple typing build in `SLA` facade accelerator.

You're want to save, multiple fields once and manipulate with them your can simply "Subscribe". This opportunely is great for contact or some mail subscribe. We will serialize all your data.

Everything that we expect is an instance of `Illuminate\Http\Request` etc. `$request->all()`.

If you provide us `email` and `full_name` in the request we will send a welcome message to the user. To set up custom message visit `leads/settings`.

To start using leads, place code below to post method in your app:

`SLA::lead()->subscribe($request->all())`

Don't forget to `use SLA` in your controller.

In case that your want to unsubscribe specific user use:

`SLA::lead()->unsubscribe($colunm, $value)` etc. `SLA::lead()->unsubscribe('email', 'JohnDoe@example.com')`