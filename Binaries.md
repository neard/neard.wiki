**Binaries** are the main factor of Neard.<br />
Some require to be run as a service like Apache and others are used on demand like Node.js.

## Installation of a binary

> {name} : Name of the binary (apache, php, ...)<br />
> {version} : Version of the binary (2.2.22, 5.3.13, ...)

To install a new version of a binary you have to :

* Download and install [Neard](https://github.com/crazy-max/neard).
* Execute Neard (`neard.exe` file).
* Download a bundle of the binary of your choice (download links in the binary wiki page of your choice like [Apache](https://github.com/crazy-max/neard/wiki/Apache)).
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

* Reload Neard (Right click > Reload)

[[img/reload-20160424.png]]

* Switch your binary to the downloaded version (Left click > {name} > Versions)