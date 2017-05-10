This serves as a place to track what distro packages we need and what state they are in. 

The main focus of this is list is that it contains the needed links to figure out where to get the package from and where it stands for a distro to maintain it.

In cases where distros already have a package we prefer to work with the existing upstream and try getting that bumped.

# [silan](https://github.com/x42/silan)

LibreTime Bugs: [#177](https://github.com/LibreTime/libretime/issues/177), [#193](https://github.com/LibreTime/libretime/issues/193), [#197](https://github.com/LibreTime/libretime/issues/197)

|      | Info |
| ---- | ---- |
| Status | Bump with patch fixes needed for 0.3.3 on Debian/Ubuntu, CentOS package should move to Nux Dextop since ffmpeg is from there |
| Debian<sup>1</sup> | [PTS](https://tracker.debian.org/pkg/silan), [NMU bug<sup>3</sup>](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=855319) |
| Ubuntu<sup>1</sup> | [launchpad](https://launchpad.net/ubuntu/+source/silan) |
| 3rd party .deb | [provisional libretime NMU build](https://github.com/LibreTime/libretime/issues/177#issuecomment-299195796), [sourcefabric](http://apt.sourcefabric.org/) |
| CentOS<sup>2</sup> | |
| Fedora EPEL<sup>2</sup> | |
| 3rd party RPM | [RaBe APEL](https://build.opensuse.org/package/show/home:radiorabe:audio/silan) |

# [liquidsoap](http://liquidsoap.fm/)

LibreTime Bugs: [#192](https://github.com/LibreTime/libretime/issues/192)

|      | Info |
| ---- | ---- |
| Status | Needs bumping on Debian/Ubuntu and an `ocaml-ssl` update on CentOS |
| Debian<sup>1</sup> | [PTS](https://tracker.debian.org/pkg/liquidsoap) |
| Ubuntu<sup>1</sup> | [launchpad](https://tracker.debian.org/pkg/liquidsoap) |
| 3rd party .deb |
| CentOS<sup>2</sup> | 
| Fedora EPEL<sup>2</sup> | 
| 3rd party RPM | [RaBe LSD](https://build.opensuse.org/package/show/home:radiorabe:liquidsoap/liquidsoap)

# [python-rgain](https://bitbucket.org/fk/rgain)

|      | Info |
| ---- | ---- |
| Status | No longer maintained by upstream, either someone steps up or we replace rgain when it breaks |

----

<sup>1</sup> No link means there is no package available.

<sup>2</sup> No link means no package available. Once it is available it needs to be mapped to Fedora in https://release-monitoring.org/ for Fedora and Fedora EPEL. Once a package is in Fedora rawhide a epel7 branch can be requested for the package. All of this will understandably not get much traction unless a large RHEL customer decides to use LibreTime.

<sup>3</sup>[Non maintainer uploads (NMU)](https://wiki.debian.org/NonMaintainerUpload) are a way to submit patches against Debian and contrib/non-free without becoming maintainer of a package.