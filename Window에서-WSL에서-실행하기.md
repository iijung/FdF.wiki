WSL에서 리눅스 GUI 프로그램을 사용하기 위해서는 아래의 단계가 필요합니다.

# VcXsrv Windows X Server 설치
 - https://sourceforge.net/projects/vcxsrv/

# XLaunch 실행
- Display settings
  - [x] Multiple windows
  - Display number: `-1`
- Client startup
  - [x] Start no client
- Extra settings
  - [x] Clipboard
    - [x] Primary Selection
  - [x] Native opengl
  - [x] Disable access control
  - Additional parameters for VcXsrv
    ```
    -ac
    ```
- Finish configuration
  - `Save configuration` 후 해당 파일 클릭 시 위 옵션이 적용되어 XLaunch가 실행됨

# WSL Display 설정
- WSL 에서는 호스트와 이더넷이 분리되어 동적 IP가 할당되므로 DISPLAY에 동적 IP 설정 필요
   ```
   $ echo 'export DISPLAY=$(grep -oP "(?<=nameserver ).+" /etc/resolv.conf):0' >> ~/.bashrc
   $ source ~/.bashrc
   ```
- 만약, `Error: Can't open display: xxx.xxx.xxx.xxx:0` 오류가 발생한 경우 `DISPLAY=:0`으로 설정
   ```
   $ export DISPLAY=:0
   ```

# 설치 확인 (선택)
```
$ apt install -y x11-apps
$ xeyes
```