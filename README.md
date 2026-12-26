# Pi dashboard updates

Updates for a wall dashboard on a Raspberry Pi Zero W. The Pi looks at the latest
[release](https://github.com/marcoadkins/pi-dashboard-updates/releases/latest) every night and installs it.
It only accepts releases signed with its owner's key.

The Pi also reads [settings.toml](settings.toml) every 5 minutes: the screens and their times, the weather
location, the timezone, the news sources and the address of the 3D printer. Edit it here to change them. It is
public, so it must not hold passwords or calendar links.

Each release has the Linux kernel, the system files, a signed list of them in `update.json`, and
`os.tar.gz`, the settings that built the system with [Buildroot](https://buildroot.org). Linux, BusyBox and the
other programs in it are under their own licences, mostly the GPL.

The map on the weather screen uses outlines from [Natural Earth](https://www.naturalearthdata.com), highways
from the US Census Bureau, and towns from [GeoNames](https://www.geonames.org), under [CC BY
4.0](https://creativecommons.org/licenses/by/4.0/). Radar and alerts come from the National Weather Service.
