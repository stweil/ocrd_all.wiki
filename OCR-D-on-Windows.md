    # Memory usage of WSL1 with Debian stable, no additional packages.
    sudo du -mscx /
    366     /
    366     total

    # 55 MiB
    sudo apt install --no-install-recommends ca-certificates git make
    git clone https://github.com/OCR-D/ocrd_all.git

    mkdir -p $HOME/src/github/OCR-D
    cd $HOME/src/github/OCR-D
    # Installation can take about 20 minutes.
    sudo nohup make deps-ubuntu | tee -a build.log

    sudo apt clean
    sudo du -mscx /
    1824    /
    1824    total

    Filesystem      Size  Used Avail Use% Mounted on
    rootfs          689G  520G  169G  76% /

    # Building all OCR-D tools takes from 20 minutes (modern fast desktop PC) to 60 minutes (older desktop PC).
    make all

    du -hsc ../ocrd_all/
    5.1G    ../ocrd_all/
    5.1G    total

    Filesystem      Size  Used Avail Use% Mounted on
    rootfs          689G  526G  163G  77% /
