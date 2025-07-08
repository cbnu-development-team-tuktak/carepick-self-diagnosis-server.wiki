## 📩 WinSCP를 통한 서버 소스 코드 복제

### 1️⃣ WinSCP 접속 설정
- **파일 프로토콜**: SCP
- **호스트 이름**: EC2 인스턴스의 공인 IP 주소 (예: `3.34.135.144`)
- **포트 번호**: 22
- **사용자 이름**: `ubuntu` (AWS의 인스턴스 AMI에 맞춤)
- **비밀번호**: (사용하지 않음)
- **키 파일 경로**: `.pem` 형식의 개인 키 파일 (예: `carepick-self-diagnosis-key.pem`)
  - \[Advanced] → \[Authentication] → **Private key file** 항목에 설정

---

### 2️⃣ 서버 소스 코드 업로드 절차
- **좌측**: 로컬 디렉토리 (예: `C:/Users/Administrator/Desktop/CBNU/2025년 1학기 강의자료/졸업작품/carepick-self-diagnosis-server`)
- **우측**: 원격 서버 디렉토리
- 로컬에서 전체 프로젝트 폴더(`carepick-self-diagnosis-server`)를 선택한 후 드래그하여 우측에 드롭
- 전송 완료 후, 서버 내 경로는 `/home/ubuntu/carepick-self-diagnosis-server`

---

### 3️⃣ 이후 조치
- 서버 내에서 해당 디렉토리로 이동(`cd ~/carepick-self-diagnosis-server`)
- `requirements.txt`를 기반으로 Python 패키지 설치
- Flask 서버를 실행