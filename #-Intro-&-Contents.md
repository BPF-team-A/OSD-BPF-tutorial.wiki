# 경북대학교 2018 공개SW 체험캠프

해당 체험 캠프에서 **BPF_kernel**프로젝트에 참여해 수행한 내용을 정리한 보고서입니다.
* 팀 이름 : A
* 팀 멤버
  * 곽대훈
  * 서창호
  * 권예환
  * 홍성기


## Contents

1. [Git Github 협업실습과정 보고서](https://github.com/BPF-team-A/OSD-BPF-tutorial/wiki/%231-Git-Github-%ED%98%91%EC%97%85%EC%8B%A4%EC%8A%B5%EA%B3%BC%EC%A0%95-%EB%B3%B4%EA%B3%A0%EC%84%9C)
1. [프로젝트 소개](https://github.com/BPF-team-A/OSD-BPF-tutorial/wiki/%232-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EC%86%8C%EA%B0%9C)
1. [개발환경구성 방법 보고서](https://github.com/BPF-team-A/OSD-BPF-tutorial/wiki/%233-%EA%B0%9C%EB%B0%9C%ED%99%98%EA%B2%BD%EA%B5%AC%EC%84%B1-%EB%B0%A9%EB%B2%95-%EB%B3%B4%EA%B3%A0%EC%84%9C)
1. [samples/bpf/xdp_rx_info를 활용한 실습방법 보고서](https://github.com/BPF-team-A/OSD-BPF-tutorial/wiki/%234-samples%5Cbpf%5Cxdp_rx_info%EB%A5%BC-%ED%99%9C%EC%9A%A9%ED%95%9C-%EC%8B%A4%EC%8A%B5%EB%B0%A9%EB%B2%95-%EB%B3%B4%EA%B3%A0%EC%84%9C)


## reference

* https://cilium.readthedocs.io/en/v1.2/

## 추가 사항

리드더독스 서비스로 f


xdp_rxq_info_user에서 xdp_rxq_info_kernel커널을 부름, 소스코드 분석 해보기


```
host에서 git/linux bpf꺼 클론받아 오기.
sudo make-kpkg -j8 --initrd --append-to-vertion=<버전이름> kernel-image kernel-headers modules
-> .deb 파일 생성

linux디렉토리에서 sudo make headers_install
linux/samples/bpf/에서 sudo make
-> sample code compile 완료

(scp <보내는곳> <받는곳>) 을 통해서 생성된 .deb 파일을 vm으로 가져오기.
(scp -r <보내는곳> <받는곳>) 을 통해서 컴파일 완료한 bpf디렉토리 가져오기.
```
```
vm에서

sudo dpkg -i ./*.deb
reboot

virtualBox Global Tools -> create
vm settings -> network -> attached to를 Host-only Adapter로 변경.

sudo apt-get install llvm clang

bpf/에서 sudo ./xdp_rxq_info --dev enp0s3
```
```
host 에서
sudo apt-get install hping3

sudo hping3 -2 127.0.0.1 -k --flood
로 ping 전송 후 vm에서 결과 확인.
```