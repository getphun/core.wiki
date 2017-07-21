Framework ini memiliki beberapa fungsi global yang adalah miliki modul `core`. Fungsi-fungsi ini didefinisikan di file `./modules/core/helper/devel.php`.

1. [alt](#altargarg1)
1. [autoload_class_existsname](#autoload_class_existsname)
1. [calculate_pagination](#calculate_pagination)
1. [deb](#debargarg1)
1. [group_by_prop](#group_by_proparr-prop)
1. [hs](#hsstr)
1. [is_dev](#is_dev)
1. [is_indexed_array](#is_indexed_arrayarr)
1. [module_exists](#module_existsname)
1. [object_replace](#object_replaceorigin-new)
1. [prop_as_key](#prop_as_keyarr-prop)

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

## autoload_class_exists($name)

Mengecek jika suatu autoload class terdaftar.

```php
$exists = autoload_class_exists('User\\Model\\User');
```

## calculate_pagination()

Adalah fungsi yang bertugas menghitung dan menggenerasi pagination.

```php
/**
 * @param integer $page Adalah halaman sekarang, dimulai dari 1.
 * @param integer $rpp Adalah total item per halaman.
 * @param integer $total Adalah total semua item.
 * @param integer $pts Adalah total pagination link yang akan ditampilkan. Default 10.
 * @param array $conds Adalah tambahan query string pada link. Default [].
 * @param string $prev_label adalah label yang akan digunakan untuk tombol prev. Default &#171;.
 * @param string $next_label adalah label yang akan digunakan untuk tombol next. Default &#187;.
 * @return array label-link pair
 */

$pages = calculate_pagination(1, 12, 20);
deb($pages);
// Array
// (
//     [&#171;] => #
//     [1] => #
//     [2] => ?page=2
//     [&#187;] => ?page=2
// )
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

## object_replace($origin, $new)

Mengubah atau menambah nilai properti object `$origin` dengan properti dari `$new`. Fungsi ini hampir sama dengan fungsi `array_replace` dengan data sumber object.

## prop_as_key($arr, $prop)

Menjadikan properti array menjadi array key.