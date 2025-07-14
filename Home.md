## 📌 프로젝트 소개
본 프로젝트는 **기존에 학습된 질병 예측 모델**을 **Flask 서버**로 구성하여, <br>
입력 문장에 대해 **모델의 예측 결과**를 **실시간으로 제공**하는 시스템입니다.

사용자가 **자연어로 작성한 증상 문장**을 입력하면, **Spring Boot 서버**는 이를 **Flask 서버**에 전달하고,  
**Flask 서버**는 **Top-k 질병 목록**를 반환합니다.

이후 **Spring Boot 서버**는 반환된 질병명을 기반으로 **내부 데이터베이스에서 진료과 목록을 조회**하고,  
사용자가 적절한 진료과를 선택해 **병원 추천 단계로 연계**할 수 있도록 안내합니다.

---

## 🖲️ 예측 모델 구성

현재 시스템은 다음과 같은 3가지 예측 모델을 기준으로 설계되어 있습니다.

- **질병 예측 모델 (mini)**  
  사용자가 입력한 문장을 기반으로  
  전체 질병 중에서 Top-k 질병을 직접 예측하는 **단일 단계 모델**입니다.

- **진료과 예측 모델**  
  입력 문장에서 먼저 진료과를 예측하고,  
  이후 해당 진료과에 속한 질병을 추천하는 구조로 확장하기 위한 **진료과 분류 전용 모델**입니다.

- **질병 심층 예측 모델 (advanced)**  
  진료과 예측 모델의 결과를 기반으로,  
  특정 진료과에 속한 질병만을 대상으로 예측을 수행하는 **2단계 심화 모델**입니다.

---
## 📑 문서 가이드  

### 🖲️ 모델 로드
- [💾 모델 로드 방법](https://github.com/cbnu-development-team-tuktak/carepick-self-diagnosis-server/wiki/모델-로드-방법)
- [💠 질병 단순 예측 모델 로드](https://github.com/cbnu-development-team-tuktak/carepick-self-diagnosis-server/wiki/질병-단순-예측-모델-로드)
- [💠 진료과 예측 모델 로드](https://github.com/cbnu-development-team-tuktak/carepick-self-diagnosis-server/wiki/진료과-단순-예측-모델-로드)
- [💠 질병 심화 예측 모델 로드](https://github.com/cbnu-development-team-tuktak/carepick-self-diagnosis-server/wiki/질병-심화-예측-모델-로드)

### 🔮 예측 방식
- [💠 top-k 예측 방식](https://github.com/cbnu-development-team-tuktak/carepick-self-diagnosis-server/wiki/top%E2%80%90k-%EC%98%88%EC%B8%A1-%EB%B0%A9%EC%8B%9D)
### 📡 라우트 설정
- [📡 질병 예측 라우트 설정](https://github.com/cbnu-development-team-tuktak/carepick-self-diagnosis-server/wiki/질병-예측-라우트-설정)

### 📦 배포
- [📕 AWS 인프라 개념 정리](https://github.com/cbnu-development-team-tuktak/carepick-self-diagnosis-server/wiki/AWS-%EC%9D%B8%ED%94%84%EB%9D%BC-%EA%B0%9C%EB%85%90-%EC%A0%95%EB%A6%AC)
- [⚙️ EC2 인스턴스 설정 및 구성 절차](https://github.com/cbnu-development-team-tuktak/carepick-self-diagnosis-server/wiki/EC2-%EC%9D%B8%EC%8A%A4%ED%84%B4%EC%8A%A4-%EC%84%A4%EC%A0%95-%EB%B0%8F-%EA%B5%AC%EC%84%B1-%EC%A0%88%EC%B0%A8)
- [📩 WinSCP를 통한 서버 소스 코드 복제](https://github.com/cbnu-development-team-tuktak/carepick-self-diagnosis-server/wiki/WinSCP%EB%A5%BC-%ED%86%B5%ED%95%9C-%EC%84%9C%EB%B2%84-%EC%86%8C%EC%8A%A4-%EC%BD%94%EB%93%9C-%EB%B3%B5%EC%A0%9C)
- [⚙️ SSH 접속 후 최종 구동 설정](https://github.com/cbnu-development-team-tuktak/carepick-self-diagnosis-server/wiki/SSH-%EC%A0%91%EC%86%8D-%ED%9B%84-%EC%B5%9C%EC%A2%85-%EA%B5%AC%EB%8F%99-%EC%84%A4%EC%A0%95)
### 🔖 부록
- [📨 POST 요청 테스트](https://github.com/cbnu-development-team-tuktak/carepick-self-diagnosis-server/wiki/POST-요청-테스트)
- [📁 Github LFS](https://github.com/cbnu-development-team-tuktak/carepick-self-diagnosis-server/wiki/LFS)