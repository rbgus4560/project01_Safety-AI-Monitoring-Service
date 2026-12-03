# 산업안전 AI 모니터링 서비스

CCTV 영상에서 작업자와 안전모 착용 여부를 탐지하고, 안전모 미착용과 위험구역 접근 이벤트를 관제 화면에서 확인하는 서비스입니다.

**팀 하이영 · 4인 팀 프로젝트 · 미래내일 일경험 · 2026.05.04~2026.06.28**<br>
**담당 · 고규현 · 학습 데이터 구축 및 YOLO26 모델 성능 테스트**

## 1. 프로젝트 개요

여러 CCTV 채널을 동시에 관제할 때 작업자의 안전모 미착용이나 위험구역 접근을 놓칠 수 있습니다. 팀은 카메라별 영상에서 객체를 탐지하고, 채널별 규칙으로 위험 이벤트를 판단해 관리자가 영상과 이력을 함께 확인할 수 있는 프로토타입을 구현했습니다.

- **실시간 탐지** · 작업자, 안전모 착용, 안전모 미착용을 구분합니다.
- **이벤트 판정** · 안전모 미착용과 위험구역 접근 여부를 채널별 규칙과 관심 영역(ROI)을 기준으로 판단합니다.
- **관제 및 조회** · 여러 채널의 영상, 탐지 박스, 발생 시각과 이벤트 이력을 Viewer에서 확인합니다.

## 2. 본인 기여

| 담당 | 수행 내용 |
|---|---|
| **학습용 데이터 수집·검토** | AI-Hub와 공공데이터에서 현장 영상·이미지 후보를 살펴보고, 작업자와 안전모 착용 여부가 확인되는 데이터의 수집에 참여했습니다. |
| **라벨링·데이터 증강** | 작업자 및 안전모 착용·미착용을 구분하는 라벨링과 데이터 증강에 참여했습니다. 촬영 거리·조명·카메라 각도에 따라 안전모가 작거나 흐릿하게 보이는 사례를 데이터 검토 과정에서 살펴봤습니다. |
| **모델 성능 테스트** | YOLO26n/s/l의 탐지 성능과 추론 속도를 비교하는 테스트에 참여했습니다. 작은 객체 탐지 지표와 Recall을 함께 보며, CCTV에서 작게 찍힌 안전모를 놓치는 문제를 고려했습니다. |

해당 역할은 팀 최종 결과보고서의 **업무 분장 및 참여 소감**, 발표자료의 **팀 업무 분담**, WBS의 **담당자별 주요 책임**에 기록되어 있습니다. Client·Server·Viewer 구현은 팀 결과입니다.

## 3. 기술 스택

| 기술 | 사용한 곳 |
|---|---|
| Python · OpenCV · YOLO26 | 카메라 프레임 처리 및 작업자·안전모 상태 탐지 |
| TensorRT | 최종 후보 YOLO26l의 추론 엔진 변환 및 비교 |
| FastAPI | Client 내장 처리 API와 중앙 Server의 이벤트·영상 조회 API |
| SQLite | 감지된 이벤트와 관련 기록 저장 |
| Flutter · Dart | Client 설정 화면과 멀티채널 관제 Viewer |

## 4. 시스템 아키텍처

```mermaid
flowchart LR
    CAM["CCTV / 카메라"] -->|"영상 프레임"| CLIENT["Client · 영상 입력 및 객체 탐지"]
    CLIENT -->|"탐지 결과 및 프리뷰"| SERVER["Server · 이벤트 규칙 평가 및 API"]
    SERVER -->|"이벤트 및 기록 저장"| DB[("SQLite")]
    SERVER -->|"프리뷰 및 이벤트 조회"| VIEWER["Viewer · 멀티채널 관제"]
```

Client는 카메라를 열고 영상에서 `Person`, `YES_Helmet`, `NO_Helmet`을 탐지합니다. Server는 채널 규칙에 해당하는 이벤트를 기록하고, Viewer는 영상 프리뷰와 이벤트 이력을 보여줍니다. 객체 탐지 결과는 [탐지 수신 API](safety_monitor_workspace/safety_monitor_server/app/routers/frame_detections.py)를 통과하고, 중앙의 [이벤트 처리 코드](safety_monitor_workspace/safety_monitor_server/app/server_event_processor.py)에서 처리됩니다. 저장 항목은 [DB 스키마](safety_monitor_workspace/DB_SCHEMA.md)에 정리되어 있습니다.

## 5. 구현 화면과 검증

최종 발표자료에는 팀이 시연한 **2채널 미착용 경고 화면**과 **4채널 다중 관제 화면**이 남아 있습니다. 2채널 화면에서 탐지 박스와 미착용 경고 로그를 확인했고, 4채널 화면에서는 채널별 상태와 룰 설정을 한 화면에 배치했습니다.

| 확인 범위 | 자료에서 확인한 내용 |
|---|---|
| 영상 관제 | 여러 채널의 프리뷰와 탐지 박스를 Viewer에 표시 |
| 이벤트 이력 | `NO_HELMET / WARNING` 로그에 발생 시각과 채널을 표시 |
| 채널별 설정 | 미착용 규칙과 위험구역 규칙을 설정하는 화면을 제공 |
| 현장 적용 | 최종 자료 기준 실증 범위는 팀의 프로토타입 시연입니다. 실제 산업 현장 상시 운영과 야간·악천후 강건성은 후속 검증 항목입니다. |

### 모델 평가와 최종 학습 조건

팀은 YOLO26n/s/l을 비교하며 모델 크기에 따른 **처리 속도와 작은 객체 탐지의 균형**을 살펴봤습니다. 최종 연구보고서와 발표자료에서는 작은 안전모 및 작업자의 미탐 감소를 고려해 **YOLO26l · Batch 32 · AdamW**를 최종 학습 조건으로 선정했습니다. 최종 자료의 YOLO26l 내부 비교 결과는 아래와 같습니다.

| YOLO26l 학습 조건 | F1-score | Recall | 미탐(FN) |
|---|---:|---:|---:|
| Batch 16 · AdamW | 0.7410 | 0.6553 | 6,482 |
| **Batch 32 · AdamW** | **0.7467** | **0.6650** | **6,300** |
| Batch 32 · MuSGD | 0.7413 | 0.6567 | 6,457 |

이 표는 **팀의 YOLO26l 내부 비교**이며, 전체 CCTV 관제 처리량이나 현장 정확도를 나타내는 수치와 구분합니다. 최종 보고서는 TensorRT 엔진을 적용하는 방향으로 정리했습니다. 학습 설정·평가 CSV·그래프는 별도 학습 자료에 보관합니다.

## 6. 폴더 구조

```text
safety_monitor_workspace/
├─ safety_monitor_client/       # Flutter Client와 내장 Python 백엔드
├─ safety_monitor_server/       # 중앙 FastAPI 서버와 이벤트 저장
├─ safety_monitor_viewer/       # Flutter 멀티채널 관제 화면
├─ scripts/                    # 빌드 및 실행 설정 보조
├─ RUN_GUIDE.md                 # 설치·빌드·실행 절차
└─ DB_SCHEMA.md                 # 이벤트 및 소스 설정 저장 구조
```

## 7. 설치 및 실행

Python 패키지와 구성요소별 설치 방법은 [DEPENDENCIES.md](safety_monitor_workspace/DEPENDENCIES.md)를 참고하세요.

[실행 가이드](safety_monitor_workspace/RUN_GUIDE.md)를 기준으로 **Python 3.12, Flutter SDK, Visual Studio C++ Build Tools와 Windows SDK**를 준비합니다. Windows 빌드 경로 길이 제한이 있으므로 실행용 워크스페이스는 짧은 경로에 둡니다.

1. `check_environment.bat`로 환경을 확인하고, 가이드에 따라 의존성을 설치하고 Client·Viewer를 빌드합니다.
2. Client에 실행용 모델 `best.pt` 또는 `best.engine`을 준비합니다. 모델 가중치는 게시용 저장소에서 별도 준비가 필요합니다.
3. `safety_monitor_workspace`에서 **Server → Viewer → Client** 순으로 실행합니다. Viewer와 Client에 Server 주소를 넣고 연결을 확인합니다.

```bat
run_server.bat
run_viewer.bat
run_client.bat
```

- [워크스페이스 소개](safety_monitor_workspace/README.md)
- [시연 체크리스트](safety_monitor_workspace/docs/demo_checklist.md)

## 8. 팀 원본과 참고 자료

이 저장소는 **팀 하이영 프로젝트의 포트폴리오 게시용 사본**입니다.

- [팀 원본 저장소](https://github.com/kimwook123/hiyoung_team_github) · [기준 커밋 2dbb6630cc20](https://github.com/kimwook123/hiyoung_team_github/commit/2dbb6630cc20bb326965469468bc4cd41780bc4b)
- 역할과 시연 근거는 팀 최종 결과보고서, WBS, 최종 발표자료를 참고했습니다. 모델 비교는 최종 연구보고서와 발표자료에 공통으로 기록된 YOLO26l 비교 결과를 인용했습니다.
- [실시간 안전모 착용 감지 기반 산업현장 안전 감시시스템](산업안전_AI_모니터링_학술대회_논문.pdf) · 한국정보통신학회 추계종합학술대회
