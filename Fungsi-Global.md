Framework ini memiliki beberapa fungsi global yang adalah miliki modul `core`. Fungsi-fungsi ini didefinisikan di file `./modules/core/helper/devel.php`.

## alt([$arg[,$arg1,...]])

Mengambil nilai yang bukan *falsy* dari semua argument yang diberikan secara berurutan.

```php
$l = false;
$m = 0;
$n = null;
$o = 1;
$p = 2;

$result = alt($l, $m, $n, $o, $p); // $result == 1
```

## deb([$arg[,$arg1,...]])

Debug semua variable yang diberikan, dan `exit` aplikasi. Fungsi ini cocok untuk mengetaui nilai suatu variable.

```php
$l = get_from_somewhere_else();

deb($l);
```

## group_by_prop($arr, $prop)

Fungsi yang mengelompokan masing-masing anggota array kedalam suatu kelompok yang sama sesuai dengan suatu properti array. Fungsi ini akan mengembalikan anggota array dalam format `object`.

## hs($str)

Shorthand untuk `htmlspecialchars($str, ENT_QUOTES)`.

## is_dev()

Shorthand untuk `ENVIRONMENT === 'development'`. Mengecek jika environment aplikasi adalah `development`. Nilai pengembalian fungsi ini selalu sama dengan isi dari file `./etc/.env`.

## is_indexed_array($arr)

Mengecek jika suatu array adalah indexed array.

## module_exists($name)

Mengecek jika folder suatu modul ada di folder `./modules`.