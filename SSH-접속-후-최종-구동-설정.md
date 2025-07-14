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