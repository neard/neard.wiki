# Apache [![](img/github-20160508.png)](https://github.com/crazy-max/neard-bin-apache) [![](img/rss-20160508.png)](https://github.com/crazy-max/neard-bin-apache/releases.atom)

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

- [About](#about)
- [Installation](#installation)
- [Compatibility table](#compatibility table)
- [Releases](#releases)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## About

**Apache** is the world's most used web server software.

* http://httpd.apache.org/
* http://www.apachehaus.com/

## Installation

* Download and install [Neard](https://github.com/crazy-max/neard).
* If you already have started Neard, stop it.
* Download [an Apache bundle](#latest) (check [compatibility table](#compatibility-table) first).
* Use a file archiver that supports [7z format](http://www.7-zip.org/7z.html) like [7zip](http://www.7-zip.org/) and extract the archive in `neard\bin\apache\`.

Directory structure example :
```
[-] neard
 | [-] bin
 |  | [-] apache
 |  |  | [-] apache2.2.22
 |  |     | neard.conf
 |  |  | [-] apache2.4.4
 |  |     | neard.conf
 ```

* Start Neard.
* Switch to the Apache version you have extracted on Neard :

![](img/bins/apache/switchVersion-20151214.png)

* If you have the [[warning icon|FAQ#warning-icon-in-apache--php-versions-menu-]] on your Apache version, **you will have to switch the PHP version first**.

## Compatibility table

|               | Apache 2.2.x                | Apache 2.4.x                |
| ------------- |:---------------------------:|:---------------------------:|
| **PHP 5.2.x** | ![OK](img/ok-20151214.png)  | ![NOK](img/ko-20151214.png) |
| **PHP 5.3.x** | ![OK](img/ok-20151214.png)  | ![OK](img/ok-20151214.png)  |
| **PHP 5.4.x** | ![OK](img/ok-20151214.png)  | ![OK](img/ok-20151214.png)  |
| **PHP 5.5.x** | ![NOK](img/ko-20151214.png) | ![OK](img/ok-20151214.png)  |
| **PHP 5.6.x** | ![NOK](img/ko-20151214.png) | ![OK](img/ok-20151214.png)  |
| **PHP 7.0.x** | ![NOK](img/ko-20151214.png) | ![OK](img/ok-20151214.png)  |

## Releases

![*](img/star-20151214.png) : Default bundle on Neard.

### Latest

| Version    | Release date | Neard compatibility | Download |
| ---------- |:------------:|:-------------------:|:--------:|
| **2.2.22** ![*](img/star-20151214.png) | 2012/01/31 | >= 1.0.22 | [neard-apache-2.2.22-r4.zip](https://github.com/crazy-max/neard-bin-apache/releases/download/r4/neard-apache-2.2.22-r4.zip) |
| **2.2.27** | 2014/03/18 | >= 1.0.22 | [neard-apache-2.2.27-r4.zip](https://github.com/crazy-max/neard-bin-apache/releases/download/r4/neard-apache-2.2.27-r4.zip) |
| **2.2.29** | 2014/09/01 | >= 1.0.22 | [neard-apache-2.2.29-r4.zip](https://github.com/crazy-max/neard-bin-apache/releases/download/r4/neard-apache-2.2.29-r4.zip) |
| **2.2.31** | 2015/07/16 | >= 1.0.22 | [neard-apache-2.2.31-r4.7z](https://github.com/crazy-max/neard-bin-apache/releases/download/r4/neard-apache-2.2.31-r4.7z) |
| **2.4.4**  | 2013/02/25 | >= 1.0.22 | [neard-apache-2.4.4-r4.zip](https://github.com/crazy-max/neard-bin-apache/releases/download/r4/neard-apache-2.4.4-r4.zip) |
| **2.4.12** | 2015/01/27 | >= 1.0.22 | [neard-apache-2.4.12-r4.zip](https://github.com/crazy-max/neard-bin-apache/releases/download/r4/neard-apache-2.4.12-r4.zip) |
| **2.4.17** | 2015/10/13 | >= 1.0.22 | [neard-apache-2.4.17-r4.zip](https://github.com/crazy-max/neard-bin-apache/releases/download/r4/neard-apache-2.4.17-r4.zip) |
| **2.4.20** | 2016/04/08 | >= 1.0.22 | [neard-apache-2.4.20-r4.7z](https://github.com/crazy-max/neard-bin-apache/releases/download/r4/neard-apache-2.4.20-r4.7z) |
| **2.4.23** | 2016/07/04 | >= 1.0.22 | [neard-apache-2.4.23-r4.7z](https://github.com/crazy-max/neard-bin-apache/releases/download/r4/neard-apache-2.4.23-r4.7z) |

### r4

* Date: 2016/11/28
* Link: https://github.com/crazy-max/neard-bin-apache/releases/tag/r4

| Version    | Release date | Neard compatibility | Download |
| ---------- |:------------:|:-------------------:|:--------:|
| **2.2.22** ![*](img/star-20151214.png) | 2012/01/31 | >= 1.0.22 | [neard-apache-2.2.22-r4.zip](https://github.com/crazy-max/neard-bin-apache/releases/download/r4/neard-apache-2.2.22-r4.zip) |
| **2.2.27** | 2014/03/18 | >= 1.0.22 | [neard-apache-2.2.27-r4.zip](https://github.com/crazy-max/neard-bin-apache/releases/download/r4/neard-apache-2.2.27-r4.zip) |
| **2.2.29** | 2014/09/01 | >= 1.0.22 | [neard-apache-2.2.29-r4.zip](https://github.com/crazy-max/neard-bin-apache/releases/download/r4/neard-apache-2.2.29-r4.zip) |
| **2.2.31** | 2015/07/16 | >= 1.0.22 | [neard-apache-2.2.31-r4.7z](https://github.com/crazy-max/neard-bin-apache/releases/download/r4/neard-apache-2.2.31-r4.7z) |
| **2.4.4**  | 2013/02/25 | >= 1.0.22 | [neard-apache-2.4.4-r4.zip](https://github.com/crazy-max/neard-bin-apache/releases/download/r4/neard-apache-2.4.4-r4.zip) |
| **2.4.12** | 2015/01/27 | >= 1.0.22 | [neard-apache-2.4.12-r4.zip](https://github.com/crazy-max/neard-bin-apache/releases/download/r4/neard-apache-2.4.12-r4.zip) |
| **2.4.17** | 2015/10/13 | >= 1.0.22 | [neard-apache-2.4.17-r4.zip](https://github.com/crazy-max/neard-bin-apache/releases/download/r4/neard-apache-2.4.17-r4.zip) |
| **2.4.20** | 2016/04/08 | >= 1.0.22 | [neard-apache-2.4.20-r4.7z](https://github.com/crazy-max/neard-bin-apache/releases/download/r4/neard-apache-2.4.20-r4.7z) |
| **2.4.23** | 2016/07/04 | >= 1.0.22 | [neard-apache-2.4.23-r4.7z](https://github.com/crazy-max/neard-bin-apache/releases/download/r4/neard-apache-2.4.23-r4.7z) |

### r3

* Date: 2016/10/08
* Link: https://github.com/crazy-max/neard-bin-apache/releases/tag/r3

| Version    | Release date | Neard compatibility | Download |
| ---------- |:------------:|:-------------------:|:--------:|
| **2.4.23** | 2016/07/04 | >= 1.0.13 | [neard-apache-2.4.23-r3.7z](https://github.com/crazy-max/neard-bin-apache/releases/download/r3/neard-apache-2.4.23-r3.7z) |

### r2

* Date: 2016/04/17
* Link: https://github.com/crazy-max/neard-bin-apache/releases/tag/r2

| Version    | Release date | Neard compatibility | Download |
| ---------- |:------------:|:-------------------:|:--------:|
| **2.4.20** | 2016/04/11 | >= 1.0.13 | [neard-apache-2.4.20-r2.7z](https://github.com/crazy-max/neard-bin-apache/releases/download/r2/neard-apache-2.4.20-r2.7z) |

### r1

* Date: 2015/12/06
* Link: https://github.com/crazy-max/neard-bin-apache/releases/tag/r1

| Version    | Release date | Neard compatibility | Download |
| ---------- |:------------:|:-------------------:|:--------:|
| **2.2.22** | 2012/01/31 | >= 1.0.13 | [neard-apache-2.2.22-r1.zip](https://github.com/crazy-max/neard-bin-apache/releases/download/r1/neard-apache-2.2.22-r1.zip) |
| **2.2.27** | 2014/03/18 | >= 1.0.13 | [neard-apache-2.2.27-r1.zip](https://github.com/crazy-max/neard-bin-apache/releases/download/r1/neard-apache-2.2.27-r1.zip) |
| **2.2.29** | 2014/09/01 | >= 1.0.13 | [neard-apache-2.2.29-r1.zip](https://github.com/crazy-max/neard-bin-apache/releases/download/r1/neard-apache-2.2.29-r1.zip) |
| **2.2.31** | 2015/07/16 | >= 1.0.13 | [neard-apache-2.2.31-r1.zip](https://github.com/crazy-max/neard-bin-apache/releases/download/r1/neard-apache-2.2.31-r1.zip) |
| **2.4.4**  | 2013/02/25 | >= 1.0.13 | [neard-apache-2.4.4-r1.zip](https://github.com/crazy-max/neard-bin-apache/releases/download/r1/neard-apache-2.4.4-r1.zip) |
| **2.4.12** | 2015/01/27 | >= 1.0.13 | [neard-apache-2.4.12-r1.zip](https://github.com/crazy-max/neard-bin-apache/releases/download/r1/neard-apache-2.4.12-r1.zip) |
| **2.4.17** | 2015/10/13 | >= 1.0.13 | [neard-apache-2.4.17-r1.zip](https://github.com/crazy-max/neard-bin-apache/releases/download/r1/neard-apache-2.4.17-r1.zip) |
