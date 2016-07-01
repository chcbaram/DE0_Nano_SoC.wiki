## ubuntu 16.04 LTS 설치 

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

  - GCC 설치
This is a pre-built (64bit) version of Linaro GCC that runs on generic linux, sorry (32bit) x86 users, it's time to upgrade...
Download/Extract:
~/
wget -c https://releases.linaro.org/components/toolchain/binaries/5.3-2016.02/arm-linux-gnueabihf/gcc-linaro-5.3-2016.02-x86_64_arm-linux-gnueabihf.tar.xz
tar xf gcc-linaro-5.3-2016.02-x86_64_arm-linux-gnueabihf.tar.xz
export CC=`pwd`/gcc-linaro-5.3-2016.02-x86_64_arm-linux-gnueabihf/bin/arm-linux-gnueabihf-