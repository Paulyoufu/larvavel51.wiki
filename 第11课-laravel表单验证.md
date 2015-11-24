Route list 文章的路由列表
Route::resource('articles','ArticlesController’);
查看路由列表的命令  php artisan route:list
文章的绑定 {!! Form::model($article,['method'=>'PATCH','url'=>'/articles’].$article->id) !!}
@include(path)
