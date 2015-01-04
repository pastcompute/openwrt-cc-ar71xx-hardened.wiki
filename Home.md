## Welcome to the openwrt-cc-ar71xx-hardened wiki!

See http://blog.oldcomputerjunk.net/2014/experiments-with-hardening-openwrt-applying-the-grsecurity-patches/ and related articles for what I am trying to do.

## Synchronisation Procedure

I followed this procedure after OpenWRT and grsecurity both bumped to the next 3.14.x kernel.

#### OpenWRT repository preparation

1. Clone the fork:

        git clone https://github.com/pastcompute/openwrt-cc-ar71xx-hardened openwrt

2. Add a remote to upstream

        cd openwrt
        git remote add upstream git://git.openwrt.org/openwrt.git

3. Start with the upstream tracking branch:

        git checkout upstream

4. Track upstream

        git pull

#### Linux preparation

1. Clone the fork

        cd ..
        git clone https://github.com/pastcompute/oopenwrt-cc-linux-3.14.x-grsecurity.git linux-3.14.x

2. Clean the master

        cd linux-3.14.x
        git checkout master ; git clean -xfd



## Branch history:

[ar71xx-3.14.27-grsecurity](https://github.com/pastcompute/openwrt-cc-ar71xx-hardened/tree/ar71xx-3.14.27-grsecurity) : (PENDING OPENWRT UPDATE) rebase grsecurity patch v3.14.27 on OpenWRT using kernel 3.14.27

[ar71xx-3.14.26-grsecurity](https://github.com/pastcompute/openwrt-cc-ar71xx-hardened/tree/ar71xx-3.14.26-grsecurity) : rebase grsecurity patch v3.14.26 on OpenWRT using kernel 3.14.26