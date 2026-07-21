# UiPath Autopilot & Coded Agent 실습 가이드

> 경북대학교 실습생을 위한 설치 및 실습 매뉴얼
>
> 이 문서는 Visual Studio Code(VS Code) 설치부터 UiPath Autopilot 확장 설치, `uip` CLI·Skill 설치, 그리고 Python 기반 **Coded Agent** 개발 준비까지의 전 과정을 안내합니다.

---

## 목차

1. [사전 준비 사항](#0-사전-준비-사항)
2. [Visual Studio Code 설치](#1-visual-studio-code-설치)
3. [UiPath Autopilot 확장 설치](#2-uipath-autopilot-확장-설치)
4. [Node.js 및 UiPath CLI(`uip`) 설치](#3-nodejs-및-uipath-cliuip-설치)
5. [Python 개발 도구(UV) 및 Coded Agent 준비](#4-python-개발-도구uv-및-coded-agent-준비)
6. [참고 링크](#참고-링크)

---

## 0. 사전 준비 사항

실습을 시작하기 전에 아래 환경을 확인하세요.

| 항목 | 권장 사양 |
|------|-----------|
| 운영체제 | Windows 10/11 또는 macOS 12 이상 |
| 인터넷 | 다운로드 및 로그인을 위한 인터넷 연결 |
| 계정 | UiPath Cloud(Automation Cloud) 계정 |
| 관리자 권한 | 프로그램 설치가 가능한 계정 |

> 💡 이 가이드는 **Windows**와 **macOS** 두 환경을 모두 다룹니다. 본인 PC 환경에 맞는 섹션을 따라가세요.

---

## 1. Visual Studio Code 설치

VS Code는 UiPath Autopilot 확장과 Coded Agent 개발에 사용할 코드 에디터입니다.

### 1-1. 다운로드

1. 웹 브라우저에서 공식 다운로드 페이지에 접속합니다.
   - 👉 <https://code.visualstudio.com/Download>
2. 본인 OS에 맞는 설치 파일을 내려받습니다.
   - **Windows**: `Windows` 버튼 클릭 → `VSCodeUserSetup-x64-*.exe` 다운로드
   - **macOS**: `Mac` 버튼 클릭 → `.zip` 다운로드 (Apple Silicon / Intel 중 본인 칩에 맞게 선택, 잘 모르면 `Universal` 선택)

> 📷 *이미지 자리*: VS Code 공식 다운로드 페이지 화면
>
> ![VS Code 다운로드 페이지](images/vscode_download.png)

### 1-2. 설치

#### Windows

1. 내려받은 `VSCodeUserSetup-x64-*.exe`를 더블 클릭하여 실행합니다.
2. 사용권 계약에 **동의**한 뒤 `다음`을 클릭합니다.
3. **추가 작업 선택** 화면에서 아래 항목을 체크하면 편리합니다.
   - ☑ "PATH에 추가" (기본 선택됨 — VS Code를 터미널에서 `code` 명령으로 실행 가능)
   - ☑ "Code(으)로 열기" 관련 탐색기 메뉴 항목
4. `설치` → `완료`를 눌러 마칩니다.

> 📷 *이미지 자리*: Windows 설치 마법사의 "추가 작업 선택" 화면
>
> ![VS Code Windows 설치](images/vscode_install_windows.png)

#### macOS

1. 내려받은 `.zip` 파일의 압축을 풉니다. `Visual Studio Code.app`이 생성됩니다.
2. 해당 앱을 **응용 프로그램(Applications)** 폴더로 드래그하여 이동합니다.
3. Launchpad 또는 Finder에서 VS Code를 실행합니다.
   - "인터넷에서 다운로드한 앱" 경고가 뜨면 `열기`를 클릭합니다.
4. (선택) 터미널에서 `code` 명령을 쓰려면, VS Code 실행 후 `Cmd + Shift + P` → `Shell Command: Install 'code' command in PATH`를 실행합니다.

> 📷 *이미지 자리*: macOS 응용 프로그램 폴더로 이동하는 화면
>
> ![VS Code macOS 설치](images/vscode_install_macos.png)

### 1-3. 설치 확인

VS Code를 실행하고 좌측 하단 톱니바퀴 → `정보(About)`에서 버전을 확인하거나, 터미널에서 다음을 실행합니다.

```bash
code --version
```

---

## 2. UiPath Autopilot 확장 설치

UiPath Autopilot은 VS Code 안에서 AI 에이전트와 대화하며 RPA 자동화를 설계·개발할 수 있게 해주는 확장입니다.

### 2-1. 확장(Extensions) 화면 열기

1. VS Code 좌측 **액티비티 바(Activity Bar)** 에서 **확장(Extensions)** 아이콘(네모 블록 모양)을 클릭합니다.
   - 단축키: **Windows** `Ctrl + Shift + X` / **macOS** `Cmd + Shift + X`
2. 상단 검색창에 **`uipath`** 를 입력합니다.

### 2-2. UiPath Autopilot 선택 및 설치

검색 결과 목록 맨 위에 표시되는 **UiPath Autopilot** 을 선택합니다.

- 게시자(Publisher)가 파란색 인증 배지가 붙은 **UiPath** 인지 반드시 확인하세요. (유사 이름의 서드파티 확장과 혼동 주의)
- 설명: *"UiPath Autopilot in VS Code. Chat with an AI agent that designs RPA automations."*
- 확장 상세 화면의 **Install(설치)** 버튼을 클릭합니다.

> 📷 아래 화면과 동일합니다. 빨간 박스로 표시된 것이 (1) 좌측 **확장 아이콘**과 (2) 검색 결과 최상단 **UiPath Autopilot(게시자: UiPath)** 항목입니다.
>
> ![UiPath Autopilot 확장 설치](images/vscode_extension_uipath_autopilot.png)

> ⚠️ 현재 UiPath Autopilot은 **Preview(미리보기)** 단계일 수 있습니다. 확장 목록에서 `UiPath Autopilot`과 게시자 `UiPath`를 반드시 확인한 뒤 설치하세요.

### 2-3. 설치 확인 및 로그인

1. 설치가 끝나면 좌측 액티비티 바에 **UiPath 아이콘**이 추가됩니다.
2. UiPath 패널을 열고 **Sign in / Login** 을 눌러 본인의 UiPath Cloud 계정으로 로그인합니다.
3. 브라우저가 열리면 인증을 완료한 뒤 VS Code로 돌아옵니다.

---

## 3. Node.js 및 UiPath CLI(`uip`) 설치

UiPath CLI(`uip`)는 인증, 도구(tool)·스킬(skill) 설치, 패키징/배포 등을 담당하는 명령줄 도구입니다. 설치를 위해 먼저 **Node.js**가 필요합니다.

### 3-1. Node.js 설치

`npm`은 Node.js에 포함되어 있으므로 Node.js(LTS 버전)를 설치하면 됩니다.

#### Windows

```powershell
winget install OpenJS.NodeJS.LTS
```

> winget이 없다면 <https://nodejs.org/> 에서 **LTS** 설치 파일을 직접 내려받아 설치하세요.

#### macOS

[Homebrew](https://brew.sh/)가 설치되어 있다면:

```bash
brew install node
```

> Homebrew가 없다면 <https://nodejs.org/> 에서 **LTS** `.pkg` 파일을 내려받아 설치하세요.

#### 설치 확인

설치가 끝나면 **새 터미널**을 열고 아래 명령으로 버전을 확인합니다.

```bash
node -v
npm -v
```

버전 숫자가 정상적으로 출력되면 성공입니다.

### 3-2. UiPath CLI(`uip`) 설치

npm을 이용해 전역(global)으로 설치합니다.

```bash
npm -g install @uipath/cli
```

> macOS/Linux에서 권한 오류(`EACCES`)가 발생하면 `sudo npm -g install @uipath/cli` 를 사용하거나, npm 전역 경로를 사용자 홈으로 변경하세요.

#### 설치 및 버전 확인

```bash
uip --version
uip --help
```

`uip` 명령이 인식되고 버전이 출력되면 정상적으로 설치된 것입니다.

### 3-3. UiPath Cloud 로그인

CLI에서 UiPath Cloud에 인증합니다. 브라우저가 열리며 OAuth 로그인을 진행합니다.

```bash
uip login
```

로그인 상태는 아래로 확인합니다.

```bash
uip login status
```

정상 로그인 시 조직 ID와 Base URL 등이 표시됩니다.

### 3-4. 추가 도구(tool) 검색 및 설치

`uip`는 플러그인 형태의 추가 도구를 지원합니다. 사용 가능한 도구 목록을 검색하려면:

```bash
uip tools search
```

검색 결과에서 필요한 도구 이름을 확인한 뒤, npm으로 해당 도구를 설치합니다. (`{tool-name}` 자리에 실제 도구 이름을 넣습니다.)

```bash
npm -g install @uipath/{tool-name}
```

예시:

```bash
# 예: 검색 결과에 나온 도구 이름이 'agent'라면
npm -g install @uipath/agent
```

### 3-5. UiPath Skill 설치

Skill은 AI 코딩 에이전트(예: VS Code의 Autopilot, Claude Code 등)에게 UiPath 자동화·에이전트를 만들고 실행·배포하는 방법을 가르쳐 주는 지식 패키지입니다.

```bash
uip skills install
```

- `uip skills install`은 PC에 설치된 AI 코딩 에이전트를 자동으로 찾아, 각 에이전트 디렉터리에 스킬을 설치합니다.
- 에이전트를 찾지 못하면 어떤 에이전트에 설치할지 물어봅니다.
- 특정 에이전트만 대상으로 하려면 `--agent` 옵션을 사용합니다.

```bash
# 예: Claude 대상으로만 설치
uip skills install --agent claude
```

> 📷 *이미지 자리*: `uip skills install` 실행 후 스킬 설치 완료 터미널 화면
>
> ![uip skills install](images/uip_skills_install.png)

---

## 4. Python 개발 도구(UV) 및 Coded Agent 준비

Coded Agent는 Python으로 작성하는 UiPath 에이전트입니다. 여기서는 빠른 Python 패키지·가상환경 관리 도구인 **UV**를 사용합니다.

### 4-1. UV 설치

#### Windows (PowerShell)

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

#### macOS / Linux

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

> Homebrew를 선호하면(macOS): `brew install uv`

#### 설치 확인

새 터미널을 열고 확인합니다.

```bash
uv --version
```

### 4-2. 프로젝트 폴더 생성 및 가상환경(venv) 구성

1. 실습용 프로젝트 폴더를 만들고 이동합니다.

   ```bash
   mkdir my-coded-agent
   cd my-coded-agent
   ```

2. UV로 Python 가상환경을 생성합니다.

   ```bash
   uv venv
   ```

3. 가상환경을 활성화합니다.

   - **Windows (PowerShell)**
     ```powershell
     .venv\Scripts\activate
     ```
   - **macOS / Linux**
     ```bash
     source .venv/bin/activate
     ```

   > 활성화되면 터미널 프롬프트 앞에 `(.venv)`가 표시됩니다.

### 4-3. `uipath` Python 패키지 설치

가상환경이 활성화된 상태에서 UiPath Python SDK를 설치합니다.

```bash
uv pip install uipath
```

설치 확인:

```bash
uipath --version
```

> 💡 `uipath`(Python SDK/CLI)와 `uip`(Node.js 기반 CLI)는 서로 다른 도구입니다.
> - `uip` : 로그인·스킬 설치·도구 관리 등 플랫폼 CLI
> - `uipath` : Coded Agent(Python) 초기화·실행·패키징·배포용 SDK/CLI

### 4-4. Coded Agent 프로젝트 준비

1. **UiPath Cloud 인증** — Python SDK용 인증을 수행합니다. 브라우저가 열리며 `.env` 파일에 자격 증명이 저장됩니다.

   ```bash
   uipath auth
   ```

2. **프로젝트 초기화** — 프로젝트 폴더에서 초기화하면 `uipath.json`, `entry-points.json` 등 필요한 파일이 생성됩니다.

   ```bash
   uipath init
   ```

   `uipath.json`에는 진입점(entry point)이 아래처럼 정의됩니다.

   ```json
   {
     "functions": {
       "main": "main.py:main"
     }
   }
   ```

3. **에이전트 실행(로컬 디버그)** — 진입점과 입력값(JSON)을 전달해 로컬에서 실행합니다.

   ```bash
   uipath run main '{"param1": "value1"}'
   ```

4. **패키징 및 배포** — 완성된 에이전트를 패키지로 만들고 UiPath Cloud(Orchestrator)에 배포합니다.

   ```bash
   uipath pack
   uipath publish
   ```

   > ⚠️ `uipath pack` 전에 `pyproject.toml`에 `description`과 `authors` 정보가 채워져 있어야 합니다.
   >
   > ```toml
   > description = "My first coded agent"
   > authors = [{ name = "Your Name", email = "your.email@example.com" }]
   > ```

### 4-5. Coded Agent 프로젝트 구성 요약

Coded Agent 프로젝트는 일반적으로 다음 파일들로 구성됩니다.

| 파일 | 설명 |
|------|------|
| `pyproject.toml` | 프로젝트 메타데이터(설명, 작성자, 의존성) |
| `uipath.json` | 진입점(`functions`) 정의 |
| `entry-points.json` | `uipath init`이 생성 — 배포용 진입점 정보 |
| `bindings.json` | `uipath init`이 생성 — 리소스 바인딩 설정 |
| `main.py` | 에이전트 로직이 담긴 Python 코드 |
| `.env` | `uipath auth`가 생성 — 인증 정보(외부 공유 금지) |

> 🔐 `.env` 파일에는 액세스 토큰이 저장됩니다. Git 등에 커밋하지 말고, `.gitignore`에 추가하세요.

---

## 참고 링크

- UiPath Python SDK (Coded Agent): <https://github.com/uipath/uipath-python>
- UiPath Agent Skills: <https://github.com/UiPath/skills>
- UiPath CLI(`uip`) npm 패키지: <https://www.npmjs.com/package/@uipath/cli>
- Coded Agent 퀵스타트 가이드: <https://uipath.github.io/uipath-python/>
- Visual Studio Code 다운로드: <https://code.visualstudio.com/Download>
- Node.js 다운로드: <https://nodejs.org/>
- UV(파이썬 도구): <https://docs.astral.sh/uv/>

---

### 실습 완료 체크리스트

- [ ] VS Code 설치 및 실행 확인 (`code --version`)
- [ ] UiPath Autopilot 확장 설치 및 로그인
- [ ] Node.js 설치 확인 (`node -v`, `npm -v`)
- [ ] UiPath CLI 설치 및 로그인 (`uip --version`, `uip login status`)
- [ ] `uip tools search` 로 도구 확인 및 필요한 도구 설치
- [ ] `uip skills install` 로 스킬 설치
- [ ] UV 설치 확인 (`uv --version`)
- [ ] 가상환경 생성·활성화 및 `uv pip install uipath`
- [ ] `uipath auth` → `uipath init` 으로 Coded Agent 프로젝트 준비
