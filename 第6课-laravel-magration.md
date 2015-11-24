数据库 laravel migrate 数据库版本控制

创建数据库选择字符集 utf8_unicode_ci
配置mamp 'unix_socket'  => '/Applications/MAMP/tmp/mysql/mysql.sock’,
在文件 config/database.php 找到mysql
'unix_socket'  => '/Applications/MAMP/tmp/mysql/mysql.sock’,

先在database
php artisan migrate 将database/migrations/schema变成表
php artisan migrate:rollback 取消上一次的动作再执行php artisan migrate
创建表 php artisan make:migration create_articles_table —create-article//—create-article这是表名
php artisan migrate
添加字段  php artisan make:migration add_into_column_to_articles —table-articles再执行php artisan migrate
