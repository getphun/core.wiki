Adalah service yang menangani semua hal yang berurusan dengan response. Service ini bisa diakses dari kontroler dengan perintah `$this->res->{method}`.

Beberapa method yang tedaftar di service ini adalah:

1. [addContent](#addcontenttext)
1. [addCookie](#addcookiename-value-expiration)
1. [addHeader](#addheadername-content)
1. [cache](#cachetime)
1. [redirect](#redirecturl-code302)
1. [render](#rendergate-view-params)
1. [send](#sendcontentnull-headers)

## addContent($text)

Menambahkan konten ke dalam output tanpa mengurangi konten yang sudah ada.

```php
/**
 * @param string $text Teks yang akan ditambahkan ke output.
 */
```

## addCookie($name, $value, $expiration)

Menambahkan cookie baru, khusus untuk request pertama saja, request dari cache tidak lagi mendapat set cookie.

```php
/**
 * @param string $name Nama cookie
 * @param string $value Nilai cookie
 * @param integer $expiration Expired dalam satuan detik.
 */
```

## addHeader($name, $content)

Menambahkan header ke response

```php
/**
 * @param string $name nama header
 * @param string|array $content Konten header
 */
```

## cache($time)

Cache output. Fungsi ini akan menggenerasi cache untuk request ini, dengan menset cache output, request selanjutnya dengan struktur url yang sama akan mengambil dari cache yang ada.

```php
/**
 * @param integer time Total lamanya output dicache dalam satuan detik.
 */
```

## redirect($url, $code=302)

Redirect ke URL lain

```php
/**
 * @param string $url Target redirect URL.
 * @param integer $code Redirect HTTP status code. Nilai standar adalah 302
 */
```

## render($gate, $view, $params)

Render view file dan tambahkan ke content output

```php
/**
 * @param string $gate Gate/template yang akan digunakan.
 * @param string $view View yang akan digunakan tanpa extensi `.phtml`.
 * @param array $params Data yang akan dikirim ke view.
 */
```

## send($content=null, $headers=[])

Mengirim konten ke user dan keluar dari aplikasi. Jika nilai `$content` diisi, maka semua nilai yang diset melalui
setcontent, addContent, atau render akan dihapus.

Jika parameter `$header` diisi, maka semua header dengan nama yang sama sebelumnya akan ditindih, dan digantikan
dengan nilai baru dari parameter ini.

```php
/**
 * @param string $content Konten yang akan di kirim.
 * @param array headers Header yang akan dikirim berbarengan dengan konten.
 */
```