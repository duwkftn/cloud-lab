# cloud-lab — Jenkins 파이프라인으로 Docker 이미지 빌드

클라우드 인프라 관리 수업에서 만든 CI 실습입니다. 저장소에 코드를 올리면 Jenkins가 받아서 Docker 이미지를 빌드합니다.

**직무:** 클라우드 인프라 운영 · CI/CD  ·  **기술:** Jenkins Pipeline, Docker, Python Flask

## 이 실습에서 한 것

- 선언형 `Jenkinsfile`로 **Checkout → Build** 두 단계 파이프라인 구성
- Checkout 단계에서 이 저장소의 `main` 브랜치를 받고, Build 단계에서 `docker build -t myflask:test .` 실행
- 빌드 대상은 `Hello, star!`를 돌려주는 Flask 앱

## 파일

| 파일 | 내용 |
|---|---|
| `Jenkinsfile` | Jenkins 파이프라인 정의 |
| `Dockerfile` | `python:3.11-slim` 기반 이미지 빌드 |
| `app.py` | Flask 앱 (0.0.0.0:5000) |

## 실행

1. Jenkins에서 Pipeline 작업을 만들고 이 저장소의 `Jenkinsfile`을 지정합니다. Jenkins 에이전트에 Docker가 설치돼 있어야 합니다.
2. 작업을 실행하면 `myflask:test` 이미지가 만들어집니다.
3. 확인: `docker run -p 5000:5000 myflask:test` 후 http://localhost:5000

## 더 해 볼 것

- 테스트 단계와 이미지 취약점 점검(예: Trivy) 단계 추가
- 빌드한 이미지를 레지스트리에 올리고 배포까지 이어지는 CD 단계 추가

---

만든 사람: 너구리(ㄴㄱㄹ)
