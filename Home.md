Welcome to the OSD-BPF-tutorial A Team wiki!

## reference

* https://cilium.readthedocs.io/en/v1.2/

## 추가 사항

리드더독스 서비스로 f


xdp_rxq_info_user에서 xdp_rxq_info_kernel커널을 부름, 소스코드 분석 해보기


```
host에서 git/linux bpd꺼 클론받아 오기.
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
vertualBox settings->Network->advanced->port porwarding->host port 2222, guest port 22 설정 시 루프백으로 ssh 가능
sudo dpkg -i ./*.deb
reboot

sudo apt-get install llvm clang

bpf/에서 sudo ./xdp_rxq_info --dev enp0s3
```
```
host 에서
sudo apt-get install hping3

sudo hping3 -2 127.0.0.1 -s 2222 -p 22 -k --flood
로 ping 전송 후 vm에서 결과 확인.
```