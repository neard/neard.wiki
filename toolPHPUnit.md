# PHPUnit [![](img/github-20160508.png)](https://github.com/crazy-max/neard-tool-phpunit) [![](img/rss-20160508.png)](https://github.com/crazy-max/neard-tool-phpunit/releases.atom)

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

- [About](#about)
- [Installation](#installation)
- [Compatibility table](#compatibility table)
- [Releases](#releases)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## About

**PHPUnit** is a programmer-oriented testing framework for PHP. It is an instance of the xUnit architecture for unit testing frameworks.

* https://phpunit.de/

## Installation

* Download and install [Neard](https://github.com/crazy-max/neard).
* If you already have installed Neard, stop it.
* Download [a PHPUnit bundle](#latest) (check [compatibility table](#compatibility-table) first).
* Extract archive in `neard\tools\phpunit\`. Directory structure example :

```
[-] neard
 | [-] tools
 |  | [-] phpunit 
 |  |  | [-] phpunit4.8.24
 |  |     | neard.conf
 |  |  | [-] phpunit5.3.2
 |  |     | neard.conf
```

* Edit the `neard.conf` file and replace the key `phpunitVersion` with the correct version.
* Start Neard.

## Compatibility table

|               | PHPUnit 4.8.x               | PHPUnit 5.3.x               | PHPUnit 5.4-6.x             |
| ------------- |:---------------------------:|:---------------------------:|:---------------------------:|
| **PHP 5.2.x** | ![NOK](img/ko-20151214.png) | ![NOK](img/ko-20151214.png) | ![NOK](img/ko-20151214.png) |
| **PHP 5.3.x** | ![OK](img/ok-20151214.png)  | ![OK](img/ok-20151214.png)  | ![NOK](img/ko-20151214.png) |
| **PHP 5.4.x** | ![OK](img/ok-20151214.png)  | ![OK](img/ok-20151214.png)  | ![NOK](img/ko-20151214.png) |
| **PHP 5.5.x** | ![OK](img/ok-20151214.png)  | ![OK](img/ok-20151214.png)  | ![NOK](img/ko-20151214.png) |
| **PHP 5.6.x** | ![OK](img/ok-20151214.png)  | ![OK](img/ok-20151214.png)  | ![OK](img/ok-20151214.png)  |
| **PHP 7.0.x** | ![NOK](img/ko-20151214.png) | ![OK](img/ok-20151214.png)  | ![OK](img/ok-20151214.png)  |

## Releases

![*](img/star-20151214.png) : Default bundle on Neard.

### Latest

| Version    | Release date | Neard compatibility | Download |
| ---------- |:------------:|:-------------------:|:--------:|
| **4.8.24** | 2016/03/14 | >= 1.0.19 | [neard-phpunit-4.8.24-r1.7z](https://github.com/crazy-max/neard-tool-phpunit/releases/download/r1/neard-phpunit-4.8.24-r1.7z) |
| **4.8.25** | 2016/05/10 | >= 1.0.19 | [neard-phpunit-4.8.25-r2.7z](https://github.com/crazy-max/neard-tool-phpunit/releases/download/r2/neard-phpunit-4.8.25-r2.7z) |
| **4.8.26** ![*](img/star-20151214.png) | 2016/05/17 | >= 1.0.19 | [neard-phpunit-4.8.26-r3.7z](https://github.com/crazy-max/neard-tool-phpunit/releases/download/r3/neard-phpunit-4.8.26-r3.7z) |
| **4.8.27** | 2016/07/21 | >= 1.0.19 | [neard-phpunit-4.8.27-r4.7z](https://github.com/crazy-max/neard-tool-phpunit/releases/download/r4/neard-phpunit-4.8.27-r4.7z) |
| **5.3.2**  | 2016/04/12 | >= 1.0.19 | [neard-phpunit-5.3.2-r1.7z](https://github.com/crazy-max/neard-tool-phpunit/releases/download/r1/neard-phpunit-5.3.2-r1.7z) |
| **5.3.4**  | 2016/05/11 | >= 1.0.19 | [neard-phpunit-5.3.4-r2.7z](https://github.com/crazy-max/neard-tool-phpunit/releases/download/r2/neard-phpunit-5.3.4-r2.7z) |
| **5.3.5**  | 2016/06/03 | >= 1.0.19 | [neard-phpunit-5.3.5-r3.7z](https://github.com/crazy-max/neard-tool-phpunit/releases/download/r3/neard-phpunit-5.3.5-r3.7z) |
| **5.4.6**  | 2016/06/16 | >= 1.0.19 | [neard-phpunit-5.4.6-r3.7z](https://github.com/crazy-max/neard-tool-phpunit/releases/download/r3/neard-phpunit-5.4.6-r3.7z) |
| **5.4.8**  | 2016/07/26 | >= 1.0.19 | [neard-phpunit-5.4.8-r4.7z](https://github.com/crazy-max/neard-tool-phpunit/releases/download/r4/neard-phpunit-5.4.8-r4.7z) |
| **5.5.7**  | 2016/10/03 | >= 1.0.19 | [neard-phpunit-5.5.7-r4.7z](https://github.com/crazy-max/neard-tool-phpunit/releases/download/r4/neard-phpunit-5.5.7-r4.7z) |
| **5.6.1**  | 2016/10/07 | >= 1.0.19 | [neard-phpunit-5.6.1-r4.7z](https://github.com/crazy-max/neard-tool-phpunit/releases/download/r4/neard-phpunit-5.6.1-r4.7z) |

### r4

* Date: 2016/10/11
* Link: https://github.com/crazy-max/neard-tool-phpunit/releases/tag/r4

| Version    | Release date | Neard compatibility | Download |
| ---------- |:------------:|:-------------------:|:--------:|
| **4.8.27** | 2016/07/21 | >= 1.0.19 | [neard-phpunit-4.8.27-r4.7z](https://github.com/crazy-max/neard-tool-phpunit/releases/download/r4/neard-phpunit-4.8.27-r4.7z) |
| **5.4.8**  | 2016/07/26 | >= 1.0.19 | [neard-phpunit-5.4.8-r4.7z](https://github.com/crazy-max/neard-tool-phpunit/releases/download/r4/neard-phpunit-5.4.8-r4.7z) |
| **5.5.7**  | 2016/10/03 | >= 1.0.19 | [neard-phpunit-5.5.7-r4.7z](https://github.com/crazy-max/neard-tool-phpunit/releases/download/r4/neard-phpunit-5.5.7-r4.7z) |
| **5.6.1**  | 2016/10/07 | >= 1.0.19 | [neard-phpunit-5.6.1-r4.7z](https://github.com/crazy-max/neard-tool-phpunit/releases/download/r4/neard-phpunit-5.6.1-r4.7z) |

### r3

* Date: 2016/06/20
* Link: https://github.com/crazy-max/neard-tool-phpunit/releases/tag/r3

| Version    | Release date | Neard compatibility | Download |
| ---------- |:------------:|:-------------------:|:--------:|
| **4.8.26** ![*](img/star-20151214.png) | 2016/05/17 | >= 1.0.19 | [neard-phpunit-4.8.26-r3.7z](https://github.com/crazy-max/neard-tool-phpunit/releases/download/r3/neard-phpunit-4.8.26-r3.7z) |
| **5.3.5**  | 2016/06/03 | >= 1.0.19 | [neard-phpunit-5.3.5-r3.7z](https://github.com/crazy-max/neard-tool-phpunit/releases/download/r3/neard-phpunit-5.3.5-r3.7z) |
| **5.4.6**  | 2016/06/16 | >= 1.0.19 | [neard-phpunit-5.4.6-r3.7z](https://github.com/crazy-max/neard-tool-phpunit/releases/download/r3/neard-phpunit-5.4.6-r3.7z) |

### r2

* Date: 2016/05/12
* Link: https://github.com/crazy-max/neard-tool-phpunit/releases/tag/r2

| Version    | Release date | Neard compatibility | Download |
| ---------- |:------------:|:-------------------:|:--------:|
| **4.8.25** | 2016/05/10 | >= 1.0.19 | [neard-phpunit-4.8.25-r2.7z](https://github.com/crazy-max/neard-tool-phpunit/releases/download/r2/neard-phpunit-4.8.25-r2.7z) |
| **5.3.4**  | 2016/05/11 | >= 1.0.19 | [neard-phpunit-5.3.4-r2.7z](https://github.com/crazy-max/neard-tool-phpunit/releases/download/r2/neard-phpunit-5.3.4-r2.7z) |

### r1

* Date: 2016/04/23
* Link: https://github.com/crazy-max/neard-tool-phpunit/releases/tag/r1

| Version    | Release date | Neard compatibility | Download |
| ---------- |:------------:|:-------------------:|:--------:|
| **4.8.24** | 2016/03/14 | >= 1.0.19 | [neard-phpunit-4.8.24-r1.7z](https://github.com/crazy-max/neard-tool-phpunit/releases/download/r1/neard-phpunit-4.8.24-r1.7z) |
| **5.3.2**  | 2016/04/12 | >= 1.0.19 | [neard-phpunit-5.3.2-r1.7z](https://github.com/crazy-max/neard-tool-phpunit/releases/download/r1/neard-phpunit-5.3.2-r1.7z) |
