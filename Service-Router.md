Adalah service yang berhubungan dengan router. Service ini bisa dipanggil dari kontroler dengan perintah `$this->router->{method|property}`.

Property dan method yang terdaftar di router ini adalah:

## $gate Array

Daftar informasi gate yang sedang aktif pada request ini.

## $route Array

Daftar informasi route yang sedang aktif pada request ini.

## to($name[, $args=[]])

```php
/**
 * Menggenerasi URL ke suatu route
 * @param string $name Nama route yang akan digenerasi, harus sudah terdaftar di router.
 * @param array $args Daftar URL parameter yang akan di tempel ke url.
 * @notes Jike gate memiliki property host, maka fungsi ini akan menggenerasi absolute URL
 *     jika tidak, maka url yang digenerasi adalah relative URL.
 */
```