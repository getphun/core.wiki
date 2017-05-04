Service yang menangani semua urusan dengan cache. Service ini bisa diakses dari kontroler dengan perintah `$this->cache->{method}`.

Service ini akan menyimpan dan mencari cache file dari `./etc/cache`. Beberapa method yang ada di service cache adalah:

## save($name, $content, $expiration)

```php
/**
 * Menyimpan atau mengupdate cache yang sudah ada.
 * @param string $name Nama cache
 * @param mixed $content Data cache, konten akan di `serialize`.
 * @param integer $expiration Total waktu cache disimpan dalam satuan detik.
 */
```

## get($name)

```php
/**
 * Mengambil nilai suatu cache
 * @param string $name Nama cache
 */
```