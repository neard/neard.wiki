<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->


- [Where is the source code of neard.exe ?](#where-is-the-source-code-of-neardexe-)
- [Could not execute menu item (internal error)](#could-not-execute-menu-item-internal-error)
- [http.exe missing MSVCR100.dll](#httpexe-missing-msvcr100dll)
- [Apache error 41d](#apache-error-41d)
- [Unable to load dynamic library php_imagick.dll](#unable-to-load-dynamic-library-php_imagickdll)
- [How to use MySQL and MariaDB simultaneously ?](#how-to-use-mysql-and-mariadb-simultaneously-)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

### Where is the source code of neard.exe ?

`neard.exe` is based on [Aestan Tray Menu 1.6.2](http://obroekma.home.xs4all.nl/aetraymenu/).<br />
You can download the source code here : [aetraymenu_src.zip](http://obroekma.home.xs4all.nl/aetraymenu/aetraymenu_src.zip)<br />
Neard uses the exe and the ini file to generate the tray menu.

### Could not execute menu item (internal error)

[[img/aestan-could-not-execute-20160424.png]]

Neard tray icon is based on [Aestan Tray Menu](https://obroekma.home.xs4all.nl/aetraymenu/).<br />

There are several cases to reproduce this error :
* Execute multiple actions at the same time.
* Do not wait for an action ends.
* A procedure error with Neard based on `neard.ini` file.

For the last case you will have to [create an issue](https://github.com/crazy-max/neard/issues/new).

### http.exe missing MSVCR100.dll

[[img/http-msvcr100-dll-20160424.png]]

This error occurs because you probably have not installed the latests [Neard Visual C++ Redistributables Package](https://github.com/crazy-max/neard-misc#visual-c-redistributables-package).

### Apache error 41d

[[img/apache-error-41d-20160424.png]]

See [http.exe missing MSVCR100.dll](#httpexe-missing-msvcr100dll)

### Unable to load dynamic library php_imagick.dll

[[img/unable-to-load-php-imagick-20160424.png]]

See [http.exe missing MSVCR100.dll](#httpexe-missing-msvcr100dll)

### How to use MySQL and MariaDB simultaneously ?

By default MySQL is started on port 3306 and MariaDB on port 3307.<br />
Here is an example using PDO to access a database named `wordpress` installed on MySQL and MariaDB :
```php
$mysql = new PDO('mysql:host=127.0.0.1;port=3306;dbname=wordpress', 'root', '');
$mysqlStmt = $mysql->query("SELECT * FROM wp_comments");
var_dump($mysqlStmt->fetchAll(PDO::FETCH_ASSOC));

$mariadb = new PDO('mysql:host=127.0.0.1;port=3307;dbname=wordpress', 'root', '');
$mariadbStmt = $mariadb->query("SELECT * FROM wp_comments");
var_dump($mariadbStmt->fetchAll(PDO::FETCH_ASSOC));
```
