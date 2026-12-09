<h1 align="center">Industrial Safety AI Monitoring · 산업 안전 영상 이벤트 탐지 및 AI 모니터링 서비스</h1>

<p align="center">현장 PC에서 YOLO26으로 안전모 착용 여부를 탐지하고, 중앙 서버에서 이벤트를 판정하는 <strong>실시간 산업 안전 관제 시스템</strong></p>

<p align="center"><strong>[미래내일일경험 프로젝트] (주)하이버스 기업 연계 · 하이영 팀 4인 프로젝트 · 기간 2026.05.04 ~ 2026.06.28</strong></p>

<p align="center"><strong>한국정보통신학회 2026년 제60회 추계종합학술대회 논문 게재</strong></p>

<p align="center">
  <code>Python</code> · <code>YOLO26</code> · <code>TensorRT</code> · <code>OpenCV</code> · <code>FastAPI</code> · <code>Flutter</code> · <code>SQLite</code>
</p>

<p align="center"><img src="docs/monitoring-ui-mockup.png" alt="구현 전에 구상한 4채널 관제 UI" width="100%"></p>

## 1. 프로젝트 개요

### 1-1. 개발 배경과 목표

- **개발 배경** · 녹화 중심 CCTV는 사고 이후 영상 확인에 주로 쓰이며, 관리자가 여러 채널을 동시에 감시할 때 안전모 미착용 같은 위험 상황을 즉시 파악하기 어려움
- **개발 목표** · CCTV 영상에서 안전모 착용 여부를 실시간으로 탐지하고, 미착용 이벤트 알림과 이력을 한 화면에서 확인할 수 있는 산업 안전 관제 프로토타입 구현

### 1-2. 팀 구현 및 담당 역할

- **팀 구현** · 현장 AI 클라이언트에서 객체 탐지, 중앙 서버에서 카메라별 규칙에 따라 이벤트 판정·저장, 4채널 뷰어에서 실시간 영상과 이벤트 로그 확인
- **개인 담당** · AI-Hub 및 공공데이터 기반 안전모 학습 이미지 수집·라벨링·증강, YOLO26n/s/l 학습 및 성능 테스트

### 1-3. 기술 스택

| Category | Technologies |
| --- | --- |
| Languages | Python 3.12 · Dart |
| AI / Computer Vision | Ultralytics YOLO26 · PyTorch · ONNX · TensorRT 11 · OpenCV |
| Backend | FastAPI · Pydantic · Uvicorn |
| Realtime / Network | REST API · WebSocket · MJPEG Stream |
| Database / Storage | SQLite · MP4 · JPEG |
| Desktop UI | Flutter · media_kit |

### 1-4. 실행 환경 및 지원 범위

**실행 환경**  
- Windows 데스크톱 · Python 3.12 · Flutter SDK  
- TensorRT 추론 시 NVIDIA GPU 및 호환 CUDA 환경 필요

**지원 범위**
- **영상 관제** · CCTV·웹캠 영상 입력 및 채널별 안전모 탐지 결과 표시
- **이벤트 관리** · 카메라별 감지 규칙 설정, 미착용 경고 이력 및 영상 클립 조회
- **시연 확인** · 단일 PC에서 4채널 관제 화면과 미착용 이벤트 로그 확인



## 2. 시스템 구성

### 2-1. 시스템 아키텍처

![현장 AI 클라이언트, 중앙 FastAPI 서버, Flutter 관제 뷰어 구성](docs/system-architecture.png)

- **AI Client** · 현장 PC에서 YOLO26l·TensorRT GPU 추론으로 객체 탐지, 프레임 간 객체 추적, 프리뷰·탐지 결과·연결 상태를 중앙 서버로 전송
- **Central Server** · 채널별 규칙에 따라 이벤트 판정, 이벤트 상태·이력·영상 클립 관리
- **Monitoring Viewer** · 실시간 프리뷰, 이벤트 이력·영상 클립 조회, 카메라별 규칙·위험구역 설정

### 2-2. 서비스 흐름도

```mermaid
flowchart LR
    A["카메라 영상 입력"] --> B["YOLO 객체 탐지"]
    B --> C["프리뷰·탐지 결과 전송"]
    C --> D["서버 규칙 판정"]
    D --> E["이벤트 이력·클립 저장"]
    E --> F["관제 화면에서 확인"]
```

### 2-3. 이벤트 처리 흐름

1. **후보 생성** · 서버가 프레임별 탐지 박스에 카메라별 규칙을 적용하고, 안전모 미착용 또는 작업자와 위험구역(ROI)의 겹침을 기준으로 이벤트 후보 생성
2. **이벤트 상태 관리** · 연속 프레임의 탐지 위치를 비교해 같은 대상을 기존 이벤트에 연결하고, 짧은 탐지 누락이나 추적 ID 변경 시에도 위치가 이어지면 동일 이벤트로 관리. 시작·종료 시각을 기준으로 지속 시간 기록
3. **증거 영상 저장** · 메모리의 프레임 버퍼에서 이벤트 시작 3초 전부터 종료 1초 후까지의 구간을 우선 추출해 영상 클립과 썸네일 생성
4. **관제 화면 갱신** · 뷰어가 WebSocket 갱신 신호를 받고 REST API로 이벤트 이력과 클립 조회

### 2-4. 시스템 화면

**최종 관제 화면**

![최종 시연에서 확인한 실시간 탐지 결과와 이벤트 로그](docs/final_monitoring_ui.png)

> 여러 카메라의 탐지 결과와 안전모 미착용 이벤트 로그를 표시한 시연 화면.

## 3. 주요 기능

### 3-1. 실시간 다중 카메라 관제

- YOLO 객체 탐지 결과를 실시간 영상에 표시하고 TensorRT로 GPU 추론
- 여러 카메라의 프리뷰를 관제 화면에서 동시에 확인

### 3-2. 카메라 등록 및 연결 상태 확인

- 여러 클라이언트의 카메라를 소스로 등록
- 주기적인 상태 신호(heartbeat)를 받아 카메라별 연결 상태 표시

### 3-3. 이벤트 이력 조회 및 재생

- 안전모 미착용 경고의 발생 시각과 카메라 정보 확인
- 카메라와 발생 기간으로 이벤트 이력을 검색하고 저장된 클립 재생

### 3-4. 채널별 감지 규칙 관리

- 관제 화면에서 카메라 표시 이름과 감지 규칙 활성화 여부 설정
- 채널별 위험구역(ROI)을 지정하고 작업자의 구역 진입 감지

## 4. 객체 탐지 모델 선정 및 최적화

- **모델 선정** · YOLO26n/s/l의 탐지 성능과 현장 PC 추론 시간을 비교해 모델 후보 선정
- **학습 및 배포** · YOLO26l의 학습 조건을 비교한 뒤, 동일한 가중치의 실행 형식별 추론 성능 확인

### 4-1. 원거리 영상에 적용할 모델 선정

| 모델 | Parameters | GFLOPs | mAP@50–95 | mAP_S | F1-score | Recall | 클라이언트 추론 시간 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| YOLO26n | 2.50M | 5.77 | 0.3767 | 0.2978 | 0.6982 | 0.5741 | **10.6 ms/frame** |
| YOLO26s | 9.95M | 22.50 | 0.3873 | 0.3097 | 0.7129 | 0.5885 | 17.8 ms/frame |
| **YOLO26l** | 26.18M | 93.13 | **0.3933** | **0.5790** | **0.7200** | **0.5964** | 28.8 ms/frame |

- **YOLO26n** · 프레임당 추론 시간 **10.6 ms**로 가장 빠른 모델. 소형 객체 탐지 지표인 mAP_S는 **0.2978**, Recall은 **0.5741**로 세 모델 중 가장 낮은 결과
- **YOLO26s** · YOLO26n 대비 추론 시간이 **10.6 → 17.8 ms**로 늘어난 중간 규모 모델. mAP_S는 **0.2978 → 0.3097**로 소폭 개선
- **YOLO26l** · YOLO26s 대비 추론 시간이 **17.8 → 28.8 ms**로 늘었지만, mAP_S는 **0.3097 → 0.5790**으로 크게 향상. Recall도 **0.5964**로 세 모델 중 최고
- **선정 근거** · 30 FPS 목표에 해당하는 프레임당 시간은 약 **33.3 ms**. 세 모델 모두 추론 시간 기준을 충족해, 원거리 영상에서 작게 찍히는 객체의 탐지 성능이 가장 높았던 **YOLO26l**을 최종 후보로 선정

### 4-2. YOLO26l 학습 조건 비교

- **비교 조건** · YOLO26l과 입력 크기 640×640을 유지하고 배치 크기와 옵티마이저 조합을 비교

| 학습 조건 | mAP@50–95 | mAP_S | F1-score | Recall | TP | FN |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Batch 16 · AdamW | 0.4891 | 0.3904 | 0.7410 | 0.6553 | 12,326 | 6,482 |
| **Batch 32 · AdamW** | **0.4897** | 0.3988 | **0.7467** | **0.6650** | **12,508** | **6,300** |
| Batch 32 · MuSGD | 0.4861 | **0.4083** | 0.7413 | 0.6567 | 12,351 | 6,457 |

- **배치 크기 비교** · AdamW에서 배치를 16에서 32로 늘렸을 때 Recall은 **0.6553 → 0.6650**, F1-score는 **0.7410 → 0.7467**로 상승
- **옵티마이저 비교** · Batch 32에서 MuSGD는 소형 객체 탐지 지표인 mAP_S가 **0.4083**으로 가장 높음. AdamW는 mAP@50–95, Recall, F1-score에서 더 높은 결과
- **선정 근거** · 전체 탐지 성능과 검출 누락을 함께 고려해 **Batch 32 · AdamW** 채택. 세 조건 중 FN이 가장 낮은 **6,300** 기록

### 4-3. 현장 클라이언트 추론 최적화

- **비교 조건** · 최종 선정한 YOLO26l Batch 32 · AdamW 가중치를 PyTorch, ONNX, TensorRT 11 형식으로 실행해 추론 시간과 처리량 비교

| 실행 형식 | 평균 추론 시간 | 추론 처리량 | PyTorch 대비 추론 시간 감소 |
| --- | ---: | ---: | ---: |
| PyTorch (`.pt`) | 29.275 ms | 34.16 FPS | 기준 |
| ONNX (`.onnx`) | 14.670 ms | 68.17 FPS | 49.9% |
| **TensorRT 11 (`.engine`)** | **7.118 ms** | **140.37 FPS** | **75.7%** |

- **실행 형식별 차이** · PyTorch에서 ONNX로 전환 시 추론 시간 **29.275 → 14.670 ms**. TensorRT 11에서는 **7.118 ms**, 추론 처리량 **140.37 FPS** 기록
- **최종 적용** · TensorRT 11 엔진을 현장 클라이언트에 적용. 형식 비교에서 PyTorch 대비 추론 시간 **75.7% 감소**, 실제 적용 환경의 클라이언트 추론 시간 **8.35 ms/frame** 기록
- **측정 범위** · TensorRT 벤치마크의 7.118 ms는 `trtexec`에서 측정한 평균 GPU 연산 시간. 영상 입력부터 관제 화면에 이벤트가 표시되기까지의 지연과 다중 채널 처리량은 별도 검증 항목

## 5. 한계와 개선 방향

**1. 촬영 환경 변화**

- **한계** · 야간·역광·우천·강설 조건에서 탐지 성능 미검증
- **개선 방향** · 조건별 영상으로 미탐률을 평가하고, 미탐이 많은 환경의 학습 데이터 보강

**2. 원거리 안전모 탐지**

- **한계** · 초기 YOLO26n 시연에서 멀리 있거나 작게 찍힌 객체의 탐지 누락 관찰
- **개선 방향** · 최종 모델을 기준으로 입력 해상도 조정과 영상 분할 추론의 소형 객체 탐지 성능 비교

**3. 장시간 다중 채널 관제**

- **한계** · 시연에서 다중 채널 화면은 확인했으나 장시간 운영 시 지연과 메모리 사용량은 확인되지 않음
- **개선 방향** · 여러 채널을 장시간 구동하며 이벤트 표시 지연과 메모리 사용량 측정

## 6. 프로젝트 구조

```text
.
├─ README.md
├─ 산업안전_AI_모니터링_학술대회_논문.pdf
├─ docs/
└─ safety_monitor_workspace/
   ├─ safety_monitor_client/
   │  ├─ lib/                         # Flutter 클라이언트 UI
   │  └─ embedded_backend/
   │     └─ app/
   │        └─ analysis/              # 객체 탐지 모델 및 영상 분석 로직
   ├─ safety_monitor_server/
   │  ├─ main.py                      # 중앙 FastAPI 서버 진입점
   │  └─ app/
   │     ├─ routers/                  # 영상·이벤트·클립 API
   │     ├─ server_event_processor.py # 이벤트 규칙 판정
   │     └─ server_clip_recorder.py   # 이벤트 영상 클립 저장
   ├─ safety_monitor_viewer/
   │  └─ lib/                         # Flutter 관제 화면
   ├─ scripts/                        # 빌드·실행 보조 스크립트
   ├─ DB_SCHEMA.md                    # DB 구조
   ├─ DEPENDENCIES.md                 # 설치 환경 및 의존성
   └─ RUN_GUIDE.md                    # 설치·빌드·실행 절차
```

## 7. 설치 및 실행

- **설치·빌드·네트워크 설정** · [실행 가이드](safety_monitor_workspace/RUN_GUIDE.md)
- **필수 프로그램·패키지** · [의존성 목록](safety_monitor_workspace/DEPENDENCIES.md)
- **실행 순서** · Server → Viewer → Client

## 8. 관련 문서

- [워크스페이스 구성 설명](safety_monitor_workspace/README.md)
- [SQLite DB 스키마](safety_monitor_workspace/DB_SCHEMA.md)
- [FastAPI 학습 정리](safety_monitor_workspace/docs/FASTAPI_PROJECT_SUMMARY.md)
- [산업안전 AI 모니터링 학술대회 논문](산업안전_AI_모니터링_학술대회_논문.pdf)
