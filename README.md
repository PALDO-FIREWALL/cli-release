# wk (paldo cli) 설치 파일

터미널에서 보안 점검을 실행하는 `wk` 명령어 도구의 설치 파일을 받는 곳이에요.
소스 코드는 비공개 저장소에 있고, 여기에는 [Releases](https://github.com/PALDO-FIREWALL/cli-release/releases)에 빌드된 설치 파일(`.tgz`)만 올라가요.

## 설치

Node 22 이상이 필요해요 (`node -v` 로 확인).

```bash
npm i -g https://github.com/PALDO-FIREWALL/cli-release/releases/latest/download/paldo-cli.tgz
wk --version
```

## 업데이트

같은 명령을 다시 실행하면 최신 버전으로 바뀌어요.
특정 버전을 설치하려면 주소의 `latest/download` 를 `download/v0.1.0` 처럼 버전 태그로 바꿔요.

## 사용법

```bash
wk --help
```
