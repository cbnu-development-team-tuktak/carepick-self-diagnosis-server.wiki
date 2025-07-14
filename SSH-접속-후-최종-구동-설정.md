## ⚙️ SSH 접속 후 최종 구동 설정

### 1️⃣ EC2 인스턴스 SSH 접속
- 로컬 터미널(CMD, PowerShell 등)에서 SSH를 통해 EC2 인스턴스에 접속

  ```bash
  ssh -i "C:/Users/Administrator/.ssh/carepick-self-diagnosis-key.pem" ubuntu@3.34.135.144
  ```
  - `-i` 뒤에는 개인 키(.pem)의 경로를 지정
  - `ubuntu@`는 인스턴스의 기본 사용자이며, 사용하는 AMI에 따라 달라질 수 있음

---
### 2️⃣ pip3 설치 및 업그레이드
- Python 패키지 관리자인 pip3를 설치

  ```bash
  sudo apt update
  sudo apt install python3-pip y
  ```
- 설치 후 버젼 확인
  
  ```bash
  pip3 --version
  ```

---

### 3️⃣ 프로젝트 디렉토리로 이동 후 requirements.txt 설치
- WinSCP를 통해 업로드한 프로젝트 디렉토리로 이동

  ```bash
  cd ~/carepick-self-diagnosis-server
  ```

- requirements.txt에 명시된 패키지들을 설치

  ```bash
  pip3 install --user -r requirements.txt
  ```

  - `--user` 옵션은 시스템 전체가 아닌 사용자 디렉토리에 설치되도록 하는 것

- 설치 도중 특정 패키지 버전 오류가 발생하면, 개별 설치 필요
 
  ```bash
  pip3 install numpy
  pip3 install flask
  pip3 install scikit-learn
  ```

---

### 4️⃣ EBS 디스크 볼륨 확장

#### (1) AWS 콘솔에서 디스크 크기 확장
1. AWS 콘솔 → EC2 → 왼쪽 메뉴에서 **Elastic Block Store → Volumes** 선택
2. 현재 연결된 루트 볼륨 선택 (`/dev/nvme0n1`)
3. 상단 **Actions → Modify Volume**을 클릭
4. **Size** 항목을 기존의 8GB에서 더 큰 값 16GB로 변경 후 "Modify" 버튼 클릭
5. 수 초 내로 `optimizing` 상태로 바뀐 것을 확인

#### (2) 인스턴스 내에서 확장 적용
- SSH로 접속한 후 파일 시스템에 확장을 적용
  ```bash
  # 파일 시스템 확장 적용 (ext4 기준)
  sudo grwopart /dev/nvme0n1 1
  sudo resize2fx /dev/nvme0n1p1
  ```
- 디스크 확장을 확인
  ```bash
  df -h
  ``` 

---

5️⃣ 가상 메모리 설정
물리 메모리가 부족한 상황에서 서버가 정상 작동하도록, <br>
가상 메모리(swap)을 수동으로 생성

#### (1) Swap 파일 생성 및 활성화
```bash
# 4GB 크기의 swap 파일을 생성
sudo fallocate -l 4G /swapfile

# 생성한 swap 파일의 권한을 600으로 설정 (소유자만 읽고 쓸 수 있도록)
sudo chmod 600 /swapfile

# swap 영역으로 초기화
sudo mkswap /swapfile

# swap 활성화 
sudo swapon /swapfile
```
---

#### (2) Swap 활성화 확인
```bash
free -h
```

#### (3) 부팅 시 자동 적용
```bash
# 부팅 시 swap 자동 마운트 설정을 /etc/fstab에 추가
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

6️⃣ systemd 서비스 등록
EC2 시작 시 Flask 앱이 자동 실행되도록 systemd에 등록

#### (1) Gunicorn 테스트 실행
```bash
# 프로젝트 디렉토리로 이동
cd ~/carepick-self-diagnosis-server

# Gunicorn으로 Flask 앱 실행 (워커 4개, 포트 10000에서 외부 접속 허용)
gunicorn -w 4 -b 0.0.0.0:10000 app:app
```

#### (2) systemd 서비스 파일 생성
```bash
sudo nano /etc/systemd/system/carepick.service
```

```ini
# 서비스 설명 및 네트워크가 준비된 후 시작되도록 설정
[Unit]
Description=Carepick Flask Gunicorn Service
After=network.target

[Service]
# 서비스를 실행할 사용자
User=ubuntu

# 서비스의 작업 디렉토리 (Flask 앱이 위치한 폴더)
WorkingDirectory=/home/ubuntu/carepick-self-diagnosis-server

# Gunicorn을 사용하여 앱 실행
ExecStart=/home/ubuntu/.local/bin/gunicorn -w 4 -b 0.0.0.0:10000 app:app

# 서비스가 중단될 경우 자동 재시작
Restart=always

# 실행 환경의 PATH 설정
Environment="PATH=/home/ubuntu/.local/bin:/usr/bin"

[Install]
# 시스템 부팅 시 자동 시작
WantedBy=multi-user.target
```

#### (3) 서비스 활성화 및 시작
```bash
# systemd 자체를 다시 실행
sudo systemctl daemon-reexec

# systemd 설정 파일 변경 내용을 반영
sudo systemctl daemon-reload

# carepick 서비스를 부팅 시 자동 시작 되도록 부팅
sudo systemctl enable carepick

# carepick 서비스를 즉시 시작
sudo systemctl start carepick
```

#### (4) 서비스 상태 및 로그 확인
```bash
# carepick 서비스의 현재 상태 확인
sudo systemctl status carepick

# carepick 서비스의 실시간 로그 출력
journalctl -u carepick -f
```

---

7️⃣ 로그 용량 자동 정리 설정 (logrotate)

로그가 지속적으로 쌓이는 것을 방지하기 위해 `logrotate`를 설정

#### (1) 로그 디렉토리 지정 (예: `/var/log/carepick`)
```bash
# carepick 전용 로그 디렉토리 생성
sudo mkdir -p /var/log/carepick

# 해당 디렉토리의 소유자를 ubuntu 사용자로 변경
sudo chown ubuntu:ubuntu /var/log/carepick
```

#### (2) gunicorn 실행 경로 수정 (로그 경로 포함)
`ExecStart`를 수정
```ini
# Gunicorn으로 Flask 앱 실행
# -w 4: 워커 4개 사용
# -b 0.0.0.0:10000: 모든 IP에서 포트 10000으로 접속 허용
# --access-logfile: 접근 로그 저장 위치
# --error-logfile: 에러 로그 저장 위치
ExecStart=/home/ubuntu/.local/bin/gunicorn -w 4 -b 0.0.0.0:10000 app:app \
  --access-logfile /var/log/carepick/access.log \
  --error-logfile /var/log/carepick/error.log
```

#### (3) logrotate 설정 추가
```bash
sudo nano /etc/logrotate.d/carepick
```

```nginx
# /var/log/carepick 디렉토리의 모든 .log 파일을 대상으로 로그 순환 설정
/var/log/carepick/*.log {
    daily # 매일 로그 순환
    rotate 7 # 최대 7개까지 보관 (8일차부터 삭제)
    compress # 오래된 로그는 gzip 등으로 압축
    missingok # 로그 파일이 없어도 에러 없이 통과
    notifempty # 로그가 비어있으면 순환하지 않음
    copytruncate # 로그 파일을 복사한 후 원본 파일 내용을 바꿈
}
```
