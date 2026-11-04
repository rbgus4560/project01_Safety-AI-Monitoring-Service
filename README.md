# 산업안전 AI 모니터링 팀 프로젝트

미래내일 일경험 과정에서 진행한 **팀 하이영의 산업안전 영상 모니터링 프로젝트**입니다. 카메라 영상의 객체 탐지 결과를 서버로 전달하고, 서버가 위험 이벤트를 판정·저장하며, 관제 뷰어가 실시간 화면과 이벤트를 제공합니다.

## 원본 팀 저장소

- 원본: [kimwook123/hiyoung_team_github](https://github.com/kimwook123/hiyoung_team_github)
- 가져온 브랜치: `kimwook` (원본의 기본 브랜치)
- 기준 커밋: [`2dbb6630cc20`](https://github.com/kimwook123/hiyoung_team_github/commit/2dbb6630cc20bb326965469468bc4cd41780bc4b)
- [원본 프로젝트 소개](docs/team-original-readme.md)

이 저장소는 팀 프로젝트 코드를 개인 포트폴리오에서 확인할 수 있도록 정리한 사본입니다. 원본 팀 작업을 개인 단독 개발로 표현하지 않으며, 이 저장소에 파일을 반영한 커밋은 당시 팀 기여 이력을 의미하지 않습니다. 개인별 담당 범위는 별도 확인 후 기재합니다.

## 구성과 처리 흐름

`Camera → Client 객체 탐지 → Server 이벤트 판정·저장 → Viewer 실시간 관제`

| 구성 | 역할 | 사용 기술 |
|---|---|---|
| Client | 카메라 입력, 객체 탐지, source 등록·heartbeat·프리뷰·탐지 결과 전송 | Flutter · Python · OpenCV · YOLO |
| Server | 탐지 결과 수신, 룰 기반 이벤트 판정, DB·클립·썸네일 관리 | Python · FastAPI |
| Viewer | 서버 API를 통한 프리뷰·이벤트·클립·룰 설정 조회 및 관리 | Flutter · Dart |
| 학습 결과 | 모델·학습 조건별 설정과 평가 결과 | YOLO · CSV · 그래프 |

역할 설명은 팀 원본의 workspace README와 소스 구조를 기준으로 합니다. 이번 저장소 교체 작업에서 카메라·추론·서버·뷰어의 전체 실행을 새로 검증한 결과는 아닙니다.

## 코드와 문서

```text
safety_monitor_workspace/
├─ safety_monitor_client/       # Client UI + 내장 Python backend
├─ safety_monitor_server/       # 중앙 서버
├─ safety_monitor_viewer/       # 관제 뷰어
├─ client_server_viewer_model/  # 구조 설명용 예제
├─ scripts/                    # 실행·설정 보조 스크립트
├─ RUN_GUIDE.md
└─ DB_SCHEMA.md
train_model/                   # 원본 학습 설정·평가 CSV·그래프
docs/                          # 원본 출처·사본 정리 내역
```

## 실행 안내

1. [workspace 소개](safety_monitor_workspace/README.md)에서 Client·Server·Viewer 역할을 확인합니다.
2. [실행 가이드](safety_monitor_workspace/RUN_GUIDE.md)에 따라 Python·Flutter·Windows 빌드 환경을 준비합니다.
3. 서버 주소와 카메라·모델 경로를 실행 환경에 맞게 설정합니다.
4. `safety_monitor_workspace`에서 Server → Viewer → Client 순서로 실행합니다.

```bat
run_server.bat
run_viewer.bat
run_client.bat
```

- [DB 구조](safety_monitor_workspace/DB_SCHEMA.md)
- [서버 의존성](safety_monitor_workspace/requirements-server.txt)
- [클라이언트 backend 의존성](safety_monitor_workspace/requirements.txt)

실행 DB·모델 가중치·캐시·로그·샘플 영상/학습 이미지·팀 보고서 원본은 게시용 사본에서 제외했습니다. 실행에 필요한 모델은 원본 프로젝트의 담당자·준비 방법을 확인해 별도로 설정해야 합니다. 원본 전체는 요청에 따라 로컬 클론에 보존했습니다.

## 정리 범위

- 기존 개인화 버전 대신 위 기준 커밋의 팀 소스로 교체
- 기존 개인화 버전의 파일 ZIP·Git 이력 백업을 로컬에 보존
- 소스 파일은 원본을 유지하고 게시용 안내·제외 규칙만 추가
- [정리 내역](docs/import-manifest.json) / [변경 및 확인 기록](docs/import-notes.md)
