#using layouts

To maintain consistency across the site you can use layouts as a base for all your views.

##using the master layout

let us suppose you want to create a page with the title "add user" and on that page you want to add a HTML form. To make this new page look consistent you may choose to use the master layout, here is how you would do it.

in your view let's say `resources/views/add-user.blade.php` you would write:

```
@extends('layouts.master')

@yield('title', 'add user')

@section('content')
    <form action="/somepath" action="POST">
        <input type="text" name="username">
    </form>
@endsection
```

If you want more information on layouts you can read up [here](http://laravel.com/docs/5.1/blade#template-inheritance).