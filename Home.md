**1 laravel安装**
 curl -sS https://getcomposer.org/installer | php#!/usr/bin/env php
**2 中国服务器**
composer config -g repositories.packagist composer http://packagist.phpcomposer.com

**3创建项目**
 composer create-project laravel/laravel larvavel5
 把composer 放到全局  mv composer.phar /usr/local/bin/composer

**4开启服务器8000端口**
第一种方法 php artisan serve
第二种方法 php -s localhost:8888 -t public


