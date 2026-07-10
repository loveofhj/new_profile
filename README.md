# CAMTIC 신입사원 소개 웹페이지

FastAPI와 Uvicorn으로 신입사원 소개 정적 페이지를 제공하는 Docker 기반 웹 애플리케이션입니다.

## 로컬 실행

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

브라우저에서 <http://localhost:8000> 에 접속합니다.

## Docker Compose 실행

백그라운드로 빌드 및 실행합니다.

```bash
docker compose up -d --build
```

브라우저에서 <http://localhost:9000> 에 접속합니다.

중지할 때는 다음 명령을 사용합니다.

```bash
docker compose down
```

## Docker 단일 컨테이너 실행

`docker run`은 기본적으로 foreground로 실행되어 터미널을 점유합니다. 백그라운드 실행이 필요하면 `-d` 옵션을 사용하세요.

```bash
docker build -t camtic-new-profile .
docker run -d --name camtic-new-profile -p 9000:8000 camtic-new-profile
```

## 프로필 사진 교체

`static/profile.png` 파일을 추가하면 좌측 프리즘 카드에 해당 이미지가 표시됩니다. 파일이 없으면 기본 SVG 프로필 이미지가 자동으로 표시됩니다.
