## 📨 POST 요청 테스트

### [REQBIN](https://reqbin.com/)
![](https://lh3.googleusercontent.com/sbFl8gN0KRSCx2KZFq7TAU8EdJVEBaKe5JQg2B08gXjGH3jWSySNaI68wQ6t7DrcBXinyCybWXOsijA6x8R4S-dO-w=s1280-w1280-h800)
- GET, POST, PUT 등의 다양한 메서드를 통해 HTTP 요청을 송수신할 수 있는 사이트

---

### 🅿️ POST 메서드 응답 송수신 방법
1. **요청 주소 입력**  
   ```
   http://localhost:5000/disease/mini
   ```

2. **HTTP 메서드 설정**  
   - `POST`로 설정

3. **Query Params 설정**  
   - `k=5`  
   - 또는 URL에 직접 `?k=5` 추가

4. **BODY 탭에서 요청 데이터 입력**  
   ```json
   {
       "text": "기침이 나고 열이 납니다"
   }
   ```

5. **Headers 설정**  
   - Key: `Content-Type`  
   - Value: `application/json`

6. **Send 버튼 클릭 후 응답 확인**  
   - 한글 출력이 깨질 수 있으나 **응답 유무만 확인**하면 충분함
