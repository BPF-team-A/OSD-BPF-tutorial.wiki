## samples/bpf/xdp_rx_info 실행하는 방법
```
vm에서

sudo dpkg -i ./*.deb
reboot

virtualBox Global Tools -> create
vm settings -> network -> attached to를 Host-only Adapter로 변경.

sudo apt-get install llvm clang

bpf/에서 sudo ./xdp_rxq_info --dev enp0s3
```
## `hping --flood` 보내는 방법
```
host 에서
sudo apt-get install hping3

sudo hping3 -2 127.0.0.1 -k --flood
로 ping 전송 후 vm에서 결과 확인.
```
## rx_queue 로그 확인