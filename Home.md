## Welcome to the openwrt-cc-ar71xx-hardened wiki!

See http://blog.oldcomputerjunk.net/2014/experiments-with-hardening-openwrt-applying-the-grsecurity-patches/ and related articles for what I am trying to do.

**Presently, this procedure has only works with ar71xx target and has only been tested against the carambola2 platform **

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

4. Track upstream up to date

        git pull
        git push origin upstream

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
        git rebase base-v3.14.27 master
        git push origin base-v3.14.27 master

 Note: Output from `git log master --decorate --online` should show each point release:

        deab76f (HEAD, master, base-v3.14.27) Update 3.14.26 --> 3.14.27
        178184b (base-v3.14.26) Update
        52fd6ac (tag: initial_import, base-v3.14.25) import

4. Reapply the openwrt patches.
    ***This should not yet be done, until OpenWRT has bumped to the same kernel version!***

        SOURCES=../openwrt ../embedded-helper-utils/apply-owrt-kernel-patches-to-git.sh v3.14.27
        git push origin owrt-applied-on-v3.14.27

 This creates a new branch, `owrt-applied-on-v3.14.27` from `base-v3.14.27`.
 There will be one commit for each patch that was applied.

 Provided that OpenWRT has no bugs in any patches, expect that all were applied cleanly.

 However, in the event of a conflict, the script will stop and drop into a shell, where you can resolve conflicts. When the shell is exited, note that _all_ files are added, then committed, so remove and `*.rej` files first. (This step has not been necessary for me to date)

 Sample output from `git log --oneline --decorate`

        ddf1ae0 (HEAD, owrt-applied-on-v3.14.27) 998-enable_wilink_platform_without_drivers.patch
        89bfe9e 997-device_tree_cmdline.patch
        b1c231f 996-zsmalloc_allow_module_build.patch
        a2427f7 990-gpio_wdt.patch
        (...)

#### Applying Grsecurity

1. Get the latest stable patch and verify the signature

        cd ..
        wget https://grsecurity.net/stable/grsecurity-3.0-3.14.27-201501011217.patch
        wget https://grsecurity.net/stable/grsecurity-3.0-3.14.27-201501011217.patch.sig
        wget https://grsecurity.net/spender-gpg-key.asc
        gpg --import spender-gpg-key.asc
        gpg --verify grsecurity-3.0-3.14.27-201501011217.patch.sig

2. Apply grsecurity, making a new branch point again:

        cd linux-3.14.x
        git checkout -b grsec-applied-on-owrt-on-v3.14.27
        patch -p1 < ../grsecurity-3.0-3.14.27-201501011217.patch
        
 This will result in several rejects, luckily, not too many.
 First, we commit all changes and new files:

        git add -u
        git st --porcelain|egrep '^\?\? '|egrep -v '\.rej$'|cut -c 4-| xargs git add
        git commit -m "9900: Apply grsecurity update 3.14.27, with four skipped rejects"

 We need to tag this point to make cherry-picking the next iteration easier

        git tag grsec-pending-on-owrt-on-v3.14.27

 This leaves just the rejects visible:

        #	include/linux/fs.h.rej
        #	include/linux/skbuff.h.rej
        #	kernel/time/timer_list.c.rej
        #	mm/vmstat.c.rej

3. Cherry-pick to address rejects

 The hard work has already been done in addressing each of these, so we can just cherry-pick from the previous iteration. (see also http://blog.oldcomputerjunk.net/2014/experiments-with-hardening-openwrt-applying-the-grsecurity-patches/ )

        git cherry-pick grsec-pending-on-owrt-on-v3.14.26..grsec-applied-on-owrt-on-v3.14.26

 All going well (if OpenWRT hasn't changed anything significant) these will apply cleanly.

 Output from `git log --oneline --decorate`:

        096500d (HEAD, grsec-applied-on-owrt-on-v3.14.27) 9911 Fixes openwrt-305-mips-module-reloc.patch to work with grsecurity-3.14.25+
        1d5dd73 9910 Fixes openwrt-930-crashlog.patch to work with grsecurity-3.14.25+
        b8c761c 9905 Fixes openwrt-530-jffs2_make_lzma_available.patch to work with grsecurity-3.14.25+ stricter compiler options
        cd7bd90 9902 Fixes grsecurity-3.14.26 misapplied patches
        b6251cf 9901 Fixes grsecurity-3.14.26 patch rejects
        27b8fc2 (tag: grsec-pending-on-owrt-on-v3.14.27) 9900: Apply grsecurity update 3.14.27, with four skipped rejects
        ddf1ae0 (owrt-applied-on-v3.14.27) 998-enable_wilink_platform_without_drivers.patch
89bfe9e 997-device_tree_cmdline.patch

 Update everything:

        git push origin --tags grsec-applied-on-owrt-on-v3.14.27 owrt-applied-on-v3.14.27
        git branch -f latest-update
        git push -f origin latest-update

#### Generating patches for OpenWRT

 Make a patch set.

        git format-patch owrt-applied-on-v3.14.27..grsec-applied-on-owrt-on-v3.14.27 

 At  the moment there should be 6 patches:

        0001-9900-Apply-grsecurity-update-3.14.27-with-four-skipp.patch
        0002-9901-Fixes-grsecurity-3.14.26-patch-rejects.patch
        0003-9902-Fixes-grsecurity-3.14.26-misapplied-patches.patch
        0004-9905-Fixes-openwrt-530-jffs2_make_lzma_available.pat.patch
        0005-9910-Fixes-openwrt-930-crashlog.patch-to-work-with-g.patch
        0006-9911-Fixes-openwrt-305-mips-module-reloc.patch-to-wo.patch

#### Merging patches into OpenWRT

1. Go back to the OpenWRT clone and make a new start point

        cd ../openwrt
        git checkout upstream
        git checkout -b ar71xx-3.14.27-grsecurity
        git tag ar71xx-3.14.27-grsecurity-base0

2. Copy the generated patches from the Linux directory

        cd ../linux-3.14.x
        for x in `ls -1 *.patch` ; do
          y=`echo $x | sed -e 's/^00[0-9][0-9]-//'`
          cp -v $x ../openwrt/target/linux/ar71xx/patches-3.14/$y
        done
        cd ../openwrt
        git add -A target/linux/ar71xx/patches-3.14
        git commit -m "Apply grsecurity-3.14.27 patches to ar71xx target"
        git tag ar71xx-3.14.27-grsecurity-base1

3. Apply fixes for the following issues: simplest is to try and cherry-pick the previous iteration

 1. Fix an issue with the build system;
 2. Make compat-wireless build with grsecurity
 3. Turn on NX for the openssl package

3. Apply fixes for the following issues: simplest is to try and cherry-pick the previous iteration

        git cherry-pick ar71xx-3.14.26-grsecurity-base1..ar71xx-3.14.26-grsecurity-issues
        git tag ar71xx-3.14.27-grsecurity-issues
        git push origin --tags ar71xx-3.14.27-grsecurity
        git branch -f latest-update
        git push -f origin latest-update

## Testing

#### Regression Testing

* First, build OpenWRT with default kernel configuiration (grsecurity turned off)
* Second, rebuild OpenWRT, after turning on applicable grsecurity options as follows:

        make kernel_menuconfig # and navigate to the grsecurity options

Note that `CONFIG_GRKERNSEC_RANDSTRUCT` must be _left disabled_ because of how OpenWRT requires `CONFIG_MODVERSIONS=n` for module loading.

### Build efficiencies

To avoid masses of re-downloading, start with the following configuration in `openwrt/`:

    CONFIG_TARGET_ar71xx_generic_CARAMBOLA2=y
    CONFIG_DEVEL=y
    CONFIG_DOWNLOAD_FOLDER="/path/to/download/cache"
    CONFIG_BUILD_LOG=y
    
And prepare using

    make defconfig

It is not necessary to rebuild the toolchain each time, so the following will suffice instead of a full `make clean`:

    make target/linux/clean

## Automation

This should be automated, this is not yet a priority for me.

## Branch Changelog

***Branch Changelog for [openwrt-cc-ar71xx-hardened](https://github.com/pastcompute/openwrt-cc-ar71xx-hardened)***

[ar71xx-3.14.27-grsecurity](https://github.com/pastcompute/openwrt-cc-ar71xx-hardened/tree/ar71xx-3.14.27-grsecurity) : rebase grsecurity patch v3.14.27 on OpenWRT using kernel 3.14.27

[ar71xx-3.14.26-grsecurity](https://github.com/pastcompute/openwrt-cc-ar71xx-hardened/tree/ar71xx-3.14.26-grsecurity) : rebase grsecurity patch v3.14.26 on OpenWRT using kernel 3.14.26

## Troubleshooting

It will likely be necessary to create a symbolic link in /lib/modules/... 3.14.x to 3.14.x-grsec from because the modified kernel will otherwise not be able to locate modules.