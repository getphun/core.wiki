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

Sampai saat ini, service ini hanya memiliki satu method yaitu `set`:

## set($arg0, $arg1[, ...])

Fungsi ini akan mengubah/menambah data config dengan argument terakhir fungsi ini adalah nilai, dan sisanya adalah array key.

```php
// di salah satu controller

// mengubah nilai config
$this->config->set('host', 'website.com');

// mengubah nilai host untuk gates site
$this->config->set('_gates', 'site', 'host', 'website.com');
```