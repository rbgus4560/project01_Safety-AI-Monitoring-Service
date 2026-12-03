# 실행 의존성

Windows에서 실행하는 구성요소에 따라 필요한 패키지가 달라집니다. 아래 명령은 `safety_monitor_workspace` 폴더에서 실행합니다.

| 실행 구성 | Python 패키지 목록 | 설치 명령 |
| --- | --- | --- |
| 중앙 서버만 | [requirements-server.txt](requirements-server.txt) · FastAPI, Uvicorn, WebSocket, OpenCV 등 | `./install_dependencies.bat server` |
| 카메라 Client | [requirements.txt](requirements.txt) · 서버 패키지와 PyTorch CUDA, Ultralytics, TensorRT, ONNX 등 | `./install_dependencies.bat client` |
| Server·Client·Viewer를 한 PC에서 실행 | [requirements.txt](requirements.txt) | `./install_dependencies.bat all` |
| Viewer만 | Viewer 전용 PC에는 Python 패키지 설치가 필요 없습니다. | 소스에서 빌드할 때 Flutter 도구를 준비합니다. |

`install_dependencies.bat`는 워크스페이스의 `.venv`를 만들거나 재사용합니다. Python 3.12를 권장합니다. 패키지를 직접 설치할 때는 만든 가상환경에서 `python -m pip install -r requirements.txt`를 실행합니다. `pip`는 `-r` 뒤의 파일에서 설치할 패키지와 버전을 읽습니다. 중앙 서버만 수동 설치할 때는 `requirements-server.txt`를 지정합니다.

## 별도로 준비할 항목

- **Client 추론** · 카메라와 CUDA를 지원하는 NVIDIA GPU 환경이 필요합니다. `safety_monitor_client/embedded_backend/app/analysis/models/weights/`에 `best.pt` 또는 해당 환경에서 로드 가능한 `best.engine`을 둡니다. Git LFS 포인터만 받은 경우 실제 모델 파일을 받아야 합니다.
- **Client·Viewer Windows 빌드** · Flutter SDK와 Visual Studio의 C++ 빌드 도구 및 Windows SDK가 필요합니다.
- **중앙 서버 저장소** · SQLite는 Python에 포함되어 있어 별도 DB 서버 설치가 필요 없습니다.

설치 후 빌드와 실행 순서는 [RUN_GUIDE.md](RUN_GUIDE.md)를 참고하세요.
