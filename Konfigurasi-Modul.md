Semua modul harus memiliki file konfigurasi, yang disimpan di folder modul yaitu `./modules/[nama-modul]/config.php`. Menempatkan file konfigurasi di tempat yang lain akan mengakibatkan system error.

Contoh di bawah adalah contoh sederhana isi file konfigurasi modul:

```php
<?php

return [
    '__name'    => 'core',
    '__version' => '0.0.1',
    '__git'     => 'https://github.com/phun/core',
    
    '__files'   => [
        'modules/core'  => ['install', 'remove', 'update'],
        'index.php'     => ['install', 'remove', 'update'],
        'etc'           => ['install', 'remove'],
        '.htaccess'     => ['install', 'remove'],
    ],

    '__dependencies' => [
        'core',
        'lib-mysql',
        'lib-formatter'
    ],
    
    '_services' => [
        'param'     => 'Core\\Library\\Param',
        'req'       => 'Core\\Library\\Request',
        'res'       => 'Core\\Library\\Response'
    ],
    '_autoload' => [
        'classes' => [
            'Core\\Library\\Router'     => 'modules/core/library/Router.php',
            'Core\\Library\\Param'      => 'modules/core/library/Param.php',
            'Core\\Library\\Request'    => 'modules/core/library/Request.php',
            'Core\\Controller\\HomeController'    => 'modules/core/controller/HomeController.php'
        ],
        'files'   => [
            'core-helper-devel' => 'modules/core/helper/devel.php'
        ]
    ]
    
];
```

Properti yang harus ada adalah:

**__name**  
Nama modul, harus sama dengan nama folder di mana dia disimpan.

**__version**  
Versi modul.

**__git**  
Git repository modul.

**__files**  
Daftar semua file milik modul ini dan rule nya. Key dari array ini adalah path ke file nya relative ke basepath aplikasi. Value dari array nya rule kapan file-file ini digunakan dengan type array. Type rule yang dikenali sampai saat ini adalah `install`, `update`, dan `remove`. File dengan rule `install` akan diikutkan pada saat prosese instalasi module, rule `update` akan ikut terupdate ketika modul di update, dan rule `remove` menentukan jika file/folder tersebut akan ikut dihapus ketika modul dihapus.

Jika key dari array adalah folder, semua isi file akan menggunakan rule yang sama dengan folder nya. Jika suatu file memiliki rule `['install']` saja, maka ketika modul dihapus, file tersebut akan tetap ada di aplikasi.

**__dependencies**  
Adalah daftar modul lain yang dibutuhkan modul ini agar bisa berjalan dengan baik. Pada dasarnya, semua module akan membutuhkan module `core`.

**_services**  
Adalah daftar service yang akan didaftarkan pada aplikasi dimana key array adalah nama service yang akan didaftarkan, dan nilainya adalah class yang akan di panggil ketika service dipanggil. Seperti contoh di atas, service `param` bisa dipanggil dari controller dengan perintah `$this->param`.

**_autoload**  
Adalah daftar file/class yang akan diload jika dibutuhkan, kecuali untuk key `files`, akan selalu di load ketika system start.

---

Konfigurasi lainnya akan ditambahkan ke dalam konfigurasi global sehingga bisa di akses dari controller dengan perintah `$this->config->[config-name]`.

Perlu diketahui bahwa semua konfigurasi modul akan di-cache dan disimpan di file `./etc/cache/config.php`. Masing-masing konfigurasi module digabungkan dengan fungsi `array_replace_recursive` dengan penghilangan konfigurasi dengan nama yang diawali dengan `__`.