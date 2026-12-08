- **담당자:** 박준
- **작성일:** 2026-12-07

## 1. 얼굴 비식별화 기술 검토

얼굴 대조에는 식별 정보가 필요하므로, 비식별화 대신 **식별 정보를 사용하고 빠르게 파기**합니다.

### 1.1 특징값은 비식별 정보가 아니다

식별 목적의 얼굴 특징정보는 [민감정보](https://datalaw.kr/posts/user-video-ai-training-consent/)이며 별도 동의가 필요합니다. 입력 사진은 특징값 생성 직후, 특징값은 대조 종료 즉시 파기합니다.

### 1.2 동일인을 가리기 어렵다

눈썹·동공·입술 간격 비율은 고화질 사진에서도 [식별에 실패](https://www.ojp.gov/ncjrs/virtual-library/abstracts/failure-anthropometry-facial-identification-technique-using-high)했습니다. 대조에는 얼굴 인식 전용 모델의 임베딩을 씁니다.

### 1.3 같은 사람을 찾지 못한다

PDQ 같은 이미지 해시는 '같은 사진'을 찾는 기술입니다. 같은 사람의 다른 사진은 얼굴 대조로 찾아야 합니다.

### 1.4 상업적 사용 제한

[InsightFace 사전학습 모델](https://github.com/deepinsight/insightface/blob/master/python-package/README.md)은 비상업 연구용이고, [dlib 68점 모델](https://raw.githubusercontent.com/davisking/dlib-models/HEAD/README.md)은 상업 사용이 제한됩니다. 공모전 출품작이므로 선정 기준에서는 제외하되, 대회 규정의 라이선스 조항은 확인합니다.

## 2. 필요한 기술 세부 내역 조사

필요한 기술은 A\~G의 7개 용도로 나뉘며, 3장의 구성도 같은 기호를 씁니다.

✅ 양호: 그대로 사용 · ⚠️ 주의: 보완이나 일부 교체 필요 · ❌ 경고: 원안대로면 목적 달성이 어려움

구분: **필수**는 핵심 기능(B·C·D), **권장**은 구현 부담이 작은 보강(F), **선택**은 없어도 시연이 가능한 기능(A·E·G)입니다.

| 용도 | 구분 | 쉬운 설명 | 원안 기술 | 검증 결과 |
| --- | --- | --- | --- | --- |
| A. 사진 각도·품질 확인 | 선택 | 얼굴에 점 478개를 찍어 고개 방향 등을 확인 | MediaPipe | ✅ 양호: 확인용으로 적합 (식별용은 아님) |
| B. 얼굴 찾기 | 필수 | 사진에서 얼굴 위치를 찾아 잘라내고 기울기를 맞춤 | dlib | ⚠️ 주의: 더 최신 검출기로 교체 |
| C. 동일인 대조 | 필수 | 얼굴을 숫자 묶음(임베딩)으로 바꿔 얼마나 비슷한지 비교 | InsightFace, dlib | ✅ 양호: 임베딩 대조 방식이 적합 |
| D. 재유포 이미지 찾기 | 필수 | 사진의 '지문'을 만들어 같거나 변형된 사진을 검색 | PDQ, blockhash-js, imghash | ❌ 경고: PDQ는 잘라낸 사진을 놓침 |
| E. 메타데이터 정리 | 선택 | 파일에 숨은 촬영 일시·위치 기록(EXIF)을 읽고 삭제 | exifr, ExifTool, piexif | ⚠️ 주의: exifr는 갱신이 멈춤 |
| F. 기록 위·변조 방지 | 권장 | 기록마다 디지털 지문(SHA-256)을 남겨 수정 여부를 확인 | Web Crypto API | ⚠️ 주의: 앞 기록과 연결하고 서명 추가 |
| G. 게시물 글자 읽기 | 선택 | 캡처 화면 속 글자를 텍스트로 옮김(OCR) | Tesseract.js, PaddleOCR, Florence-2, SmolVLM | ⚠️ 주의: PaddleOCR만 적합, SmolVLM은 영어 전용 |

## 3. 권장 오픈소스 구성

공모전 출품용이므로 상업 제한은 따지지 않고 정확도를 우선해 골랐습니다.

| 용도 | 구분 | 선정 기술 | 선정 이유 |
| --- | --- | --- | --- |
| A. 사진 각도·품질 확인 | 선택 | [MediaPipe Face Landmarker](https://ai.google.dev/edge/mediapipe/solutions/vision/face_landmarker) | 브라우저에서 바로 실행 |
| B. 얼굴 찾기 | 필수 | [SCRFD-10GF](https://pypi.org/project/insightface/0.6/) (InsightFace) | C의 대조 모델 묶음에 포함 |
| C. 동일인 대조 | 필수 | [AdaFace R100](https://github.com/mk-minchul/AdaFace) (WebFace12M) + [antelopev2](https://pypi.org/project/insightface/0.6/) 교차 확인 | AdaFace는 저화질 대응에 강점, antelopev2는 다른 데이터로 학습한 R100 |
| D. 재유포 이미지 찾기 | 필수 | SSCD + PDQ | 한 [비교 실험](https://arxiv.org/html/2610.04151v1)의 크롭 조건에서 PDQ 0%, SSCD 98% 검색 |
| E. 메타데이터 정리 | 선택 | ExifTool + 이미지 재인코딩 | 서버에서 정밀 조회 후 제거 |
| F. 기록 위·변조 방지 | 권장 | SHA-256 해시 체인 + HMAC 서명 | 표준 기능만으로 구현 |
| G. 게시물 글자 읽기 | 선택 | [PaddleOCR-VL-1.6](https://huggingface.co/PaddlePaddle/PaddleOCR-VL-1.6) | [한국어 비교](https://ttlab.hopto.org/blog/ocr-korean-01-three-engines-compared?lang=en)의 흐린 사본에서 글자 오류율 1.51% (PP-OCRv5 4.47%) |

**조립 순서**

```mermaid
flowchart TD
  subgraph S1["📸 ① 본인 사진 등록"]
    direction LR
    A["A 품질 확인"] --> E["E 메타데이터 정리"] --> B1["B 얼굴 찾기"] --> C1["C 특징값 생성<br/>🗑️ 원본 사진 파기"]
  end

  subgraph S2["🔍 ② 게시물 탐지"]
    direction LR
    D["D 재유포 이미지 찾기"]
    B2["B 얼굴 찾기"] --> C2["C 동일인 대조"]
    G["G 계정·일시·본문 추출"]
  end

  subgraph S3["⚖️ ③ 판정"]
    J{"C의 두 모델"}
    J -->|둘 다 통과| OK["✅ 후보"]
    J -->|하나만 통과| H["👤 사람 확인"]
  end

  subgraph S4["🧹 ④ 마무리"]
    direction LR
    X["🗑️ 특징값 파기"] --> F["F 처리 기록·파기 시각 저장"]
  end

  S1 --> S2 --> S3 --> S4

  classDef optional stroke-dasharray: 5 5
  class A,E,G optional
```

점선 상자는 선택 기능이다.

일정이 빠듯하면 B·C·D를 먼저 만들고 F를 붙입니다. A·E·G는 이후에 추가하며, G는 캡처 이미지를 입력받을 때만 필요합니다. E를 빼더라도 업로드 사진은 다시 저장해 위치 정보를 지웁니다.

위 선정은 공개 자료 기준이며 직접 실행하지 않았습니다. 벤치마크 조건이 서로 다르므로 동의받은 시험 사진으로 정확도를 확인해야 합니다.
