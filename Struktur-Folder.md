Di bawah adalah struktur folder framework Phun:

```
/
    etc/
        cache/
        log/
        .env
        config.php
    modules/
        core/
            controller/
                HomeController.php
            helper/
                devel.php
            library/
                Router.php
            config.php
            Phun.php
    theme/
        site/
            static/
            index.phtml
    .htaccess
    index.php
```
**./etc**  
Semua file-file lain-lain yang bersifat global disimpan disini.

**./etc/cache**  
Adalah tempat penyimpanan cache file.

**./etc/log**
Adalah tempat penyimpanan semua log.

**./etc/.env**  
File tempat menyimpan ENVIRONMENT aplikasi. Jika isi file ini adalah `development`, maka semua error pada source-code akan ditampilkan ke browser dan cache tidak digunakan. Selain itu, semua pesan error akan dihilangkan, dan jika cache ada, maka cache akan digunakan.

**./etc/config.php**  
Adalah [konfigurasi global aplikasi](Konfigurasi-Aplikasi).

**./modules**  
Semua module disimpan di folder ini. Anak dari folder `module` hanya boleh folder yang adalah nama modul.

**./modules/core**  
Adalah folder tempat semua file-file milik modul `core` disimpan.

**./modules/core/controller**  
Adalah folder tempat semua file-fil kontroller milik modul `core` disimpan.

**./modules/core/controller/HomeController.php**  
Adalah kontroller bawaan. Pada kebanyakan kasus aplikasi, file ini mungkin tidak akan pernah digunakan.

**./modules/core/helper**  
Adalah tempate semua file-file helper milik modul `core` disimpan.

**./modules/core/helper/devel.php**  
Adalah file helper milik modul `core` yang menyimpan beberapa fungsi global.

**./modules/core/library**  
Adalah folder tempate menyimpan semua library milik modul `core`.

**./modules/core/library/Router.php**  
Adalah library milik modul `core` yang bertugas menangani matching request.

**./modules/core/config.php**  
Adalah file konfigurasi module `core`.

**./modules/core/Phun.php**  
Adalah framework Phun bootstrap.

**./theme**  
Semua template website akan disimpan di sini. Nama template harus sama dengan nama [gate](Konfigurasi-Gate) yang sedang aktif.

**./theme/site**  
Adalah folder tempat pemnyimpanan semua file-file theme untuk request dari [gate](Konfigurasi-Gate) `site`.

**./theme/site/static**  
Adalah folder tempat penyimpanan semua file aset ( js, css, gambar ) untuk semua request dari [gate](Konfigurasi-Gate) `site`.

**./theme/site/index.phtml**  
Semua file template yang adalah file php harus disimpan dengan ekstensi `.phtml`.

**./index.php**  
Adalah file yang memanggil bootstrap. File ini akan terupdate jika module `code` di-update.

**./.htaccess**  
Standar apache htaccess file.