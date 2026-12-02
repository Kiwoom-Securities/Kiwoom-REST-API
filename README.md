# 키움증권 OpenAPI 공식 SDK · CLI · MCP

[![PyPI kwcli](https://img.shields.io/pypi/v/kwcli?label=kwcli)](https://pypi.org/project/kwcli/)
[![License](https://img.shields.io/github/license/Kiwoom-Securities/Kiwoom-REST-API)](LICENSE.md)
[![Python](https://img.shields.io/badge/python-3.13%2B-blue)](https://www.python.org/downloads/)
[![Release](https://img.shields.io/github/v/release/Kiwoom-Securities/Kiwoom-REST-API)](https://github.com/Kiwoom-Securities/Kiwoom-REST-API/releases)
[![Kiwoom-Securities/Kiwoom-REST-API MCP server](https://glama.ai/mcp/servers/Kiwoom-Securities/Kiwoom-REST-API/badges/score.svg)](https://glama.ai/mcp/servers/Kiwoom-Securities/Kiwoom-REST-API)

국내·미국 주식 337개 API를 Python, CLI, AI 에이전트(MCP)로 바로 쓰는 키움증권 공식 저장소입니다.

- macOS · Linux · Windows 모두 지원 (영웅문 설치 없이)
- Apache 2.0: 개인·상업 프로젝트에 자유롭게 사용
- 앱키는 OS 키체인에 저장, 주문은 명시적 확인 후에만 전송

---

## MCP가 뭔가요?

MCP(Model Context Protocol)는 Claude, ChatGPT 같은 AI가 외부 프로그램을 "도구"로 쓸 수 있게 해 주는 표준 연결 방식입니다.
MCP 서버를 연결하면 AI에게 "삼성전자 현재가 알려줘", "내 잔고 보여줘"처럼 말로 물어볼 수 있고, AI가 키움 OpenAPI를 직접 호출해 답합니다.

## 키움 MCP는 CLI 기반입니다

```
Claude · Codex 등 AI  →  키움 MCP  →  kiwoomcli  →  키움 OpenAPI
```

키움 MCP는 API를 따로 감싸지 않고, 사람이 터미널에서 쓰는 공식 CLI(`kiwoomcli`)를 그대로 실행합니다.
그래서 AI가 하는 일과 사람이 하는 일이 같은 명령, 같은 인증, 같은 안전장치를 거칩니다.

| 서버 | 앱키 | 하는 일 |
| --- | --- | --- |
| `kiwoom-spec-mcp` | 필요 없음 | 337개 API 스펙 검색, 실행 가능한 예제 코드 반환 |
| `kiwoom-exec-mcp` | 필요 | 시세·계좌 조회 실행, (허용 시) 주문 미리보기·전송 |

## 키움 OpenAPI가 다른 점

1. **사람·코드·AI가 같은 명령을 씁니다**
   공식 CLI 하나를 CLI, Python 예제, MCP가 함께 씁니다. AI가 실행한 조회는 터미널에서 같은 `kiwoomcli` 명령으로 그대로 재현할 수 있습니다.
2. **앱키를 파일에 적지 않습니다**
   `kiwoomcli setup` 한 번이면 키가 OS 키체인에 저장되고, CLI·예제·MCP가 함께 씁니다. 설정 파일이나 `.env`에 평문으로 둘 필요가 없습니다.
3. **AI 주문은 기본으로 막혀 있습니다**
   주문 도구는 직접 켜야 등록되고, 켠 뒤에도 미리보기 → `confirm=true`를 거쳐야 전송됩니다. 키는 AI 대화나 도구 인자로 받지 않습니다.
4. **외부 코드를 내려받아 실행하지 않습니다**
   MCP는 설치된 공식 CLI만 실행합니다.
5. **키 없이 바로 체험할 수 있습니다**
   `kiwoom-spec-mcp`는 앱키 없이 337개 API 스펙 검색과 예제 코드를 제공합니다.

## 30초 만에 써보기

**① 키 없이 (Claude Desktop)**

[`mcpb/kiwoom-spec-mcp-1.0.1.mcpb`](mcpb/) 파일을 내려받아 더블클릭해 설치한 뒤, Claude에게 "삼성전자 현재가 조회하는 코드 알려줘"라고 물어보세요.
(시스템에 Python 3.13+와 uv가 필요합니다. 자세한 내용은 [mcpb/README.md](mcpb/README.md))

**② CLI**

```bash
uv tool install kwcli
kiwoomcli setup                               # 앱키 입력 (OS 키체인에 저장)
kiwoomcli domestic stocks info --code 005930  # 삼성전자 종목 정보
```

**③ Python** (②의 `kiwoomcli setup`을 마친 뒤, 이 저장소에서 `uv sync`)

```python
from kiwoom import get_client

res = get_client().fetch_page(api_id="ka10001", path="/api/dostk/stkinfo", body={"stk_cd": "005930"})
print(res.body["stk_nm"], res.body["cur_prc"])
```

## 무엇이 들어있나

| 구성 | 내용 |
| --- | --- |
| [`kiwoom/`](kiwoom/) | OAuth·REST·WebSocket 런타임, 전체 337 API 스펙 |
| [`examples/`](examples/) | 함수명 기반 Python 예제 362개 (국내주식 226 · 미국주식 134 · OAuth 2) |
| [`mcp_spec/`](mcp_spec/), [`mcp_exec/`](mcp_exec/) | AI 에이전트용 MCP 서버 (스펙 검색 / 조회·주문) |
| [`mcpb/`](mcpb/) | Claude Desktop용 사전 빌드 번들, CLI 클라이언트용 설치 스크립트 |
| [`postman/`](postman/) | HTTP API 306개, 실전·모의 환경별 요청 612개 |
| [`llms.txt`](llms.txt) | AI 에이전트가 저장소 구조·인증·안전 규칙을 파악하기 위한 안내 |

CLI 소스(`kiwoom_cli/`)는 이 공개 저장소에 포함되지 않습니다. CLI가 필요하면 PyPI 패키지 `kwcli`를 별도로 설치하며, 설치 후 명령은 `kiwoomcli`입니다. Postman Collection에는 OAuth 2, 국내 HTTP 183, 미국 HTTP 121개가 포함되고, WebSocket API 31개는 Python 예제로 제공합니다.

## 문의 안내

| 이런 내용이라면 | 여기로 |
| --- | --- |
| API 사용법·TR 명세·주문/잔고 기준·앱키·IP 등 이용 문의 | [키움 REST API Q&A 게시판](https://openapi.kiwoom.com/board/Board0201View) |
| SDK·CLI·MCP·예제 코드 버그 | [GitHub Issues](https://github.com/Kiwoom-Securities/Kiwoom-REST-API/issues/new/choose) |
| 키움 API로 만든 프로젝트 소개 | [Discussions · Show and tell](https://github.com/Kiwoom-Securities/Kiwoom-REST-API/discussions/categories/show-and-tell) |

---

## 라이선스

이 저장소의 코드(`kiwoom/`, `examples/`, `mcp_exec/`, `mcp_spec/`, `postman/`)는 [Apache License 2.0](LICENSE.md)으로 배포됩니다. 개인·상업 프로젝트에 자유롭게 복사·수정·재배포할 수 있습니다. 재배포할 때는 `LICENSE.md`와 `NOTICE`를 함께 포함해 주세요. "키움증권" 명칭과 로고는 상표로 별도 보호되며, OpenAPI 서비스 이용은 키움증권 OpenAPI 이용약관을 따릅니다.

## 커뮤니티 프로젝트 (Showcase)

키움 REST API로 만든 프로젝트를 소개합니다. 아래 프로젝트는 개인 개발자가 만든 것으로 키움증권 공식 제품이 아닙니다.

| 프로젝트 | 설명 |
| --- | --- |
| [chicago007/kiwoom_mac_trading](https://github.com/chicago007/kiwoom_mac_trading) | 영웅문 없이 macOS에서 공식 REST로 미국주식 시세·잔고 확인 후 수동 주문하는 웹앱 (자동매매 없음) |
| [duct-tape2/hts-for-mac](https://github.com/duct-tape2/hts-for-mac) | 위 프로젝트를 확장한 macOS용 조회 전용 HTS. 국내·미국 현재가, 10단계 호가, 4차트 배치, 관심종목 (주문 기능 없음) |

직접 만든 프로젝트가 있다면 [Discussions의 Show and tell](https://github.com/Kiwoom-Securities/Kiwoom-REST-API/discussions/categories/show-and-tell)에 소개해 주세요. 확인 후 이 목록에 추가합니다.

---

# 상세 설치 가이드

안녕하세요, 키움증권입니다.

이 가이드 하나만 따라 하면 **키 발급 → 설치 → 인증 → 샘플코드/Postman 실행**까지 끝낼 수 있습니다. 처음 사용하는 분을 기준으로, 위에서 아래로 순서대로 진행하면 됩니다. 운영체제별로 명령이 다른 곳은 `macOS/Linux`와 `Windows PowerShell`을 나누어 표기했습니다.

## 시작하기 전에

- **인증은 PyPI CLI(`uv tool install kwcli` 후 `kiwoomcli setup`)로 하는 것을 권장합니다.** App Key/Secret이 운영체제 자격 증명 저장소(macOS Keychain, Windows 자격 증명 관리자, Linux Secret Service)에 저장되며, 프로젝트 폴더나 Git에는 저장되지 않습니다.
- CLI로 인증하면 같은 자격 증명을 샘플코드(`examples/`)도 그대로 사용합니다. 즉 **CLI 인증만 마치면 `.env`를 따로 만들지 않아도 예제가 실행됩니다.**
- 반대로 `.env`를 만들어 두면 예제가 그쪽을 먼저 사용하므로, CLI로 인증하는 경우에는 `.env`를 만들지 마세요. `.env` 방식은 자격 증명 저장소를 쓸 수 없는 환경을 위한 대체 경로이며 [부록 A](#부록-a-env-대체-경로)에서 다룹니다.

---

## 빠른 시작 (Quickstart)

App Key/Secret을 이미 발급받았다면, 아래 순서대로 진행하면 됩니다. 각 단계의 자세한 설명은 이어지는 절에 있습니다.

### macOS/Linux

```bash
# 1) Python 3.13+ 확인
python3 --version

# 2) uv 설치 (없을 때)
curl -LsSf https://astral.sh/uv/install.sh | sh

# 3) CLI 설치
uv tool install kwcli

# 4) 인증 설정 (대화형: 별칭/서버/키 입력)
kiwoomcli setup

# 5) 동작 확인
kiwoomcli auth status
kiwoomcli domestic stocks info --code 005930

# 6) (선택) 샘플코드 실행 - 이 프로젝트 폴더에서
cd <저장소를-clone한-폴더>
uv sync
uv run python "examples/국내주식/종목정보/list_domestic_stocks.py"
```

### Windows PowerShell

```powershell
# 1) Python 3.13+ 확인
py --version

# 2) uv 설치 (없을 때)
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"

# 3) CLI 설치
uv tool install kwcli

# 4) 인증 설정 (대화형: 별칭/서버/키 입력)
kiwoomcli setup

# 5) 동작 확인
kiwoomcli auth status
kiwoomcli domestic stocks info --code 005930

# 6) (선택) 샘플코드 실행 - 이 프로젝트 폴더에서
cd <저장소를-clone한-폴더>
uv sync
uv run python "examples/국내주식/종목정보/list_domestic_stocks.py"
```

---

## 1단계: 키움 App Key / Secret 발급

키움증권 OpenAPI를 호출하려면 **App Key**와 **App Secret**이 필요합니다. 발급은 [키움증권 OpenAPI 포털](https://openapi.kiwoom.com/main/home)에서 진행합니다.

- **운영(real)** 과 **모의투자(demo)** 는 키가 **서로 다릅니다.** 사용할 환경의 키를 발급받으세요.
- 발급받은 키는 외부에 노출되지 않도록 보관합니다. 문자 메시지/메일/공유 문서에 그대로 두지 마세요.

발급 절차(요약):

1. 키움증권 OpenAPI 포털에 로그인합니다.
2. OpenAPI 사용 신청 후 앱(App)을 등록합니다.
3. 등록한 앱에서 **App Key**와 **App Secret**을 확인/발급합니다.
4. 운영과 모의투자를 모두 사용할 경우, 각 환경의 키를 따로 발급받습니다.

> 발급 화면의 메뉴 이름과 위치는 키움 포털 정책에 따라 달라질 수 있습니다. 포털 안내를 기준으로 진행하세요.

이 단계에서 준비물:

- 운영용 App Key / App Secret (운영을 쓸 경우)
- 모의투자용 App Key / App Secret (모의투자를 쓸 경우)

---

## 2단계: Python 설치

이 프로젝트는 **Python 3.13 이상**을 기준으로 합니다.

### macOS/Linux

설치 여부 확인:

```bash
python3 --version
```

`Python 3.13.x` 이상이 출력되면 설치된 상태입니다. 없거나 버전이 낮으면 설치합니다.

macOS(Homebrew):

```bash
brew install python@3.13
```

Linux는 배포판 패키지 관리자 또는 공식 배포판을 사용합니다.

- https://www.python.org/downloads/

### Windows PowerShell

설치 여부 확인:

```powershell
py --version
```

`Python 3.13.x` 이상이 출력되면 설치된 상태입니다. 없거나 버전이 낮으면 설치합니다.

winget 사용 시:

```powershell
winget install Python.Python.3.13
```

또는 공식 Windows installer를 사용합니다.

- https://www.python.org/downloads/windows/

---

## 3단계: uv 설치

이 저장소의 의존성 동기화와 샘플코드 실행에는 [`uv`](https://docs.astral.sh/uv/)를 사용합니다. CLI는 PyPI 패키지 `kwcli`를 `uv tool`로 별도 설치합니다.

설치 여부 확인:

```bash
uv --version
```

버전이 출력되면 설치된 상태입니다. 없으면 아래로 설치합니다.

### macOS

Homebrew 사용 시:

```bash
brew install uv
```

Homebrew를 쓰지 않으면 공식 스크립트:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

### Linux

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

설치 후 새 터미널을 열거나 shell 설정을 다시 로드합니다.

### Windows PowerShell

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

설치 후 새 PowerShell 창을 엽니다.

설치가 끝나면 다시 확인합니다.

```bash
uv --version
```

---

## 4단계: CLI 설치

> CLI는 이 공개 저장소에 포함되지 않습니다.

PyPI에서 CLI를 설치합니다. 배포 패키지 이름은 `kwcli`이며, 설치 후 사용하는 명령은 `kiwoomcli`입니다. `uv tool install`로 설치하면 어느 폴더에서나 `kiwoomcli` 명령을 쓸 수 있습니다.

### macOS/Linux

```bash
uv tool install kwcli
```

### Windows PowerShell

```powershell
uv tool install kwcli
```

설치 확인(공통):

```bash
kiwoomcli --help
```

명령 목록이 출력되면 설치된 상태입니다.

> `kiwoomcli` 명령을 찾을 수 없다는 메시지가 나오면, `uv tool` 실행 경로가 PATH에 등록되도록 새 터미널을 열거나 `uv tool update-shell`(안내가 나올 경우)을 실행한 뒤 다시 시도하세요.

---

## 5단계: 인증 설정 (`kiwoomcli setup`)

CLI로 인증을 설정합니다. 이 한 번으로 키가 자격 증명 저장소에 저장되고, 이후 CLI와 샘플코드가 모두 이 자격 증명을 사용합니다.

```bash
kiwoomcli setup
```

대화형으로 다음을 진행합니다.

1. **계좌 별칭** 입력 (예: `모의계좌`, `실전계좌`). 그냥 Enter를 누르면 기본 별칭으로 저장됩니다.
2. **서버 선택**: `[1] demo(모의투자)` 또는 `[2] real(실전투자)`. Enter는 안전을 위해 demo가 기본입니다.
3. **App Key / Secret 입력**: 1단계에서 발급받은 값을 붙여넣습니다. 입력값은 화면에 표시되지 않습니다.
4. CLI가 안전한 조회 API로 연결을 검증하고, 성공하면 키를 자격 증명 저장소에 저장합니다.

성공하면 다음과 같은 다음 단계 안내가 출력됩니다.

```text
kiwoomcli auth status --profile <별칭>
kiwoomcli domestic stocks info --code 005930 --profile <별칭>
```

상태 확인:

```bash
kiwoomcli auth status
```

자격 증명 존재 여부, 토큰 유효/만료 시각 등이 출력됩니다.

> 같은 별칭을 다시 `kiwoomcli setup`하면 "전환 / 토큰만 재발급 / 키 다시 입력 / 삭제 후 재설정" 중에서 선택할 수 있습니다.

---

## 6단계: CLI 사용법

인증이 끝나면 별도 설치한 CLI로 국내주식과 미국주식을 조회할 수 있습니다. 전체 명령은 `--help`로 확인합니다.

```bash
kiwoomcli --help
```

예시 — 종목 정보 조회(삼성전자 `005930`):

```bash
kiwoomcli domestic stocks info --code 005930
kiwoomcli overseas stocks info --exchange NASDAQ --code AAPL
```

여러 계좌(별칭)를 쓰는 경우 `--profile`로 대상을 지정할 수 있습니다.

```bash
kiwoomcli domestic stocks info --code 005930 --profile 모의계좌
kiwoomcli auth status --profile 실전계좌
```

각 하위 명령의 옵션은 해당 명령에 `--help`를 붙여 확인합니다.

```bash
kiwoomcli domestic stocks --help
kiwoomcli auth --help
```

> 주문 등 실제 계좌에 영향을 줄 수 있는 명령은 별도의 확인 절차(`--confirm` 등)를 요구합니다. 실행 전 대상 계좌(`real`/`demo`)와 입력값을 반드시 확인하세요.

---

## 7단계: 샘플코드(examples) 실행

`examples/` 폴더에는 전체 337 API를 대상으로 한 함수명 예제 362개가 있습니다. **5단계에서 CLI로 인증을 마쳤다면 `.env` 없이 그대로 실행됩니다.**

먼저 이 프로젝트 폴더로 이동해 의존성을 설치합니다.

### macOS/Linux

```bash
cd <저장소를-clone한-폴더>
uv sync
uv run python "examples/국내주식/종목정보/list_domestic_stocks.py"
```

### Windows PowerShell

```powershell
cd <저장소를-clone한-폴더>
uv sync
uv run python "examples/국내주식/종목정보/list_domestic_stocks.py"
```

다른 조회 예제도 같은 방식으로 실행합니다(경로에 공백이 있으므로 따옴표로 감쌉니다).

```bash
uv run python "examples/국내주식/시세/get_domestic_stock_quote.py"
uv run python "examples/국내주식/차트/get_domestic_stock_daily_chart.py"
uv run python "examples/국내주식/계좌/list_domestic_accounts.py"
uv run python "examples/미국주식/종목정보/get_overseas_stock_list.py"
uv run python "examples/미국주식/시세/get_overseas_stock_quote.py"
```

실행 결과는 API에 따라 `pandas.DataFrame` 또는 `dict[str, pandas.DataFrame]` 형태입니다. 복수 테이블 응답은 `[테이블명]` 단위로 나뉘어 표시됩니다.

WebSocket 실시간 예제는 `*_async.py`, `*_pubsub.py` 두 패턴으로 제공되며 연결을 유지하므로 장시간 실행될 수 있습니다.

> `examples/국내주식/주문/`, `examples/국내주식/신용주문/`, `examples/미국주식/주문/` 아래 예제는 실제 주문/정정/취소를 수행할 수 있습니다. 운영 환경에서는 반드시 파일 내용과 대상 계좌를 확인하세요.

---

## 8단계: Postman Collection

`postman/kiwoom-openapi.postman_collection.json`을 Postman에서 Import합니다.

- `PRD`: 운영 환경 HTTP 요청 306개
- `MOCK(모의투자)`: 모의 환경 HTTP 요청 306개
- Collection 변수: `APP_KEY`, `APP_SECRET`, `APP_KEY_MOCK`, `APP_SECRET_MOCK`
- WebSocket API는 포함되지 않으며 `examples/`의 실시간 예제를 사용합니다.

OAuth 토큰 발급 요청을 실행하면 토큰은 Collection 변수에 저장됩니다. 실제 키와 토큰을 공유 Collection, export 파일 또는 Git에 포함하지 마세요.

---

## 부록 A: `.env` 대체 경로

운영체제 자격 증명 저장소를 쓸 수 없는 환경(예: 일부 헤드리스 서버)에서는 `.env` 파일로 자격 증명을 제공할 수 있습니다. **CLI로 인증한 경우에는 이 절을 사용하지 마세요**(중복되면 충돌합니다).

이 프로젝트 폴더에서 `.env.example`을 복사해 `.env`를 만듭니다.

### macOS/Linux

```bash
cp .env.example .env
```

### Windows PowerShell

```powershell
Copy-Item .env.example .env
```

`.env`에서 사용할 환경의 값을 채웁니다.

- 운영(real): `KIWOOM_MODE=real`, `APP_KEY=<운영 App Key>`, `APP_SECRET=<운영 App Secret>`
- 모의투자(demo): `KIWOOM_MODE=demo`, `APP_KEY_MOCK=<모의 App Key>`, `APP_SECRET_MOCK=<모의 App Secret>`

`.env.example`에서 사용할 mode에 맞는 운영 또는 모의투자 키를 입력합니다. `PRD`, `MOCK`, `W_PRD`, `W_MOCK`은 기본 키움 엔드포인트가 내장되어 있어 기본값을 사용할 때는 수정할 필요가 없습니다.

환경에 로드합니다.

### macOS/Linux

```bash
set -a
source .env
set +a
echo "$KIWOOM_MODE"
```

### Windows PowerShell

```powershell
Get-Content .env | ForEach-Object {
    if ($_ -and -not $_.StartsWith("#")) {
        $name, $value = $_ -split "=", 2
        Set-Item -Path "Env:$name" -Value $value
    }
}
$env:KIWOOM_MODE
```

이후 샘플코드를 실행하면 환경변수의 자격 증명을 사용합니다.

> `.env`는 비밀 정보를 담으므로 절대 Git에 커밋하지 마세요. 이 프로젝트의 `.gitignore`는 `.env`를 제외하도록 설정되어 있습니다.

---

## 부록 B: 자주 발생하는 오류

### `kiwoomcli` 명령을 찾을 수 없음

- CLI 설치 후 PATH가 반영되도록 **새 터미널**을 엽니다.
- `uv tool install kwcli`가 정상 완료되었는지 확인합니다.

### 자격 증명을 찾을 수 없음 (`CredentialsNotFoundError`)

- CLI 사용: `kiwoomcli setup` 완료 여부를 `kiwoomcli auth status`로 확인합니다.
- `.env` 사용: `KIWOOM_MODE`와 현재 mode에 맞는 `APP_KEY(_MOCK)`/`APP_SECRET(_MOCK)`을 확인합니다.
- CLI 인증을 쓰는 경우 로드된 `.env` 환경변수를 해제하거나 새 터미널을 사용하세요.

### 실행 mode를 찾을 수 없음 (`ModeNotConfiguredError`)

- `kiwoomcli setup`으로 현재 프로필을 설정하거나 `.env`의 `KIWOOM_MODE=real|demo`를 로드합니다.

### 자격 증명 저장소를 쓸 수 없음 (`KeyringUnavailableError`)

- 자격 증명 저장소가 없는 환경입니다. [부록 A](#부록-a-env-대체-경로)의 `.env` 방식을 사용하세요.

### 모듈을 찾을 수 없음 (`ModuleNotFoundError`) — 샘플코드 실행 시

- 프로젝트 폴더에서 `uv sync`를 먼저 실행했는지, 그리고 `uv run python ...`으로 실행했는지 확인합니다.

### API 응답 코드/메시지가 보임

- 응답에 키움 서버의 `return_code` / `return_msg`가 포함될 수 있습니다. 요청 파라미터, 계좌 권한, 운영/모의 환경, 장 운영 시간을 확인하세요.

---

## 부록 C: 보안 주의

- App Key/Secret은 **운영 자금에 직접 영향**을 줄 수 있는 민감 정보입니다.
- 가능하면 자격 증명 저장소를 쓰는 CLI 인증(`kiwoomcli setup`)을 사용하고, `.env`는 꼭 필요한 환경에서만 쓰세요.
- 키를 화면 공유, 캡처, 공용 저장소에 노출하지 마세요.
- Postman Collection/환경 변수에도 실제 키나 토큰을 저장한 채 공유하지 마세요.
- 운영(real)과 모의투자(demo)를 구분해 사용하고, 주문 계열 명령/예제는 대상 환경을 반드시 확인한 뒤 실행하세요.

---

## 실행 순서 요약

1. 키움에서 App Key/Secret 발급 (운영/모의 각각)
2. Python 3.13+ 설치
3. `uv` 설치
4. `uv tool install kwcli`로 CLI 설치
5. `kiwoomcli setup`으로 인증 설정
6. `kiwoomcli auth status`와 국내/미국 조회 명령으로 확인
7. 저장소에서 `uv sync` 후 `uv run python "examples/..."`로 샘플코드 실행
8. 필요하면 `postman/kiwoom-openapi.postman_collection.json` Import
