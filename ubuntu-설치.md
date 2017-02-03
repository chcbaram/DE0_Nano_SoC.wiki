## Ubuntu 16.04 LTS 설치 

https://eewiki.net/display/linuxonarm/DE0-Nano-SoC+Kit 사이트의 우분투 설치법을 따라하면서 일부 추가할 사항을 정리해보았다.


  - **사전 패키지 설치**

    ```c
    sudo apt-get update
    sudo apt-get install build-essential fakeroot lzma lzop libncurses5-dev:amd64

    sudo apt-get install make
    sudo apt-get install gcc
    sudo apt-get install device-tree-compiler
    sudo apt-get install bc

    git config --global user.email "you@example.com"
    ```

  - **gcc 설치**
     ```
     wget -c https://releases.linaro.org/components/toolchain/binaries/5.3-2016.02/arm-linux-gnueabihf/gcc-linaro-5.3-2016.02-x86_64_arm-linux-gnueabihf.tar.xz     
     tar xf gcc-linaro-5.3-2016.02-x86_64_arm-linux-gnueabihf.tar.xz
     export CC=`pwd`/gcc-linaro-5.3-2016.02-x86_64_arm-linux-gnueabihf/bin/arm-linux-gnueabihf-
     ```

  - **uboot**
    ```
    git clone https://github.com/u-boot/u-boot
    cd u-boot/
    git checkout v2016.05 -b tmp
    ```

    ```
    wget -c https://rcn-ee.com/repos/git/u-boot-patches/v2016.05/0001-de0_nano-fixes.patch  
    patch -p1 < 0001-de0_nano-fixes.patch
    ```
    ```
    make ARCH=arm CROSS_COMPILE=${CC} distclean
    make ARCH=arm CROSS_COMPILE=${CC} socfpga_de0_nano_soc_defconfig
    make ARCH=arm CROSS_COMPILE=${CC} u-boot-with-spl.sfp
    ```

  - **linux kernel**
    ```
    git clone https://github.com/RobertCNelson/socfpga-kernel-dev
    cd socfpga-kernel-dev/
    ```
    ```
    git checkout origin/v4.5.x -b tmp
    ```
    ```
    ./build_kernel.sh
    ```

  - **root file system**
    - Ubuntu 16.04 LTS
      - id : ubuntu
      - pw : temppwd
    ```
    wget -c https://rcn-ee.com/rootfs/eewiki/minfs/ubuntu-16.04-minimal-armhf-2016-06-06.tar.xz
    tar xf ubuntu-16.04-minimal-armhf-2016-06-06.tar.xz
    ```


  - **sd card 파티션**
    - <= 2.25
    ```
    sudo sfdisk --unit M ${DISK} <<-__EOF__
    1,1,0xA2,
    2,4096,0x83,
    ,,,-
    __EOF__
    ```
    - >= 2.26
    ```
    sudo sfdisk ${DISK} <<-__EOF__
    1,1M,0xA2,
    2M,4096M,0x83,
    ,,,-
    __EOF__
    ```
