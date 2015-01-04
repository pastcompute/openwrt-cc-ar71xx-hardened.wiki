## Welcome to the openwrt-cc-ar71xx-hardened wiki!

See http://blog.oldcomputerjunk.net/2014/experiments-with-hardening-openwrt-applying-the-grsecurity-patches/ and related articles for what I am trying to do.

## Synchronisation Procedure

I followed this procedure after OpenWRT and grsecurity both bumped to the next 3.14.x kernel.

#### Helper tools

        git clone https://github.com/pastcompute/embedded-helper-utils.git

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
 This Linux fork was created by importing the source from kernel.org : linux-3.14.25.tar.xz and then applying the update patches.

        cd ..
        git clone https://github.com/pastcompute/oopenwrt-cc-linux-3.14.x-grsecurity.git linux-3.14.x

 Note: Output from `git log master --decorate --online` should show each point release:

        178184b (HEAD, master, base-3.14.26) Update
        52fd6ac (tag: initial_import, base-3.14.25) import

2. Clean the master

        git checkout master ; git clean -xfd

3. Track the next Linux upstream

        git checkout -b base-v3.14.27
        wget https://www.kernel.org/pub/linux/kernel/v3.x/incr/patch-3.14.26-27.xz
        xzcat patch-3.14.26-27.xz |patch -p1
        git commit -m "Update 3.14.26 --> 3.14.27" -a

 Note: Output from `git log master --decorate --online` should show each point release:

        deab76f (HEAD, master, base-v3.14.27) Update 3.14.26 --> 3.14.27
        178184b (base-v3.14.26) Update
        52fd6ac (tag: initial_import, base-v3.14.25) import

4. Reapply the openwrt patches.
    ***This should not yet be done, until OpenWRT has bumped to the same kernel version!***

        SOURCES=../openwrt ../embedded-helper-utils/apply-owrt-kernel-patches-to-git.sh v3.14.27

 This creates a new branch, `owrt_applied_v3.14.27` from `master`, which will be `base-v3.14.27`.
 There will be one commit for each patch that was applied.

 Provided that OpenWRT has no bugs in any patches, expect that all were applied cleanly.

 However, in the event of a conflict, the script will stop and drop into a shell, where you can resolve conflicts. When the shell is exited, note that _all_ files are added, then committed, so remove and `*.rej` files first. (This step has not been necessary for me to date)


## Branch history:

[ar71xx-3.14.27-grsecurity](https://github.com/pastcompute/openwrt-cc-ar71xx-hardened/tree/ar71xx-3.14.27-grsecurity) : (PENDING OPENWRT UPDATE) rebase grsecurity patch v3.14.27 on OpenWRT using kernel 3.14.27

[ar71xx-3.14.26-grsecurity](https://github.com/pastcompute/openwrt-cc-ar71xx-hardened/tree/ar71xx-3.14.26-grsecurity) : rebase grsecurity patch v3.14.26 on OpenWRT using kernel 3.14.26