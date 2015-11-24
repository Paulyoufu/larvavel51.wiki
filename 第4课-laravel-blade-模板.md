app.blade.php ====layout
**1模板**
<!doctype html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Document</title>
    <link rel="stylesheet" href="//cdn.bootcss.com/bootstrap/3.3.5/css/bootstrap.css">
</head>
<body>
     @yield("content")
     @yield("foot")
</body>
</html>
**2内容页**
@extends('app’)//继承app母板
@section('content’) // @yield("content")  
@stop
**创建步骤**
**1创建路由**
Route::get('contact','SitesController@contact’);
**2创建控制器**
public function contact()
{
    $first='<span style="color:green">Jelly</span>';
    $last='<span style="color:blue">Green</span>';
    return view("sites.contact",compact("first","last"));
}
view
@extends("app")
@section("content")
  <h3>people i admire</h3>
  <ul>
      @foreach($people as $person)
          <li>
              {{ $person }}
          </li>
      @endforeach
  </ul>
@stop

@section('foot')
    <script>alert("this is foot page");</script>
@stop