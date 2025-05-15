## 🔮 top-k 예측 방식

### 1. 입력 텍스트 확인 및 유효성 검사

1. 입력값 `text`가 비어 있거나 문자열이 아닌 경우 예외로 처리한다.  
2. 이 경우, `{"error": "No valid input text provided"}, 400` 형태로 에러 응답을 반환한다.

---

### 2. 텍스트 토크나이징 및 텐서 변환

1. `tokenizer()`를 사용하여 입력 텍스트를 토큰화하고 PyTorch 텐서로 변환한다.  
2. 주요 파라미터는 다음과 같다:
   - `return_tensors="pt"`: 텐서 형식 지정
   - `truncation=True`: 최대 길이 초과 시 자름
   - `padding=True`: 길이 맞춤을 위한 패딩
   - `max_length=512`: 최대 입력 길이
3. 생성된 `input_ids`와 `attention_mask`를 추론에 사용할 디바이스(CPU 또는 GPU)로 이동시킨다.

---

### 3. 모델 추론 수행

1. `torch.no_grad()` 문맥에서 추론을 수행하여 연산 그래프 생성을 방지한다.  
2. 모델에 `input_ids`, `attention_mask`를 입력하여 로짓(`logits`)을 얻는다.  
3. `softmax()` 함수를 적용하여 각 클래스에 대한 확률 분포를 계산한다.

---

### 4. 예외 클래스 마스킹 처리

1. 예외 처리 대상 클래스 집합을 `EXCLUDE_CLASSES`에 정의한다.  
   예: `{"배 아프고 몸 무겁게 느껴져서 힘들어"}`
2. 해당 클래스에 해당하는 인덱스를 `label_encoder`에서 조회한다.  
3. 이 인덱스들에 대해 확률을 `-1.0`으로 마스킹 처리하여 예측에서 제외한다.

---

### 5. Top-k 예측 결과 추출

1. `torch.topk()`를 사용하여 확률이 가장 높은 `k`개의 클래스 인덱스와 확률 값을 추출한다.  
2. `topk.indices`: 예측된 클래스 인덱스  
   `topk.values`: 해당 인덱스의 예측 확률

---

### 6. 라벨 디코딩 및 결과 구성

1. 예측된 인덱스를 `label_encoder.inverse_transform()`을 사용하여 실제 질병명으로 디코딩한다.  
2. 예외 클래스에 포함된 질병은 결과에서 제외한다.  
3. 결과는 아래와 같은 형식의 리스트로 구성된다.
    ```json
    [
        { "disease": "감기",         "score": 0.7821 },
        { "disease": "기관지염",     "score": 0.0953 },
        { "disease": "폐렴",         "score": 0.0659 },
        { "disease": "천식",         "score": 0.0341 },
        { "disease": "알레르기 비염", "score": 0.0226 }
    ]
    ```

---

### 7. 최종 반환

1. 구성된 예측 결과 리스트를 JSON 형태로 반환한다.  
2. HTTP 상태 코드 `200`과 함께 아래와 같은 응답 형식으로 전달한다.
    ```json
    {
        "status": 200,
        "result": [
            { "disease": "감기",         "score": 0.7821 },
            { "disease": "기관지염",     "score": 0.0953 },
            { "disease": "폐렴",         "score": 0.0659 },
            { "disease": "천식",         "score": 0.0341 },
            { "disease": "알레르기 비염", "score": 0.0226 }
        ]
    }
    ```