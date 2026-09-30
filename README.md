<div align="center">

# Park Hwarang

### AI / LLM Application Developer

AI 기술을 실제 서비스로 구현하고  
문제를 분석해 더 나은 구조와 성능으로 개선하는 개발자를 목표로 합니다.

</div>

---

## About Me

LLM과 Computer Vision을 활용한 AI 기능 개발부터  
FastAPI와 Spring Boot 기반 백엔드 개발, Edge AI 환경의 모델 최적화까지 경험했습니다.

단순히 기능을 구현하는 것보다  
**서비스에서 발생하는 문제를 찾고 구조와 성능을 개선하는 과정**에 관심이 많습니다.

```text
AI Application  →  Backend  →  Optimization  →  Deployment
```

---

## Tech Stack

| Level | 기술 | 기준 |
|:---:|---|---|
| **Level 3** | `Python` `LangGraph` `RAG` `SQL` | 핵심 기능 설계와 구현, 오류 분석 및 구조 개선 가능 |
| **Level 2** | `FastAPI` `PostgreSQL` `MySQL` `PyTorch` `LangChain` `YOLO` `PaddleOCR` `TensorRT` `ONNX` `Docker` `Git` `Linux` `MQTT` | 프로젝트에 직접 적용하고 필요한 기능 구현 가능 |
| **Level 1** | `Java` `Spring Boot` `JavaScript` `HTML/CSS` `Vue.js` `Jenkins` `Jetson Orin Nano` `Raspberry Pi` | 교육 또는 프로젝트에서 사용, 기본 구조와 동작 방식 이해 |

### Main

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C1C1C?style=flat-square)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

---

## Featured Projects

| Project | Description | Key Result |
|---|---|---|
| [**서집사**](https://github.com/SKNETWORKS-FAMILY-AICAMP/SKN04-FINAL-1Team) | LangGraph 기반 부동산 검색·추천 AI 챗봇 | Text-to-SQL 구조 개선 |
| [**도도**](https://github.com/hwarange/DODO) | Jetson 기반 도서관 오배열 탐지 AIoT | **21.9초 → 1.93초** |
| [**CapShop**](https://github.com/SyncShopper/syncshopper) | 이미지 기반 상품 검색·추천 서비스 | Query 처리 **14초 → 1초** |

<br>

### 서집사
**자연어 기반 부동산 매물 검색·추천 챗봇**

사용자가 지역, 가격, 거래 유형, 옵션 등을 자연어로 입력하면  
조건을 분석해 DB를 조회하고 적합한 매물을 추천하는 서비스입니다.

**Tech Stack**

`Python` `LangGraph` `LangChain` `OpenAI API` `RAG`  
`Text-to-SQL` `FastAPI` `PostgreSQL` `ChromaDB`

<details>
<summary><b>담당 역할 및 개선 과정</b></summary>

<br>

**담당**

- LangGraph 기반 AI 처리 흐름 설계
- 사용자 질문 분류 및 매매·전월세 분기
- Text-to-SQL Prompt 개선
- SQL 정제 및 PostgreSQL 조회
- 조회 결과 기반 추천 응답 생성
- 멀티턴 대화 요약 및 Streaming 응답 구현
- ChromaDB 기반 Question-SQL Retrieval 구성

**문제와 개선**

초기 Text-to-SQL 구조에서는 `역세권`, `도보 시간`, `엘리베이터`처럼  
해석이 필요한 표현이 들어오면 DB 구조와 맞지 않는 SQL이 생성되는 문제가 있었습니다.

관련 사례와 TAG(Table-Augmented Generation)를 참고해  
자연어 표현을 DB 조건으로 변환하는 Domain Rule을 정의했습니다.

KoSBERT로 질문을 임베딩하고 ChromaDB에서 유사한 Question-SQL 사례를 검색한 뒤

```text
User Question
+ DB Schema
+ Domain Rule
+ Similar SQL
```

구조로 Prompt를 구성했습니다.

이를 통해 복잡한 자연어 조건에서도  
실제 DB 구조를 반영한 SQL을 생성하도록 개선했습니다.

</details>

---

### 도도
**도서관 오배열 탐지 AIoT 서비스**

로봇이 도서관 서가를 촬영하면  
AI가 잘못 배치된 도서를 탐지하고 사서용 Dashboard에 결과를 전달합니다.

**Tech Stack**

`Python` `PyTorch` `YOLO` `PaddleOCR` `OpenCV` `ONNX`  
`TensorRT` `CUDA` `Jetson Orin Nano` `MQTT` `Jenkins` `Linux`

**Result**

```text
21.9 sec  →  1.93 sec
```

책장 한 칸 처리 시간을 약 **10배 단축**했습니다.

<details>
<summary><b>담당 역할 및 성능 개선 과정</b></summary>

<br>

**담당**

- Jetson Orin Nano 기반 Vision Pipeline 개발
- YOLO 및 PaddleOCR 모델 배포
- PyTorch 모델 TensorRT FP16 변환
- Vision Model 비교 및 성능 측정
- MQTT 기반 AI Worker 개발
- Jenkins 기반 배포 환경 구성

**문제와 개선**

초기에는 책장 한 칸을 처리하는 데 평균 `21.9초`가 걸렸습니다.

먼저 모델 추론이 병목이라고 판단해  
YOLO 모델을 TensorRT FP16으로 변환했습니다.

```text
책등 YOLO      51.7ms  →  25.8ms
청구기호 YOLO   40.4ms  →  18.9ms
```

하지만 모델 추론 속도가 개선된 것과 달리  
전체 처리 시간에는 큰 변화가 없었습니다.

전체 과정을 단계별로 측정한 결과  
처리 시간의 약 65%가 요청마다 반복되는  
Process, CUDA, OCR 초기화에서 발생하고 있었습니다.

요청마다 모델을 실행하던 구조를  
모델을 메모리에 유지하는 **상주 GPU Worker 구조**로 변경했고

최종적으로

```text
21.9 sec  →  1.93 sec
```

까지 처리 시간을 줄였습니다.

</details>

---

### CapShop
**영상 속 상품 이미지 기반 검색·추천 서비스**

영상에서 원하는 상품을 캡처하면  
이미지를 분석해 유사한 쇼핑 상품을 찾아주는 서비스입니다.

**Tech Stack**

`Java` `Spring Boot` `Spring Security` `MyBatis`  
`Python` `FastAPI` `LangGraph` `Gemini API`  
`Naver Search API` `MySQL` `Docker` `Chrome Extension`

**Result**

```text
Query Processing
14 sec  →  1 sec
```

<details>
<summary><b>담당 역할 및 성능 개선 과정</b></summary>

<br>

**담당**

- LangGraph 기반 상품 검색 흐름 설계
- Gemini 기반 이미지 분석 및 상품 특징 추출
- OCR과 Visual Analysis 병렬 처리
- 상품 특징 기반 검색어 생성
- Naver Shopping API 연동
- 검색 결과 Filtering 및 Visual Re-ranking
- FastAPI 기반 AI Server 개발
- Chrome Extension 캡처 기능 구현
- Spring Boot Backend 연동

**문제와 개선**

초기에는 여러 단계에서 LLM을 호출하면서  
상품 검색에 50~100초 이상 걸리는 경우가 있었습니다.

검색 과정에서 LLM이 필요한 부분과  
규칙 기반으로 처리할 수 있는 부분을 분리했습니다.

```text
Before
Image → LLM → LLM → Search → LLM

After
Image ─┬─ OCR ──────────┐
       └─ Visual Analysis ─┤ → Query → Search → Re-ranking
                           ┘
```

Query 생성은 LLM 대신 Keyword Rule 기반으로 변경하고  
서로 의존하지 않는 처리는 병렬로 실행했습니다.

LLM 호출에는 Timeout과 Fallback을 적용해  
외부 API의 응답 속도가 전체 검색 시간을 결정하지 않도록 개선했습니다.

</details>

---

## Currently Learning

```text
LangGraph        AI Agent & Workflow
RAG              Retrieval & Text-to-SQL
Multimodal AI    Search & Recommendation
Spring Boot      Backend Architecture
Docker           Deployment & CI/CD
```

AI 모델 자체뿐 아니라  
**AI 기능을 안정적으로 서비스에 연결하기 위한 구조와 운영 방법**을 공부하고 있습니다.

---

<div align="center">

**AI를 모델에서 끝내지 않고 실제 서비스로 연결합니다.**

</div>
