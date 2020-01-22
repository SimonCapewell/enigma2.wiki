## Operating System
Use Ubuntu 16.04.5 LTS (Ubuntu 18 brings with it a load of compile issues) and ensure it's updated
```
sudo apt-get update
```
This could cause a checksum error. If so, run 
```
sudo rm -rf /var/lib/apt/lists/*
sudo apt-get update
```
Configure Ubuntu to use Bash as default shell instead of Dash.
```
sudo dpkg-reconfigure dash (and answer NO).
```

## Install dependencies
```
sudo apt-get install -y psmisc autoconf automake bison bzip2 curl cvs diffstat flex g++ gawk gcc gettext git gzip help2man ncurses-bin libncurses5-dev libc6-dev libtool make texinfo patch perl pkg-config subversion tar texi2html wget zlib1g-dev chrpath libxml2-utils xsltproc libglib2.0-dev python-setuptools zip info coreutils diffstat chrpath libproc-processtable-perl libperl4-corelibs-perl sshpass default-jre default-jre-headless java-common libserf-dev qemu quilt libssl-dev
```

## Set up the build environment.

OpenVix is currently built against the oe-alliance **4.3** branch
```
mkdir ~/openvix
cd ~/openvix
git clone https://github.com/oe-alliance/build-enviroment.git -b 4.3 build-environment
cd build-environment
make update
```
This takes around 5-10 minutes

## Configure for your hardware
You can adjust the number of threads used to build, the current default is 4 threads per CPU core, which seems to be good.
Open the site.conf file in **Nano** Editor, or via ftp.
`nano site.conf`
Change the number of threads `BB_NUMBER_THREADS` to a value to suit your hardware, then save and exit (Ctrl+X).

## Point at your git repository
Add the location of your git repository to `site.conf`:
```
ENIGMA2_URI = "git://github.com/SimonCapewell/enigma2.git;protocol=git;branch=Dev"
```

## Build an image.

Update and then build image.

```
MACHINE=et8500 DISTRO=openvix DISTRO_TYPE=developer make image
```
`make image` takes 4-8 hours on a Core-i5 with 4 cores and will use around 30GB of disk.

## Quicker build for Enigma2 binary
If just building the c++ enigma2 binary, you can speed things up by only building its dependencies rather than the whole distribution. The build then takes somewhere between 10 and 30 minutes for an initial build, and between 1 and 2 minutes if a few files have been changed:

### Setup
Fetch the source from the git repo
```
cd builds/openvix/developer/et8500
MACHINE=et8500
MACHINEBUILD=et8500
. env.source
bitbake -c clean enigma2
bitbake -c unpack enigma2
```

### Build
Now that the source is in place, any changes can be copied over the top if needed. Example location: *builds/developer/et8500/tmp/work/et8500-oe-linux/enigma2/enigma2-5.3+gitAUTOINC+f3fe89ab92-r0/git*
```
bitbake -c compile enigma2
```
This will build an `enigma2` binary to *builds/developer/et8500/tmp/work/et8500-oe-linux/enigma2/enigma2-5.3+gitAUTOINC+f3fe89ab92-r0/git/main*

You can copy this to your hard disk rather than flash if running short on space and run it from there, e.g. `/hdd/bin/enigma2`

If you want a non debug version, you'll need to also run the `package` command after `compile`
```
bitbake -c package enigma2
```
Once built, this smaller enigma2 binary can be found in, for example, *builds/developer/et8500/tmp/work/et8500-oe-linux/enigma2/enigma2-5.3+gitAUTOINC+f3fe89ab92-r0/package/usr/bin/*

### Even quicker build
To speed things up further, you can tell bitbake to run the enigma2 recipe directly and avoid the dependency resolution step. This will only work if the previous normal build step has been completed. 
```
bitbake -b ../../../../meta-oe-alliance/meta-oe/recipes-oe-alliance/enigma2/enigma2.bb -c compile enigma2
```
