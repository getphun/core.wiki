Semua konfigurasi global aplikasi disimpan di file `etc/config.php`. File ini diharapkan mengembalikan data dengan type `array` dengan minimal konfigurasi seperti di bawah. Masing-masing modul mungkin membutuhkan konfigurasi-konfigurasi tambahan di file ini.

```php
<?php
/**
 * Application config
 * @package core
 * @version 0.0.1
 * @upgrade false
 */

return [
    'name' => 'Phun',
    'version' => '0.0.1',
    'host' => 'cms.phu',
    'timezone' => 'Asia/Jakarta',
    'install' => '2017-06-31 13:07:00',

    '_gates' => [
        'site' => [
            'host' => 'HOST',
            'path' => '/'
        ]
    ],

    '_routes' => [
        'site' => [
            '404' => [
                'handler' => 'Core\\Controller\\Home::notFound'
            ],
            'siteHome' => [
                'rule' => '/',
                'handler' => 'Core\\Controller\\Home::index'
            ]
        ]
    ]
];
```

## name
Adalah nama aplikasi, nilai dari property ini akan digunakan di berbagai kebutuhan.

## version
Versi aplikasi, untuk sementara nilai dari properti ini tidak digunakan, hanya untuk kebutuhan developer saja.

## host
Adalah hostname default website. Nilai ini harus ada dan hanya hostname saja tanpa akhiran `/` dan tanpa awalah `http(s)://`.

## timezone
Adalah timezone yang akan digunakan pada aplikasi.

## install

Adalah timestamp kapan aplikasi ini mulai beroperasi, mungkin akan dibutuhkan dalam berbagai operasi. Format yang digunakan adalah `Y-m-d H:i:s` jika menggunakan fungsi `date` PHP.

## _gates
Adalah semua gates yang dikenali aplikasi beserta rules nya. Lebih lengkap tentang konfigurasi ini ada di [konfigurasi gates](Konfigurasi-Gate).

## _routes
Adalah semua routes yang dikenali aplikasi beserta rules dan handler nya. Lebih lengkap tentang konfigurasi ini ada di [konfigurasi route](Konfigurasi-Router).