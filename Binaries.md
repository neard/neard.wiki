**Binaries** are the main factor of Neard. Some require to be run as a service like Apache and others are used on demand like Node.js.

* [:package:](https://github.com/crazy-max/neard-bin-apache/releases) [![](img/rss-20160508.png)](https://github.com/crazy-max/neard-bin-apache/releases.atom) [[Apache|binApache]], the world's most used web server software.
* [:package:](https://github.com/crazy-max/neard-bin-filezilla/releases) [![](img/rss-20160508.png)](https://github.com/crazy-max/neard-bin-filezilla/releases.atom) [[Filezilla|binFilezilla]], a FTP server application.
* [:package:](https://github.com/crazy-max/neard-bin-mailhog/releases) [![](img/rss-20160508.png)](https://github.com/crazy-max/neard-bin-mailhog/releases.atom) [[MailHog|binMailHog]], a Web and API based SMTP testing.
* [:package:](https://github.com/crazy-max/neard-bin-mariadb/releases) [![](img/rss-20160508.png)](https://github.com/crazy-max/neard-bin-mariadb/releases.atom) [[MariaDB|binMariaDB]], a community-developed fork of the MySQL relational database management system intended to remain free under the GNU GPL.
* [:package:](https://github.com/crazy-max/neard-bin-mysql/releases) [![](img/rss-20160508.png)](https://github.com/crazy-max/neard-bin-mysql/releases.atom) [[MySQL|binMySQL]], an open-source relational database management system.
* [:package:](https://github.com/crazy-max/neard-bin-nodejs/releases) [![](img/rss-20160508.png)](https://github.com/crazy-max/neard-bin-nodejs/releases.atom) [[Node.js|binNode.js]], an open-source, cross-platform runtime environment for developing server-side web applications.
* [:package:](https://github.com/crazy-max/neard-bin-php/releases) [![](img/rss-20160508.png)](https://github.com/crazy-max/neard-bin-php/releases.atom) [[PHP|binPHP]], a server-side scripting language designed for web development including PEAR and extra extensions.

## Typical installation

To install a new version of a binary you have to :

* Download and install [Neard](https://github.com/crazy-max/neard).
* If you already have started Neard, stop it.
* Download a bundle of the binary of your choice (download links in the binary wiki page of your choice like [[Apache|binApache]]).
* Use a file archiver that supports [7z format](http://www.7-zip.org/7z.html) like [7zip](http://www.7-zip.org/) and extract the archive in `neard\bin\{name}\` :
```
[-] neard
 | [-] bin
 |  | [-] {name}
 |  |  | [-] {name}{version}
 |  |     | neard.conf
 |  |  | [-] {name}{version}
 |  |     | neard.conf
 ```

* Start Neard.
* Switch your binary to the downloaded version (Left click > {name} > Versions)

## Contribute

If you want to contribute to a binary bundle and create new bundles, you have to download [neard-dev](https://github.com/crazy-max/neard-dev) in the parent folder of the bundle.

```
[-] neard-dev
 | [-] build
 |  |  | build-commons.xml 
[-] neard-bin-{name}
 |  | build.xml
```

To create a new bundle :
* Do not forget to increment the `build.release` in the `build.properties` file.
* If you want you can change the `build.path` (default `C:\neard-build`).
* Open a command prompt in your bundle folder and call the Ant target `release` : `ant release`.
* Upload your release on a file hosting system like [Sendspace](https://www.sendspace.com/).
* Create an [issue on Neard repository](https://github.com/crazy-max/neard/issues) to integrate your release.
