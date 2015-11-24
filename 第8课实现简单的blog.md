模板扩展
@extends(‘app’）
@section(‘content’)
@stop
视图views  所在目录 ../resources/views/yourview
路由  控制器  视图
@foreach($articles as $article) @endforeach
$article = Article::findOrFail($id); 超出范围会有提示
 abort(404);显示错误页
