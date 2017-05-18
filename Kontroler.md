Adalah class `Controller` yang harus di-`extends` dari semua kontroller aplikasi. Class ini bertanggungjawab dalam menyediakan beberapa kebutuhan kontroler pada umumnya seperti `respond`, `ajax`, dan penyedia service. Class `Controller` didefinisikan di file `./modules/core/library/Controller.php`.

Contoh sederhana kontroler modul adalah seperti di bawah:

```php
<?php

namespace ModuleName\Controller;

class HomeController extends \Controller
{
    public function indexAction(){
    }
}
```

Masing-masing kontroler yang sudah terekstend dari Class ini akan secara otomatis memilii beberapa method seperti di bawah:

## ajax($data)

Mengirim data ke client dalam format JSON

```php
/**
 * @param array $data Data yang akan di kirim
 */
```

## redirect($url[, $code=302])

Redirect user ke suatu halaman lain

```php
/**
 * @param string $url URL target user dikirim
 * @param integer $code HTTP status, nilai standar 302
 */
```

## redirectUrl($name[, $args=[][, $query=[][, $code=302]]])

Redirect user ke suatu route berdasarkan route name.

```php
/**
 * @param string $name Router name.
 * @param array $args List route parameter
 * @param array $query Tambahan search query
 * @param integer $code Redirect HTTP code
 */
```

## respond($view[, $params=array()[, $cache=null]])

Render view dan mengirimkannya ke client

```php
/**
 * @param string $view Path file view yang berada di dalam folder theme 
 *    ( berdasarkan gate yang aktif )
 * @param array $params Data yang akan dikirim ke view pada saat render.
 * @param integer $cache Total detik view ini akan di-cache.
 */
```