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
Perl module and Java (java for vu xbmc).
```
sudo apt-get upgrade
sudo apt-get install apt-file
sudo apt-file update
sudo apt-get install libproc-processtable-perl
sudo apt-get install default-jre
sudo apt-get install default-jdk

sudo apt-get install -y autoconf automake bison bzip2 chrpath cvs diffstat flex g++ gawk gcc genromfs gettext git-core gparted guile-1.8-libs gzip help2man libc6-dev libc6-i386 libglib2.0-dev libtool libxml2-utils make ncurses-bin ncurses-dev patch perl pkg-config python-setuptools quilt subversion tar texi2html texinfo wget xsltproc zip zlib1g-dev
```

## Set up the build environment.

OpenVix is currently built against the oe-alliance **4.3** branch
```
mkdir ~/openvix
cd ~/openvix
git clone https://github.com/oe-alliance/build-enviroment.git -b 4.3 build-environment
cd build-environment
make init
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
make update
MACHINE=et8500 DISTRO=openvix DISTRO_TYPE=developer make image
```
`make image` takes in the region of 4 hours on a Core-i5 with 4 cores and will use around 20GB of disk.

## Quicker build for Enigma2 binary
If just building the c++ enigma2 binary, you can speed things up by skipping the rest of the distribution. The build then takes somewhere between 10 and 30 minutes for an initial build, and between 1 and 2 minutes if a few files have been changed:

### Setup
Fetch the source from the git repo
```
cd builds/openvix/developer/et8500
MACHINE=et8500
MACHINEBUILD=et8500
. env.source
bitbake -f -c clean enigma2
bitbake -f -c unpack enigma2
```

### Build
Now that the source is in place, any changes can be copied over the top if needed. Example location: *builds/developer/et8500/tmp/work/et8500-oe-linux/enigma2/enigma2-5.3+gitAUTOINC+f3fe89ab92-r0/git*
```
bitbake -f -c compile enigma2
```
This will build an `enigma2` binary to *builds/developer/et8500/tmp/work/et8500-oe-linux/enigma2/enigma2-5.3+gitAUTOINC+f3fe89ab92-r0/git/main*

You can copy this to your hard disk rather than flash if running short on space and run it from there, e.g. `/hdd/bin/enigma2`

If you want a non debug version, you'll need to also run the `package` command after `compile`
```
bitbake -c package enigma2
```
Once built, this smaller enigma2 binary can be found in, for example, *builds/developer/et8500/tmp/work/et8500-oe-linux/enigma2/enigma2-5.3+gitAUTOINC+f3fe89ab92-r0/package/usr/bin/*
