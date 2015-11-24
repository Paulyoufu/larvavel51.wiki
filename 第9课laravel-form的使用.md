在app/config.php  找到数providers 最后一行添加
Illuminate\Html\HtmlServiceProvider::class,
在aliases 添加'Form'      => Illuminate\Html\FormFacade::class, {!! Form::open() !!}
{!! Form::text('name') !!} input
 {!! Form::close() !!}
{!! Form::text('name',null,['class'=>'form']) !!}
dd($request->all());//测试提交数据
$articles = Article::latest()->get();//将最新的文章放在最前面
dd($article->created_at->diffForHumans());//显示多少天之前
scopeYourFunctionName  在类中写方法 
