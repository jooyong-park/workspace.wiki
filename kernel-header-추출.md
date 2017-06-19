# make headers_install 명령을 통해서 사용자 영역에서 사용할 수 있는 kernel header 를 추출
kernel header 는 system call 이나 system call 과 연관된 구조체, 상수 등을 정의하는데 사용
glibc 나 uClibc 가 대표적으로 사용하고 있는 라이브러리

header가 어떤 CPU architecture에 사용되지는지, 어디에 설치할지만 결정 후 아래 명령을 실행
ex) arm architecture, /develop/header 위치에 설치
### > make headers_install ARCH=arm INSTALL_HDR_PATH=/develop/header> 

make headers_install_all
