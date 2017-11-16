Welcome to the linux-l4fame wiki!

## Merging upstream linux-stable changes into mdc branch (example using linux-4.13.y branch)

    git clone https://github.com/FabricAttachedMemory/linux-l4fame.git
    cd linux-l4fame.git
    git remote add upstream https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux-stable.git
    git fetch upstream
    git checkout mdc/linux-4.13.y
    git merge upstream/linux-4.13.y
    git push

