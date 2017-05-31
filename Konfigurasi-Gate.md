Gate adalah ketentuan pertama darimana user datang. Template yang digunakan pada masing-masing request juga secara otomatis diambil dari nama gate. Dalam suatu website, ada kemungkinan beberapa gate seperti site, admin, api, microsite, dan lain-lain.

Masing-masing gate biasanya dibedakan berdasarkan domain, atau path. Contoh, gate `admin` menggunakan prefix path `/admin` sehingga semua request yang awalan path-nya adalah `/admin` akan dianggap gate `admin`, dan akan menggunakan template dari folder `./theme/admin`. Jika halaman tidak ditemukan, maka akan menggunakan handler dari router gate `admin/404`. Contoh kedua adalah gate microsite dengan menggunakan hostname `:micro.HOST` sehingga semua request dengan hostname seperti `something.hostname.com` akan dianggap gate microsite.

Semua gates pada sebuah aplikasi ditentukan di file `./etc/config.php`. Filter yang dikenali gate adalah domain dan prefix path.

Masing-masing gate akan di proses dari yang paling pertama didaftarkan. Dan jika suatu gate berhasil ditemukan, gate yang lain tidak akan di proses.

Contoh di bawah adalah cara mendaftarkan gate di file `./etc/config.php`:

```php
<?php

return [
    ...,
    '_gates' => [

        'video' => [
            'host' => 'video.HOST',
            'path' => '/'
        ],

        'audio' => [
            'host' => 'audio.website.com',
            'path' => '/'
        ],

        'micro' => [
            'host' => ':name.HOST',
            'path' => '/'
        ],

        'admin' => [
            'path' => '/admin'
        ],

        'site' => [
            'path' => '/'
        ]

    ]
];
```

Property `path` adalah wajib, sementara property `host` bersifat optional. Jika property `host` tidak diisi, maka semua host akan dianggap cocok. Walaupun properti `host` optional, sangat disarankan mengisi properti ini agar generasi sitemap menggunakan absolute URL.

Jika dalam property `host` terdapat teks `HOST`, maka nilai tersebut akan diubah secara otomatis menjadi nilai yang sama dengan property `host` pada [konfigurasi aplikasi](Konfigurasi-Aplikasi).

Melihat contoh pendaftaran gate di atas, maka bisa ditarik kesimpulan seperti berikut:

1. Semua request dari domain `http://video.domain.com/` akan dianggap gate `video`.
1. Semua request dari domain `http://audio.domain.com/` akan dianggap gate `audio`.
1. Semua request dari domain `http://[apa-saja].domain.com/` akan dianggap gate `micro`. Karena `host` gate ini memiliki variable selector dengan nama `:name`, maka nilai dari selector tersebut akan dikirim ke controller dengan nama `name` dan bisa diakses dari kontroller dengan perintah `$this->param->name`.
1. Semua request dari domain apa saja dan dengan prefix path ( ex: `http://domain.com/admin/lorem` ) akan masuk ke gate admin.
1. Semua request dari domain apa saja dan path apa saja akan masuk ke gate `site`.

Masing-masing gate akan di proses secara berurutan, sehingga jika dalam urutan ditemukan gate yang cocok, maka gate selanjutnya tidak lagi di proses.