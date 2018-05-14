
## Development branches
For testing the drm-vX.Y-WIP development branch please use:   
(replace X and Y with whatever is the current -WIP branch) 

#### FreeBSD 12-CURRENT
Needed for changes in non-gplv2 part of LinuxKPI.  
https://github.com/FreeBSDDesktop/freebsd-base-graphics/tree/drm-vX.Y-WIP  
(most likely, just building and copying the linuxkpi.ko module will do)

#### Kernel Modules
https://github.com/FreeBSDDesktop/kms-drm/tree/drm-vX.Y-WIP  
or  
https://github.com/FreeBSDDesktop/kms-drm/tree/drm-vX.Y

#### GPU Firmware 
https://github.com/FreeBSDDesktop/kms-firmware (or `pkg install gpu-firmware-kmod`)

### Known bugs

