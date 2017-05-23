Adalah service yang menyediakan data-data request. Service ini bisa diakses dari controller dengan perintah `$this->req->{action|param}`.

Beberapa property dan method yang terdefinisi di service ini adalah:

1. [$method](#method-string)
1. [$uri](#uri-string)
1. [$url](#url-string)
1. [get](#getname-defnull)
1. [getcookie](#getcookiename-defnull)
1. [getfile](#getfilename)
1. [getip](#getip)
1. [getpost](#getpostname-defnull)
1. [getquery](#getqueryname-defnull)
1. [getserver](#getservername-defnull)
1. [isajax](#isajax)

## $method String

Request method yang sedang terjadi. Nilai yang dikembalikan sesuai dengan `$_SERVER['REQUEST_METHOD']`.

## $uri String

URI request yang sedang tarjadi dengan penghilangan URL Query.

## $url String

Full URL request yang sedang terjadi.

## get($name, $def=null)

Mengambil request paremeter secara berurutan dari `$_GET`, `$_POST`, dan `$_FILES`. Jika semuanya null, maka nilai `$def` akan dikembalikan.

## getCookie($name, $def=null)

Mengambil nilai cookie yang terdaftar, atau sama dengan nilai `$_COOKIE[$name]`. Jika cookie tidak ditemukan, maka nilai `$def` akan dikembalikan.

## getFile($name)

Mengambil file yang di-upload user, atau sama dengan `$_FILES[$name]`.

## getIP()

Berusaha mengambil IP user dari http header. Data diambil dari header berikut secara berurutan:

1. HTTP_CLIENT_IP
1. HTTP_X_FORWARDED_FOR
1. HTTP_X_FORWARDED
1. HTTP_FORWARDED_FOR
1. HTTP_FORWARDED
1. REMOTE_ADDR

## getPost($name, $def=null)

Mengambil request parameter POST, atau sama dengan `$_POST[$name]`. Jika POST tidak ditemukan, maka nilai dari `$def` akan dikembalikan.

## getQuery($name, $def=null)

Mengambil URL query atau sama dengan `$_GET[$name]`. Jika tidak ada query ditemukan, maka nilai `$def` akan dikembalikan.

## getServer($name, $def=null)

Mengambil nilai global variable SERVER, atau sama dengan `$_SERVER[$name]`. Jika variable tidak ditemukan, maka nilai `$def` akan dikembalikan.

## isAjax()

Mengecek jika request dibuat dengan ajax.