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

## Docker 실행

```bash
docker build -t camtic-new-profile .
docker run --rm -p 8000:8000 camtic-new-profile
```

## 프로필 사진 교체

`static/profile.png` 파일을 추가하면 좌측 프리즘 카드에 해당 이미지가 표시됩니다. 파일이 없으면 기본 SVG 프로필 이미지가 자동으로 표시됩니다.
