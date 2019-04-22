Most time in RelEng is currently spent on the release notes. I also keep an eye on stability and try to not cut a buggy release and do some manual cross distro testing before each release.

Once the release notes are ready and I'm confident that everything looks good there are some last minute changes to be done on the release notes like adding emojis to the Colophon part and removing any draft warnings.

The actual release is done through the GitHub web interface by clicking the green publish button. Once the release has been published, the binary is created by running the following commands from my local repo:

```bash
git pull upstream master --tags
cd dev_tools/release
./release.sh 3.0.0-alpha.7 # ./release <release version>
```

Time permitting the aim is to ship a release roughly every 3 months which leads to the following release schedule.

* 3.0.0-alpha.4 = 3. Feb 2018
* 3.0.0-alpha.5 = first week of may 2018
* 3.0.0-alpha.6 = first week of august 2018

I will also delay releases if I feel that there haven't been enough changes to the code base to warrant the release.

## Debian packaging
* See the [libretime-debian-packaging repository](https://github.com/LibreTime/libretime-debian-packaging).

## RPM packaging
* Is currently done on the *unsupported* OBS [home:radiorabe:airtime OBS repo](https://build.opensuse.org/project/show/home:radiorabe:airtime).