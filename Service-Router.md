Adalah service yang berhubungan dengan router. Service ini bisa dipanggil dari kontroler dengan perintah `$this->router->{method|property}`.

Property dan method yang terdaftar di router ini adalah:

1. [$gate](#gate-array)
1. [$route](#route-array)
1. [to](#existsname)
1. [exists](#toname-args-query)

## $gate Array

Daftar informasi gate yang sedang aktif pada request ini.

## $route Array

Daftar informasi route yang sedang aktif pada request ini.

## exists($name)

Mencaritahu jika router dengan nama `$name` terdaftar.

```php
/**
 * @param string $name Nama router yang akan di cari.
 * @return boolean true jika ada, false jika tidak ada.
 */
```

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