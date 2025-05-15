## 🔮 Top-k 예측 방식 요약

### 1. 입력 텍스트 확인 및 전처리
- `text`가 비어 있거나 문자열이 아닐 경우 예외 처리
- 유효하지 않으면 `{"error": "No valid input text provided"}, 400` 반환

---

### 2. 텍스트 토크나이징 (BERT 입력 변환)
- `tokenizer()`를 사용해 입력 텍스트를 토큰화 및 텐서로 변환
  - `return_tensors="pt"`: PyTorch 텐서 반환
  - `truncation=True`: 길이 자름
  - `padding=True`: 패딩 추가
  - `max_length=512`: 최대 길이 제한
- `input_ids`, `attention_mask`를 디바이스(GPU/CPU)로 이동

---

### 3. 모델 추론 수행
- `torch.no_grad()` 문맥 안에서 추론 (학습 X, 메모리 효율적)
- `model(input_ids, attention_mask)`로 로짓(logits) 출력
- `softmax(output.logits, dim=1)`로 확률 변환

---

### 4. 예외 클래스 마스킹
- 예외 클래스 정의: `EXCLUDE_CLASSES = { "배 아프고 몸 무겁게 느껴져서 힘들어" }`
- 해당 클래스 인덱스를 찾아 `probs[:, indices] = -1.0`으로 마스킹

---

### 5. Top-k 예측 추출
- `torch.topk(probs, k=k, dim=1)` 사용
- 가장 확률 높은 k개의 클래스 인덱스(`topk.indices`)와 확률(`topk.values`) 추출

---

### 6. 라벨 디코딩 및 결과 구성
- `label_encoder.inverse_transform(indices)`로 질병명 복원
- 결과 포맷:
  ```json
  [
    {"disease": "감기", "score": 0.7821},
    {"disease": "기관지염", "score": 0.0953},
    {"disease": "폐렴", "score": 0.0659},
    {"disease": "천식", "score": 0.0341},
    {"disease": "알레르기 비염", "score": 0.0226}
  ]
  ```
- 예외 클래스는 결과에서 필터링

---

### 7. 최종 반환
- `return result, 200` 형태로 예측 결과 리스트와 HTTP 성공 상태 반환
