**Tools** are useful utilities to make Neard better. Some tools are required like ImageMagick because PHP binaries included Imagick extension.

* [[Composer|toolComposer]], a dependency Manager for PHP.
* [[Console|toolConsole]], a multi command prompt with TCC/LE and ANSICON including MySQL / MariaDB, Git, SVN, Node.js and many others views.
* [[Drush|toolDrush]], a command line shell and scripting interface for Drupal.
* [[Git|toolGit]], a widely used version control system for software development.
* [[HostsEditor|toolHostsEditor]], a small application for editing windows Hosts file.
* [[ImageMagick|toolImageMagick]], a free and open-source software suite for displaying, converting, and editing raster image and vector image files.
* [[Notepad2-mod|toolNotepad2-mod]], is a fork of Notepad2, the fast and light-weight Notepad-like text editor with syntax highlighting.
* [[PhpMetrics|toolPhpMetrics]], gives metrics about PHP project and classes.
* [[PHPUnit|toolPHPUnit]], a programmer-oriented testing framework for PHP. It is an instance of the xUnit architecture for unit testing frameworks.
* [[SVN|toolSVN]], a software versioning and revision control system.
* [[WP-CLI|toolWP-CLI]], a command line interface for WordPress.
* [[XDebugClient|toolXDebugClient]], a simple frontend for XDebug.

## Typical installation

To install a new version of a tool you have to :

* Download and install [Neard](https://github.com/crazy-max/neard).
* If you already have started Neard, stop it.
* Download a bundle of the tool of your choice (download links in the tool wiki page of your choice like [[Composer|toolComposer]]).
* Use a file archiver that supports [7z format](http://www.7-zip.org/7z.html) like [7zip](http://www.7-zip.org/) and extract the archive in `neard\tools\{name}\` :
```
[-] neard
 | [-] tools
 |  | [-] {name}
 |  |  | [-] {name}{version}
 |  |     | neard.conf
 |  |  | [-] {name}{version}
 |  |     | neard.conf
 ```

* Edit the `neard.conf` file and replace the key `{name}Version` with the correct version.
* Start Neard.

## Contribute

If you want to contribute to a tool bundle and create new bundles, you have to download [neard-dev](https://github.com/crazy-max/neard-dev) in the parent folder of the bundle.

```
[-] neard-dev
 | [-] build
 |  |  | build-commons.xml 
[-] neard-tool-{name}
 |  | build.xml
```

To create a new bundle :
* Do not forget to increment the `build.release` in the `build.properties` file.
* If you want you can change the `build.path` (default `C:\neard-build`).
* Open a command prompt in your bundle folder and call the Ant target `release` : `ant release`.
* Upload your release on a file hosting system like [Sendspace](https://www.sendspace.com/).
* Create an [issue on Neard repository](https://github.com/crazy-max/neard/issues) to integrate your release.
