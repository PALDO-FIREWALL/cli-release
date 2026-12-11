# wk — 터미널에서 하는 보안 점검

`wk` 는 내 코드를 보안 점검 서버([https://p4-3.skala-ai.com](https://p4-3.skala-ai.com))로 보내 보안 점검을 돌리고, 결과를 터미널에 보여 주는 명령어 도구예요.
소스 코드는 비공개이고, 이 저장소의 [Releases](https://github.com/PALDO-FIREWALL/cli-release/releases) 에는 설치 파일만 올라가요.

## 목차

- [설치](#설치)
- [시작하기](#시작하기)
- [프로젝트 종류별 .waike.json 위치](#프로젝트-종류별-waikejson-위치)
- [명령어와 옵션](#명령어와-옵션)
- [상황별 예시](#상황별-예시)
- [wk check 가 하는 일](#wk-check-가-하는-일)
- [--diff 의 비교 기준](#--diff-의-비교-기준)
- [zip 에서 빠지는 파일](#zip-에서-빠지는-파일)
- [자주 나는 문제](#자주-나는-문제)

## 설치

### 1. Node.js 22 설치

Node.js 는 nvm 으로 설치해요. nvm 은 Node.js 를 내 홈 폴더(`~/.nvm`)에 따로 넣어서, 이미 깔린 다른 Node.js 나 Homebrew 패키지와 섞이지 않아요.

macOS · Linux:

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.41.0/install.sh | bash
. "$HOME/.nvm/nvm.sh"
nvm install 22
nvm alias default 22
```

Windows:

```bash
winget install OpenJS.NodeJS.LTS
```

설치 확인:

```bash
node -v    # v22 로 시작
npm -v
```

### 2. wk 설치

```bash
npm i -g https://github.com/PALDO-FIREWALL/cli-release/releases/latest/download/paldo-cli.tgz
wk --version
```

버전이 나오면 설치 끝이에요.

| 하고 싶은 것 | 방법 |
| --- | --- |
| 최신 버전으로 업데이트 | 위 설치 명령을 다시 실행 |
| 특정 버전 설치 | `npm i -g https://github.com/PALDO-FIREWALL/cli-release/releases/download/v0.1.0/paldo-cli-0.1.0.tgz` (버전은 [Releases](https://github.com/PALDO-FIREWALL/cli-release/releases) 에서 확인) |
| 지우기 | `npm uninstall -g @paldo/cli` |

## 시작하기

1. **토큰 발급**: [https://p4-3.skala-ai.com](https://p4-3.skala-ai.com) 에서 사이드바 **프로젝트** → 프로젝트 선택 → **프로젝트 정보** → **CLI 연결** → **토큰 발급**
   - 이 메뉴는 개발자 화면에만 있어요
   - 토큰은 발급할 때 한 번만 보여요. 바로 복사해 두세요
2. **로그인**

   ```bash
   wk login --token <토큰>
   ```

   서버 주소는 기본이 `https://p4-3.skala-ai.com` 이라 따로 넣지 않아도 돼요.

3. **프로젝트 정하기**: 점검할 폴더에 `.waike.json` 을 만들어요 (어느 폴더인지는 [아래](#프로젝트-종류별-waikejson-위치)). 프로젝트 id 는 웹 주소 `https://p4-3.skala-ai.com/projects/{id}` 의 숫자예요.

   ```json
   {"projectId": 1}
   ```

   파일을 만들기 싫으면 매번 `--project 1` 을 붙여도 돼요.

4. **점검**

   ```bash
   wk check
   ```

## 프로젝트 종류별 .waike.json 위치

먼저 알아 둘 것:

- `wk` 는 `wk check` 를 실행한 폴더(또는 `--path` 로 정한 폴더)에서만 `.waike.json` 을 찾아요. 위 폴더로 올라가며 찾지 않아요
- 그 폴더 전체가 zip 으로 묶여 올라가요

### GitHub 저장소 1개 프로젝트

- 저장소를 clone 한 폴더(맨 위)에 `.waike.json` 을 둬요
- 그 폴더의 git origin 이 프로젝트에 연결한 저장소와 같아야 해요
- `--remote` · `--branch` 를 쓸 수 있어요

### ZIP 업로드 프로젝트

- 웹에 올렸던 zip 과 같은 구조의 맨 위 폴더에 둬요
- `--branch` 는 쓸 수 없어요

### GitHub 저장소 여러 개를 묶은 프로젝트

서버에는 ZIP 프로젝트로 저장돼요.

- 저장소들을 한 폴더에 모으고, 그 폴더에 `.waike.json` 을 둬요. 실행도 그 폴더에서 해요
- 안의 폴더 이름은 **저장소 이름과 똑같아야** 해요. 서버가 저장소를 묶을 때 저장소 이름으로 폴더를 만들기 때문이에요 (주인이 다른데 이름이 같은 저장소는 `주인-이름`). 이름이 다르면 모든 파일이 바뀐 것으로 잡혀요

```
Wespeak/              ← .waike.json, 여기서 wk check
├── .waike.json
├── Wespeak-ai/
├── Wespeak-be/
└── Wespeak-fe/
```

- 다른 저장소가 섞인 폴더(예: `github/` 전체)에 두지 마세요. 이 프로젝트 저장소만 든 폴더를 따로 만들어요
- **저장소 하나(예: `Wespeak-be`) 안에서만 실행하지 마세요**
  - 프로젝트 소유자가 실행하면 올린 zip 이 프로젝트 소스가 돼요. 묶여 있던 소스가 그 저장소 하나로 바뀌어요
  - 공유받은 사람이 실행하면 미리 보기지만, 나머지 저장소가 빠져서 결과가 맞지 않아요
- `--branch` 는 쓸 수 없어요. GitHub 최신 코드로 점검하려면 웹에서 저장소 묶기를 다시 한 뒤 `wk check --remote` 를 실행해요

## 명령어와 옵션

| 명령어 · 옵션 | 설명 |
| --- | --- |
| `wk login --token <토큰>` | CLI 토큰으로 로그인해요. 토큰과 서버 주소는 `~/.config/waike/credentials.json` 에 저장돼요 |
| `--api-base <주소>` | (login) 서버 주소. 기본은 `https://p4-3.skala-ai.com`. 내 컴퓨터에 띄운 서버는 `http://localhost:7777`. 주소를 바꾸려면 다시 `wk login` |
| `wk check` | 지금 폴더를 올려 전체 점검하고, 끝날 때까지 상태를 보여 줘요 |
| `--project <id>` | 점검할 프로젝트 id. 없으면 폴더의 `.waike.json` 을 봐요 |
| `--path <폴더>` | 점검할 폴더 (기본은 지금 폴더) |
| `--diff` | 지난 점검과 비교해 **바뀐 코드만** 점검해요. 바뀐 게 없으면 새로 점검하지 않고 지난 결과를 보여 줘요 |
| `--remote` | 폴더를 올리지 않고 서버에 있는 코드를 점검해요. GitHub 프로젝트는 **지금 브랜치**의 GitHub 최신 커밋, ZIP 프로젝트는 마지막으로 올린 zip |
| `--branch <이름>` | GitHub 의 그 브랜치 최신 커밋을 점검해요 (`--remote` 가 같이 켜져요). GitHub 프로젝트만 돼요 |
| `wk --help` | 명령어 목록. `wk check --help` 처럼 명령어마다 볼 수 있어요 |
| `wk --version` | 설치된 버전 |

## 상황별 예시

**내 폴더 코드 전체 점검** (커밋 · push 안 한 변경도 들어가요)

```bash
wk check
```

**바뀐 코드만 빨리 점검**

```bash
wk check --diff
```

**GitHub 에 push 한 브랜치 점검**

```bash
wk check --remote            # 지금 브랜치의 GitHub 최신 커밋
wk check --branch feature/x  # 지정한 브랜치의 GitHub 최신 커밋
wk check --branch main       # 기본 브랜치 점검 (이슈 상태까지 바뀌어요)
```

**다른 폴더 · 다른 프로젝트 점검**

```bash
wk check --path ../my-app --project 3
```

**CI 에서 쓰기**

`wk check` 는 아래일 때 종료 코드 1 로 끝나서, CI 단계를 바로 실패시킬 수 있어요.

- Quality Gate 를 통과하지 못했을 때
- 점검이 실패했거나 취소됐을 때
- 로그인 · 프로젝트 id · 폴더 같은 입력이 잘못됐을 때

```bash
npm i -g https://github.com/PALDO-FIREWALL/cli-release/releases/latest/download/paldo-cli.tgz
wk login --token "$WK_TOKEN"
wk check --project 1
```

토큰은 CI 의 비밀 변수(예: `WK_TOKEN`)에 넣고, 코드에 직접 적지 마세요.

## wk check 가 하는 일

옵션 없이 (또는 `--diff` 만) 돌리면:

1. GitHub 프로젝트면 이 폴더가 프로젝트에 연결된 저장소를 clone 한 폴더인지 확인해요. 아니면 점검하지 않아요
2. 폴더를 zip 으로 묶어요 (커밋 · push 안 한 변경도 들어가요)
3. zip 을 서버에 올려요 (최대 200MB). 누가 어떤 프로젝트에 올리느냐에 따라 결과가 달라요

   | 프로젝트 | 올린 사람 | 결과 |
   | --- | --- | --- |
   | ZIP | 프로젝트 소유자 | **프로젝트의 소스가 이 zip 으로 바뀌어요** (웹에서 소스를 올리는 것과 같아요) |
   | ZIP | 공유받은 개발자 | 미리 보기. 프로젝트 소스는 그대로예요 |
   | GitHub | 누구든 | 미리 보기. 프로젝트 소스는 그대로예요 |

4. 점검을 시작하고, 상태가 바뀔 때마다 보여 줘요
   - `[WAITING]` 은 보안 담당자 승인을 기다리는 중이에요
   - 끝날 때까지 기다려요
   - `Ctrl+C` 를 누르면 **서버의 점검도 취소돼요** (종료 코드 130)
     - 이미 끝난 점검이면 그렇다고 알려 줘요. 취소하지 못하면 이유를 보여 주니 웹에서 취소해요
     - 다른 사람이 먼저 시작한 점검에 합류했으면 취소하지 않고 기다리기만 멈춰요
     - 취소를 기다리는 중 한 번 더 누르면 바로 끝나요
     - 압축 · 업로드 중에 누르면 점검을 시작하지 않고 끝나요
5. 끝나면 점검 종류(전체 / 바뀐 코드만), 심각도별 개수, Quality Gate 결과를 보여 줘요

`--remote` · `--branch` 를 주면 1~3 대신 서버가 GitHub 에서 그 브랜치 최신 커밋을 가져와요 (ZIP 프로젝트는 마지막으로 올린 zip). 커밋 · push 안 한 변경은 들어가지 않는다고 알려 줘요.

**이슈 상태가 바뀌는 경우**

- 바뀌는 점검: GitHub 프로젝트의 **기본 브랜치** 점검, ZIP 프로젝트 **소유자**의 점검
- 그 밖의 점검(미리 보기)은 결과만 보여 주고 이슈 상태는 그대로예요. 다른 브랜치에서 고친 것은 기본 브랜치에 merge 한 뒤 기본 브랜치를 점검해야 반영돼요

## --diff 의 비교 기준

`--diff` 는 **기본 브랜치의 마지막 점검**(ZIP 프로젝트는 소유자의 마지막 점검)과 비교해요. 내 브랜치에서 돌리면 "기본 브랜치와 비교해 내 브랜치에서 바뀐 코드"를 점검해요.
미리 보기 점검은 비교 기준이 되지 않아요.

비교할 점검이 없으면 거절돼요. 이럴 땐 먼저 전체 점검을 한 번 돌려요.

- GitHub 프로젝트: `wk check --branch <기본 브랜치>` 또는 웹에서 기본 브랜치 전체 점검
- ZIP 프로젝트: 소유자가 `--diff` 없이 `wk check` 를 한 번

## zip 에서 빠지는 파일

- `.gitignore` 에 적힌 파일
- `node_modules` · `dist` · `build` · `coverage` · `.git` (하위 폴더 포함)
- 비밀 파일: `.env*`, `*.pem`, `*.key`, `id_rsa*` 등
- 심볼릭 링크

## 자주 나는 문제

| 증상 | 원인과 해결 |
| --- | --- |
| `서버에 연결하지 못했어요: TypeError: fetch failed` | 서버에 닿지 못했어요. 네트워크를 확인하고, `--api-base` 로 다른 주소를 넣었다면 주소가 맞는지 확인해요 |
| `토큰을 확인하지 못했어요` · 잘 되다가 갑자기 인증 오류 | 토큰이 만료됐거나(기본 90일, 최대 365일) 비밀번호를 바꿔 토큰이 끊겼어요. 토큰을 새로 발급해 다시 `wk login` 해요 |
| `npm` 이나 `wk` 를 못 찾음 | 터미널을 닫고 새로 연 뒤 `nvm use 22` 를 실행해요 |
| `로그인이 안 되어 있어요` | 먼저 `wk login` 을 실행해요 |
| `프로젝트 id 를 몰라요` | `--project <id>` 를 주거나 폴더에 `.waike.json` 을 만들어요 |
| `이 폴더는 프로젝트에 연결된 저장소(...)를 clone 한 폴더가 아니에요` · `이 폴더의 저장소(...)가 프로젝트에 연결된 저장소(...)와 달라요` | GitHub 프로젝트는 연결된 저장소를 clone 한 폴더에서만 점검돼요. 폴더나 `--project` 를 확인해요 |
| `... 브랜치가 GitHub 에 없어요` | `git push -u origin <브랜치>` 로 올린 뒤 다시 실행해요 |
| `기준 브랜치(...) 점검이 아직 없어요` · `비교할 지난 점검이 없어요` | `--diff` 의 비교 기준이 없어요. [위](#--diff-의-비교-기준)처럼 전체 점검을 먼저 돌려요 |
