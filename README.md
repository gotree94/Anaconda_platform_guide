# 최신 Anaconda 플랫폼 입문: 설치부터 간단 활용까지

> 작성 기준일: 2026-12-01 / 근거: Anaconda 공식 문서(anaconda.com/docs)
> 일부 제품(Anaconda MCP, Desktop의 일부 메뉴)은 **베타**이며 화면·명령 옵션이 바뀔 수 있습니다. 실습 전 공식 문서로 한 번 더 확인하세요.

---

## 0. 이 자료의 목표

| 구분 | 내용 |
|---|---|
| 대상 | Python/AI 개발환경을 처음 구성하는 학생, 기존 Anaconda 사용자 중 최신 구성을 파악하려는 분 |
| 목표 | 4가지 Anaconda 제품의 **역할 차이**를 이해하고, 각각을 **설치 → 최소 실습**까지 해본다 |
| 소요 시간 | 약 3~4시간 (실습 4개 × 40~50분) |
| 준비물 | Anaconda 계정(무료 가입), 인터넷, 디스크 여유 10GB 이상 (로컬 LLM 실습 시 +5~10GB) |

---

## 1. 큰 그림: Anaconda가 여러 제품으로 분화되었다

예전에는 "Anaconda = 설치 파일 하나"였지만, 지금은 **역할별로 나뉜 도구 세트**입니다.

| 제품 | 한 줄 정의 | 주 사용자 | 인터페이스 |
|---|---|---|---|
| **Anaconda Distribution / Navigator** | Python, conda, Jupyter, Spyder 등이 묶인 전통적 통합 배포판 | 데이터 분석·ML 입문자 | 설치형 + GUI(Navigator) |
| **Anaconda Desktop** | 환경 관리 + 앱 실행 + **로컬 LLM 다운로드·채팅·API 서버**를 한 앱에 통합 | AI 개발자, 데이터 사이언티스트 | GUI |
| **Anaconda CLI (`ana`)** | 로그인, 도구 설치(pixi 등), **패키지 저장소(채널) 설정**을 담당하는 독립 실행 파일 | 개발자, 조직 관리자 | 명령행 |
| **Anaconda MCP** | AI 코딩 에이전트(Claude Code, Cursor, VS Code 등)가 **실제 conda 환경·패키지 정보를 보고** 의존성을 다루게 연결 | AI 코딩 도구 사용자 | MCP 서버 |

### 1.1 관계도 (개념)

```
          ┌──────────────── Anaconda 계정 (로그인) ────────────────┐
          │                                                        │
   ┌──────▼──────┐     ┌─────────────┐     ┌──────────────┐   ┌─────▼──────┐
   │ Distribution │     │  Desktop    │     │ CLI (ana)    │   │ MCP        │
   │ + Navigator  │     │ (환경+LLM)  │     │ (도구·채널)  │   │ (AI 에이전트│
   │ conda/Python │     │             │     │              │   │  연결)     │
   └──────┬───────┘     └──────┬──────┘     └──────┬───────┘   └─────┬──────┘
          └────────── 모두 conda / pixi 환경 위에서 동작 ───────────┘
```

### 1.2 핵심 포인트 (헷갈리기 쉬운 부분)

1. **`ana`는 conda를 대체하지 않습니다.** 패키지·환경 관리는 여전히 `conda`(또는 `pixi`)가 합니다. `ana`는 로그인, 채널 설정, 도구 설치 같은 "주변 관리"를 맡습니다.
2. **`ana` 설치에는 Python도 conda도 필요 없습니다.** 독립 실행 파일이라 가장 먼저 깔아도 됩니다.
3. **`ana`는 conda를 자동 설치하지 않습니다.** 대신 `ana tool download miniconda`로 설치 파일만 내려받아 줍니다(실행은 사용자가 직접).
4. **Desktop은 "Navigator의 후속 방향"**으로 이해하면 쉽습니다. 환경·패키지·앱 실행 기능에 로컬 LLM 기능이 합쳐졌습니다.
5. **MCP는 "사람이 쓰는 도구"가 아니라 "AI가 쓰는 도구"**입니다. 사람은 한 번 연결만 해주면 됩니다.

### 1.3 상황별 선택 가이드

| 하고 싶은 일 | 추천 시작점 |
|---|---|
| 처음 Python 데이터 분석 환경이 필요 | Distribution + Navigator |
| 환경 관리를 GUI로 하고 싶고, 로컬 LLM도 써보고 싶다 | Desktop |
| 회사/학교 승인 저장소만 쓰도록 설정, 스크립트 자동화 | CLI (`ana`) |
| Claude Code/Cursor가 내 환경을 정확히 알고 패키지를 설치하게 하고 싶다 | MCP |
| 가볍고 빠른 재현 가능한 환경 | CLI로 pixi 설치 |

---

## 2. 실습 1 — Anaconda Distribution + Navigator

### 2.1 설치

1. [anaconda.com](https://www.anaconda.com)에서 Anaconda Distribution 설치 파일을 OS에 맞게 다운로드합니다.
   - Windows: `.exe` / macOS: `.pkg` 또는 `.sh` / Linux: `.sh`
2. 설치 마법사를 따라 진행합니다. (Windows는 기본값 권장. PATH 자동 추가 옵션은 "권장하지 않음"이 기본이므로 **Anaconda Prompt**를 사용하세요.)
3. 설치 확인 (Windows는 Anaconda Prompt, macOS/Linux는 새 터미널):

```bash
conda --version
python --version
```

> **라이선스 주의:** Anaconda 기본 채널(defaults) 이용은 조직 규모에 따라 유료 라이선스가 필요할 수 있습니다. 교육·개인·소규모 사용은 대체로 무료이지만, 기업 업무에 쓰기 전에는 약관을 확인하세요. 로그인 후 사용 가능한 채널은 구독 플랜에 따라 달라집니다.

### 2.2 conda 핵심 개념 3줄

- **환경(environment)**: 프로젝트별로 분리된 Python + 패키지 묶음
- **채널(channel)**: 패키지를 내려받는 저장소
- **`base` 환경**: 기본 환경. 여기에 패키지를 마구 설치하지 말고 **프로젝트마다 새 환경**을 만든다

### 2.3 실습: 환경 만들고 간단한 분석 해보기

```bash
# 1) 환경 생성 (이름: ds-demo, Python 3.12)
conda create -n ds-demo python=3.12 -y

# 2) 활성화
conda activate ds-demo

# 3) 패키지 설치
conda install pandas matplotlib jupyterlab -y

# 4) 설치된 패키지 확인
conda list

# 5) 환경 목록 확인 (* 표시가 현재 환경)
conda env list
```

간단한 Python 실습 (`hello_conda.py`):

```python
import pandas as pd
import matplotlib.pyplot as plt

df = pd.DataFrame({
    "month": ["Jan", "Feb", "Mar", "Apr"],
    "sales": [120, 150, 90, 200],
})
print(df)
print("평균 매출:", df["sales"].mean())

df.plot(x="month", y="sales", kind="bar", legend=False, title="Monthly Sales")
plt.tight_layout()
plt.savefig("sales.png")
print("sales.png 저장 완료")
```

```bash
python hello_conda.py
```

### 2.4 환경 재현하기 (중요)

```bash
# 현재 환경을 파일로 저장
conda env export --from-history > environment.yml

# 다른 PC에서 같은 환경 만들기
conda env create -f environment.yml

# 환경 삭제
conda deactivate
conda env remove -n ds-demo
```

### 2.5 Navigator로 같은 일을 GUI로

1. 시작 메뉴(또는 터미널)에서 Navigator 실행: `anaconda-navigator`
2. 왼쪽 **Environments** → **Create** → 이름 `ds-demo`, Python 버전 선택
3. 패키지 목록에서 `pandas`를 검색해 체크 → **Apply**
4. **Home** 탭에서 해당 환경을 선택하고 **JupyterLab** 또는 **Spyder**의 Launch 클릭

> 📝 **이해 점검:** 같은 작업을 CLI와 GUI로 해봤을 때 무엇이 다른가? (재현성, 속도, 자동화 가능 여부)

---

## 3. 실습 2 — Anaconda CLI (`ana`)

### 3.1 설치

`ana`는 독립 실행 파일이며 **Python/conda 없이** 설치됩니다. (macOS는 Apple Silicon, Linux는 x86_64/aarch64, Windows는 x86_64 지원)

**Windows (PowerShell 5.1 이상):**

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://anaconda.sh/install.ps1 | iex"
```

**macOS / Linux:**

```bash
curl -fsSL https://anaconda.sh/install.sh | bash
```

설치 후 **새 터미널**을 열어 확인합니다.

```bash
ana --help
```

설치 스크립트는 `ana bootstrap`을 자동 실행해 `ana org`, `ana mcp` 명령에 필요한 보조 도구를 설치합니다. 건너뛰었다면 수동으로 실행합니다.

```bash
ana bootstrap
```

### 3.2 로그인

```bash
ana login
```

브라우저가 열리면 Anaconda 계정으로 로그인합니다. (자동화/CI 환경의 API 키 로그인은 공식 문서의 Authentication 항목 참고)

### 3.3 도구 관리: `ana tool`

```bash
# 관리 가능한 도구와 내려받을 수 있는 설치 파일 목록
ana tool list

# pixi 설치
ana tool install pixi

# (필요 시) 제거
ana tool uninstall pixi
```

### 3.4 conda가 아직 없다면: Miniconda 설치 파일 받기

```bash
ana tool download miniconda
```

- `ana`는 **설치 파일만 내려받고 실행하지 않습니다.** 터미널에 출력되는 설치 명령을 직접 실행하거나(Windows는 `.exe` 더블클릭) 진행하세요.
- 지원 대상은 `miniconda`뿐입니다. (`ana tool install miniconda`는 동작하지 않음)

### 3.5 패키지 소스(채널) 설정: `ana feature`

`main-x`는 기본 `main` 채널에 **13,000개 이상의 Anaconda 큐레이션 패키지**를 더한 인증 채널입니다. 로그인 후 구독 플랜에 맞는 채널 주소를 자동으로 설정해 줍니다.

```bash
# 사용 가능한 feature 확인
ana feature list

# conda에 main-x 적용 (표시되는 conda config 명령을 검토 후 확인)
ana feature enable main-x

# pixi에 적용하려면
ana feature enable main-x --pixi

# 결과 설정 확인
conda config --show default_channels
```

> `--conda`와 `--pixi`는 동시에 쓸 수 없으므로 **각각 따로** 실행합니다. 채널 활성화는 구독이나 라이선스 조건을 바꾸지 않습니다. 명령이 보여주는 이용약관 안내를 꼭 읽어보세요.

### 3.6 업데이트

```bash
ana self update
```

새 버전이 나오면 CLI가 알려주지만 **자동 업그레이드하지 않습니다.** 원하는 시점에 직접 실행합니다.

### 3.7 보너스: pixi 맛보기

`pixi`는 conda 및 PyPI 패키지를 쓰는 빠른 패키지 매니저로, **프로젝트 폴더 단위**로 환경이 관리됩니다.

```bash
pixi init pixi-demo
cd pixi-demo
pixi add python=3.12 pandas
pixi run python -c "import pandas as pd; print(pd.__version__)"
```

생성된 `pixi.toml`(의존성 선언)과 `pixi.lock`(정확한 버전 고정)을 열어서 conda 방식(`environment.yml`)과 비교해 봅니다.

| 비교 | conda | pixi |
|---|---|---|
| 환경 위치 | 중앙(`envs/`)에 이름으로 관리 | 프로젝트 폴더 안 |
| 재현성 파일 | `environment.yml` | `pixi.toml` + `pixi.lock` |
| 활성화 | `conda activate` | `pixi run` / `pixi shell` |

> 📝 **이해 점검:** `ana`가 conda/pixi를 "대체"하지 않고 "연결"한다는 말의 의미를 `ana feature enable main-x`의 동작으로 설명해 보세요.

---

## 4. 실습 3 — Anaconda Desktop

Desktop은 **환경 관리 + 앱 카탈로그 + 로컬 AI 모델**을 한 앱에서 다룹니다.

### 4.1 주요 기능 요약

| 영역 | 기능 |
|---|---|
| 개발환경 | 원하는 Python 버전으로 conda 환경 생성, 패키지를 GUI로 설치/업데이트/삭제, 채널 설정 |
| 앱 카탈로그 | JupyterLab, Spyder, Jupyter Notebook 등을 환경 자동 구성과 함께 설치·실행 |
| 로컬 모델 | Anaconda 큐레이션 모델 카탈로그(벤치마크, 양자화 옵션 비교), 다운로드, 채팅 UI |
| API 서버 | 내장 llama.cpp 기반 로컬 추론 REST API (인증·모니터링 포함) |
| 조직 관리 | Anaconda Platform으로 조직원이 쓸 수 있는 모델 제어 (엔터프라이즈) |

### 4.2 설치

1. anaconda.com의 다운로드 페이지에서 **Anaconda Desktop**을 OS에 맞게 받아 설치합니다.
2. 실행 후 Anaconda 계정으로 로그인합니다.
3. 첫 실행 시 안내되는 초기 설정(환경 저장 위치 등)을 확인합니다.

> 메뉴 이름과 위치는 버전별로 다를 수 있습니다. 아래 단계는 "개념 + 일반적인 흐름"으로 이해하고, 실제 화면과 다르면 공식 문서(Anaconda Desktop 항목)를 따르세요.

### 4.3 실습 A: 환경 만들고 Jupyter 실행

1. **Environments** 메뉴 → 새 환경 생성(이름 `desktop-demo`, Python 3.12)
2. 패키지 검색에서 `numpy`, `pandas`를 추가하고 의존성 변경 내용을 확인한 뒤 적용
3. **앱 카탈로그**에서 JupyterLab을 선택해 해당 환경으로 실행
4. 노트북에서 다음 셀을 실행:

```python
import numpy as np
x = np.linspace(0, 2*np.pi, 5)
print(np.sin(x).round(3))
```

### 4.4 실습 B: 로컬 LLM 내려받아 대화하기

1. **Models** 메뉴에서 모델 카탈로그를 둘러봅니다.
2. 비교 차트에서 **파일 크기, 메모리 요구량, 벤치마크**를 보고, 내 PC 사양(RAM/VRAM)에 맞는 작은 모델(예: 1~4B급)과 **양자화 옵션**(예: 4bit)을 선택해 다운로드합니다.
3. 다운로드가 끝나면 채팅 화면에서 모델을 로드하고 질문합니다.
   - 예: `conda 환경과 가상환경(venv)의 차이를 두 문장으로 설명해줘`
4. 파라미터(temperature, 최대 토큰 등)를 바꿔 가며 응답이 어떻게 달라지는지 비교합니다.

> **모델 선택 기준:** (모델 크기 × 양자화 비트)가 내 메모리에 들어가야 합니다. 처음에는 **작은 모델로 흐름을 익히고**, 이후 큰 모델로 올립니다.

### 4.5 실습 C: 로컬 API 서버로 코드에서 호출하기

1. Desktop에서 다운로드한 모델의 **API Server**를 시작합니다.
2. 화면에 표시되는 **주소(포트)와 인증 정보**를 확인합니다.
3. 아래처럼 호출합니다. (llama.cpp 서버 계열은 보통 OpenAI 호환 엔드포인트를 제공하지만, **정확한 경로·포트·키는 Desktop 화면/문서 기준**으로 바꾸세요.)

```python
# pip install openai  (또는 conda install openai)
from openai import OpenAI

client = OpenAI(
    base_url="http://localhost:<포트>/v1",   # Desktop에 표시된 주소로 교체
    api_key="<Desktop에 표시된 키 또는 임의 문자열>",
)

resp = client.chat.completions.create(
    model="<로드한 모델 이름>",
    messages=[{"role": "user", "content": "안녕! 한 줄로 자기소개 해줘."}],
)
print(resp.choices[0].message.content)
```

> 📝 **이해 점검:** 클라우드 LLM API와 비교해 로컬 API 서버의 장점(데이터가 외부로 나가지 않음)과 한계(PC 사양 의존)를 정리해 보세요.

---

## 5. 실습 4 — Anaconda MCP

### 5.1 MCP란?

**Model Context Protocol(MCP)**은 AI 도구가 외부 시스템의 정보·기능을 표준 방식으로 쓰게 해주는 규격입니다. Anaconda MCP를 연결하면 AI 코딩 에이전트가 "추측"이 아니라 **실제 conda 환경, 설치된 패키지, 채널 설정**을 확인한 뒤 의존성을 처리할 수 있습니다.

> 문제 상황 예: 에이전트가 `pip install`을 base 환경에 해버림 / 존재하지 않는 패키지 버전을 제안함 / 채널 정책을 모르고 충돌을 일으킴 → MCP 연결로 완화

현재 문서상 지원 어시스턴트: Claude Desktop, Claude Code, Cursor, VS Code, Opencode, Windsurf (Codex 등 일부는 `ana mcp` 방식에서 지원)

### 5.2 연결 방법은 두 가지 경로가 있다

Anaconda 문서에는 MCP 연결 방법이 **여러 갈래**로 나와 있습니다. 둘 다 베타/신규 기능이므로 **자기 환경에서 동작하는 쪽**을 쓰세요.

| 방법 | 명령 | 특징 |
|---|---|---|
| ① `ana mcp` (CLI) | `ana mcp setup` | 원격 Anaconda 서비스에 연결, "Anaconda Intelligence" 스킬을 어시스턴트에 설치 |
| ② `anaconda mcp` (로컬 패키지) | `anaconda mcp setup` | `anaconda-mcp` 패키지가 로컬 conda 환경·패키지·채널 정보를 노출. 베타 약관 동의 필요 |
| ③ Desktop 메뉴 | Desktop의 **MCP(BETA)** 메뉴에서 어시스턴트 토글 | `anaconda-mcp`라는 전용 환경을 자동 생성하고 어시스턴트를 자동 설정 |

### 5.3 실습 (CLI 방법)

**1) 로그인**

```bash
ana login
```

**2) 어시스턴트 연결**

```bash
# 대화형으로 어시스턴트 선택
ana mcp setup

# 또는 지정해서 연결 (예: Claude Code)
ana mcp setup --client claude-code
```

로컬 패키지 방식을 쓸 경우:

```bash
anaconda mcp setup                          # 대화형 마법사
anaconda mcp setup --client claude-code     # 특정 어시스턴트
anaconda mcp setup --client cursor --scope project   # 프로젝트 단위로만 적용
```

**3) 어시스턴트 재시작** 후 MCP 연결 상태를 확인합니다. (Claude Code라면 `/mcp` 또는 `claude mcp list`)

**4) 프롬프트 예시** — 라우팅을 분명히 하려면 "conda에서" 같은 말을 넣어 줍니다.

```
conda에서 현재 만들어진 환경 목록을 보여줘.
```

```
ds-demo 환경에 설치된 pandas 버전을 확인하고,
matplotlib이 없으면 conda로 설치하는 계획을 먼저 보여줘.
```

```
이 프로젝트에 필요한 패키지를 requirements 기준으로 분석해서,
새 conda 환경 'proj-x' 생성 명령과 의존성 충돌 가능성을 알려줘.
```

> 💡 **좋은 습관:** 에이전트가 환경을 바꾸는 명령을 실행하기 전에 **계획을 먼저 보여달라**고 요청하고, 승인 후 실행하게 하세요.

### 5.4 연결 해제

```bash
ana mcp remove --client claude-code
```

연결을 제거해도 **`ana` 로그인과 API 키는 유지**됩니다. 키 접근 자체를 끊으려면 API 키 관리 화면에서 키를 폐기하세요.

### 5.5 보너스: Anaconda 문서 MCP

Anaconda 공식 문서를 AI가 실시간으로 검색하게 하려면 문서용 MCP 서버를 별도로 추가할 수 있습니다. (Claude Code 예)

```bash
claude mcp add --transport http "Anaconda Docs" https://www.anaconda.com/docs/mcp
claude mcp list
```

> 📝 **이해 점검:** MCP 연결 전/후에 같은 질문("내 환경에 설치된 numpy 버전은?")을 AI에게 해보고 답의 정확성을 비교해 보세요.

---

## 6. 종합 미니 프로젝트 (60분)

**주제: "로컬 AI로 CSV 요약 도우미" 만들기**

| 단계 | 사용 도구 | 할 일 |
|---|---|---|
| 1 | `ana` | 로그인, `ana feature enable main-x`로 채널 설정 |
| 2 | conda | `conda create -n csv-helper python=3.12 pandas openai` |
| 3 | Desktop | 작은 로컬 모델 다운로드 후 API 서버 시작 |
| 4 | MCP + AI 코딩 도구 | "conda에서 csv-helper 환경을 확인하고, CSV를 읽어 통계를 뽑은 뒤 로컬 API로 요약하는 스크립트를 작성해줘" 요청 |
| 5 | 검증 | 생성된 코드 실행, `conda env export --from-history > environment.yml`로 재현 파일 저장 |

완성 기준: 다른 PC에서 `environment.yml`만으로 환경이 재현되고 스크립트가 동작한다.

---

## 7. 정리 표

| 항목 | Distribution/Navigator | Desktop | CLI (`ana`) | MCP |
|---|---|---|---|---|
| 한 줄 역할 | 전통적 통합 배포판 | 환경 + 로컬 LLM GUI | 로그인·도구·채널 관리 | AI 에이전트 ↔ conda 연결 |
| conda 필요 | 포함 | 앱이 관리 | **불필요** (별도 설치) | 환경 대상 |
| 대표 명령/동작 | `conda create`, Navigator | 환경 생성, 모델 다운로드 | `ana login`, `ana feature enable main-x` | `ana mcp setup` |
| 상태 | 안정 | 신규 방향 | GA | **베타** |
| 대표 용도 | 분석 입문 | 환경 + 로컬 AI | 저장소 정책·자동화 | AI 코딩 보조 |

---

## 8. 자주 겪는 문제

| 증상 | 확인할 것 |
|---|---|
| `conda: command not found` | 새 터미널을 열었는가? Windows는 **Anaconda Prompt** 사용. `ana`는 conda를 설치하지 않음 |
| `ana: command not found` | 설치 후 **새 터미널**을 열었는가? 설치 위치(Windows는 `%USERPROFILE%\.local\bin`)가 PATH에 있는가? |
| `ana tool install miniconda` 실패 | 지원 안 함. `ana tool download miniconda` 사용 |
| `ana feature enable` 실패 | `ana login` 먼저. conda 또는 pixi가 설치되어 있어야 함. `--conda`/`--pixi` 동시 사용 불가 |
| conda 빌드의 `ana`에서 일부 명령 없음 | conda로 설치한 `ana`는 `tool install`, `platform`, `channel` 등이 제외됨. 그 경우 conda로 관리 |
| MCP 연결 후 에이전트가 모름 | 어시스턴트 **재시작**했는가? 프롬프트에 "conda에서" 명시 |
| 로컬 LLM이 너무 느림/실패 | 모델 크기·양자화가 RAM/VRAM에 맞는가? 더 작은 모델로 교체 |
| `base`가 지저분해짐 | 항상 프로젝트별 환경을 만들어 사용 |

---

## 9. 참고 자료

- Anaconda 공식 문서: https://www.anaconda.com/docs
- Anaconda CLI 시작하기 / 도구 / feature / mcp 레퍼런스: 공식 문서의 `cli-reference` 항목
- Anaconda Desktop 문서: 공식 문서의 `anaconda-desktop` 항목
- Anaconda 문서 MCP: https://www.anaconda.com/docs/mcp

---

### 부록 A. 명령어 치트시트

```bash
# conda
conda create -n NAME python=3.12 -y
conda activate NAME
conda install PKG
conda list
conda env list
conda env export --from-history > environment.yml
conda env create -f environment.yml
conda env remove -n NAME

# ana
ana login
ana tool list
ana tool install pixi
ana tool download miniconda
ana feature enable main-x          # conda용
ana feature enable main-x --pixi   # pixi용
ana self update
ana mcp setup [--client claude-code]
ana mcp remove --client claude-code

# pixi
pixi init NAME && cd NAME
pixi add python=3.12 pandas
pixi run python script.py
```

### 부록 B. 강의 진행 팁

- 1교시에 **1장 관계도**를 칠판에 그리고, 이후 실습마다 "지금 이 도구는 그림의 어디인가?"를 되묻는다.
- 실습 순서는 **Distribution → CLI → Desktop → MCP** 권장. 앞 단계에서 만든 환경을 뒤 단계에서 재사용하면 연결성이 보인다.
- MCP·Desktop 일부 기능은 베타이므로 **강의 전날 사전 테스트**를 하고, 메뉴가 다르면 스크린샷을 교체한다.
- 수강생 PC 사양 편차가 크면 Desktop 로컬 LLM 실습은 **시연 위주**로 진행하거나 작은 모델로 통일한다.
