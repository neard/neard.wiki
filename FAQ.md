### Where is the source code of neard.exe ?

`neard.exe` file comes from [Aestan Tray Menu 1.6.2](http://obroekma.home.xs4all.nl/aetraymenu/).<br />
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


### Migrate MySQL databases from/to MariaDB

A DB tool will be released in the [neard-misc](https://github.com/crazy-max/neard-misc) repository to migrate databases.
