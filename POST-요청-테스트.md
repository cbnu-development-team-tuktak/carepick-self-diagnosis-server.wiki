## 📨 POST 요청 테스트

### [REQBIN](https://reqbin.com/)
![](https://lh3.googleusercontent.com/sbFl8gN0KRSCx2KZFq7TAU8EdJVEBaKe5JQg2B08gXjGH3jWSySNaI68wQ6t7DrcBXinyCybWXOsijA6x8R4S-dO-w=s1280-w1280-h800)
- GET, POST, PUT 등의 다양한 메서드를 통해 HTTP 요청을 송수신할 수 있는 사이트

---

- POST 메서드 응답 송수신 방법
  1. 링크를 입력한다: `http://localhost:5000/disease/mini`
  2. 메서드를 `POST`로 설정한다.
  3. 매개변수(Query Params)에서 `k=5`로 설정한다.  
     (또는 링크에 직접 `?k=5`를 입력해도 무관)
  4. `BODY` 탭에서 `text` 값을 입력한다.  
     예시:
     ```json
     {
       "text": "기침이 나고 열이 납니다"
     }
     ```
  5. `Headers` 탭에서 `Content-Type`을 `application/json`으로 설정한다.
  6. **Send** 버튼을 눌러 아래에 출력되는 송신 결과를 확인한다.  
     (주의: 한글 출력이 깨질 수 있으나, 출력 여부만 확인하면 된다.)
