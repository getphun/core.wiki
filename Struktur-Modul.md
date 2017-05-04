Semua modul disimpan di folder `./modules` dengan nama modul sebagai nama folder nya. Pada dasarnya setiap modul boleh menyimpan file/folder dimana saja di dalam aplikasi, khusus untuk file [konfigurasi modul](Konfigurasi-Modul) harus disimpan di folder `modules/[nama-module]/config.php`.

Semua file/folder modul harus diregistrasikan di file [konfigurasi modul](Konfigurasi-Modul) beserta rule-rule nya. Tidak ada spesifikasi khusus bagaimana file/folder suatu modul harus distrukturkan. Tapi untuk menjaga kesamaan antar masing-masing module, maka struktur di bawah sebaiknya digunakan:

```
/
    modules/
        [nama-module]/
            config.php
            controller/
                [module]Controller.php
            model/
                [Model].php
            library/
                [Library].php
            service/
                [Service].php
            provider/
                [Provider].php
            [etc]/
                [etc].php
```

Selain itu, masing-masing library modul sangat disarankan menggunakan namespace seperti di bawah:

1. controller `ModuleName\Controller`
1. model `ModuleName\Model`
1. library `ModuleName\Library`
1. service `ModuleName\Service`
1. provider `ModuleName\Provider`
1. etc...

Tidak ada keharusan menggunakan struktur namespace seperti di atas, tapi sangat disarankan seandainya dimasa sepan autoloader class ingin ditingkatkan agar masing-masing class tidak perlu didaftarkan di file [konfigurasi module](Konfigurasi-Modul).

## Penamaan Modul

1. Pastikan nama modul memang uniq dari modul-modul yang sudah pernah ada.
1. Semua harus menggunakan huruf kecil
1. Karakter yang boleh digunakan untuk nama modul adalah `a-z,0-9,-`.
1. Masing-masing kata harus dipisahkan dengan `-`.