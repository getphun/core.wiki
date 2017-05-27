Adalah service yang menangani semua hal yang berurusan dengan response. Service ini bisa diakses dari kontroler dengan perintah `$this->res->{method}`.

Beberapa method yang tedaftar di service ini adalah:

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
 * @param integer time Total lamanya output dicache dalam detik.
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
 * @param string $gate Gate/template yang akan digunakan, template yang akan digunakan 
 *     adalah folder `./theme/[gate]`.
 * @param string $view View yang akan digunakan tanpa extensi `.phtml`. Jangan awali dengan '/'
 *     dan jangan akhiri dengan extensi file.
 * @param array $params Data yang akan dikirim ke view.
 */
```

## send($content=null, $headers=[])

Mengirim konten ke user.

```php
/**
 * @param string $content Konten yang akan di kirim. Jika arg ini di-set, maka nilai
 *    konten yang di-set sebelumnya melalui setContent, addContent, atau render akan
 *    ditindih. Jika nilai ini NULL, maka konten yang sebelumnya di-set akan digunakan.
 * @param array headers Header yang akan dikirim berbarengan dengan konten. Semua header
 *    sebelumnya akan dihilangkan dan digantikan dengan header ini. Jika nilai ini null,
 *    maka header sebelumnya akan digunakan.
 */
```