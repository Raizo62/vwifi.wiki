# On cross-compiler

    mkdir -p ~/OpenWRT
    cd ~/OpenWRT

## Download the SDK of OpenWRT

* The file is here : 
  * https://downloads.openwrt.org/releases/
  * https://downloads.openwrt.org/releases/19.07.3/targets/x86/64/

* Download it
    
    `wget https://downloads.openwrt.org/releases/19.07.3/targets/x86/64/openwrt-sdk-19.07.3-x86-64_gcc-7.5.0_musl.Linux-x86_64.tar.xz`

* Uncompress and rename it

    `tar xvf openwrt-sdk-19.07.3-x86-64_gcc-7.5.0_musl.Linux-x86_64.tar.xz`

    `mv openwrt-sdk-19.07.3-x86-64_gcc-7.5.0_musl.Linux-x86_64 SDK`

## Download the code of libnl

* The file is here : 
  * https://tracker.debian.org/pkg/libnl3
  * https://snapshot.debian.org/package/libnl3/

* Download it

    `wget https://snapshot.debian.org/archive/debian/20180517T101225Z/pool/main/libn/libnl3/libnl3_3.4.0.orig.tar.gz`

* Uncompress and rename it

    `tar xvf libnl3_3.4.0.orig.tar.gz`

    `mv libnl-3.4.0 libnlsrc`

## Compilation of libnl for OpenWRT

    cd libnlsrc

* Update PATH

    `PATH=$PATH:"~/OpenWRT/SDK/staging_dir/toolchain-x86_64_gcc-7.5.0_musl/x86_64-openwrt-linux-musl/bin"`

    `export PATH`

    `STAGING_DIR="~/OpenWRT/SDK/staging_dir/toolchain-x86_64_gcc-7.5.0_musl/x86_64-openwrt-linux-musl/"`

    `export STAGING_DIR`

* Build

    `./configure --build=x86_64-unknown-linux-gnu  --host=x86_64-openwrt-linux-musl LDFLAGS="-static"`

    `make`

* Keep necessary files

    `mkdir -p ~/OpenWRT/libnl/`

    `cp -R ~/OpenWRT/libnlsrc/include ~/OpenWRT/libnl`

    `cp -R ~/OpenWRT/libnlsrc/lib/.libs ~/OpenWRT/libnl/lib`

# On OpenWRT

## To compile

  * Packages necessary to compile vwifi

    `opkg update`

    `opkg install gcc make`

  * For libpthread

    `ar -rc /usr/lib/libpthread.a`

## To use

  * Package necessary to use : mac80211-hwsim

    `opkg install kmod-mac80211-hwsim`

  * Package necessary if vwifi compiled on other OpenWRT

    `opkg install libstdcpp6`

