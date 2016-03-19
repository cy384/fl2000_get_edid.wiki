# notes on reverse engineering FL2000 devices
current state of the art: read EDID, bring up display in 800x600 60Hz, write 15 bit RGB pixels to screen, shut down display when done

## people/code working on this
* [cy384](http://www.cy384.com/projects/fl2000dx-driver.html)
* [mgulin](https://bitbucket.org/mgulin/fl2000_show_static)
* [maqulainen](https://github.com/maqulainen/fl2000_get_edid)

## notes
* [[configuration addresses and settings]]
* [[display packet format and encoding]]
