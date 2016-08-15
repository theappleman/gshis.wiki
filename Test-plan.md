GSHIS doesn't have a test suite, but here is a list of the expected scenarios that the scripts are supposed to work:

## Tested
### Bootloader method
#### BIOS![good](http://findicons.com/files/icons/1588/farm_fresh_web/32/tick.png)
#### EFI![good](http://findicons.com/files/icons/1588/farm_fresh_web/32/tick.png)
### Profile
#### Standard systemd![good](http://findicons.com/files/icons/1588/farm_fresh_web/32/tick.png)
#### Hardened![untested](https://cdn3.iconfinder.com/data/icons/lynx/22x22/actions/dialog-close.png)
### Platform
#### Bare-metal![good](http://findicons.com/files/icons/1588/farm_fresh_web/32/tick.png)
#### Xen![untested](https://cdn3.iconfinder.com/data/icons/lynx/22x22/actions/dialog-close.png)

Choose one of the "bootloader", "profile" and "platform" to categorise an installation.

## Automation
* BSB ![good](http://findicons.com/files/icons/1588/farm_fresh_web/32/tick.png)
* ESB ![untested](https://cdn3.iconfinder.com/data/icons/lynx/22x22/actions/dialog-close.png) - use bootctl and create [loader entry](https://www.freedesktop.org/wiki/Specifications/BootLoaderSpec/)
* BHB ![good](http://findicons.com/files/icons/1588/farm_fresh_web/32/tick.png)
* ESX ![untested](https://cdn3.iconfinder.com/data/icons/lynx/22x22/actions/dialog-close.png) - use efibootmgr and create [xen cfg](https://xenbits.xen.org/docs/unstable/misc/efi.html)