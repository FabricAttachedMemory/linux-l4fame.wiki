Welcome to the linux-l4fame wiki!

## Merging upstream linux-stable changes into mdc branch (example using linux-4.13.y branch)

    git clone git@github.com:FabricAttachedMemory/linux-l4fame.git
    cd linux-l4fame
    git remote add upstream https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux-stable.git
    git fetch upstream
    git checkout mdc/linux-4.13.y
    git merge upstream/linux-4.13.y
    git push

## Building Debian kernel package for MFT (this can be done on a "torms" system)

    sudo apt-get install build-essential libssl-dev gcc-aarch64-linux-gnu fakeroot
    git clone https://github.com/FabricAttachedMemory/linux-l4fame.git
    cd linux-l4fame
    git checkout mdc/linux-4.14.y
    cp config.arm64-mft .config
    make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- -s -j40 bindeb-pkg
