Adalah service yang berhubungan dengan router. Service ini bisa dipanggil dari kontroler dengan perintah `$this->router->{method|property}`.

Property dan method yang terdaftar di router ini adalah:

## $gate Array

Daftar informasi gate yang sedang aktif pada request ini.

## $route Array

Daftar informasi route yang sedang aktif pada request ini.

## to($name[, $args=[][, $query=[]]])

Menggenerasi URL berdasarkan nama router.

```php
/**
 * @param string $name Nama route yang akan digenerasi
 * @param array $args Daftar URL parameter yang akan di tempel ke url.
 * @param array $query Daftar search query yang akan ditambahkan ke url.
 * @notes Jike gate memiliki property host, maka fungsi 
 *     ini akan menggenerasi absolute URL
 *     jika tidak, maka url yang digenerasi
 *     adalah relative URL.
 */

 // /admin
$url = $this->router->to('adminHome');

// /post/read/lorem
$url = $this->router->to('sitePostSingle', ['slug'=>'lorem']);

// /post/category/indonesia?page=2
$url = $this->router->to(
    'siteCatSingle',
    ['slug'=>'indonesia'],
    ['page'=>2]
);
```