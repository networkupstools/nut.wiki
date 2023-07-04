Some system-local setups go into greater detail than NUT generated `udev.rules` files go, e.g. to create a named definitively named symbolic link for their UPS regardless of the USB port/device enumeration:
````
ATTRS{idVendor}=="1234", ATTRS{idProduct}=="5678", ATTRS{serial}=="SN123456", SYMLINK+="ttyUSB-nut", GROUP="nut", MODE="0664"
````

The rule set above also matches an USB device serial number -- combined with `SYMLINK` this can help definitively name several unique USB UPS devices monitored by the same system. Note however that not all vendors provide the value, or a unique one - e.g. all-zeroes or all-spaces does happen.

See also https://www.freedesktop.org/software/systemd/man/hwdb.html

See also http://who-t.blogspot.com/2019/02/adding-entries-to-udev-hwdb.html about more details on editing HWDB in a live system, and possibly more tricks to apply it.