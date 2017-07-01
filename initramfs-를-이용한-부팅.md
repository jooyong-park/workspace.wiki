본 문서는 initramfs (initial RAM file system)를 이용하여 am335x 평가 보드를 부팅하는 방법에 대해 안내하는 문서입니다.

1. [Prerequisites](#prerequisites)
2. [initramfs 이미지 생성하기](#create-initramfs)
3. [커널 빌드하기](#build-kernel)
4. [커널 이미지 복사하기](#copy-kernel)

> NOTE: 인지하고 있는 [문제점](#known-issues)에 대해 확인해 보세요.

## Prerequisites

initramfs를 이용하여 AM335x 평가 보드를 부팅하기 위해서는 다음과 같이 두 가지 사전 작업을 수행해야 합니다.

- [am335x 보드 설정하기](#am335x-board)
- [개발 환경 구성하기](#setup-env)
- [devfs2 바이너리 생성하기](#devfs2)

<a id="am335x-board">

### am335x 보드 설정하기

부팅을 테스트 하는 하드웨어로 사용되는 am335x 보드를 사용할 수 있는 상태로 준비해야 합니다.
am335x 보드를 설정하는 방법에 대한 자세한 안내는 [1602-0030-iEM-AM335x-매뉴얼-V1_2-20161223.docx](https://svn.falinux.com/falinux/1602_0030_EIM_AM335x/doc/1602-0030-iEM-AM335x-%eb%a7%a4%eb%89%b4%ec%96%bc-V1_2-20161223.docx) 문서를 참고하세요.

<a id="setup-env">

### 개발 환경 구성하기

개발 환경을 구성하려면 먼저 부트로더, 커널, 빌드 루트 소스 코드를 PC로 복사하고, 빌드 환경을 설정해야 합니다. 여러분의 PC에 개발 환경을 구성하려면 다음의 안내를 따라 수행하세요.

1. 여러분의 PC에서 작업할 프로젝트 디렉토리를 생성하고, 프로젝트 루트 디렉토리로 이동하세요.

       $ mkdir <프로젝트_디렉토리>
       $ cd <프로젝트_디렉토리>
2. 생성한 프로젝트 디렉토리로 [깃](http://git.falinux.com:10080/wos/am335x.git)에 위치한 am335x 프로젝트를 클론하세요.

       $ git clone http://git.falinux.com:10080/wos/am335x.git
3. 프로젝트 루트 디렉토리에 위치한 am335x 디렉토리로 이동하세요.

       $ cd am335x
4. `source` 명령어를 이용하여 크로스 빌드 환경을 설정하세요.

       $ source bsp/env-4.9.4.env

<a id="devfs2">

### devfs2 바이너리 생성하기
[devfs2 바이너리 생성 가이드](/환경설정.md)를 참고하여 devfs2 바이너리 파일을 생성하세요.

<a id="create-initramfs">

## initramfs 생성하기
[사전 작업](#prerequisites)이 완료 되었다면, initramfs 파일 시스템 이미지를 생성해야 합니다. 파일 시스템 이미지를 생성하려면 다음의 안내를 따라 수행하세요.

1. 터미널에서 아래에 안내된 디렉토리로 이동하세요.

       $ cd <프로젝트_디렉토리>/am335x/bsp/buildroot/buildroot-2016.08.1
2. `source` 명령어를 이용하여 크로스 빌드 환경을 설정하세요.

       $ source ../../env-4.9.4.env
3. 커널에 있는 설정 값을 buildroot로 가지고 오기 위해 아래 안내된 명령어를 터미널에 입력하세요.

       $ ./make.sh defconfig
4. Buildroot의 설정을 바꾸기 위해 다음의 명령어를 입력하세요. 터미널에 Buildroot 설정 창이 나타납니다.

       $ ./make.sh menuconfig

       Buildroot 2016.08.1 Configuration
5. Buildroot 설정 창에서:
    1. **Filesystem images** 메뉴를 선택하세요.

       ```
       - Filesystem images
       ```
    2. **tar the root filesystem** 항목을 선택하세요.

       ```
       -   [*] tar the root filesystem
       ```
    3. Buildroot 설정 창을 닫으면서 5번-6번 단계에서 설정한 값을 저장하세요.
6. initramfs 파일 시스템 이미지를 생성하기 위해 아래 안내된 것과 같이 `make sh` 명령어를 입력하세요.

       $ ./make.sh
       $ ./make.sh image
7. 다음의 명령어를 입력하여 생성된 initramfs 파일 시스템 이미지의 압축을 해제하세요.

       $ cd ../output-buildroot-2016.08.1/images/
       $ sudo tar -C /destination/of/extraction -xf images/rootfs.tar
8. 압축 해제된 디렉토리로 이동하세요.

       $ cd /destination/of/extraction

    1. 아래 안내된 디렉토리 및 파일은 **남기고**, 나머지 항목들은 모두 삭제하세요.

        ```     
       bin  dev  etc  init  lib  lib32  linuxrc  mnt  proc  root  run  sbin  sys  tmp  usr  var
        ```
    2. [사전 작업](#prerequisites)에서 devfs2를 생성하는 과정에서 생성된 sbin 디렉토리와 usr 디렉토리를 압축 해제된 디렉토리로 복사하세요.

9. cpio를 이용하여 initramfs 파일 시스템 이미지를 압축하세요. 다음 안내된 명령어를 이용하세요.

        $ find . -print0 | cpio --null -ov --format=newc ../bsp/kernel/linux-4.4.36/initramfs.cpio

10. initramfs.cpio 파일이 생성되었는지 확인하세요.


<a id="build-kernel">

## 커널 빌드하기
다음의 안내를 따라 am355x 평가 보드에 올릴 커널에 initramfs 이미지를 포함하여 빌드하세요.

1. 터미널에서 아래에 안내된 디렉토리로 이동하세요.

       $ cd <프로젝트_디렉토리>/am335x/bsp/kernel/linux-4.4.36

2. 커널의 설정을 바꾸기 위해 다음의 명령어를 입력하세요. 터미널에 커널 설정 창이 나타납니다.

       $ ./make-am335x.sh menuconfig

       Linux/arm 4.4.36 Kernel Configuration
3. 커널 설정 창에서:
    1. **General setup** 항목을 선택하세요.

       ```
         - General setup  --->
       ```       
    2. **Initial RAM filesystem and RAM disk (initramfs/initrd) support** 항목을 선택하세요. 파일 경로 입력란이 나타납니다.

       ```
       -   [*] Initial RAM filesystem and RAM disk (initramfs/initrd) support
       ```      
    3. 파일 경로 입력란(괄호 표시)에 [initramfs 생성하기](#create-initramfs) 단계에서 생성된 **cpio** 파일의 경로를 입력하세요.

       ```
       -   (<cpio_파일_경로>)    Initramfs source file(s)
       ```    
    4. 커널 설정 창을 닫으면서 3번 단계의 수정 사항을 저장하세요.
4. 커널 이미지를 빌드하세요.

       $ ./make.sh
5. uImage.am335x 파일이 생성되었는지 확인하세요.


<a id="copy-kernel">

## 커널 이미지 복사하기
다음의 안내를 따라 [커널 빌드하기](#build-kernel) 단계에서 생성된 커널 이미지를 am335x 평가 보드로 복사하세요.

1. am355x 평가 보드와 작업하고 있는 PC를 UART 케이블로 연결하세요.
2. PC에서 보드 콘솔 창을 실행하세요.
3. 보드의 전원을 켜세요.
4. uboot 단계에서 PC의 **Enter** 키를 눌러 부팅을 멈추세요.
5. bootram_fat_ram 환경 변수 값을 변경하기 위해 다음의 명령어를 입력하세요.

       $ edit bootram_fat_ram
    1. fdtfile의 로딩 위치를 0x80800000에서 0x83000000으로 변경하세요.
    2. bootm의 로딩 위치를 0x80800000에서 0x83000000으로 변경하세요.
    3. 변경한 값을 저장하세요.

       ```
        $ saveenv
       ```
6. 커널 이미지를 보드에 복사하세요.

       $ run kernel
7. am335x 보드를 재부팅 하기 위해 다음의 명령어를 입력하세요.

       $ reset
8. am335x 보드가 재부팅 되면서 메시지를 출력하는 중 로그인 창이 나타나면, webdav 접속용 아이디와 비밀번호를 입력하세요.

        U-Boot SPL 2015.04 (Jun 27 2017 - 14:55:44)
        detected max. frequency: 800 - retuning MPU-PLL to: 1000 MHz.


        U-Boot 2015.04 (Jun 27 2017 - 14:55:44)

               Watchdog enabled
        I2C:   ready
        DRAM:  512 MiB
        MMC:   OMAP SD/MMC: 0, OMAP SD/MMC: 1

        ...생략...

        Starting kernel ...

        [    0.000000] Booting Linux on physical CPU 0x0

        ...생략...

        [    2.965023] net eth0: initializing cpsw version 1.12 (0)
        [    2.970632] net eth0: initialized cpsw ale version 1.4
        [    2.976018] net eth0: ALE Table size 1024
        [    3.059431] net eth0: phy found : id is : 0x4dd072
        Please enter the username to authenticate with server
        http://192.168.2.185/webdav or hit enter for none.


다음의 메시지가 출력되면 am355x 평가 보드는 initramfs 파일 시스템을 통해 정상적으로 부팅 되었음을 의미합니다.

```
http://192.168.2.185/webdav or hit enter for none.
```

<a id="known-issues">

## 문제점

다음은 initramfs를 통해 am355x 평가 보드를 부팅할 때 발생하는 문제점입니다.

- am355x 평가 보드 부팅 후 webdav 접속 시 ID/Password를 잘못 입력하면, 재입력이 불가합니다. 로그인 인증이 실패하면 am355x 보드를 리셋하세요.
- webdav 접속 후 webdav에 연결 된 디렉토리내의 init 또는 /sbin/init 실행 에러발생(권한 문제로 추정됨)
