# &#91;검토·재조사\] 얼굴 비식별화 및 Image-to-Text 오픈소스 분석

Dec 8, 2026 · @박준

## 1. 얼굴 비식별화 기술 검토

얼굴 대조에는 식별 정보가 필요하므로, 비식별화 대신 **식별 정보를 사용하고 빠르게 파기**합니다.

### 1.1 특징값은 비식별 정보가 아니다

식별 목적의 얼굴 특징정보는 [민감정보](https://datalaw.kr/posts/user-video-ai-training-consent/)이며 별도 동의가 필요합니다. 입력 사진은 특징값 생성 직후, 특징값은 대조 종료 즉시 파기합니다.

### 1.2 동일인을 가리기 어렵다

눈썹·동공·입술 간격 비율은 고화질 사진에서도 [식별에 실패](https://www.ojp.gov/ncjrs/virtual-library/abstracts/failure-anthropometry-facial-identification-technique-using-high)했습니다. 대조에는 얼굴 인식 전용 모델의 임베딩을 씁니다.

### 1.3 같은 사람을 찾지 못한다

PDQ 같은 이미지 해시는 '같은 사진'을 찾는 기술입니다. 같은 사람의 다른 사진은 얼굴 대조로 찾아야 합니다.

### 1.4 상업적 사용 제한

[InsightFace 사전학습 모델](https://github.com/deepinsight/insightface/blob/master/python-package/README.md), [LVFace 가중치](https://github.com/bytedance/LVFace), [AdaFace](https://github.com/mk-minchul/adaface)(2026-12-02 명시)는 비상업 연구용이고, [dlib 68점 모델](https://raw.githubusercontent.com/davisking/dlib-models/HEAD/README.md)은 상업 사용이 제한됩니다. 공모전 출품작이므로 이 모델들은 비상업 연구 목적으로만 사용하고 모델 파일은 배포하지 않습니다. 대회 규정의 사업화·권리 양도 조항은 확인합니다.

## 2. 필요한 기술 세부 내역 조사

유포물 추적 업체의 홍보 화면(Image Trace)이 제시한 5단계를 대상 흐름으로 삼았습니다. 3장도 같은 번호를 씁니다.

```mermaid
flowchart LR
  P1["01 이미지 접수"] --> P2["02 특징점·메타데이터 분석"] --> P3["03 문자로 식별"] --> P4["04 전방위 대조"] --> P5["05 유포 URL 확인"]
```

✅ 양호: 공개 도구로 구현 가능 · ⚠️ 주의: 조건이나 보완 필요 · ❌ 경고: 원안대로는 성립하기 어려움

원안 판정은 홍보 문구 기준이며 업체의 실제 구현은 확인하지 않았습니다. 수정 후 판정은 바꾼 방식 기준입니다.

| 단계 | 홍보 화면의 주장 | 원안 판정 | 바꾼 방식 | 수정 후 |
| --- | --- | --- | --- | --- |
| 01 이미지 접수 | 사진 한 장, 원본 비공개 분석 | ⚠️ | 동의 → 품질 확인 → 메타데이터 제거 → 특징값·지문 생성 직후 원본 파기 | ✅ |
| 02 특징 분석 | 얼굴 치수(cm), EXIF·해시 추출 | ❌ | 치수 대신 얼굴 임베딩, EXIF 대신 이미지 지문 | ✅ |
| 03 문자로 식별 | 문자 식별값 하나로 검색 | ❌ | 문자 ID는 사건 번호로만 쓰고, 대조는 벡터·해시로 수행 | ✅ |
| 04 전방위 대조 | 914개+ 플랫폼, 일치 98.8% | ❌ | 제출받거나 가상 SNS에서 모은 이미지를 지문 우선으로 비교 (4장) | ⚠️ |
| 05 유포 URL 확인 | 모든 URL 목록화, 즉시 삭제 | ⚠️ | 증거 보존 → 신고 초안 → 사람 승인 → 삭제 여부 재확인 | ✅ |

- 치수: 사진 한 장에는 실제 크기 기준이 없습니다. 홍채로 추정해도 [거리 오차가 10% 미만](https://research.google/blog/mediapipe-iris-real-time-iris-tracking-depth-estimation/)인 수준입니다.
- EXIF: [플랫폼이 업로드 때 대부분 지우는](https://iptc.org/news/what-does-facebook-do-with-your-photo-metadata/) 경우가 있어 추적 근거로 약합니다.
- 문자 ID: 인터넷 게시물에는 이 ID가 없으므로, 수집한 이미지마다 지문을 계산해 비교해야 합니다.
- 플랫폼 수: 참고로 중앙디지털성범죄피해자지원센터는 [성인사이트 310곳](https://www.etoday.co.kr/news/view/2646364)을 자동 대조합니다.

## 3. 권장 오픈소스 구성

공모전 출품용이므로 상업 제한은 따지지 않고 정확도를 우선했습니다. **필수**는 핵심 기능, **권장**은 보강, **선택**은 없어도 시연이 가능한 기능입니다.

### 01 이미지 접수

| 작업 | 구분 | 선정 기술과 이유 | 대안 | 판정 |
| --- | --- | --- | --- | --- |
| 01-1 사진 품질 확인 | 선택 | [OFIQ](https://www.bsi.bund.de/dok/OFIQ1-e): 얼굴 품질 국제표준(ISO/IEC 29794-5)의 참조 구현 | [python-ofiq](https://github.com/unicef/python-ofiq), MediaPipe | ✅ |
| 01-2 메타데이터 제거 | 권장 | ExifTool + 이미지 재인코딩 | ExifReader, Pillow, piexif | ✅ |

### 02 특징값·지문 추출

| 작업 | 구분 | 선정 기술과 이유 | 대안 | 판정 |
| --- | --- | --- | --- | --- |
| 02-1 얼굴 찾기 | 필수 | [SCRFD-10GF](https://pypi.org/project/insightface/0.6/): InsightFace에서 바로 사용 | [YuNet](https://huggingface.co/opencv/face_detection_yunet)(MIT, 가벼움), RetinaFace | ✅ |
| 02-2 얼굴 임베딩 | 필수 | [LVFace-B](https://github.com/bytedance/LVFace) + [AdaFace R100](https://github.com/mk-minchul/adaface) 교차 확인: 최신 구조와 저화질 대응을 함께 확보 | [antelopev2](https://pypi.org/project/insightface/0.6/), buffalo\_l | ✅ |
| 02-3 이미지 지문 | 필수 | [SSCD](https://github.com/facebookresearch/sscd-copy-detection) + [PDQ](https://docs.rs/crate/pdqhash/latest): 크롭은 SSCD, 좌우반전은 PDQ 반전 해시 | [vPDQ](https://github.com/meta/ThreatExchange/wiki)(영상), blockhash-js | ✅ |

### 03 식별 레코드

| 작업 | 구분 | 선정 기술과 이유 | 대안 | 판정 |
| --- | --- | --- | --- | --- |
| 03-1 벡터 색인 | 필수 | FAISS: 서버 없이 쓰는 검색 라이브러리 | Qdrant, pgvector | ✅ |
| 03-2 암호화·파기 | 필수 | 사건별 키로 AES-GCM 암호화, 종료 시 데이터와 키 삭제 (Python cryptography) | libsodium | ✅ |
| 03-3 기록 위·변조 방지 | 권장 | SHA-256 해시 체인 + HMAC 서명 | OpenTimestamps, RFC 3161 타임스탬프 | ✅ |

### 04 수집·대조

| 작업 | 구분 | 선정 기술과 이유 | 대안 | 판정 |
| --- | --- | --- | --- | --- |
| 04-1 게시물 이미지 확보 | 필수 | 피해자 제출(URL·캡처), 시연은 Scrapy + Playwright로 가상 SNS 수집 | [Crawlee](https://pypi.org/project/crawlee) | ✅ |
| 04-2 크롭 재검증 | 권장 | [LightGlue](https://github.com/cvg/LightGlue) + ALIKED: 후보 두 장의 대응점을 확인 | DISK, SIFT | ✅ |
| 04-3 게시물 글자 읽기 | 선택 | [PaddleOCR-VL-1.6](https://huggingface.co/PaddlePaddle/PaddleOCR-VL-1.6): [한국어 비교](https://ttlab.hopto.org/blog/ocr-korean-01-three-engines-compared?lang=en)의 흐린 사본 글자 오류율 1.51% | PP-OCRv5, Tesseract | ✅ |
| 04-4 웹 역검색 | 선택 | Google Vision 웹 감지(오픈소스 아님): 사진이 외부로 전송되어 별도 동의 필요 | TinEye API | ⚠️ |

### 05 유포 URL 확인·삭제 요청

| 작업 | 구분 | 선정 기술과 이유 | 대안 | 판정 |
| --- | --- | --- | --- | --- |
| 05-1 증거 보존 | 권장 | [Browsertrix](https://webrecorder.net/browsertrix/): 화면을 WACZ 파일로 보존 | [ArchiveBox](https://github.com/ArchiveBox/ArchiveBox), SingleFile | ✅ |
| 05-2 신고처 찾기 | 권장 | [whoisit](https://github.com/meeb/whoisit): 도메인·IP의 신고 연락처 조회 | ipwhois, abuse\_whois | ✅ |
| 05-3 신고와 재확인 | 필수 | 신고 초안 템플릿 + 사람 승인, Playwright로 재방문 | [중앙디성센터](https://d4u.stop.or.kr/support), StopNCII(성인의 사적 이미지) | ✅ |

**조립 순서**

```mermaid
flowchart TD
  subgraph S1["📥 01 이미지 접수"]
    direction LR
    Q["동의·품질 확인"] --> M["메타데이터 제거"]
  end
  subgraph S2["🧬 02 특징값·지문 추출"]
    direction LR
    FD["얼굴 찾기"] --> EM["얼굴 임베딩"]
    IH["이미지 지문"]
  end
  subgraph S3["🔐 03 식별 레코드"]
    direction LR
    ID["사건 번호 + 암호화 색인"] --> DEL["🗑️ 원본 사진 파기"]
  end
  subgraph S4["🔍 04 비교 분석"]
    CR["게시물 이미지<br/>피해자 제출 또는 가상 SNS"] --> FP{"1차 지문 비교"}
    FP -->|일치| OK["✅ 후보"]
    FP -->|불일치, 필요할 때만| FC{"2차 얼굴 대조"}
    FC -->|두 모델 통과| OK
    FC -->|한 모델만 통과| HU["👤 사람 확인"]
  end
  subgraph S5["📨 05 URL 확인·삭제 요청"]
    direction LR
    EV["증거 보존"] --> RP["신고·재확인"] --> FIN["🗑️ 특징값 파기·기록 저장"]
  end
  S1 --> S2 --> S3 --> S4 --> S5
```

일정이 빠듯하면 필수 항목(02-1\~02-3, 03-1·03-2, 04-1, 05-3)부터 만듭니다. 업로드 사진은 선택 기능을 빼더라도 다시 저장해 위치 정보를 지웁니다.

## 4. 적용 범위와 한계

목표는 **업로드한 이미지와 SNS에 올라온 이미지를 비교 분석**하는 것입니다. SNS 이미지를 확보하면 비교는 가능하며, 어려움은 확보에 있습니다.

| 비교 방식 | 찾을 수 있는 것 | 판정 | 남의 얼굴 특징값 |
| --- | --- | --- | --- |
| 이미지 지문 (PDQ·SSCD) | 올린 사진의 복사본, 자르거나 보정한 것 | ✅ | 만들지 않음 |
| 얼굴 대조 (LVFace·AdaFace) | 같은 사람의 다른 사진, 합성물 | ⚠️ | 만듦 |

| SNS 이미지 확보 방법 | 판정 |
| --- | --- |
| 피해자가 게시물 URL·캡처 제출 | ✅ 가장 현실적 (얼굴 대조는 법적 확인 필요) |
| 가상 SNS에서 자동 수집 | ✅ 공모전 시연용 |
| 실제 SNS 자동 수집 | ❌ 플랫폼 허가와 법적 근거 필요 |

- 실제 SNS: Instagram은 [허가 없는 자동 수집](https://help.instagram.com/740480200552298)을 약관 위반으로 봅니다.
- 제3자 얼굴: 개인정보보호위원회는 [크롤링한 공개정보에서 생체인식정보를 추출하는 처리](https://upri.korea.ac.kr/upri/news/news.do?articleNo=329696&attachNo=233585&mode=download&totalBoardNo=&totalNoticeYn=)를 엄격히 제한한다고 밝혔습니다(2023).
- 범위: 인터넷 전체, 비공개 게시판, 메신저는 찾지 못합니다. 삭제 여부는 운영자가 정합니다.
- 검증: ✅는 공개 자료 기준이며 직접 실행하지 않았습니다. 동의받은 시험 사진으로 정확도와 판정 기준을 확인해야 합니다. SSCD 저장소는 2023년부터 보관(읽기 전용) 상태입니다.
