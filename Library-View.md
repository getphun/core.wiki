Adalah bagian yang bekerja pada file template. Library ini bisa dipanggil dengan `$this` dari setiap file template.

Semua service bisa dipanggil dari library View dengan perintah yang sama ketika berada di kontroler, `$this->{service-name}`.

Selain itu, View juga memiliki beberapa method yang bisa dipanggil dari template:

## asset($file)

```php
/**
 * Menggenerasi url ke static file theme. Static file theme adalah semua file
 *     yang berada di folder `./theme/[gate]/static`.
 * @param string $file relative path ke file dari folder static tanpa awalan `/`.
 * @return relative path ke static file.
 */
```

## partial($view[, $params=[]])

```php
/**
 * Adalah fungsi untuk menambahkan file theme lain yang masih dalam satu gate
 *     dengan template yang sedang di render.
 * @param string $view Nama view yang ingin ditambahkan tanpa awalan `/` dan tanpa ektensi
 * @param array $params Tambahan data yang akan dikirim ke view.
 */
```