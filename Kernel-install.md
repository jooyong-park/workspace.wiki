## * make modules_install
컴파일된 모듈이 /lib/modules 하위에 인스톨 된다

## * make install
커널 이미지가 /boot 아래에 인스톨 된다
 - 페도라계열 : 부팅 시 초기화용 파일시스템 이미지 함께 생성되어 /boot 하위에 동일하게 인스톨
 - 우분투(데비안)계열 : 하기 명령을 이용하여 부팅시 초기화용 파일시스템 이미지를 생성, 인스톨되도록 한다
   ### * update-ibnitramfs -c -k \<kernel version\>


/lib/modules/\<kernel version\>/ : 모듈이 배치된 디렉토리

/boot/vmlinuz-\<kernel version\> : 커널 이미지 파일

/boot/initramfs-\<kernel version\> : 부팅 시 초기화용 파일시스템 이미지

or /boot/initrd.img-\<kernel version\> 

/boot/Systemmap-\<kernel version\> : 어드레스 정보 파일

시스템 설정에 따라 지금 인스톨한 커널로 부팅하기 위해 grup를 수동으로 설정해야할 때 
/boot/grub/menu.list 편집 후  
## update-grup 

