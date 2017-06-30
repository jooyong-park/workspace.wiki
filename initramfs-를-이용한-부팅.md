## prerequisite

### am335x 보드 세팅
	iEM-AM335x-매뉴얼-V1_2-20161223.pdf

### 빌드 환경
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

>Filesystem images
>
>[*] tar the root filesystem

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
> -General setup  ---> 
> -[*] Initial RAM filesystem and RAM disk (initramfs/initrd) support
> -(cpio생성파일경로)    Initramfs source file(s) 

        $ ./make.sh

## davfs2 file download & build

        $ wget http://download.savannah.nongnu.org/releases/davfs2/davfs2-1.5.4.tar.gz
        $ tar xvf davfs2-1.5.4.tar.gz
        $ cd davfs2-1.5.4
        $ ./configure --host=arm-buildroot-linux-gnueabihf --with-neon=/home/jooyongpark/gitlab/am335x/neon-0.30.2/image/usr/local ac_cv_func_malloc_0_nonnull=yes
        $ make
        $ make DESTDIR=<destdir>  install

------------------------------------------------------
    Configuration for building davfs2 1.5.4:

    Install Prefix:            /usr/local
    Compiler:                  arm-buildroot-linux-gnueabihf-gcc
    Large File Support:        yes
    Neon Library:              library in /usr/local (0.30.2)
                               SSL is not supported by neon
    National Language Support: libc
------------------------------------------------------

## 이미지 copy

보드 console	
        $ nfsmnt -->아이피주소 변경 후 빌드 된 이미지 폴더로 이동
		$ cp -rf <이미지> <루트 />
		
## 테스트 방법

보드 console
		$ mkdir <마운트 될 폴더>
		$ mount.davfs <webdav 주소> <마운트 될 폴더>
		
		
