Welcome to the larvavel51 wiki!
 install
 curl -sS https://getcomposer.org/installer | php
#!/usr/bin/env php



 composer create-project laravel/laravel larvavel5


 mv composer.phar /usr/local/bin/composer

php artisan serve


创建controllor
 php artisan make:controller SitesController

php artisan make:controller TestController —plain  创建空的控制器

数据库
php artisan migrate
创建数据库选择字符集 utf8_unicode_ci
配置mamp 'unix_socket'   => '/Applications/MAMP/tmp/mysql/mysql.sock’,

946939.png
在数据库中创建表
 php artisan make:migration create_articles_table --create=articles
向表里添加字段
php artisan make:migration add_into_column_to_articles --table=articles
引入包  composer require doctrine/dbal
第7节课
1创建数据模型
php artisan make:model Article
2进入命令行
php artisan tinker
3 创建article类
 $article=new App\Article;
4 创建字段
$article->title='my first title’;
 $article->published_at=Carbon\Carbon::now()
966247.png
有article类中就有以下字段
636426.png
 $article->toArray();
670956.png
 $first=App\Article::find(1);
435110.png
 $first->title='Update'
$first->save();
查询 $second=App\Article::where('content','=','content')->get()
487220.png
提交表单
>>> $article=App\Article::create(['title'=>'Second Title','content'=>'Second Content','published_at'=>Carbon\Carbon::now()]);
