Initramfs (initial RAM file system)를 이용하여 am335x 평가 보드를 부팅하는 방법에 대해 안내하는 문서입니다.

## Prerequisites
initramfs를 이용하여 AM335x 평가 보드를 부팅하기 위해서는 다음과 

- [am335x 보드 설정하기](#am335x-board)
- [빌드 환경 구성하기](#빌드-환경-구성하기) 

### am335x 보드 설정하기 <a id="am335x-board">

	iEM-AM335x-매뉴얼-V1_2-20161223.pdf

### 빌드 환경 구성하기 <a id="setup-env">
        $ mkdir <작업폴더>
        $ cd <작업폴더>
        $ git clone http://git.falinux.com:10080/wos/am335x.git
        $ cd am335x
        $ source bsp/env-4.9.4.env

## initramfs 생성

        $ cd <작업폴더/am335x/bsp/buildroot/buildroot-2016.08.1>
        $ source ../../env-4.9.4.env
        $ ./make.sh defconfig
        $ ./make.sh menuconfig

>Buildroot 2016.08.1 Configuration
>
>- Filesystem images
>-   [*] tar the root filesystem

        $ ./make.sh
        $ ./make.sh image
        $ cd ../output-buildroot-2016.08.1/images/
        $ sudo tar -C /destination/of/extraction -xf images/rootfs.tar
        $ cd /destination/of/extraction

> **디렉토리 구조**
>
> - bin  dev  etc  init  lib  lib32  linuxrc  mnt  proc  root  run  sbin  sys  tmp  usr  var
> - copy davfs 빌드 이미지 : sbin, usr

        $ find . -print0 | cpio --null -ov --format=newc > ../bsp/kernel/linux-4.4.36/initramfs.cpio

## kernel 빌드

        $ cd <작업폴더/am335x/bsp/kernel/linux-4.4.36>
        $ ./make-am335x.sh menuconfig

>Linux/arm 4.4.36 Kernel Configuration
>
> - General setup  ---> 
> -   [*] Initial RAM filesystem and RAM disk (initramfs/initrd) support
> -   (cpio생성파일경로)    Initramfs source file(s) 

        $ ./make.sh

## 이미지 copy

보드 console (bootram_fat_ram의 fdt, bootm 로딩 위치 변경 후 이미지 다운로드)

        $ edit bootram_fat_ram
        $ bootram_fat_ram=echo; echo Booting from eMMC (FAT32 Area bootting) ...; fatload mmc 1:1 0x83000000 ${fdtfile}; fatload mmc 1:1 0x81000000 ${kernelfile}; fatload mmc 1:1 0x82000000 ${ramdiskfile}; bootm 0x81000000 - 0x83000000
	$ saveenv

		
## 문제점

부팅 후 webdav 접속시 ID/password 입력 에러시 재입력 불가
webdav 접속 후 init 실행 에러( 권한 문제로 추정됨)