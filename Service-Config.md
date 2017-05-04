Adalah service yang menyediakan data [konfigurasi aplikasi](Konfigurasi-Aplikasi) yang sudah di-*merge* dengan [konfigurasi modul](Konfigurasi-Modul).

Service ini bisa dipanggil dari kontroler dengan perintah `$this->config->{config-name}`.

```php
<?php

class HomeController extends Controller
{
    public function indexAction(){
        echo $this->config->name; // Phun
    }
}
```