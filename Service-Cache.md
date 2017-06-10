Service yang menangani semua urusan dengan cache. Service ini bisa diakses dari kontroler dengan perintah `$this->cache->{method}`.

Service ini akan menyimpan dan mencari cache file dari `./etc/cache`. Beberapa method yang ada di service cache adalah:

1. [get](#getname)
1. [getOutputName](#getoutputname)
1. [remove](#removename)
1. [removeOutput](#removeoutputurl)
1. [save](#savename-content-expiration)
1. [save_output](#save_outputres-expiration)
1. [total](#total)
1. [truncate](#truncate)

## get($name)

Mengambil nilai suatu cache

```php
/**
 * @param string $name Nama cache
 */
```

## getOutputName()

Mengambil nama output cache dari request yang sedang berlangsung.

## remove($name)

Menghapus cache berdasarkan nama

```php
/**
 * @param string $name Nama cache
 */
```

## removeOutput($url)

Menghapus output cache.

```php
/**
 * @param string $url Absolut URL output, termasuk query string jika ada.
 */
```

## save($name, $content, $expiration)

Menyimpan atau mengupdate cache yang sudah ada.

```php
/**
 * @param string $name Nama cache
 * @param mixed $content Data cache, konten akan di `serialize`.
 * @param integer $expiration Total waktu cache disimpan dalam satuan detik.
 */
```

## save_output($res, $expiration)

Menset cache untuk response yang sedang berlangsung. Fungsi ini akan menggunakan fungsi getOutputName() untuk menggenerasi nama cache.

```php
/**
 * @param array $res response yang memiliki property `headers` dan `content`.
 * @param integer $expiration Total lamanya cache akan disimpan dalam satuan detik.
 */
```

## total()

Mengambil jumlah cache yang tersimpan

```php
/**
 * @return integer total cache
 */
```

## truncate()

Menghapus semua cache yang ada. Fungsi ini tidak memiliki parameter, dan pun tidak mengembalikan nilai apa-apa.