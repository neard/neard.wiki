**Applications** are third-party utilities used by some binaries like phpMyAdmin used by PHP and MySQL / MariaDB. Each application has is own Apache alias (see `neard\alias` folder).

* [[Adminer|appAdminer]] (formerly phpMinAdmin) is a full-featured database management tool written in PHP.
* [[GitList|appGitlist]], an elegant and modern git repository viewer.
* [[phpMemAdmin|appPhpMemAdmin]], to handle the administration of Memcached over the web.
* [[phpMyAdmin|appPhpMyAdmin]] to handle the administration of MySQL and MariaDB over the Web.
* [[Webgrind|appWebgrind]], the Xdebug Profiling Web Frontend in PHP.
* [[WebSVN|appWebSVN]], an online subversion repository browser.

## Typical installation

To install a new version of an application you have to :

* Download and install [Neard](https://github.com/crazy-max/neard).
* If you already have started Neard, stop it.
* Download a bundle of the application of your choice (download links in the application wiki page of your choice like [[Adminer|appAdminer]]).
* Use a file archiver that supports [7z format](http://www.7-zip.org/7z.html) like [7zip](http://www.7-zip.org/) and extract the archive in `neard\apps\{name}\` :
```
[-] neard
 | [-] apps
 |  | [-] {name}
 |  |  | [-] {name}{version}
 |  |     | neard.conf
 |  |  | [-] {name}{version}
 |  |     | neard.conf
 ```

* Edit the `neard.conf` file and replace the key `{name}Version` with the correct version.
* Start Neard.

## Contribute

If you want to contribute to a application bundle and create new bundles, you have to download [neard-dev](https://github.com/crazy-max/neard-dev) in the parent folder of the bundle.

```
[-] neard-dev
 | [-] build
 |  |  | build-commons.xml 
[-] neard-app-{name}
 |  | build.xml
```

To create a new bundle :
* Do not forget to increment the `build.release` in the `build.properties` file.
* If you want you can change the `build.path` (default `C:\neard-build`).
* Open a command prompt in your bundle folder and call the Ant target `release` : `ant release`.
* Upload your release on a file hosting system like [Sendspace](https://www.sendspace.com/).
* Create an [issue on Neard repository](https://github.com/crazy-max/neard/issues) to integrate your release.
