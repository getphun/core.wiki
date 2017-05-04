Adalah pelayan yang disediakan oleh modul yang bisa diakses dari kontroler dengan perintah `$this->{service-name}`. Semua service harus didaftarkan dari [konfigurasi modul](Konfigurasi-Modul) dengan property `_services` seperti contoh di bawah:

```php
// file ./modules/core/config.php ( Konfigurasi Module `core` )

return [
    ...
    '_services' => [
        'param' => 'Core\\Service\\Param.php'
    ]
    ...
];
```

Penamaan service yang didaftarkan harus menggunakan karakter `a-z, A-Z, 0-9`, dan harus diawali bukan dengan karakter `0-9`.

Pada contoh konfigurasi seperti di atas, service dari class `Core\\Service\\Param.php` akan di daftarkan dengan nama `param` sehingga bisa di akses dari kontroler dengan perintah `$this->param`.

Perlu diketahui bahwa system akan memanggil `$ctrl->$param = new $ClassName();` untuk membuat service.