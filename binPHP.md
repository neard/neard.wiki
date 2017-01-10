# PHP [![](img/github-20160508.png)](https://github.com/crazy-max/neard-bin-php) [![](img/rss-20160508.png)](https://github.com/crazy-max/neard-bin-php/releases.atom)

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

- [About](#about)
- [Installation](#installation)
- [Compatibility table](#compatibility table)
- [Additionnal extensions](#additionnal extensions)
- [Releases](#releases)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## About

**PHP** a server-side scripting language designed for web development including PEAR and extra extensions.

* http://windows.php.net/

## Installation

* Download and install [Neard](https://github.com/crazy-max/neard).
* If you already have installed Neard, stop it.
* Download [a PHP bundle](#latest) (check [compatibility table](#compatibility-table) first).
* Use a file archiver that supports [7z format](http://www.7-zip.org/7z.html) like [7zip](http://www.7-zip.org/) and extract the archive in `neard\bin\php\`.

Directory structure example :
```
[-] neard
 | [-] bin
 |  | [-] php
 |  |  | [-] php5.3.13
 |  |     | neard.conf
 |  |  | [-] php5.6.14
 |  |     | neard.conf
 ```

* Start Neard.
* Switch to the PHP version you have extracted on Neard :

![](img/bins/php/switchVersion-20151214.png)

* If you have the [[warning icon|FAQ#warning-icon-in-apache--php-versions-menu-]] on your PHP version, **you will have to switch the Apache version first**.

## Compatibility table

|               | Apache 2.2.x                | Apache 2.4.x                |
| ------------- |:---------------------------:|:---------------------------:|
| **PHP 5.2.x** | ![OK](img/ok-20151214.png)  | ![NOK](img/ko-20151214.png) |
| **PHP 5.3.x** | ![OK](img/ok-20151214.png)  | ![OK](img/ok-20151214.png)  |
| **PHP 5.4.x** | ![OK](img/ok-20151214.png)  | ![OK](img/ok-20151214.png)  |
| **PHP 5.5.x** | ![NOK](img/ko-20151214.png) | ![OK](img/ok-20151214.png)  |
| **PHP 5.6.x** | ![NOK](img/ko-20151214.png) | ![OK](img/ok-20151214.png)  |
| **PHP 7.0.x** | ![NOK](img/ko-20151214.png) | ![OK](img/ok-20151214.png)  |
| **PHP 7.1.x** | ![NOK](img/ko-20151214.png) | ![OK](img/ok-20151214.png)  |

## Additionnal extensions

|                  | PHP 5.2.x                   | PHP 5.3.x                   | PHP 5.4.x                   | PHP 5.5.x                   | PHP 5.6.x                   | PHP 7.x.x                   |
| ---------------- |:---------------------------:|:---------------------------:|:---------------------------:|:---------------------------:|:---------------------------:|:---------------------------:|
| **php_apc**      | ![NO](img/ko-20151214.png)  | ![YES](img/ok-20151214.png) | ![YES](img/ok-20151214.png) | ![NO](img/ko-20151214.png)  | ![NO](img/ko-20151214.png)  | ![NO](img/ko-20151214.png)  |
| **php_imagick**  | ![NO](img/ko-20151214.png)  | ![YES](img/ok-20151214.png) | ![YES](img/ok-20151214.png) | ![YES](img/ok-20151214.png) | ![YES](img/ok-20151214.png) | ![YES](img/ok-20151214.png) |
| **php_memcache** | ![YES](img/ok-20151214.png) | ![YES](img/ok-20151214.png) | ![YES](img/ok-20151214.png) | ![YES](img/ok-20151214.png) | ![YES](img/ok-20151214.png) | ![YES](img/ok-20151214.png) |
| **php_ssh2**     | ![NO](img/ko-20151214.png)  | ![YES](img/ok-20151214.png) | ![YES](img/ok-20151214.png) | ![YES](img/ok-20151214.png) | ![YES](img/ok-20151214.png) | ![YES](img/ok-20151214.png) |
| **php_vld**      | ![NO](img/ko-20151214.png)  | ![YES](img/ok-20151214.png) | ![YES](img/ok-20151214.png) | ![YES](img/ok-20151214.png) | ![YES](img/ok-20151214.png) | ![NO](img/ko-20151214.png)  |

## Releases

![*](img/star-20151214.png) : Default bundle on Neard.

### Latest

| Version    | Release date | Neard compatibility | Download |
| ---------- |:------------:|:-------------------:|:--------:|
| **5.2.17** | 2011/01/06 | >= 1.0.16 | [neard-php-5.2.17-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-5.2.17-r11.7z) |
| **5.3.13** ![*](img/star-20151214.png) | 2012/05/08 | >= 1.0.16 | [neard-php-5.3.13-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-5.3.13-r11.7z) |
| **5.3.28** | 2013/12/12 | >= 1.0.16 | [neard-php-5.3.28-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-5.3.28-r11.7z) |
| **5.3.29** | 2014/08/14 | >= 1.0.16 | [neard-php-5.3.29-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-5.3.29-r11.7z) |
| **5.4.16** | 2013/06/06 | >= 1.0.16 | [neard-php-5.4.16-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-5.4.16-r11.7z) |
| **5.4.26** | 2014/03/06 | >= 1.0.16 | [neard-php-5.4.26-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-5.4.26-r11.7z) |
| **5.4.30** | 2014/06/26 | >= 1.0.16 | [neard-php-5.4.30-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-5.4.30-r11.7z) |
| **5.4.31** | 2014/07/24 | >= 1.0.16 | [neard-php-5.4.31-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-5.4.31-r11.7z) |
| **5.4.40** | 2015/04/16 | >= 1.0.16 | [neard-php-5.4.40-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-5.4.40-r11.7z) |
| **5.4.45** | 2015/09/03 | >= 1.0.16 | [neard-php-5.4.45-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-5.4.45-r11.7z) |
| **5.5.10** | 2014/03/06 | >= 1.0.16 | [neard-php-5.5.10-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-5.5.10-r11.7z) |
| **5.5.14** | 2014/06/26 | >= 1.0.16 | [neard-php-5.5.14-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-5.5.14-r11.7z) |
| **5.5.16** | 2014/08/21 | >= 1.0.16 | [neard-php-5.5.16-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-5.5.16-r11.7z) |
| **5.5.24** | 2015/04/16 | >= 1.0.16 | [neard-php-5.5.24-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-5.5.24-r11.7z) |
| **5.5.30** | 2015/10/01 | >= 1.0.16 | [neard-php-5.5.30-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-5.5.30-r11.7z) |
| **5.5.31** | 2016/01/06 | >= 1.0.16 | [neard-php-5.5.31-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-5.5.31-r11.7z) |
| **5.5.32** | 2016/02/04 | >= 1.0.16 | [neard-php-5.5.32-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-5.5.32-r11.7z) |
| **5.5.34** | 2016/03/30 | >= 1.0.16 | [neard-php-5.5.34-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-5.5.34-r11.7z) |
| **5.5.35** | 2016/04/28 | >= 1.0.16 | [neard-php-5.5.35-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-5.5.35-r11.7z) |
| **5.5.36** | 2016/05/25 | >= 1.0.16 | [neard-php-5.5.36-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-5.5.36-r11.7z) |
| **5.5.37** | 2016/06/23 | >= 1.0.16 | [neard-php-5.5.37-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-5.5.37-r11.7z) |
| **5.5.38** | 2016/07/20 | >= 1.0.16 | [neard-php-5.5.38-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-5.5.38-r11.7z) |
| **5.6.0**  | 2014/08/28 | >= 1.0.16 | [neard-php-5.6.0-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-5.6.0-r11.7z) |
| **5.6.8**  | 2015/04/16 | >= 1.0.16 | [neard-php-5.6.8-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-5.6.8-r11.7z) |
| **5.6.14** | 2015/10/01 | >= 1.0.16 | [neard-php-5.6.14-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-5.6.14-r11.7z) |
| **5.6.16** | 2015/11/26 | >= 1.0.16 | [neard-php-5.6.16-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-5.6.16-r11.7z) |
| **5.6.17** | 2016/01/06 | >= 1.0.16 | [neard-php-5.6.17-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-5.6.17-r11.7z) |
| **5.6.18** | 2016/02/04 | >= 1.0.16 | [neard-php-5.6.18-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-5.6.18-r11.7z) |
| **5.6.20** | 2016/04/01 | >= 1.0.16 | [neard-php-5.6.20-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-5.6.20-r11.7z) |
| **5.6.21** | 2016/04/28 | >= 1.0.16 | [neard-php-5.6.21-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-5.6.21-r11.7z) |
| **5.6.22** | 2016/05/26 | >= 1.0.16 | [neard-php-5.6.22-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-5.6.22-r11.7z) |
| **5.6.23** | 2016/06/22 | >= 1.0.16 | [neard-php-5.6.23-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-5.6.23-r11.7z) |
| **5.6.26** | 2016/09/16 | >= 1.0.16 | [neard-php-5.6.26-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-5.6.26-r11.7z) |
| **5.6.28** | 2016/11/09 | >= 1.0.16 | [neard-php-5.6.28-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-5.6.28-r11.7z) |
| **5.6.29** | 2016/12/08 | >= 1.0.16 | [neard-php-5.6.29-r12.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r12/neard-php-5.6.29-r12.7z) |
| **7.0.0**  | 2015/12/03 | >= 1.0.16 | [neard-php-7.0.0-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-7.0.0-r11.7z) |
| **7.0.2**  | 2016/01/06 | >= 1.0.16 | [neard-php-7.0.2-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-7.0.2-r11.7z) |
| **7.0.3**  | 2016/02/04 | >= 1.0.16 | [neard-php-7.0.3-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-7.0.3-r11.7z) |
| **7.0.5**  | 2016/03/30 | >= 1.0.16 | [neard-php-7.0.5-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-7.0.5-r11.7z) |
| **7.0.6**  | 2016/04/29 | >= 1.0.16 | [neard-php-7.0.6-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-7.0.6-r11.7z) |
| **7.0.7**  | 2016/05/25 | >= 1.0.16 | [neard-php-7.0.7-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-7.0.7-r11.7z) |
| **7.0.8**  | 2016/06/22 | >= 1.0.16 | [neard-php-7.0.8-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-7.0.8-r11.7z) |
| **7.0.11** | 2016/09/14 | >= 1.0.16 | [neard-php-7.0.11-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-7.0.11-r11.7z) |
| **7.0.13** | 2016/11/09 | >= 1.0.16 | [neard-php-7.0.13-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-7.0.13-r11.7z) |
| **7.0.14** | 2016/12/07 | >= 1.0.16 | [neard-php-7.0.14-r12.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r12/neard-php-7.0.14-r12.7z) |
| **7.1.0**  | 2016/12/02 | >= 1.0.16 | [neard-php-7.1.0-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-7.1.0-r11.7z) |

### r12

* Date: 2017/01/10
* Link: https://github.com/crazy-max/neard-bin-php/releases/tag/r12

| Version    | Release date | Neard compatibility | Download |
| ---------- |:------------:|:-------------------:|:--------:|
| **5.6.29** | 2016/12/08 | >= 1.0.16 | [neard-php-5.6.29-r12.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r12/neard-php-5.6.29-r12.7z) |
| **7.0.14** | 2016/12/07 | >= 1.0.16 | [neard-php-7.0.14-r12.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r12/neard-php-7.0.14-r12.7z) |

### r11

* Date: 2016/12/15
* Link: https://github.com/crazy-max/neard-bin-php/releases/tag/r11

| Version    | Release date | Neard compatibility | Download |
| ---------- |:------------:|:-------------------:|:--------:|
| **5.2.17** | 2011/01/06 | >= 1.0.16 | [neard-php-5.2.17-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-5.2.17-r11.7z) |
| **5.3.13** ![*](img/star-20151214.png) | 2012/05/08 | >= 1.0.16 | [neard-php-5.3.13-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-5.3.13-r11.7z) |
| **5.3.28** | 2013/12/12 | >= 1.0.16 | [neard-php-5.3.28-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-5.3.28-r11.7z) |
| **5.3.29** | 2014/08/14 | >= 1.0.16 | [neard-php-5.3.29-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-5.3.29-r11.7z) |
| **5.4.16** | 2013/06/06 | >= 1.0.16 | [neard-php-5.4.16-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-5.4.16-r11.7z) |
| **5.4.26** | 2014/03/06 | >= 1.0.16 | [neard-php-5.4.26-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-5.4.26-r11.7z) |
| **5.4.30** | 2014/06/26 | >= 1.0.16 | [neard-php-5.4.30-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-5.4.30-r11.7z) |
| **5.4.31** | 2014/07/24 | >= 1.0.16 | [neard-php-5.4.31-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-5.4.31-r11.7z) |
| **5.4.40** | 2015/04/16 | >= 1.0.16 | [neard-php-5.4.40-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-5.4.40-r11.7z) |
| **5.4.45** | 2015/09/03 | >= 1.0.16 | [neard-php-5.4.45-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-5.4.45-r11.7z) |
| **5.5.10** | 2014/03/06 | >= 1.0.16 | [neard-php-5.5.10-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-5.5.10-r11.7z) |
| **5.5.14** | 2014/06/26 | >= 1.0.16 | [neard-php-5.5.14-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-5.5.14-r11.7z) |
| **5.5.16** | 2014/08/21 | >= 1.0.16 | [neard-php-5.5.16-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-5.5.16-r11.7z) |
| **5.5.24** | 2015/04/16 | >= 1.0.16 | [neard-php-5.5.24-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-5.5.24-r11.7z) |
| **5.5.30** | 2015/10/01 | >= 1.0.16 | [neard-php-5.5.30-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-5.5.30-r11.7z) |
| **5.5.31** | 2016/01/06 | >= 1.0.16 | [neard-php-5.5.31-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-5.5.31-r11.7z) |
| **5.5.32** | 2016/02/04 | >= 1.0.16 | [neard-php-5.5.32-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-5.5.32-r11.7z) |
| **5.5.34** | 2016/03/30 | >= 1.0.16 | [neard-php-5.5.34-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-5.5.34-r11.7z) |
| **5.5.35** | 2016/04/28 | >= 1.0.16 | [neard-php-5.5.35-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-5.5.35-r11.7z) |
| **5.5.36** | 2016/05/25 | >= 1.0.16 | [neard-php-5.5.36-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-5.5.36-r11.7z) |
| **5.5.37** | 2016/06/23 | >= 1.0.16 | [neard-php-5.5.37-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-5.5.37-r11.7z) |
| **5.5.38** | 2016/07/20 | >= 1.0.16 | [neard-php-5.5.38-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-5.5.38-r11.7z) |
| **5.6.0**  | 2014/08/28 | >= 1.0.16 | [neard-php-5.6.0-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-5.6.0-r11.7z) |
| **5.6.8**  | 2015/04/16 | >= 1.0.16 | [neard-php-5.6.8-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-5.6.8-r11.7z) |
| **5.6.14** | 2015/10/01 | >= 1.0.16 | [neard-php-5.6.14-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-5.6.14-r11.7z) |
| **5.6.16** | 2015/11/26 | >= 1.0.16 | [neard-php-5.6.16-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-5.6.16-r11.7z) |
| **5.6.17** | 2016/01/06 | >= 1.0.16 | [neard-php-5.6.17-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-5.6.17-r11.7z) |
| **5.6.18** | 2016/02/04 | >= 1.0.16 | [neard-php-5.6.18-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-5.6.18-r11.7z) |
| **5.6.20** | 2016/04/01 | >= 1.0.16 | [neard-php-5.6.20-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-5.6.20-r11.7z) |
| **5.6.21** | 2016/04/28 | >= 1.0.16 | [neard-php-5.6.21-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-5.6.21-r11.7z) |
| **5.6.22** | 2016/05/26 | >= 1.0.16 | [neard-php-5.6.22-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-5.6.22-r11.7z) |
| **5.6.23** | 2016/06/22 | >= 1.0.16 | [neard-php-5.6.23-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-5.6.23-r11.7z) |
| **5.6.26** | 2016/09/16 | >= 1.0.16 | [neard-php-5.6.26-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-5.6.26-r11.7z) |
| **5.6.28** | 2016/11/09 | >= 1.0.16 | [neard-php-5.6.28-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-5.6.28-r11.7z) |
| **7.0.0**  | 2015/12/03 | >= 1.0.16 | [neard-php-7.0.0-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-7.0.0-r11.7z) |
| **7.0.2**  | 2016/01/06 | >= 1.0.16 | [neard-php-7.0.2-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-7.0.2-r11.7z) |
| **7.0.3**  | 2016/02/04 | >= 1.0.16 | [neard-php-7.0.3-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-7.0.3-r11.7z) |
| **7.0.5**  | 2016/03/30 | >= 1.0.16 | [neard-php-7.0.5-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-7.0.5-r11.7z) |
| **7.0.6**  | 2016/04/29 | >= 1.0.16 | [neard-php-7.0.6-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-7.0.6-r11.7z) |
| **7.0.7**  | 2016/05/25 | >= 1.0.16 | [neard-php-7.0.7-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-7.0.7-r11.7z) |
| **7.0.8**  | 2016/06/22 | >= 1.0.16 | [neard-php-7.0.8-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-7.0.8-r11.7z) |
| **7.0.11** | 2016/09/14 | >= 1.0.16 | [neard-php-7.0.11-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-7.0.11-r11.7z) |
| **7.0.13** | 2016/11/09 | >= 1.0.16 | [neard-php-7.0.13-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-7.0.13-r11.7z) |
| **7.1.0**  | 2016/12/02 | >= 1.0.16 | [neard-php-7.1.0-r11.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r11/neard-php-7.1.0-r11.7z) |

### r10

* Date: 2016/11/29
* Link: https://github.com/crazy-max/neard-bin-php/releases/tag/r10

| Version    | Release date | Neard compatibility | Download |
| ---------- |:------------:|:-------------------:|:--------:|
| **5.6.28** | 2016/11/09 | >= 1.0.16 | [neard-php-5.6.28-r10.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r10/neard-php-5.6.28-r10.7z) |
| **7.0.11** | 2016/09/14 | >= 1.0.16 | [neard-php-7.0.11-r10.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r10/neard-php-7.0.11-r10.7z) |
| **7.0.13** | 2016/11/09 | >= 1.0.16 | [neard-php-7.0.13-r10.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r10/neard-php-7.0.13-r10.7z) |

### r9

* Date: 2016/10/06
* Link: https://github.com/crazy-max/neard-bin-php/releases/tag/r9

| Version    | Release date | Neard compatibility | Download |
| ---------- |:------------:|:-------------------:|:--------:|
| **5.2.17** | 2011/01/06 | >= 1.0.16 | [neard-php-5.2.17-r9.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r9/neard-php-5.2.17-r9.7z) |
| **5.3.13** ![*](img/star-20151214.png) | 2012/05/08 | >= 1.0.16 | [neard-php-5.3.13-r7.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r7/neard-php-5.3.13-r7.7z) |
| **5.3.28** | 2013/12/12 | >= 1.0.16 | [neard-php-5.3.28-r9.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r9/neard-php-5.3.28-r9.7z) |
| **5.3.29** | 2014/08/14 | >= 1.0.16 | [neard-php-5.3.29-r9.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r9/neard-php-5.3.29-r9.7z) |
| **5.4.16** | 2013/06/06 | >= 1.0.16 | [neard-php-5.4.16-r9.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r9/neard-php-5.4.16-r9.7z) |
| **5.4.26** | 2014/03/06 | >= 1.0.16 | [neard-php-5.4.26-r9.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r9/neard-php-5.4.26-r9.7z) |
| **5.4.30** | 2014/06/26 | >= 1.0.16 | [neard-php-5.4.30-r9.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r9/neard-php-5.4.30-r9.7z) |
| **5.4.31** | 2014/07/24 | >= 1.0.16 | [neard-php-5.4.31-r9.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r9/neard-php-5.4.31-r9.7z) |
| **5.4.40** | 2015/04/16 | >= 1.0.16 | [neard-php-5.4.40-r9.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r9/neard-php-5.4.40-r9.7z) |
| **5.4.45** | 2015/09/03 | >= 1.0.16 | [neard-php-5.4.45-r9.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r9/neard-php-5.4.45-r9.7z) |
| **5.5.10** | 2014/03/06 | >= 1.0.16 | [neard-php-5.5.10-r9.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r9/neard-php-5.5.10-r9.7z) |
| **5.5.14** | 2014/06/26 | >= 1.0.16 | [neard-php-5.5.14-r9.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r9/neard-php-5.5.14-r9.7z) |
| **5.5.16** | 2014/08/21 | >= 1.0.16 | [neard-php-5.5.16-r9.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r9/neard-php-5.5.16-r9.7z) |
| **5.5.24** | 2015/04/16 | >= 1.0.16 | [neard-php-5.5.24-r9.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r9/neard-php-5.5.24-r9.7z) |
| **5.5.30** | 2015/10/01 | >= 1.0.16 | [neard-php-5.5.30-r9.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r9/neard-php-5.5.30-r9.7z) |
| **5.5.31** | 2016/01/06 | >= 1.0.16 | [neard-php-5.5.31-r9.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r9/neard-php-5.5.31-r9.7z) |
| **5.5.32** | 2016/02/04 | >= 1.0.16 | [neard-php-5.5.32-r9.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r9/neard-php-5.5.32-r9.7z) |
| **5.5.34** | 2016/03/30 | >= 1.0.16 | [neard-php-5.5.34-r9.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r9/neard-php-5.5.34-r9.7z) |
| **5.5.35** | 2016/04/28 | >= 1.0.16 | [neard-php-5.5.35-r9.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r9/neard-php-5.5.35-r9.7z) |
| **5.5.36** | 2016/05/25 | >= 1.0.16 | [neard-php-5.5.36-r9.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r9/neard-php-5.5.36-r9.7z) |
| **5.5.37** | 2016/06/23 | >= 1.0.16 | [neard-php-5.5.37-r9.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r9/neard-php-5.5.37-r9.7z) |
| **5.5.38** | 2016/07/20 | >= 1.0.16 | [neard-php-5.5.38-r9.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r9/neard-php-5.5.38-r9.7z) |
| **5.6.0**  | 2014/08/28 | >= 1.0.16 | [neard-php-5.6.0-r9.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r9/neard-php-5.6.0-r9.7z) |
| **5.6.8**  | 2015/04/16 | >= 1.0.16 | [neard-php-5.6.8-r9.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r9/neard-php-5.6.8-r9.7z) |
| **5.6.14** | 2015/10/01 | >= 1.0.16 | [neard-php-5.6.14-r9.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r9/neard-php-5.6.14-r9.7z) |
| **5.6.16** | 2015/11/26 | >= 1.0.16 | [neard-php-5.6.16-r9.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r9/neard-php-5.6.16-r9.7z) |
| **5.6.17** | 2016/01/06 | >= 1.0.16 | [neard-php-5.6.17-r9.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r9/neard-php-5.6.17-r9.7z) |
| **5.6.18** | 2016/02/04 | >= 1.0.16 | [neard-php-5.6.18-r9.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r9/neard-php-5.6.18-r9.7z) |
| **5.6.20** | 2016/04/01 | >= 1.0.16 | [neard-php-5.6.20-r9.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r9/neard-php-5.6.20-r9.7z) |
| **5.6.21** | 2016/04/28 | >= 1.0.16 | [neard-php-5.6.21-r9.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r9/neard-php-5.6.21-r9.7z) |
| **5.6.22** | 2016/05/26 | >= 1.0.16 | [neard-php-5.6.22-r9.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r9/neard-php-5.6.22-r9.7z) |
| **5.6.23** | 2016/06/22 | >= 1.0.16 | [neard-php-5.6.23-r9.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r9/neard-php-5.6.23-r9.7z) |
| **5.6.26** | 2016/09/16 | >= 1.0.16 | [neard-php-5.6.26-r9.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r9/neard-php-5.6.26-r9.7z) |
| **7.0.0**  | 2015/12/03 | >= 1.0.16 | [neard-php-7.0.0-r9.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r9/neard-php-7.0.0-r9.7z) |
| **7.0.2**  | 2016/01/06 | >= 1.0.16 | [neard-php-7.0.2-r9.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r9/neard-php-7.0.2-r9.7z) |
| **7.0.3**  | 2016/02/04 | >= 1.0.16 | [neard-php-7.0.3-r9.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r9/neard-php-7.0.3-r9.7z) |
| **7.0.5**  | 2016/03/30 | >= 1.0.16 | [neard-php-7.0.5-r9.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r9/neard-php-7.0.5-r9.7z) |
| **7.0.6**  | 2016/04/29 | >= 1.0.16 | [neard-php-7.0.6-r9.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r9/neard-php-7.0.6-r9.7z) |
| **7.0.7**  | 2016/05/25 | >= 1.0.16 | [neard-php-7.0.7-r9.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r9/neard-php-7.0.7-r9.7z) |
| **7.0.8**  | 2016/06/22 | >= 1.0.16 | [neard-php-7.0.8-r9.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r9/neard-php-7.0.8-r9.7z) |
| **7.0.11** | 2016/09/14 | >= 1.0.16 | [neard-php-7.0.11-r9.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r9/neard-php-7.0.11-r9.7z) |

### r8

* Date: 2016/06/20
* Link: https://github.com/crazy-max/neard-bin-php/releases/tag/r8

| Version    | Release date | Neard compatibility | Download |
| ---------- |:------------:|:-------------------:|:--------:|
| **5.5.36** | 2016/05/25 | >= 1.0.16 | [neard-php-5.5.36-r8.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r8/neard-php-5.5.36-r8.7z) |
| **5.6.22** | 2016/05/26 | >= 1.0.16 | [neard-php-5.6.22-r8.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r8/neard-php-5.6.22-r8.7z) |
| **7.0.6**  | 2016/04/29 | >= 1.0.16 | [neard-php-7.0.6-r8.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r8/neard-php-7.0.6-r8.7z) |
| **7.0.7**  | 2016/05/25 | >= 1.0.16 | [neard-php-7.0.7-r8.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r8/neard-php-7.0.7-r8.7z) |

### r7

* Date: 2016/05/05
* Link: https://github.com/crazy-max/neard-bin-php/releases/tag/r7

| Version    | Release date | Neard compatibility | Download |
| ---------- |:------------:|:-------------------:|:--------:|
| **5.3.13** | 2012/05/08 | >= 1.0.16 | [neard-php-5.3.13-r7.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r7/neard-php-5.3.13-r7.7z) |
| **5.3.28** | 2013/12/12 | >= 1.0.16 | [neard-php-5.3.28-r7.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r7/neard-php-5.3.28-r7.7z) |
| **5.3.29** | 2014/08/14 | >= 1.0.16 | [neard-php-5.3.29-r7.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r7/neard-php-5.3.29-r7.7z) |
| **5.4.16** | 2013/06/06 | >= 1.0.16 | [neard-php-5.4.16-r7.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r7/neard-php-5.4.16-r7.7z) |
| **5.4.26** | 2014/03/06 | >= 1.0.16 | [neard-php-5.4.26-r7.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r7/neard-php-5.4.26-r7.7z) |
| **5.4.30** | 2014/06/26 | >= 1.0.16 | [neard-php-5.4.30-r7.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r7/neard-php-5.4.30-r7.7z) |
| **5.4.31** | 2014/07/24 | >= 1.0.16 | [neard-php-5.4.31-r7.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r7/neard-php-5.4.31-r7.7z) |
| **5.4.40** | 2015/04/16 | >= 1.0.16 | [neard-php-5.4.40-r7.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r7/neard-php-5.4.40-r7.7z) |
| **5.4.45** | 2015/09/03 | >= 1.0.16 | [neard-php-5.4.45-r7.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r7/neard-php-5.4.45-r7.7z) |
| **5.5.35** | 2016/04/28 | >= 1.0.16 | [neard-php-5.5.35-r7.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r7/neard-php-5.5.35-r7.7z) |
| **5.6.21** | 2016/04/28 | >= 1.0.16 | [neard-php-5.6.21-r7.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r7/neard-php-5.6.21-r7.7z) |
| **7.0.6**  | 2016/04/29 | >= 1.0.16 | [neard-php-7.0.6-r7.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r7/neard-php-7.0.6-r7.7z) |

### r6

* Date: 2016/04/18
* Link: https://github.com/crazy-max/neard-bin-php/releases/tag/r6

| Version    | Release date | Neard compatibility | Download |
| ---------- |:------------:|:-------------------:|:--------:|
| **5.2.17** | 2011/01/06 | >= 1.0.16 | [neard-php-5.2.17-r6.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r6/neard-php-5.2.17-r6.7z) |
| **5.5.34** | 2016/03/30 | >= 1.0.16 | [neard-php-5.5.34-r6.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r6/neard-php-5.5.34-r6.7z) |
| **5.6.20** | 2016/04/01 | >= 1.0.16 | [neard-php-5.6.20-r6.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r6/neard-php-5.6.20-r6.7z) |
| **7.0.5**  | 2016/03/30 | >= 1.0.16 | [neard-php-7.0.5-r6.7z](https://github.com/crazy-max/neard-bin-php/releases/download/r6/neard-php-7.0.5-r6.7z) |

### r5

* Date: 2016/02/09
* Link: https://github.com/crazy-max/neard-bin-php/releases/tag/r5

| Version    | Release date | Neard compatibility | Download |
| ---------- |:------------:|:-------------------:|:--------:|
| **5.5.31** | 2016/01/06 | >= 1.0.16 | [neard-php-5.5.31-r5.zip](https://github.com/crazy-max/neard-bin-php/releases/download/r5/neard-php-5.5.31-r5.zip) |
| **5.5.32** | 2016/02/04 | >= 1.0.16 | [neard-php-5.5.32-r5.zip](https://github.com/crazy-max/neard-bin-php/releases/download/r5/neard-php-5.5.32-r5.zip) |
| **5.6.17** | 2016/01/06 | >= 1.0.16 | [neard-php-5.6.17-r5.zip](https://github.com/crazy-max/neard-bin-php/releases/download/r5/neard-php-5.6.17-r5.zip) |
| **5.6.18** | 2016/02/04 | >= 1.0.16 | [neard-php-5.6.18-r5.zip](https://github.com/crazy-max/neard-bin-php/releases/download/r5/neard-php-5.6.18-r5.zip) |
| **7.0.2**  | 2016/01/06 | >= 1.0.16 | [neard-php-7.0.2-r5.zip](https://github.com/crazy-max/neard-bin-php/releases/download/r5/neard-php-7.0.2-r5.zip) |
| **7.0.3**  | 2016/02/04 | >= 1.0.16 | [neard-php-7.0.3-r5.zip](https://github.com/crazy-max/neard-bin-php/releases/download/r5/neard-php-7.0.3-r5.zip) |

### r4

* Date: 2016/01/28
* Link: https://github.com/crazy-max/neard-bin-php/releases/tag/r4

| Version    | Release date | Neard compatibility | Download |
| ---------- |:------------:|:-------------------:|:--------:|
| **5.2.17** | 2011/01/06 | >= 1.0.16 | [neard-php-5.2.17-r4.zip](https://github.com/crazy-max/neard-bin-php/releases/download/r4/neard-php-5.2.17-r4.zip) |
| **5.3.13** | 2012/05/08 | >= 1.0.16 | [neard-php-5.3.13-r4.zip](https://github.com/crazy-max/neard-bin-php/releases/download/r4/neard-php-5.3.13-r4.zip) |
| **5.3.28** | 2013/12/12 | >= 1.0.16 | [neard-php-5.3.28-r4.zip](https://github.com/crazy-max/neard-bin-php/releases/download/r4/neard-php-5.3.28-r4.zip) |
| **5.3.29** | 2014/08/14 | >= 1.0.16 | [neard-php-5.3.29-r4.zip](https://github.com/crazy-max/neard-bin-php/releases/download/r4/neard-php-5.3.29-r4.zip) |
| **5.4.16** | 2013/06/06 | >= 1.0.16 | [neard-php-5.4.16-r4.zip](https://github.com/crazy-max/neard-bin-php/releases/download/r4/neard-php-5.4.16-r4.zip) |
| **5.4.26** | 2014/03/06 | >= 1.0.16 | [neard-php-5.4.26-r4.zip](https://github.com/crazy-max/neard-bin-php/releases/download/r4/neard-php-5.4.26-r4.zip) |
| **5.4.30** | 2014/06/26 | >= 1.0.16 | [neard-php-5.4.30-r4.zip](https://github.com/crazy-max/neard-bin-php/releases/download/r4/neard-php-5.4.30-r4.zip) |
| **5.4.31** | 2014/07/24 | >= 1.0.16 | [neard-php-5.4.31-r4.zip](https://github.com/crazy-max/neard-bin-php/releases/download/r4/neard-php-5.4.31-r4.zip) |
| **5.4.40** | 2015/04/16 | >= 1.0.16 | [neard-php-5.4.40-r4.zip](https://github.com/crazy-max/neard-bin-php/releases/download/r4/neard-php-5.4.40-r4.zip) |
| **5.4.45** | 2015/09/03 | >= 1.0.16 | [neard-php-5.4.45-r4.zip](https://github.com/crazy-max/neard-bin-php/releases/download/r4/neard-php-5.4.45-r4.zip) |
| **5.5.10** | 2014/03/06 | >= 1.0.16 | [neard-php-5.5.10-r4.zip](https://github.com/crazy-max/neard-bin-php/releases/download/r4/neard-php-5.5.10-r4.zip) |
| **5.5.14** | 2014/06/26 | >= 1.0.16 | [neard-php-5.5.14-r4.zip](https://github.com/crazy-max/neard-bin-php/releases/download/r4/neard-php-5.5.14-r4.zip) |
| **5.5.16** | 2014/08/21 | >= 1.0.16 | [neard-php-5.5.16-r4.zip](https://github.com/crazy-max/neard-bin-php/releases/download/r4/neard-php-5.5.16-r4.zip) |
| **5.5.24** | 2015/04/16 | >= 1.0.16 | [neard-php-5.5.24-r4.zip](https://github.com/crazy-max/neard-bin-php/releases/download/r4/neard-php-5.5.24-r4.zip) |
| **5.5.30** | 2015/10/01 | >= 1.0.16 | [neard-php-5.5.30-r4.zip](https://github.com/crazy-max/neard-bin-php/releases/download/r4/neard-php-5.5.30-r4.zip) |
| **5.5.31** | 2016/01/06 | >= 1.0.16 | [neard-php-5.5.31-r4.zip](https://github.com/crazy-max/neard-bin-php/releases/download/r4/neard-php-5.5.31-r4.zip) |
| **5.6.0**  | 2014/08/28 | >= 1.0.16 | [neard-php-5.6.0-r4.zip](https://github.com/crazy-max/neard-bin-php/releases/download/r4/neard-php-5.6.0-r4.zip) |
| **5.6.8**  | 2015/04/16 | >= 1.0.16 | [neard-php-5.6.8-r4.zip](https://github.com/crazy-max/neard-bin-php/releases/download/r4/neard-php-5.6.8-r4.zip) |
| **5.6.14** | 2015/10/01 | >= 1.0.16 | [neard-php-5.6.14-r4.zip](https://github.com/crazy-max/neard-bin-php/releases/download/r4/neard-php-5.6.14-r4.zip) |
| **5.6.16** | 2015/11/26 | >= 1.0.16 | [neard-php-5.6.16-r4.zip](https://github.com/crazy-max/neard-bin-php/releases/download/r4/neard-php-5.6.16-r4.zip) |
| **5.6.17** | 2016/01/06 | >= 1.0.16 | [neard-php-5.6.17-r4.zip](https://github.com/crazy-max/neard-bin-php/releases/download/r4/neard-php-5.6.17-r4.zip) |
| **7.0.0**  | 2015/12/03 | >= 1.0.16 | [neard-php-7.0.0-r4.zip](https://github.com/crazy-max/neard-bin-php/releases/download/r4/neard-php-7.0.0-r4.zip) |
| **7.0.2**  | 2016/01/06 | >= 1.0.16 | [neard-php-7.0.2-r4.zip](https://github.com/crazy-max/neard-bin-php/releases/download/r4/neard-php-7.0.2-r4.zip) |

### r3

* Date: 2015/12/13
* Link: https://github.com/crazy-max/neard-bin-php/releases/tag/r3

| Version    | Release date | Neard compatibility | Download |
| ---------- |:------------:|:-------------------:|:--------:|
| **7.0.0**  | 2015/12/03 | >= 1.0.16 | [neard-php-7.0.0-r3.zip](https://github.com/crazy-max/neard-bin-php/releases/download/r3/neard-php-7.0.0-r3.zip) |

### r2

* Date: 2015/12/13
* Link: https://github.com/crazy-max/neard-bin-php/releases/tag/r2

| Version    | Release date | Neard compatibility | Download |
| ---------- |:------------:|:-------------------:|:--------:|
| **5.2.17** | 2011/01/06 | >= 1.0.13 | [neard-php-5.2.17-r2.zip](https://github.com/crazy-max/neard-bin-php/releases/download/r2/neard-php-5.2.17-r2.zip) |
| **5.3.13** | 2012/05/08 | >= 1.0.13 | [neard-php-5.3.13-r2.zip](https://github.com/crazy-max/neard-bin-php/releases/download/r2/neard-php-5.3.13-r2.zip) |
| **5.3.28** | 2013/12/12 | >= 1.0.13 | [neard-php-5.3.28-r2.zip](https://github.com/crazy-max/neard-bin-php/releases/download/r2/neard-php-5.3.28-r2.zip) |
| **5.3.29** | 2014/08/14 | >= 1.0.13 | [neard-php-5.3.29-r2.zip](https://github.com/crazy-max/neard-bin-php/releases/download/r2/neard-php-5.3.29-r2.zip) |
| **5.4.16** | 2013/06/06 | >= 1.0.13 | [neard-php-5.4.16-r2.zip](https://github.com/crazy-max/neard-bin-php/releases/download/r2/neard-php-5.4.16-r2.zip) |
| **5.4.26** | 2014/03/06 | >= 1.0.13 | [neard-php-5.4.26-r2.zip](https://github.com/crazy-max/neard-bin-php/releases/download/r2/neard-php-5.4.26-r2.zip) |
| **5.4.30** | 2014/06/26 | >= 1.0.13 | [neard-php-5.4.30-r2.zip](https://github.com/crazy-max/neard-bin-php/releases/download/r2/neard-php-5.4.30-r2.zip) |
| **5.4.31** | 2014/07/24 | >= 1.0.13 | [neard-php-5.4.31-r2.zip](https://github.com/crazy-max/neard-bin-php/releases/download/r2/neard-php-5.4.31-r2.zip) |
| **5.4.40** | 2015/04/16 | >= 1.0.13 | [neard-php-5.4.40-r2.zip](https://github.com/crazy-max/neard-bin-php/releases/download/r2/neard-php-5.4.40-r2.zip) |
| **5.4.45** | 2015/09/03 | >= 1.0.13 | [neard-php-5.4.45-r2.zip](https://github.com/crazy-max/neard-bin-php/releases/download/r2/neard-php-5.4.45-r2.zip) |
| **5.5.10** | 2014/03/06 | >= 1.0.13 | [neard-php-5.5.10-r2.zip](https://github.com/crazy-max/neard-bin-php/releases/download/r2/neard-php-5.5.10-r2.zip) |
| **5.5.14** | 2014/06/26 | >= 1.0.13 | [neard-php-5.5.14-r2.zip](https://github.com/crazy-max/neard-bin-php/releases/download/r2/neard-php-5.5.14-r2.zip) |
| **5.5.16** | 2014/08/21 | >= 1.0.13 | [neard-php-5.5.16-r2.zip](https://github.com/crazy-max/neard-bin-php/releases/download/r2/neard-php-5.5.16-r2.zip) |
| **5.5.24** | 2015/04/16 | >= 1.0.13 | [neard-php-5.5.24-r2.zip](https://github.com/crazy-max/neard-bin-php/releases/download/r2/neard-php-5.5.24-r2.zip) |
| **5.5.30** | 2015/10/01 | >= 1.0.13 | [neard-php-5.5.30-r2.zip](https://github.com/crazy-max/neard-bin-php/releases/download/r2/neard-php-5.5.30-r2.zip) |
| **5.6.0**  | 2014/08/28 | >= 1.0.13 | [neard-php-5.6.0-r2.zip](https://github.com/crazy-max/neard-bin-php/releases/download/r2/neard-php-5.6.0-r2.zip) |
| **5.6.8**  | 2015/04/16 | >= 1.0.13 | [neard-php-5.6.8-r2.zip](https://github.com/crazy-max/neard-bin-php/releases/download/r2/neard-php-5.6.8-r2.zip) |
| **5.6.14** | 2015/10/01 | >= 1.0.13 | [neard-php-5.6.14-r2.zip](https://github.com/crazy-max/neard-bin-php/releases/download/r2/neard-php-5.6.14-r2.zip) |
| **5.6.16** | 2015/11/26 | >= 1.0.13 | [neard-php-5.6.16-r2.zip](https://github.com/crazy-max/neard-bin-php/releases/download/r2/neard-php-5.6.16-r2.zip) |

### r1

* Date: 2015/12/07
* Link: https://github.com/crazy-max/neard-bin-php/releases/tag/r1

| Version    | Release date | Neard compatibility | Download |
| ---------- |:------------:|:-------------------:|:--------:|
| **5.2.17** | 2011/01/06 | >= 1.0.13 | [neard-php-5.2.17-r1.zip](https://github.com/crazy-max/neard-bin-php/releases/download/r1/neard-php-5.2.17-r1.zip) |
| **5.3.13** | 2012/05/08 | >= 1.0.13 | [neard-php-5.3.13-r1.zip](https://github.com/crazy-max/neard-bin-php/releases/download/r1/neard-php-5.3.13-r1.zip) |
| **5.3.28** | 2013/12/12 | >= 1.0.13 | [neard-php-5.3.28-r1.zip](https://github.com/crazy-max/neard-bin-php/releases/download/r1/neard-php-5.3.28-r1.zip) |
| **5.3.29** | 2014/08/14 | >= 1.0.13 | [neard-php-5.3.29-r1.zip](https://github.com/crazy-max/neard-bin-php/releases/download/r1/neard-php-5.3.29-r1.zip) |
| **5.4.16** | 2013/06/06 | >= 1.0.13 | [neard-php-5.4.16-r1.zip](https://github.com/crazy-max/neard-bin-php/releases/download/r1/neard-php-5.4.16-r1.zip) |
| **5.4.26** | 2014/03/06 | >= 1.0.13 | [neard-php-5.4.26-r1.zip](https://github.com/crazy-max/neard-bin-php/releases/download/r1/neard-php-5.4.26-r1.zip) |
| **5.4.30** | 2014/06/26 | >= 1.0.13 | [neard-php-5.4.30-r1.zip](https://github.com/crazy-max/neard-bin-php/releases/download/r1/neard-php-5.4.30-r1.zip) |
| **5.4.31** | 2014/07/24 | >= 1.0.13 | [neard-php-5.4.31-r1.zip](https://github.com/crazy-max/neard-bin-php/releases/download/r1/neard-php-5.4.31-r1.zip) |
| **5.4.40** | 2015/04/16 | >= 1.0.13 | [neard-php-5.4.40-r1.zip](https://github.com/crazy-max/neard-bin-php/releases/download/r1/neard-php-5.4.40-r1.zip) |
| **5.5.10** | 2014/03/06 | >= 1.0.13 | [neard-php-5.5.10-r1.zip](https://github.com/crazy-max/neard-bin-php/releases/download/r1/neard-php-5.5.10-r1.zip) |
| **5.5.14** | 2014/06/26 | >= 1.0.13 | [neard-php-5.5.14-r1.zip](https://github.com/crazy-max/neard-bin-php/releases/download/r1/neard-php-5.5.14-r1.zip) |
| **5.5.16** | 2014/08/21 | >= 1.0.13 | [neard-php-5.5.16-r1.zip](https://github.com/crazy-max/neard-bin-php/releases/download/r1/neard-php-5.5.16-r1.zip) |
| **5.5.24** | 2015/04/16 | >= 1.0.13 | [neard-php-5.5.24-r1.zip](https://github.com/crazy-max/neard-bin-php/releases/download/r1/neard-php-5.5.24-r1.zip) |
| **5.6.0**  | 2014/08/28 | >= 1.0.13 | [neard-php-5.6.0-r1.zip](https://github.com/crazy-max/neard-bin-php/releases/download/r1/neard-php-5.6.0-r1.zip) |
| **5.6.8**  | 2015/04/16 | >= 1.0.13 | [neard-php-5.6.8-r1.zip](https://github.com/crazy-max/neard-bin-php/releases/download/r1/neard-php-5.6.8-r1.zip) |
| **5.6.14** | 2015/10/01 | >= 1.0.13 | [neard-php-5.6.14-r1.zip](https://github.com/crazy-max/neard-bin-php/releases/download/r1/neard-php-5.6.14-r1.zip) |
