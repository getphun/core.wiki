Routes adalah koleksi test url yang akan digunakan untuk menentukan handler mana yang akan dipanggil untuk melayani request. Routes yang akan digunakan akan bergantung pada [gate](Konfigurasi-Gate) yang terpilih.

Contoh di bawah adalah contoh pendaftaran route di file `./etc/config.php`:

```php
<?php
// ./etc/config.php

return [
    'name' => 'Phun',
    ...
    '_routes' => [
        'admin' => [
            '404' => [
                'handler' => 'AdminHome::notFound'
            ],
            'adminHome' => [
                'rule' => '/',
                'handler' => 'AdminHome::index'
            ],
            'adminUser' => [
                'rule' => '/user',
                'handler' => 'AdminUser::index'
            ]
        ],
        'site' => [
            '404' => [
                'handler' => 'SiteHome::notFound'
            ],
            'siteHome' => [
                'rule' => '/',
                'handler' => 'SiteHome::index'
            ],
            'sitePageSingle' => [
                'rule' => '/page/:slug',
                'priority' => 11,
                'handler' => 'SitePage::single'
            ],
            'sitePages' => [
                'rule' => '/page',
                'priority' => 10,
                'module' => 'site',
                'method' => 'PUT',
                'handler' => 'SitePage::index'
            ]
        ]
    ]
];
```

Group route yang akan di proses adalah group route yang cocok dengan [gate](Konfigurasi-Gate) yang sedang aktif. Pada contoh di atas, `site` dan `admin` adalah [gate](Konfigurasi-Gate) yang sebelumnya sudah harus terdaftar di [konfigurasi gate](Konfigurasi-Gate).

Kemudian di dalam masing-masing group terdapat nama router ( ex: `adminHome`, `siteHome`, `sitePageSingle` ). Pastikan nama route unik bahkan antar gate, kecuali route dengan nama `404`.

Route dengan nama 404 adalah route yang akan digunakan jika tidak ada route yang cocok pada gate tersebut sesuai dengan request user.

Masing-masing gate membutuhkan dua properti yaitu `rule` dan `handler`.

## rule
Properti `rule` berisi struktur path, boleh plain teks atau bersifat variabel jika diawali dengan `:`. Jika pada rule terdapat variable, maka nilai dari variable tersebut akan dikirim ke kontroller dengan nama sesuai dengan pendefinisian di rule. Sebagai contoh pada rule router `sitePageSingle`, nilai dari `:slug` adalah variable dan cocok dengan semua karakter kecuali `/`, dan akan dikirim ke kontroller dengan nama `slug` sehingga bisa diambil dengan perintah `$this->param->slug`.

Jika gate sudah mendefinisikan `path`, maka nilai `path` dari gate akan ditambahkan sebelum rule route. Contohnya, gate admin menggunakan path `/admin`, dan route `adminUser` menggunakan rule `/user`. Request yang cocok dengan route `adminUser` adalah `http://domain.com/admin/user`.

## handler
Adalah string yang berisi nama kontroller dan nama action pada kontroller tersebut yang akan dipanggil. Hilangkan suffix `Controller` pada nama kontroller, dan hilangkan suffix `Action` pada nama action. Sebagai contoh, untuk menangani suatu request diserahkan pada kontroller `AdminHomeController` dengan action `indexAction`, maka daftarkan dengan `AdminHome::index`.

Jika menggunakan namespace pada kontroller, maka ikutkan namespace pada handler. Contoh, request yang ditangani oleh kontroller `Core\Controller\AdminController` dengan action `singleAction` akan didaftarkan dengan teks `Core\\Controller\\Admin::single`.

## priority
Jika pada suatu kondisi route perlu di urutkan secara systematis, maka penambahan property `priority` mungkin bisa menjadi solusi. Route dengan priority paling tinggi akan ditest lebih dulu. Nilai standar priority masing-masing route adalah 1.000.000 jika tidak ditentukan di konfigurasi. Route dengan priority yang sama akan diurutkan berdasarkan urutan penulisan di file konfig.

## module
Adalah filter yang akan mengikutkan route tersebut hanya jika module lain terinstall. Filter ini digunakan jika route akan berfungsi jika module lain ada. Contoh penggunaanya adalah pada module `admin` dan `upload`, dimana module `upload` tidak mendefinisikan router, dan module `admin` mendefinisikan route upload tapi hanya boleh digunakan jika module `upload` juga terinstall.

## method
Adalah filter request method. Route akan cocok jika request method sama dengan nilai ini. Atau jika nilai property `method` adalah `ANY` atau tidak di-set, maka semua method akan diterima.