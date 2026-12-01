# Anaconda 플랫폼 5일 교육 과정 (1일 7시간 / 실습 별도)

> 기준 자료: `C:\Users\user\Desktop\Anaconda_platform_guide\README.md`  
> 원문 기준일: 2026-12-01 / 근거: Anaconda 공식 문서(anaconda.com/docs)  
> 문서 성격: **강의용 7시간 커리큘럼** + **별도 실습 가이드(시간 외)**

---

## 0. 이 문서의 사용 규칙

### 0.1 시간 원칙 (매우 중요)

| 구분 | 7시간에 포함? | 설명 |
|---|---|---|
| 강의 설명, 라이브 시연, 비교 토론, 확인 퀴즈, 질의응답 | **포함** | 아래 일일 시간표의 7개 블록(각 60분 = 420분) |
| 블록 사이 휴식, 이동, 수강생 PC 세팅 | **미포함** | 별도 운영 시간으로 처리 |
| 각 날 끝의 `별도 실습` 섹션 | **미포함** | 실습 전용 시간. 강의 7시간과 합산하지 않음 |
| 통합 프로젝트 제작/발표 준비 | **미포함** | Day 5 별도 실습 트랙에서 처리 |

> 하루 구성: `7블록 × 60분 = 420분(7시간)`.  
> 각 블록은 `50분 설명·시연 + 10분 체크포인트/질의`로 운영합니다.  
> **실습은 절대 7시간 표에 넣지 않습니다.** 대신 매일 마지막에 `별도 실습(시간 외)`을 배치했습니다.

### 0.2 전체 로드맵

| 일자 | 주제 | 핵심 질문 | 강의 산출물 | 별도 실습(시간 외) |
|---|---|---|---|---|
| Day 1 | 지형도 + Distribution/Navigator + conda 기본기 | Anaconda는 왜 여러 제품이 되었나? | 제품 관계도, conda 명령 흐름도, 재현 파일 비교 | Lab 1-A/B/C |
| Day 2 | CLI(`ana`) + 채널 + pixi | GUI 밖에서 무슨 일을 자동화하지? | `ana` 역할 경계표, 채널 설정 흐름, conda↔pixi 비교 | Lab 2-A/B/C |
| Day 3 | Anaconda Desktop + 로컬 LLM + API | 환경 GUI에 로컬 AI가 더해지면? | 화면 지도, 모델 선택 기준표, API 호출 템플릿 | Lab 3-A/B/C |
| Day 4 | Anaconda MCP + AI 코딩 에이전트 | 에이전트가 내 환경을 어떻게 ‘알게’ 하나? | 3가지 연결 경로표, 안전 변경 워크플로, 프롬프트 라이브러리 | Lab 4-A/B/C |
| Day 5 | 통합 프로젝트 + 운영 + 평가 | 4가지를 하나의 재현 가능한 산출물로 묶으려면? | 아키텍처, 스크립트, 재현 파일, 루브릭 | Lab 5-A/B/C |

### 0.3 공통 준비물 (강의 전 확인)

- Anaconda 계정(무료 가입), 인터넷, 디스크 여유 10GB 이상
- 로컬 LLM 실습 참여 시 추가 5~10GB (작은 모델 1~4B 권장)
- Windows는 **Anaconda Prompt** 사용 권장(PATH 자동 추가는 기본 비권장)
- 베타 기능(Anaconda MCP, Desktop 일부 메뉴)은 **강의 전날 공식 문서로 재확인**
- 조직/기업 환경에서는 기본 채널(`defaults`) 이용 약관 확인

---

# Day 1 — Anaconda 지형도 + Distribution/Navigator로 conda 기본기

## 1.1 학습 목표

1. 네 가지 Anaconda 제품의 역할을 한 문장씩 설명할 수 있다.
2. `환경 / 채널 / base` 개념을 실제 conda 명령과 매핑할 수 있다.
3. 환경 생성 → 패키지 설치 → 재현 파일 저장 → 환경 삭제 흐름을 설명할 수 있다.
4. CLI와 Navigator(GUI)의 같은 작업을 비교하고 재현성 차이를 말할 수 있다.
5. 라이선스·채널 관련 주의사항을 교육/개인/조직 상황에서 판단할 수 있다.

## 1.2 Day 1 교육 시간표 (총 420분)

| 블록 | 교육 시간 | 누적 | 주제 | 체크포인트 |
|---|---:|---:|---|---|
| 1 | 60분 | 60분 | 오리엔테이션 + 제품 지형도 | 4제품 역할 한 문장 말하기 |
| 2 | 60분 | 120분 | conda 핵심 개념 3축 | 환경/채널/base 매핑 퀴즈 |
| 3 | 60분 | 180분 | 환경 생성~분석 라이브 시연 | 명령 순서대로 따라 말하기 |
| 4 | 60분 | 240분 | 재현 파일과 base 위생 | `--from-history` 차이 설명 |
| 5 | 60분 | 300분 | Navigator GUI 대응 관계 | CLI↔GUI 매핑표 완성 |
| 6 | 60분 | 360분 | 채널·라이선스·자주 하는 실수 | 증상→원인 매칭 |
| 7 | 60분 | 420분 | 정리 퀴즈 + Day 2 예고 | 5문항 통과 |

> 휴식과 `별도 실습`은 위 420분에 포함하지 않습니다.

## 1.3 블록별 강의 노트

### 블록 1. 오리엔테이션 + 제품 지형도 (60분)

**핵심 메시지:** 예전에는 `Anaconda = 설치 파일 하나`였지만, 지금은 **역할별 도구 세트**입니다.

| 제품 | 한 줄 정의 | 주 사용자 | 인터페이스 |
|---|---|---|---|
| Anaconda Distribution / Navigator | Python, conda, Jupyter, Spyder가 묶인 전통적 통합 배포판 | 데이터 분석·ML 입문자 | 설치형 + GUI(Navigator) |
| Anaconda Desktop | 환경 관리 + 앱 실행 + 로컬 LLM 다운로드·채팅·API 서버 통합 | AI 개발자, 데이터 사이언티스트 | GUI |
| Anaconda CLI (`ana`) | 로그인, 도구 설치(pixi 등), 패키지 저장소(채널) 설정 담당 | 개발자, 조직 관리자 | 명령행 |
| Anaconda MCP | AI 코딩 에이전트가 실제 conda 환경·패키지·채널 정보를 보게 연결 | AI 코딩 도구 사용자 | MCP 서버 |

개념 관계도(칠판에 그릴 것):

```text
          ┌──────────────── Anaconda 계정(로그인) ────────────────┐
          │                                                      │
   ┌──────▼──────┐   ┌─────────────┐   ┌──────────────┐   ┌──────▼─────┐
   │ Distribution│   │  Desktop    │   │ CLI (ana)    │   │ MCP        │
   │ + Navigator │   │ (환경+LLM)  │   │ (도구·채널)  │   │ (에이전트) │
   └──────┬──────┘   └──────┬──────┘   └──────┬───────┘   └──────┬─────┘
          └────────── 모두 conda / pixi 환경 위에서 동작 ────────┘
```

**헷갈리기 쉬운 5가지 (그대로 읽어줄 것):**

1. `ana`는 conda를 대체하지 않습니다. 패키지·환경 관리는 여전히 `conda`(또는 `pixi`)가 합니다.
2. `ana` 설치에는 Python도 conda도 필요 없습니다. 독립 실행 파일이라 가장 먼저 깔아도 됩니다.
3. `ana`는 conda를 자동 설치하지 않습니다. `ana tool download miniconda`로 **설치 파일만** 받습니다.
4. Desktop은 **Navigator의 후속 방향**으로 이해하면 쉽습니다. 환경·패키지·앱 실행에 로컬 LLM이 합쳐졌습니다.
5. MCP는 **사람이 쓰는 도구가 아니라 AI가 쓰는 도구**입니다. 사람은 연결만 한 번 해줍니다.

상황별 선택 가이드:

| 하고 싶은 일 | 추천 시작점 |
|---|---|
| 처음 Python 데이터 분석 환경 | Distribution + Navigator |
| 환경을 GUI로, 로컬 LLM도 체험 | Desktop |
| 승인 저장소 설정, 스크립트 자동화 | CLI(`ana`) |
| Claude Code/Cursor가 내 환경을 정확히 알게 | MCP |
| 가볍고 빠른 재현 환경 | CLI로 pixi 설치 |

> [강의 팁] 이후 모든 블록 시작마다 "지금 이 도구는 그림의 어디에 있나?"를 되묻습니다.

### 블록 2. conda 핵심 개념 3축 (60분)

**3줄 정의를 확장합니다.**

- **환경(environment):** 프로젝트별로 분리된 Python + 패키지 묶음. `base`와 프로젝트 환경을 섞지 않습니다.
- **채널(channel):** 패키지를 내려받는 저장소. 채널 순서/우선순위가 버전 선택에 영향을 줍니다.
- **`base` 환경:** conda 자신이 들어 있는 기본 환경. 여기에 프로젝트 패키지를 마구 설치하지 않습니다.

명령 흐름도:

```text
conda create -n NAME python=3.12
        ↓
conda activate NAME
        ↓
conda install PKG  /  conda list
        ↓
conda env export --from-history > environment.yml
        ↓
conda env create -f environment.yml   (다른 PC)
        ↓
conda deactivate → conda env remove -n NAME
```

강의용 보충 표:

| 명령 | 의미 | 실무 팁 |
|---|---|---|
| `conda --version` | conda 버전 확인 | 설치 직후 첫 확인 |
| `conda info` | 환경 경로·채널·플랫폼 요약 | 문제 보고할 때 캡처 |
| `conda create -n NAME python=3.12 -y` | 환경 생성 | `-y`는 확인 프롬프트 자동 승인 |
| `conda env list` | 환경 목록 | `*`가 현재 활성 환경 |
| `conda list` | 현재 환경 패키지 | 설치 검증 |
| `conda search PKG` | 설치 가능 버전 탐색 | 버전 충돌 사전 확인 |

> [보충] 패키지 설치 순서 원칙: **conda로 먼저 설치하고, 필요할 때만 활성 환경에서 pip를 보조로 사용**합니다. base에서 pip를 돌리면 오염이 빨라집니다.

### 블록 3. 환경 생성~분석 라이브 시연 (60분)

강사 시연 명령(그대로 입력하며 설명):

```bash
conda create -n ds-demo python=3.12 -y
conda activate ds-demo
conda install pandas matplotlib jupyterlab -y
conda list
conda env list
```

예상 화면 포인트:

- `conda env list`에서 `ds-demo` 옆에 `*` 표시
- `conda list`에서 `pandas`, `matplotlib`, `jupyterlab`, `python 3.12.x` 확인

시연용 Python 파일 `hello_conda.py`:

```python
import pandas as pd
import matplotlib.pyplot as plt

df = pd.DataFrame({
    'month': ['Jan', 'Feb', 'Mar', 'Apr'],
    'sales': [120, 150, 90, 200],
})
print(df)
print('평균 매출:', df['sales'].mean())

df.plot(x='month', y='sales', kind='bar', legend=False, title='Monthly Sales')
plt.tight_layout()
plt.savefig('sales.png')
print('sales.png 저장 완료')
```

실행:

```bash
python hello_conda.py
```

설명 포인트: 같은 코드도 **어느 환경에서 실행하느냐**에 따라 사용되는 pandas 버전이 달라집니다. 그래서 환경 이름을 항상 함께 기록합니다.

### 블록 4. 재현 파일과 base 위생 (60분)

```bash
conda env export --from-history > environment.yml
conda env create -f environment.yml
conda deactivate
conda env remove -n ds-demo
```

`--from-history`를 쓰는 이유:

| 방식 | 포함 내용 | 장점 | 단점 |
|---|---|---|---|
| `conda env export` | 빌드 문자열·의존성까지 전부 | 현재 상태 완전 보존 | OS/빌드 차이로 이관 실패 가능 |
| `conda env export --from-history` | 사용자가 요청한 패키지 위주 | 이관·문서화에 적합 | 암묵적 의존성은 재해석됨 |

생성 예시(`environment.yml`):

```yaml
name: ds-demo
channels:
  - defaults
dependencies:
  - python=3.12
  - pandas
  - matplotlib
  - jupyterlab
```

strict 재현이 필요하면 버전을 고정합니다(예: `pandas=2.2.*`). 교육에서는 `--from-history` 원본과 버전 고정본을 나란히 보여줍니다.

> base 위생 체크: `conda list -n base` 결과에 분석 패키지가 늘어나면 잘못된 설치 습관입니다. 프로젝트마다 새 환경을 만듭니다.

### 블록 5. Navigator GUI 대응 관계 (60분)

GUI 절차:

1. 시작 메뉴 또는 `anaconda-navigator`로 실행
2. 왼쪽 **Environments** → **Create** → 이름 `ds-demo`, Python 버전 선택
3. 패키지 검색에서 `pandas` 체크 → **Apply**
4. **Home**에서 해당 환경 선택 → JupyterLab 또는 Spyder의 **Launch**

CLI↔GUI 매핑표:

| CLI | Navigator | 차이 |
|---|---|---|
| `conda create -n ...` | Environments → Create | GUI는 클릭, CLI는 스크립트화 가능 |
| `conda install ...` | 패키지 검색 후 Apply | GUI가 의존성 변경을 시각적으로 보여줌 |
| `conda activate ...` | Home에서 환경 선택 후 Launch | CLI는 셸 상태 변경, GUI는 앱 실행 컨텍스트 |
| `conda env export` | 권장하지 않음 | 재현 파일은 CLI로 생성하는 편이 안전 |

비교 관점:

| 항목 | CLI | GUI(Navigator) |
|---|---|---|
| 재현성 | 높음(명령·yml 기록) | 중간(클릭 이력은 남지 않음) |
| 속도 | 빠름 | 상대적으로 느림 |
| 자동화 | 가능 | 불가 |
| 학습 곡선 | 명령 암기 필요 | 직관적 |

### 블록 6. 채널·라이선스·자주 하는 실수 (60분)

확인 명령:

```bash
conda config --show channels
conda config --show default_channels
```

라이선스 주의(원문 그대로 강조):

- 기본 채널(`defaults`) 이용은 조직 규모에 따라 **유료 라이선스**가 필요할 수 있습니다.
- 교육·개인·소규모 사용은 대체로 무료지만, 기업 업무에 쓰기 전 약관을 확인합니다.
- 로그인 후 사용 가능한 채널은 구독 플랜에 따라 달라집니다. `main-x`는 Day 2에서 다룹니다.

증상 → 원인 표:

| 증상 | 확인할 것 |
|---|---|
| `conda: command not found` | 새 터미널을 열었는가? Windows는 Anaconda Prompt 사용. `ana`는 conda를 설치하지 않음 |
| `base`가 지저분해짐 | 프로젝트별 환경을 만들지 않았는가 |
| 패키지 버전이 예상과 다름 | 채널 순서/우선순위 확인 |
| export 파일이 이관 실패 | `--from-history` 없이 빌드 문자열까지 저장했는가 |

### 블록 7. 정리 퀴즈 + Day 2 예고 (60분)

1. `ana`는 conda를 대체한다. → **X** (주변 관리만 담당)
2. `base`에 프로젝트 패키지를 설치하는 것이 권장된다. → **X**
3. `conda env export --from-history`의 목적은? → 요청한 패키지 위주 재현 파일 생성
4. Windows에서 conda 명령이 안 보일 때? → Anaconda Prompt 사용 / 새 터미널
5. Navigator에서 만든 환경을 CLI에서 보려면? → `conda env list`

**Day 2 예고:** GUI만으로는 채널 정책, 도구 설치, 반복 자동화가 불편합니다. 그래서 `ana`가 필요합니다.

## 1.4 별도 실습 (7시간 외)

### Lab 1-A. 환경 생성 + 분석 스크립트 (예상 50분, 시간 외)

- 목표: `ds-demo` 환경을 만들고 `sales.png`까지 생성
- 절차: 블록 3 명령 → `hello_conda.py` 작성 → 실행 → `conda list` 캡처
- 검증: `sales.png` 파일 존재, 평균 매출 `140.0` 출력
- 제출물: 명령 로그 + `sales.png` + `conda list` 일부

### Lab 1-B. 재현 파일 왕복 (예상 40분, 시간 외)

- 목표: `environment.yml` 저장 → 환경 삭제 → 같은 이름으로 재생성
- 절차: `conda env export --from-history > environment.yml` → `conda env remove -n ds-demo` → `conda env create -f environment.yml`
- 검증: 재생성 후 `python hello_conda.py` 재실행 성공
- 힌트: 이름이 겹치면 `conda env remove`부터 먼저 실행

### Lab 1-C. Navigator 대조 (예상 40분, 시간 외)

- 목표: 같은 환경을 GUI로 만들고 CLI 목록에서 확인
- 절차: Navigator에서 `navi-demo` 생성 → pandas 설치 → `conda env list`에서 확인
- 제출물: GUI 캡처 1장 + `conda env list` 캡처 1장

---

# Day 2 — Anaconda CLI(`ana`): 로그인·도구·채널·pixi

## 2.1 학습 목표

1. `ana`가 conda/pixi를 대체하지 않고 **연결·관리**한다는 의미를 설명할 수 있다.
2. `ana` 설치 → bootstrap → login 흐름을 OS별로 구분할 수 있다.
3. `ana tool install pixi`와 `ana tool download miniconda`의 차이를 설명할 수 있다.
4. `ana feature enable main-x`의 `--conda` / `--pixi` 사용 규칙을 적용할 수 있다.
5. conda 방식(`environment.yml`)과 pixi 방식(`pixi.toml` + `pixi.lock`)을 비교할 수 있다.

## 2.2 Day 2 교육 시간표 (총 420분)

| 블록 | 교육 시간 | 누적 | 주제 | 체크포인트 |
|---|---:|---:|---|---|
| 1 | 60분 | 60분 | `ana`의 위치와 역할 경계 | 하는 일/안 하는 일 표 완성 |
| 2 | 60분 | 120분 | 설치·bootstrap·login 시연 | OS별 명령 구분 |
| 3 | 60분 | 180분 | `ana tool` 4종 비교 | download/install 혼동 방지 |
| 4 | 60분 | 240분 | `ana feature` + main-x 채널 | config 변경 확인 |
| 5 | 60분 | 300분 | pixi 맛보기 + 파일 비교 | conda↔pixi 표 완성 |
| 6 | 60분 | 360분 | 자동화·업데이트·conda 설치 ana 주의 | 스크립트 안전성 토론 |
| 7 | 60분 | 420분 | 정리 퀴즈 + Day 3 예고 | 5문항 통과 |

## 2.3 블록별 강의 노트

### 블록 1. `ana`의 위치와 역할 경계 (60분)

| `ana`가 하는 일 | `ana`가 하지 않는 일 |
|---|---|
| Anaconda 계정 로그인 | conda環境 생성/패키지 설치 |
| 보조 도구 설치(pixi 등) | conda 자동 설치 |
| 채널(feature) 설정 | 파이썬 인터프리터 관리 |
| MCP 연결 설정 | 프로젝트 코드 실행 |
| 자기 자신 업데이트(`ana self update`) | `pip install` 대체 |

한 문장 요약: **`ana`는 조건·설치·정책의 ‘주변 관리자’이고, 실제 환경은 conda 또는 pixi가 만듭니다.**

설치 순서 추천: `ana` → (필요 시) `ana tool download miniconda` → conda → 환경 생성.

### 블록 2. 설치·bootstrap·login 시연 (60분)

Windows(PowerShell 5.1 이상):

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://anaconda.sh/install.ps1 | iex"
```

macOS / Linux:

```bash
curl -fsSL https://anaconda.sh/install.sh | bash
```

이후 **새 터미널**에서:

```bash
ana --help
ana bootstrap
ana login
```

설명 포인트:

- 설치 스크립트가 `ana bootstrap`을 자동 실행해 `ana org`, `ana mcp`에 필요한 보조 도구를 설치합니다.
- 건너뛰었다면 수동으로 `ana bootstrap`을 실행합니다.
- 브라우저에서 Anaconda 계정 로그인. CI/자동화는 공식 문서의 Authentication 항목의 API 키 방식을 사용합니다.
- Windows에서 `ana: command not found`면 `%USERPROFILE%\.local\bin`이 PATH에 있는지 확인합니다.

### 블록 3. `ana tool` 4종 비교 (60분)

```bash
ana tool list
ana tool install pixi
ana tool uninstall pixi
ana tool download miniconda
```

| 명령 | 결과 | 자주 하는 오해 |
|---|---|---|
| `ana tool list` | 관리 가능 도구/설치 파일 목록 | 조회만 함, 설치 안 함 |
| `ana tool install pixi` | pixi 설치 | correct |
| `ana tool uninstall pixi` | pixi 제거 | 환경은 그대로 남음 |
| `ana tool download miniconda` | **설치 파일만** 내려받음 | conda가 자동 설치된다고 오해하지 않음 |

강조: `ana tool install miniconda`는 **동작하지 않습니다.** 지원 대상은 `miniconda`의 다운로드뿐입니다. 터미널에 출력되는 설치 명령을 직접 실행하거나 Windows에서는 `.exe`를 더블클릭합니다.

### 블록 4. `ana feature` + main-x 채널 (60분)

`main-x` = 기본 `main` 채널에 **13,000개 이상의 Anaconda 큐레이션 패키지**를 더한 인증 채널입니다. 로그인 후 구독 플랜에 맞는 채널 주소를 자동 설정해 줍니다.

```bash
ana feature list
ana feature enable main-x
conda config --show default_channels
```

pixi에 적용할 때는 **따로** 실행:

```bash
ana feature enable main-x --pixi
```

규칙과 주의:

- `--conda`와 `--pixi`는 동시에 쓸 수 없습니다. 각각 따로 실행합니다.
- 채널 활성화는 구독이나 라이선스 조건을 바꾸지 않습니다. 명령이 보여주는 이용약관 안내를 읽습니다.
- 실패 시 체크: `ana login` 했는가? conda 또는 pixi가 설치되어 있는가?

시연 흐름: `login` → `feature list` → `enable main-x` → `conda config --show default_channels` → 새 환경에서 패키지 설치 확인.

### 블록 5. pixi 맛보기 + 파일 비교 (60분)

`pixi`는 conda 및 PyPI 패키지를 쓰는 빠른 패키지 매니저로, **프로젝트 폴더 단위**로 환경을 관리합니다.

```bash
pixi init pixi-demo
cd pixi-demo
pixi add python=3.12 pandas
pixi run python -c "import pandas as pd; print(pd.__version__)"
```

생성된 파일 핵심 발췌(실제 내용은 버전에 따라 다름):

```toml
[project]
name = "pixi-demo"
version = "0.1.0"

[dependencies]
python = "3.12.*"
pandas = "*"
```

비교 표:

| 비교 | conda | pixi |
|---|---|---|
| 환경 위치 | 중앙(`envs/`)에 이름으로 관리 | 프로젝트 폴더 안 |
| 재현성 파일 | `environment.yml` | `pixi.toml` + `pixi.lock` |
| 활성화 | `conda activate` | `pixi run` / `pixi shell` |
| 대표 명령 | `conda install` | `pixi add` |

강의 포인트: `pixi.lock`은 정확한 버전을 고정하므로 CI 재현에 유리하고, `environment.yml --from-history`는 사람이 읽고 의도를 전달하기 좋습니다.

### 블록 6. 자동화·업데이트·주의사항 (60분)

```bash
ana self update
```

- 새 버전이 나오면 CLI가 알려주지만 **자동 업그레이드하지 않습니다.** 원하는 시점에 직접 실행합니다.
- conda로 설치한 `ana`는 `tool install`, `platform`, `channel` 등 일부 명령이 제외됩니다. 그런 경우 conda로 관리합니다.
- 자동화 스크립트 예(개념 시연용):

```bash
#!/usr/bin/env bash
set -e
ana --help > /dev/null
ana feature list
ana feature enable main-x
conda config --show default_channels
```

보안 원칙: API 키를 스크립트나 저장소에 넣지 않고 환경 변수/시크릿 저장소에서 읽습니다.

### 블록 7. 정리 퀴즈 + Day 3 예고 (60분)

1. `ana` 설치에 conda가 필요하다. → **X** (독립 실행 파일)
2. `ana tool install miniconda`가 권장된다. → **X** (`download` 사용)
3. `main-x` 적용 시 conda와 pixi를 한 명령에 같이 쓸 수 있다. → **X** (각각 따로)
4. pixi의 재현 파일은? → `pixi.toml` + `pixi.lock`
5. `ana self update`는 자동으로 업데이트된다. → **X** (수동 실행)

**Day 3 예고:** 여기까지 CLI 중심이었습니다. 이제 같은 일을 GUI로, 그리고 로컬 LLM까지 Desktop에서 다룹니다.

## 2.4 별도 실습 (7시간 외)

### Lab 2-A. ana 설치/로그인/도구 목록 (예상 40분, 시간 외)

- 목표: `ana --help`, `ana bootstrap`, `ana login`, `ana tool list` 성공
- 검증: 로그인 계정 이메일이 표시되는지, `pixi`가 목록에 있는지 확인
- 제출물: 4개 명령 출력 캡처

### Lab 2-B. pixi 프로젝트와 lock 비교 (예상 50분, 시간 외)

- 목표: `pixi init` → `pixi add python=3.12 pandas` → 버전 출력
- 비교: Day 1의 `environment.yml`과 `pixi.toml`/`pixi.lock`을 나란히 열어 차이 기록
- 제출물: 비교 표 1장 + `pixi run` 출력

### Lab 2-C. 채널 설정 전/후 diff (예상 40분, 시간 외)

- 목표: `conda config --show default_channels` 전/후 저장 후 차이 설명
- 주의: `ana login` 선행, `--conda`/`--pixi` 분리 실행
- 제출물: before/after 텍스트 + 약관 확인 메모

---

# Day 3 — Anaconda Desktop: 환경 GUI + 로컬 LLM + API 서버

## 3.1 학습 목표

1. Desktop이 Navigator의 기능에 로컬 AI를 더한 제품임을 설명할 수 있다.
2. Desktop에서 conda 환경 생성 → 패키지 추가 → JupyterLab 실행 절차를 말할 수 있다.
3. 모델 카탈로그의 크기·양자화·벤치마크·메모리 요구량을 읽고 모델을 선택할 수 있다.
4. 채팅 UI 파라미터 변경이 응답에 미치는 비교 실험을 설계할 수 있다.
5. 내장 API 서버를 OpenAI 호출 형태로 사용할 때의 주의사항을 설명할 수 있다.

## 3.2 Day 3 교육 시간표 (총 420분)

| 블록 | 교육 시간 | 누적 | 주제 | 체크포인트 |
|---|---:|---:|---|---|
| 1 | 60분 | 60분 | Desktop 개요 + Navigator와 차이 | 기능 5영역 나열 |
| 2 | 60분 | 120분 | 설치·로그인·화면 지도 | 메뉴 위치 매핑 |
| 3 | 60분 | 180분 | 환경/앱 카탈로그 시연 | Jupyter 셀 실행 |
| 4 | 60분 | 240분 | 모델 카탈로그 읽기 | 메모리 계산 |
| 5 | 60분 | 300분 | 채팅 UI 비교 설계 | 파라미터 표 작성 |
| 6 | 60분 | 360분 | 로컬 API 서버 호출 | placeholders 교체 체크 |
| 7 | 60분 | 420분 | 정리 퀴즈 + Day 4 예고 | 5문항 통과 |

## 3.3 블록별 강의 노트

### 블록 1. Desktop 개요 + Navigator와 차이 (60분)

주요 기능 요약:

| 영역 | 기능 |
|---|---|
| 개발환경 | 원하는 Python 버전으로 conda 환경 생성, 패키지 GUI 설치/업데이트/삭제, 채널 설정 |
| 앱 카탈로그 | JupyterLab, Spyder, Jupyter Notebook 등을 환경 자동 구성과 함께 설치·실행 |
| 로컬 모델 | 큐레이션 모델 카탈로그(벤치마크, 양자화 옵션 비교), 다운로드, 채팅 UI |
| API 서버 | 내장 llama.cpp 기반 로컬 추론 REST API(인증·모니터링 포함) |
| 조직 관리 | Anaconda Platform으로 조직원이 쓸 수 있는 모델 제어(엔터프라이즈) |

차이 한 줄: **Navigator = 환경+앱 GUI / Desktop = 환경+앱 GUI + 로컬 모델+API.**

> 메뉴 이름과 위치는 버전별로 다를 수 있습니다. 실제 화면과 다르면 Anaconda Desktop 공식 문서를 따릅니다.

### 블록 2. 설치·로그인·화면 지도 (60분)

1. anaconda.com 다운로드 페이지에서 Anaconda Desktop을 OS에 맞게 설치
2. 실행 후 Anaconda 계정 로그인
3. 첫 실행 시 초기 설정(환경 저장 위치 등) 확인

개념 화면 지도:

```text
Desktop
├── Environments   : 환경 생성/패키지/채널
├── Apps           : JupyterLab, Spyder, Notebook 실행
├── Models (BETA)  : 카탈로그→다운로드→채팅
├── API Server     : 로컬 추론 엔드포인트/인증 확인
└── Settings/Org   : 조직 정책, 모델 제어(엔터프라이즈)
```

### 블록 3. 환경/앱 카탈로그 시연 (60분)

1. **Environments** → 새 환경 `desktop-demo`, Python 3.12
2. 패키지 검색에서 `numpy`, `pandas` 추가 → 의존성 변경 확인 → 적용
3. **앱 카탈로그**에서 JupyterLab 선택 → 해당 환경으로 실행
4. 노트북 셀:

```python
import numpy as np
x = np.linspace(0, 2 * np.pi, 5)
print(np.sin(x).round(3))
```

예상 출력: `[ 0.     0.951  0.588 -0.588 -0.951]` 근처 값.

연결 포인트: Desktop에서 만든 환경은 대부분 conda 환경으로 관리되므로 `conda env list`로도 확인할 수 있습니다(설정에 따라 다름). Day 1의 CLI 지식이 그대로 재사용됩니다.

### 블록 4. 모델 카탈로그 읽기 (60분)

비교 차트에서 볼 항목:

| 지표 | 의미 | 선택 시 해석 |
|---|---|---|
| 파일 크기 | 다운로드/디스크 비용 | 작을수록 빠름 |
| 메모리 요구량 | RAM/VRAM 점유 | 내 사양보다 작아야 함 |
| 벤치마크 | 품질/속도 지표 | 같은 크기끼리 비교 |
| 양자화 옵션 | 4bit/8bit 등 | 비트가 낮을수록 가볍지만 품질 저하 가능 |

강의용 계산 예(근사치):

```text
필요 메모리 ≈ 파라미터 수 × (비트 수 / 8) + 런타임 여유

4B, 4bit  ≈ 4 × 0.5 = 2GB + 여유
7B, 4bit  ≈ 7 × 0.5 = 3.5GB + 여유
8B, 8bit  ≈ 8 × 1.0 = 8GB + 여유
```

추천 규칙: 처음에는 **1~4B급 + 4bit**로 흐름을 익히고, 이후 큰 모델로 올립니다. CPU 추론은 느리고 GPU VRAM이 있으면 훨씬 빠릅니다.

### 블록 5. 채팅 UI 비교 설계 (60분)

프롬프트 세트:

1. `conda 환경과 가상환경(venv)의 차이를 두 문장으로 설명해줘`
2. `아래 pandas 코드에서 발생할 수 있는 오류 3가지를 나열해줘`
3. `다음 CSV 컬럼을 보고 요약 리포트의 목차를 만들어줘`
4. `같은 질문을 초등학생과 개발자에게 설명하는 버전으로 각각 써줘`

파라미터 비교표(수강생이 채우게 할 것):

| 설정 | 질문 | 응답 길이 | 톤 | 사실성/창의성 메모 |
|---|---|---|---|---|
| temperature 낮음(예 0.2) | 동일 | 짧고 일관적 | 건조 | 반복 가능 |
| temperature 높음(예 0.9) | 동일 | 다양 | 창의적 | 흔들림 가능 |
| 최대 토큰 작음 | 동일 | 잘림 가능 | - | 요약 연습에 적합 |

### 블록 6. 로컬 API 서버 호출 (60분)

절차: 다운로드한 모델의 **API Server** 시작 → 화면의 주소(포트)와 인증 정보 확인 → 호출.

기본 템플릿(README 원문):

```python
from openai import OpenAI

client = OpenAI(
    base_url="http://localhost:<포트>/v1",
    api_key="<Desktop에 표시된 키 또는 임의 문자열>",
)

resp = client.chat.completions.create(
    model="<로드한 모델 이름>",
    messages=[{"role": "user", "content": "안녕! 한 줄로 자기소개 해줘."}],
)
print(resp.choices[0].message.content)
```

운영 권장 버전(키를 코드에 쓰지 않기):

```python
import os
from openai import OpenAI

client = OpenAI(
    base_url=os.environ['LOCAL_LLM_BASE_URL'],
    api_key=os.environ.get('LOCAL_LLM_API_KEY', 'dummy'),
)

resp = client.chat.completions.create(
    model=os.environ['LOCAL_LLM_MODEL'],
    messages=[{'role': 'user', 'content': '한 줄로 자기소개 해줘.'}],
)
print(resp.choices[0].message.content)
```

curl 확인 예:

```bash
curl http://localhost:<포트>/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d "{\"model\":\"<모델>\",\"messages\":[{\"role\":\"user\",\"content\":\"안녕\"}]}"
```

주의: llama.cpp 서버 계열은 보통 OpenAI 호환 엔드포인트를 제공하지만, **정확한 경로·포트·키는 Desktop 화면/문서 기준**으로 교체합니다.

### 블록 7. 정리 퀴즈 + Day 4 예고 (60분)

1. Desktop은 Navigator와 완전히 별개 제품이다. → **X** (후속 방향, 기능 확장)
2. 모델 선택 시 비트가 낮을수록 항상 좋다. → **X** (품질 트레이드오프)
3. 로컬 API는 클라우드로 데이터가 나가지 않는다. → **O**
4. API 키는 코드에 하드코딩해도 된다. → **X**
5. Desktop의 일부 메뉴는 베타일 수 있다. → **O**

**Day 4 예고:** 이제 AI 코딩 에이전트가 "추측" 말고 "실제 conda 상태"를 보게 만듭니다. MCP입니다.

## 3.4 별도 실습 (7시간 외)

### Lab 3-A. Desktop 환경 + Jupyter (예상 40분, 시간 외)

- 목표: `desktop-demo` 생성, numpy/pandas 설치, JupyterLab에서 sin 배열 출력
- 검증: 출력 값과 `conda env list` 확인
- 제출물: 노트북 캡처 + 환경 목록 캡처

### Lab 3-B. 모델 다운로드 + 프롬프트 매트릭스 (예상 70분, 시간 외)

- 목표: 1~4B/4bit 모델 1개 다운로드 → 동일 질문 4개 × 파라미터 2세트 비교
- 검증: 비교 표 8칸 채우기
- 주의: 사양 부족 시 시연 위주로 전환

### Lab 3-C. 로컬 API 호출 (예상 50분, 시간 외)

- 목표: API Server 시작 → 환경 변수 설정 → Python/curl 호출 성공
- 제출물: 응답 텍스트 + 사용한 env 변수 이름(키 값은 쓰지 않기)

---

# Day 4 — Anaconda MCP: AI 코딩 에이전트와 conda 연결

## 4.1 학습 목표

1. MCP가 에이전트에게 "실제 상태"를 제공하는 원리를 설명할 수 있다.
2. 세 가지 연결 경로(`ana mcp`, `anaconda mcp`, Desktop 메뉴)를 상황별로 선택할 수 있다.
3. 연결 후 어시스턴트 재시작과 확인 명령을 수행할 수 있다.
4. 안전한 변경 워크플로(조회→계획→승인→실행→검증→백업)를 설계할 수 있다.
5. 연결 해제와 API 키 관리의 차이를 설명할 수 있다.

## 4.2 Day 4 교육 시간표 (총 420분)

| 블록 | 교육 시간 | 누적 | 주제 | 체크포인트 |
|---|---:|---:|---|---|
| 1 | 60분 | 60분 | MCP 개념 + 문제 상황 | 연결 전/후 표 작성 |
| 2 | 60분 | 120분 | 3가지 연결 경로 비교 | 선택 분기 말하기 |
| 3 | 60분 | 180분 | CLI 연결 시연 + 재시작 확인 | `/mcp` 또는 `claude mcp list` |
| 4 | 60분 | 240분 | 프롬프트 엔지니어링 | 계획 먼저 요청 문구 |
| 5 | 60분 | 300분 | 안전 변경 워크플로 | 백업/롤백 명령 |
| 6 | 60분 | 360분 | 문서 MCP + 해제/키 관리 | 키 유지/폐기 구분 |
| 7 | 60분 | 420분 | 정리 퀴즈 + Day 5 브리핑 | 5문항 통과 |

## 4.3 블록별 강의 노트

### 블록 1. MCP 개념 + 문제 상황 (60분)

**MCP(Model Context Protocol)** = AI 도구가 외부 시스템의 정보·기능을 표준 방식으로 쓰게 해주는 규격입니다.

연결 전 문제 상황:

| 상황 | 연결 전 | 연결 후 |
|---|---|---|
| 패키지 설치 요청 | base에 `pip install` 해버림 | 현재 환경과 대상 환경을 확인 |
| 버전 제안 | 존재하지 않는 버전 추측 | 설치된 버전/가능한 버전 확인 |
| 채널 정책 | 모르고 충돌 유발 | 설정된 채널을 읽고 계획 |

핵심: **사람은 한 번 연결만 해주면, 에이전트가 실제 conda 환경·패키지·채널 정보를 보고 의존성을 다룹니다.**

지원 어시스턴트(문서 기준): Claude Desktop, Claude Code, Cursor, VS Code, Opencode, Windsurf (Codex 등 일부는 `ana mcp` 방식에서 지원). 베타이므로 동작하는 경로를 사용합니다.

### 블록 2. 세 가지 연결 경로 비교 (60분)

| 방법 | 명령 | 특징 |
|---|---|---|
| 1 `ana mcp` (CLI) | `ana mcp setup` | 원격 Anaconda 서비스에 연결, Anaconda Intelligence 스킬 설치 |
| 2 `anaconda mcp` (로컬 패키지) | `anaconda mcp setup` | 로컬 conda 환경·패키지·채널 정보를 노출, 베타 약관 동의 필요 |
| 3 Desktop 메뉴 | **MCP(BETA)** 메뉴에서 토글 | 전용 `anaconda-mcp` 환경 자동 생성 + 어시스턴트 자동 설정 |

선택 분기:

```text
로그인 계정 기반 원격 서비스를 쓰나?  → ana mcp setup
로컬 conda 상태를 직접 노출하나?      → anaconda mcp setup
GUI에서 토글하고 싶나?                → Desktop MCP(BETA)
셋 다 안 되면?                        → 공식 문서 확인 후 다른 경로 시도
```

### 블록 3. CLI 연결 시연 + 재시작 확인 (60분)

```bash
ana login
ana mcp setup
ana mcp setup --client claude-code
```

로컬 패키지 방식:

```bash
anaconda mcp setup
anaconda mcp setup --client claude-code
anaconda mcp setup --client cursor --scope project
```

연결 후:

1. 어시스턴트 **재시작**
2. Claude Code라면 `/mcp` 또는 `claude mcp list`로 확인
3. 검증 프롬프트:

```text
conda에서 현재 만들어진 환경 목록을 보여줘.
```

해제:

```bash
ana mcp remove --client claude-code
```

> 연결을 제거해도 `ana` 로그인과 API 키는 유지됩니다. 키 접근 자체를 끊으려면 API 키 관리 화면에서 키를 폐기합니다.

### 블록 4. 프롬프트 엔지니어링 (60분)

검증된 프롬프트 라이브러리:

```text
conda에서 현재 만들어진 환경 목록을 보여줘.
```

```text
ds-demo 환경에 설치된 pandas 버전을 확인하고,
matplotlib이 없으면 conda로 설치하는 계획을 먼저 보여줘.
```

```text
이 프로젝트에 필요한 패키지를 requirements 기준으로 분석해서,
새 conda 환경 'proj-x' 생성 명령과 의존성 충돌 가능성을 알려줘.
```

안전 추가 문구:

```text
명령을 실행하지 말고 계획과 영향 범위만 먼저 나열해줘.
base 환경은 변경하지 마.
```

좋은 습관: **계획을 먼저 보여달라**고 요청하고, 승인 후 실행하게 합니다.

### 블록 5. 안전 변경 워크플로 (60분)

```text
1) 조회: conda env list / conda list -n TARGET
2) 백업: conda env export --from-history > backup-TARGET.yml
3) 계획: 에이전트가 설치/제거 명령 나열
4) 승인: 사람이 명령 확인
5) 실행: 지정 환경에서만 실행
6) 검증: conda list, 스크립트 재실행
7) 롤백 필요 시: conda env create -f backup-TARGET.yml --name TARGET-fix
```

금지 패턴:

- 대상 환경 이름 없이 `pip install`
- base 환경 수정
- 백업 없이 대량 업그레이드
- `--scope` 없이 프로젝트 설정을 전역으로 바꾸기

### 블록 6. 문서 MCP + 해제/키 관리 (60분)

Anaconda 공식 문서를 실시간 검색하게 하려면(Claude Code 예):

```bash
claude mcp add --transport http "Anaconda Docs" https://www.anaconda.com/docs/mcp
claude mcp list
```

정리:

| 작업 | 명령/위치 | 결과 |
|---|---|---|
| 연결 해제 | `ana mcp remove --client claude-code` | MCP 연결만 제거 |
| 로그인 유지 | 그대로 | `ana` 계정 세션 유지 |
| 키 폐기 | API 키 관리 화면 | 접근 자체 차단 |

### 블록 7. 정리 퀴즈 + Day 5 브리핑 (60분)

1. MCP는 사람이 직접 패키지를 설치하는 GUI다. → **X** (AI가 쓰는 연결 규격)
2. 연결 후 어시스턴트 재시작이 필요하다. → **O**
3. `ana mcp remove`는 로그인과 API 키까지 삭제한다. → **X**
4. `anaconda mcp setup --client cursor --scope project`는 프로젝트 단위 적용이다. → **O**
5. 좋은 습관은 실행 전 계획을 먼저 보게 하는 것이다. → **O**

**Day 5 브리핑:** 지금까지의 4가지를 하나의 "로컬 AI CSV 요약 도우미"로 묶습니다. 완성 기준은 **다른 PC에서 `environment.yml`만으로 재현되는가**입니다.

## 4.4 별도 실습 (7시간 외)

### Lab 4-A. 연결 전/후 답 비교 (예상 40분, 시간 외)

- 목표: 같은 질문 "내 환경에 설치된 numpy 버전은?"을 연결 전/후에 각각 요청
- 검증: 연결 후 답이 `conda list` 실제 출력과 일치하는지 비교
- 제출물: 두 답 + 실제 `conda list` 캡처

### Lab 4-B. 계획 전용 프롬프트 드릴 (예상 50분, 시간 외)

- 목표: 실행 금지 문구를 넣고 설치 계획만 받기
- 검증:base 환경 변경이 없는지 `conda env list`로 확인
- 제출물: 계획 텍스트 + 승인 메모

### Lab 4-C. 범위/해제 실습 (예상 40분, 시간 외)

- 목표: `--scope project` 적용 후 연결 해제 → 재연결
- 주의: 해제해도 로그인/키는 유지됨을 확인

---

# Day 5 — 통합 프로젝트 + 운영 + 평가

## 5.1 학습 목표

1. `ana → conda → Desktop → MCP → 검증` 통합 흐름을 설계할 수 있다.
2. CSV 요약 스크립트를 환경 변수 기반으로 안전하게 작성할 수 있다.
3. `environment.yml`만으로 다른 PC에서 재현되는지 검증할 수 있다.
4. 채널·라이선스·보안·로그 관점의 운영 체크리스트를 만들 수 있다.
5. 루브릭에 따라 데모와 산출물을 평가할 수 있다.

## 5.2 Day 5 교육 시간표 (총 420분)

| 블록 | 교육 시간 | 누적 | 주제 | 체크포인트 |
|---|---:|---:|---|---|
| 1 | 60분 | 60분 | 통합 시나리오 아키텍처 | 데이터 흐름도 완성 |
| 2 | 60분 | 120분 | 단계별 구현 계획 + 스크립트 | 코드 역할 설명 |
| 3 | 60분 | 180분 | 재현성/이관 | yml만으로 재생성 |
| 4 | 60분 | 240분 | 운영 관점 체크 | 정책/보안 표 작성 |
| 5 | 60분 | 300분 | 트러블슈팅 라이브 부스 | 증상→명령 매칭 |
| 6 | 60분 | 360분 | 평가 루브릭 + 데모 지도 | 4항목 배점 이해 |
| 7 | 60분 | 420분 | 전체 회고 + 다음 학습 경로 | 4제품 한 줄 회상 |

## 5.3 블록별 강의 노트

### 블록 1. 통합 시나리오 아키텍처 (60분)

주제: **로컬 AI로 CSV 요약 도우미 만들기**

```text
[1] ana login / ana feature enable main-x
        ↓
[2] conda create -n csv-helper python=3.12 pandas openai
        ↓
[3] Desktop: 작은 로컬 모델 다운로드 → API Server 시작
        ↓
[4] MCP + AI 코딩 도구: 스크립트 작성 요청(계획 먼저)
        ↓
[5] CSV → pandas 통계 → 로컬 API 요약 → 결과 출력
        ↓
[6] conda env export --from-history > environment.yml  (재현)
```

단계 표:

| 단계 | 사용 도구 | 할 일 |
|---|---|---|
| 1 | `ana` | 로그인, `ana feature enable main-x`로 채널 설정 |
| 2 | conda | `conda create -n csv-helper python=3.12 pandas openai` |
| 3 | Desktop | 작은 로컬 모델 다운로드 후 API 서버 시작 |
| 4 | MCP + AI 코딩 도구 | 환경 확인 + 스크립트 작성 요청 |
| 5 | 검증 | 코드 실행, `environment.yml` 저장 |

### 블록 2. 단계별 구현 계획 + 스크립트 (60분)

샘플 `sales.csv`:

```csv
month,sales
Jan,120
Feb,150
Mar,90
Apr,200
```

완성 목표 스크립트 `csv_summary.py`:

```python
import os
import pandas as pd
from openai import OpenAI

csv_path = os.environ.get('CSV_PATH', 'sales.csv')
df = pd.read_csv(csv_path)
stats = df.describe(include='all').to_string()

client = OpenAI(
    base_url=os.environ['LOCAL_LLM_BASE_URL'],
    api_key=os.environ.get('LOCAL_LLM_API_KEY', 'dummy'),
)

resp = client.chat.completions.create(
    model=os.environ['LOCAL_LLM_MODEL'],
    messages=[
        {'role': 'system', 'content': '다음 통계를 한국어 3줄로 요약해줘.'},
        {'role': 'user', 'content': stats},
    ],
)
print(resp.choices[0].message.content)
```

실행 환경 변수 예:

```bash
conda activate csv-helper
export LOCAL_LLM_BASE_URL="http://localhost:<포트>/v1"
export LOCAL_LLM_MODEL="<로드한 모델 이름>"
python csv_summary.py
```

MCP 요청 문구(그대로 사용):

```text
conda에서 csv-helper 환경을 확인하고, CSV를 읽어 통계를 뽑은 뒤
로컬 API로 요약하는 스크립트를 작성해줘.
실행하지 말고 계획과 코드만 먼저 보여줘.
```

### 블록 3. 재현성/이관 (60분)

```bash
conda activate csv-helper
conda env export --from-history > environment.yml
conda env create -f environment.yml
```

예시 파일:

```yaml
name: csv-helper
channels:
  - defaults
dependencies:
  - python=3.12
  - pandas
  - openai
```

이관 체크리스트:

- [ ] 다른 PC에서 `conda env create -f environment.yml` 성공
- [ ] `conda activate csv-helper` 후 `python csv_summary.py` 성공
- [ ] API 주소/모델 이름이 환경 변수로만 주입됨
- [ ] 키/토큰이 저장소에 없음

### 블록 4. 운영 관점 체크 (60분)

| 항목 | 확인 명령/위치 | 기준 |
|---|---|---|
| 채널 정책 | `conda config --show default_channels` | 승인 채널만 설정 |
| 라이선스 | Anaconda 약관/구독 화면 | 조직 사용 전 확인 |
| 환경 위생 | `conda env list` | 프로젝트별 환경 존재 |
| 비밀정보 | 저장소 검색 | API 키/토큰 없음 |
| 로컬 모델 | Desktop Models 화면 | 사양에 맞는 크기/양자화 |
| 로그/모니터링 | API Server 화면 | 오류 응답/지연 확인 |

### 블록 5. 트러블슈팅 라이브 부스 (60분)

| 증상 | 원인 | 확인/해결 |
|---|---|---|
| `conda: command not found` | 터미널/설치 문제 | 새 터미널, Windows는 Anaconda Prompt |
| `ana: command not found` | PATH 문제 | `%USERPROFILE%\.local\bin` 확인, 새 터미널 |
| `ana tool install miniconda` 실패 | 지원 안 됨 | `ana tool download miniconda` 사용 |
| `ana feature enable` 실패 | 로그인/대상 도구 누락 | `ana login`, conda/pixi 설치, 플래그 분리 |
| conda 빌드 `ana`에서 명령 없음 | 기능 제외됨 | conda로 관리 |
| MCP 연결 후 에이전트가 모름 | 재시작/프롬프트 문제 | 재시작, "conda에서" 명시 |
| 로컬 LLM 느림/실패 | 사양 초과 | 더 작은 모델/낮은 비트 |
| base 지저분 | 환경 미분리 | 프로젝트 환경 새로 생성 |

### 블록 6. 평가 루브릭 + 데모 지도 (60분)

| 평가 항목 | 배점 | 통과 기준 |
|---|---:|---|
| 환경 격리 | 20 | `csv-helper` 외부에 패키지 설치 없음 |
| 재현성 | 25 | `environment.yml`로 재생성 성공 |
| 통합 동작 | 30 | CSV 통계 → 로컬 API 요약 출력 성공 |
| 안전/문서 | 25 | 키 비노출, 백업, 계획 승인 이력 존재 |

감점 예: base에 설치(-10), 키 하드코딩(-10), 재현 파일 없음(-15), 백업 없이 변경(-5).

데모 순서 추천: 환경 목록 → 스크립트 실행 → 요약 출력 → `environment.yml` 내용 → 재현 재실행.

### 블록 7. 전체 회고 + 다음 학습 경로 (60분)

4제품 한 줄 회상:

- Distribution/Navigator: 전통적 통합 배포판
- Desktop: 환경 + 로컬 LLM GUI
- CLI(`ana`): 로그인·도구·채널 관리
- MCP: AI 에이전트 ↔ conda 연결

다음 학습 경로:

1. pixi 심화: `pixi.lock` 기반 CI 재현
2. MCP 스킬 개발: 조직 채널 정책을 에이전트에 설명하는 규칙
3. 모델 운영: 양자화/벤치마크 비교 자동화
4. 거버넌스: 라이선스·승인 채널·키 회전 정책 문서화

자료 정리 체크리스트:

- [ ] 5일자 강의 노트와 슬라이드 동기화
- [ ] 베타 메뉴 스크린샷 최신화
- [ ] 실습 파일 일괄 압축(`hello_conda.py`, `sales.csv`, `csv_summary.py`, `environment.yml`)

## 5.4 별도 실습 (7시간 외)

### Lab 5-A. 통합 프로젝트 완성 (예상 120분, 시간 외)

- 목표: 블록 1~3 산출물 완성
- 검증: 다른 환경 이름으로 재생성 후에도 스크립트 동작
- 제출물: 스크립트 + CSV + 환경 변수 목록 + 실행 결과 + `environment.yml`

### Lab 5-B. 이관 재현 드릴 (예상 60분, 시간 외)

- 목표: 동료 PC에서 `environment.yml`만으로 재현
- 검증: `conda list` 차이 비교, 요약 출력 동일성 확인
- 제출물: before/after diff 메모

### Lab 5-C. 트러블슈팅 카드 만들기 (예상 40분, 시간 외)

- 목표: 블록 5 표를 카드화(증상/원인/명령/주의)
- 제출물: 카드 8장

---

# 부록 A. 전체 명령 치트시트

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
conda config --show channels
conda config --show default_channels

# ana
ana login
ana tool list
ana tool install pixi
ana tool uninstall pixi
ana tool download miniconda
ana feature list
ana feature enable main-x          # conda용
ana feature enable main-x --pixi   # pixi용
ana self update
ana mcp setup [--client claude-code]
ana mcp remove --client claude-code

# anaconda mcp (로컬 패키지)
anaconda mcp setup
anaconda mcp setup --client claude-code
anaconda mcp setup --client cursor --scope project

# pixi
pixi init NAME && cd NAME
pixi add python=3.12 pandas
pixi run python script.py

# 문서 MCP (Claude Code)
claude mcp add --transport http "Anaconda Docs" https://www.anaconda.com/docs/mcp
claude mcp list
```

# 부록 B. 파일 템플릿 모음

## B.1 environment.yml (프로젝트 재현용)

```yaml
name: PROJECT_NAME
channels:
  - defaults
dependencies:
  - python=3.12
  - pandas
  - matplotlib
  - jupyterlab
```

## B.2 pixi.toml 발췌

```toml
[project]
name = "pixi-demo"
version = "0.1.0"

[dependencies]
python = "3.12.*"
pandas = "*"
```

## B.3 로컬 LLM 환경 변수 템플릿

```bash
export LOCAL_LLM_BASE_URL="http://localhost:<포트>/v1"
export LOCAL_LLM_MODEL="<모델 이름>"
export LOCAL_LLM_API_KEY="<키 대신 환경 변수로 주입>"
export CSV_PATH="sales.csv"
```

# 부록 C. 프롬프트 라이브러리

```text
conda에서 현재 만들어진 환경 목록을 보여줘.
```

```text
ds-demo 환경에 설치된 pandas 버전을 확인하고,
matplotlib이 없으면 conda로 설치하는 계획을 먼저 보여줘.
```

```text
이 프로젝트에 필요한 패키지를 requirements 기준으로 분석해서,
새 conda 환경 'proj-x' 생성 명령과 의존성 충돌 가능성을 알려줘.
```

```text
명령을 실행하지 말고 계획과 영향 범위만 먼저 나열해줘.
base 환경은 변경하지 마.
```

```text
conda에서 csv-helper 환경을 확인하고, CSV를 읽어 통계를 뽑은 뒤
로컬 API로 요약하는 스크립트를 작성해줘.
실행하지 말고 계획과 코드만 먼저 보여줘.
```

# 부록 D. 강의 전날 점검 체크리스트

- [ ] `conda --version`, `python --version` 확인
- [ ] `ana --help`, `ana login` 상태 확인
- [ ] `ana feature list` / `main-x` 표시 여부 확인
- [ ] Desktop 로그인 및 모델 카탈로그 접근 확인
- [ ] MCP 연결 경로 중 **하나 이상** 실제 동작 확인
- [ ] 로컬 모델 1개(작은 크기) 다운로드 완료
- [ ] `sales.csv`, `hello_conda.py`, `csv_summary.py` 배포 준비
- [ ] 베타 메뉴 스크린샷 최신화
- [ ] 실습 시간이 7시간 표에 섞이지 않았는지 최종 확인

# 부록 E. 용어 사전

| 용어 | 뜻 |
|---|---|
| 환경(environment) | Python + 패키지의 격리된 묶음 |
| 채널(channel) | 패키지 저장소 |
| base | conda 자체가 들어 있는 기본 환경 |
| `ana` | 로그인·도구·채널 등 주변 관리 CLI |
| pixi | 프로젝트 폴더 단위 패키지 매니저 |
| Desktop | 환경+앱+로컬 LLM GUI |
| MCP | AI 도구가 외부 시스템 정보를 쓰는 규격 |
| 양자화 | 모델 가중치를 낮은 비트로 줄여 메모리 절약 |
| `--from-history` | 사용자 요청 패키지 위주로 재현 파일 생성 |

---

> 최종 안내: 이 문서의 7시간은 **강의 시간**입니다. 모든 `Lab` 섹션은 별도 실습 시간으로 운영하고 합산하지 않습니다. 베타 기능은 강의 전날 공식 문서에서 한 번 더 확인하세요.
