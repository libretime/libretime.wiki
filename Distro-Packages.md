This serves as a place to track what distro packages we need and what state they are in. 

The main focus of this is list is that it contains the needed links to figure out where to get the package from and where it stands for a distro to maintain it.

In cases where distros already have a package we prefer to work with the existing upstream and try getting that bumped.

| Package | LibreTime Bug(s) | Debian Name | Debian PTS<sup>1</sup> | 3rd Party Deb Build | Fedora Name  | Fedora Packages<sup>2</sup> | 3rd Party CentOS Build |
| ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- |
| silan | [#177](https://github.com/LibreTime/libretime/issues/177), [#193](https://github.com/LibreTime/libretime/issues/193) | silan | [PTS](https://tracker.debian.org/pkg/silan) |  | silan<sup>3</sup> | | [RaBe APEL](https://build.opensuse.org/package/show/home:radiorabe:audio/silan) |
| liquidsoap | [#192](https://github.com/LibreTime/libretime/issues/192) | liquidsoap | [PTS](https://tracker.debian.org/pkg/liquidsoap) | | liquidsoap<sup>3</sup> | | [RaBe LSD](https://build.opensuse.org/package/show/home:radiorabe:liquidsoap/liquidsoap) |

* <sup>1</sup> No link means there is no package available
* <sup>2</sup> No link means no package available. Once it is available it needs to be mapped to Fedora in https://release-monitoring.org/ for Fedora (and by extension CentOS)
* <sup>3</sup> provisional since the package is not in the distro