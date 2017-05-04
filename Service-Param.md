Adalah service yang menyediakan parameter URL/Host yang diterima dari router. Service ini bisa dipanggil dari kontroler dengan perintah `$this->param->{param-name}`.

Sebagai contoh [route](Konfigurasi-Router) dengan rule `/page/:slug` dengan [gate](Konfigurasi-Gate) dengan properti `host` `:name.HOST` dan di akses dari URL `http://micro.domain.com/page/about-us` akan mengisi `$this->param->name` dengan nilai `micro` dan `$this->param->slug` dengan nilai `about-us`.

```php
<?php

class HomeController extends Controller 
{
    // gates =>
    //      site =>
    //          host => ':name.HOST'
    //          path => '/'
    // routes => 
    //      site =>
    //          siteHome =>
    //              rule => '/page/:slug'
    // http://micro.domain.com/page/about-us
    public function indexAction(){
        echo $this->param->name; // micro
        echo $this->param->slug; // about-us
        echo $this->param->nothing; // NULL
    }
}
```