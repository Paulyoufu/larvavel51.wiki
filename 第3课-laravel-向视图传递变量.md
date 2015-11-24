**1一个变量的传递** $name = ‘jim’
return view(‘site.about’)->with(‘name’,$name);
在视图这样写<?php= $name ?>或者 {{ $name }}
转意{!!  $name !!}
<br>
**2 多个变量传递**
<br>
**方法1**
return view(‘site.about’)->with([‘name’=>’n1’,’age’=>’21’);
在视图输出 {{name  }} {{age }}
<br>
**方法2**
$data=[];
$data[‘first’]=‘bool’;
$data[‘last’]=‘jim’;
return view(‘site.about’,$data);
<br>
**方法3**
$s1=“123”;
$s2=“bc”;
$s3=“567”;
return view(‘site.about’,compact(’s1’,’s2’,’s3’));



@section('foot')
    <script>alert("this is foot page");</script>