## Overview
* [Mounting Windows SMB shares in Linux](https://github.com/h3llrais3r/Auto-Subliminal/wiki/FAQ#mounting-windows-smb-shares-in-linux)
* [Manual git update](https://github.com/h3llrais3r/Auto-Subliminal/wiki/FAQ#manual-git-update)

## Mounting Windows SMB shares in Linux
The recommended way to mount Windows SMB shares in Linux is with the `iocharset=utf-8` option.
For more details about it, see discussion [here](https://github.com/h3llrais3r/Auto-Subliminal/issues/34).

## Manual git update
Sometimes it's possible that the automatic update doesn't work because some files may be locked while the application is running. In that case execute the following procedure:
* Stop the application
* Run a manual git clean
```
git clean -xdf autosubliminal lib web
```
* Run a manual git update
```
git pull
```
* Run a manual git clean again
```
git clean -xdf autosubliminal lib web
```
* Restart the application
