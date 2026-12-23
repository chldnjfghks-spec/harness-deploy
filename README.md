<div align="center">

<h1>Report Harness</h1>

<p>
  <strong>프로젝트 ZIP 아카이브를 분석해 한국어 기술 보고서와 발표 자료(PPTX · PDF)를 생성하는 AI 하네스</strong>
</p>

<p>
  AST 기반 정적 구조 점검 · LangGraph 역할별 팀 회의 · GPU–CPU 이중화 폴백 · 순수 Python 네이티브 렌더링
</p>

<p>
  <img src="https://img.shields.io/badge/Python-3.12-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python 3.12" />
  <img src="https://img.shields.io/badge/Streamlit-Web%20App-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" alt="Streamlit" />
  <img src="https://img.shields.io/badge/LangGraph-Multi--Agent-1C3C3C?style=flat-square" alt="LangGraph" />
  <img src="https://img.shields.io/badge/Ollama-Local%20%26%20Remote-000000?style=flat-square&logo=ollama&logoColor=white" alt="Ollama" />
  <img src="https://img.shields.io/badge/Export-MD%20%C2%B7%20PPTX%20%C2%B7%20PDF-0EA5E9?style=flat-square" alt="Export" />
</p>

<p>
  <a href="#preview">실행 화면</a> ·
  <a href="#architecture">아키텍처</a> ·
  <a href="#key-features">핵심 기능</a> ·
  <a href="#quick-start">빠른 시작</a> ·
  <a href="#deployment">배포 가이드</a> ·
  <a href="#benchmarks">실험 자료</a>
</p>

</div>

---

<a id="preview"></a>

## 실행 화면

<div align="center">
  <img src="./docs/harness_preview.png" alt="Report Harness 3단계 Streamlit 대시보드 실행 화면" width="100%" />
</div>

<br />

> **3단계 워크플로** — ① ZIP 자료 수집 및 AST 정적 점검 → ② LangGraph 역할별 AI 팀 회의·초안 편집 → ③ 네이티브 표·차트가 포함된 PPTX · PDF 발행

---

<a id="key-features"></a>

## 핵심 기능

| 영역 | 설명 | 주요 모듈 |
| :--- | :--- | :--- |
| **AST 정적 구조 점검** | 실행 전 코드·노트북·문서를 파싱해 실제 파일·모듈 목록을 추출하고, 없는 파일이나 모듈을 만들어내는 환각(Hallucination)을 억제합니다. | `entry_inspection.py`<br>`engine.py` |
| **역할별 AI 팀 회의** | LangGraph 슈퍼바이저가 작성·검토·보완 단계를 온디맨드로 라우팅하며, 생성 결과의 출처·목차·구조를 자동 검증합니다. | `workflow.py`<br>`roles.py`<br>`meeting_ui.py` |
| **GPU–CPU 이중화 폴백** | 1순위 원격 GPU 서버(`Gemma 3 12B / Qwen3 8B`) 장애 또는 스트리밍 단절 시 2순위 경량 CPU 서버(`Qwen3 4B / 1.7B`)로 자동 전환합니다. | `cloud_config.py`<br>`llm_client.py` |
| **긴 보고서 분할 슬라이드 생성** | 긴 원고와 근거 텍스트를 1,600자 이하 조각으로 나눠 순차 생성하고, 완료된 배치를 캐시(`batch_*.json`)해 재시도 시 재사용합니다. | `slide_batches.py`<br>`storyboard.py` |
| **순수 Python 네이티브 렌더링** | 외부 Node.js 의존성 없이 `python-pptx`, `pypdf`, `Matplotlib`, `Pillow`만으로 편집 가능한 PPTX 및 PDF를 생성합니다. | `portable_renderer.py`<br>`presentation_export.py` |

---

<a id="architecture"></a>

## 아키텍처

```mermaid
flowchart LR
    A["프로젝트 ZIP<br/>코드 · 노트북 · 문서 · 그래프"] --> B["AST 정적 점검<br/>entry_inspection.py"]
    B --> C["LangGraph 팀 회의<br/>workflow.py · roles.py"]
    C --> D{"LLM 이중화 라우터<br/>llm_client.py"}
    D -->|"1순위 (Primary)"| E["원격 GPU 서버<br/>Gemma 3 12B / Qwen3 8B"]
    D -.->|"장애 시 자동 전환"| F["백업 CPU 서버<br/>Qwen3 4B / 1.7B"]
    E --> G["검증 · 초안 편집<br/>Markdown 7개 대항목"]
    F --> G
    G --> H["분할 슬라이드 생성<br/>slide_batches.py"]
    H --> I["발행 결과물<br/>MD · PPTX · PDF"]
```

---

<a id="quick-start"></a>

## 빠른 시작

### 요구 사항
- **Python 3.12** (권장)
- **Ollama** (로컬 실행 또는 원격 터널 URL)

### 1. 설치

```bash
git clone https://github.com/chldnjfghks-spec/harness-deploy.git
cd harness-deploy/harness-deploy
pip install -r requirements.txt
```

### 2. 실행

<table>
<tr>
<th width="50%">macOS / Linux</th>
<th width="50%">Windows (PowerShell)</th>
</tr>
<tr>
<td>

```bash
export OLLAMA_BASE_URL="http://127.0.0.1:11434"
streamlit run app.py
```

</td>
<td>

```powershell
$env:OLLAMA_BASE_URL = "http://127.0.0.1:11434"
python -m streamlit run app.py
```

</td>
</tr>
</table>

### 3. 단위 테스트

```bash
python -m unittest discover -s tests -v
```

---

<a id="deployment"></a>

## Streamlit Community Cloud 배포

1. [Streamlit Community Cloud](https://share.streamlit.io)에서 **Create app** → 저장소와 엔트리 파일(`harness-deploy/app.py`) 선택
2. **Advanced settings**에서 Python 버전을 **`3.12`**로 지정
3. **Secrets**에 아래 형식으로 외부 Ollama 서버 주소를 입력

```toml
# [필수] 1순위 주 서버 (OLLAMA_BASE_URL 또는 OLLAMA_PRIMARY_URL)
# gemma3:12b, qwen3:8b 설치 시 상위 GPU 모델 프로필 자동 배정
OLLAMA_BASE_URL = "https://your-kaggle-gpu-tunnel.trycloudflare.com"

# [선택] 2순위 백업 CPU 서버 (연결 실패·스트리밍 단절 시 자동 전환)
# OLLAMA_FALLBACK_URL = "https://your-oracle-cpu-tunnel.trycloudflare.com"

# [선택] Bearer 인증 프록시 사용 시에만 설정
# OLLAMA_API_KEY = "your-secret-token"
```

4. 사이드바의 **모델 서버 연결 확인** 버튼으로 연결 상태를 확인한 뒤 ZIP 업로드 및 보고서 생성을 시작합니다.

> [!IMPORTANT]
> `.env`, `.streamlit/secrets.toml`, SSH 개인 키는 절대 GitHub 저장소에 커밋하지 마세요.

---

<a id="benchmarks"></a>

## 실험 및 비교 자료

| 파일 | 내용 | 상태 |
| :--- | :--- | :---: |
| [`local_model_check.ipynb`](./harness-deploy/notebooks/local_model_check.ipynb) | 로컬 5단계 회의 · 자체 승인 오류 · 별도 4B 검토 기록 | 기록 내장 |
| [`model_family_comparison.ipynb`](./harness-deploy/notebooks/model_family_comparison.ipynb) | `Qwen3 1.7B` · `Gemma 2 2B` · `Llama 3.2 3B` 각 3회(총 9회) 대조 평가 | 기록 내장 |
| [`report_comparison.ipynb`](./harness-deploy/notebooks/report_comparison.ipynb) | 단일 작성 vs 역할 분담 예비 비교 (조건당 1회) | 기록 내장 |
| [`kaggle_ollama_gpu_server.ipynb`](./harness-deploy/notebooks/kaggle_ollama_gpu_server.ipynb) | Streamlit 연동용 임시 Kaggle 무료 GPU 서버 노트북 | 실행 도구 |
| [`kaggle_model_comparison.ipynb`](./harness-deploy/notebooks/kaggle_model_comparison.ipynb) | `Qwen3 8B` · `Gemma 2 9B` · `Llama 3.1 8B` 18회 비교 실험 | 실행 준비본 |
| [`model_family_benchmark.py`](./harness-deploy/experiments/model_family_benchmark.py) | 소형 3계열 비교 재현 스크립트 | 재현 코드 |

<details>
<summary><b>로컬 소형 모델 비교 재실행 방법</b></summary>

```bash
ollama pull qwen3:1.7b
ollama pull gemma2:2b
ollama pull llama3.2:3b
python experiments/model_family_benchmark.py
```

새 기록은 `experiments/results/local_family_<timestamp>/`에 저장되며 기존 노트북 기록을 덮어쓰지 않습니다.

</details>

<details>
<summary><b>프로젝트 디렉터리 구조</b></summary>

```text
harness-deploy/
├── docs/
│   └── harness_preview.png              # 대시보드 실행 화면
└── harness-deploy/
    ├── app.py                           # Streamlit 3단계 웹앱 엔트리
    ├── cloud_config.py                  # GPU/CPU 이중화 서버 설정 및 연결 UI
    ├── llm_client.py                    # 폴백 지원 LLM 호출 클라이언트
    ├── engine.py                        # 자료 수집 및 보고서 생성 엔진
    ├── entry_inspection.py              # AST 기반 정적 코드 점검
    ├── workflow.py                      # LangGraph 역할별 회의 · 검증 워크플로
    ├── roles.py                         # 에이전트 역할 정의
    ├── meeting_ui.py                    # 회의 진행 UI 컴포넌트
    ├── execution.py                     # 실행 제어 및 상태 관리
    ├── slide_batches.py                 # 긴 보고서 분할 슬라이드 배치 생성기
    ├── storyboard.py                    # 슬라이드 스토리보드 구성
    ├── portable_renderer.py             # 순수 Python PPTX · PDF 렌더러
    ├── presentation_export.py           # 발표 자료 내보내기
    ├── deployment/
    │   └── oracle_ollama_cpu_setup.sh   # Oracle Cloud 무료 CPU 서버 설치 스크립트
    ├── experiments/                     # 모델 계열 비교 재현 스크립트 및 프로토콜
    ├── notebooks/                       # 비교 실험 및 Kaggle GPU 서버 노트북
    ├── templates/                       # 보고서 목차 · 슬라이드 정책 · 런타임 설정
    ├── tests/
    │   └── test_slide_batches.py        # 슬라이드 분할 배치 회귀 테스트
    ├── requirements.txt
    └── README.md                        # 상세 제출 · 운영 가이드
```

</details>

---

## 기술 스택

| 계층 | 사용 기술 |
| :--- | :--- |
| **Language / UI** | Python 3.12 · Streamlit |
| **Orchestration** | LangGraph · 역할별 슈퍼바이저 라우팅 |
| **LLM Runtime** | Ollama (`Gemma 3`, `Qwen3`, `Llama 3.2`) |
| **Document Rendering** | `python-pptx` · `pypdf` · `Matplotlib` · `Pillow` |
| **Infra / Deploy** | Streamlit Community Cloud · Kaggle GPU · Oracle Cloud CPU |

---

## 현재 검증 범위 및 주의사항

- **검증 완료**: 로컬 소형 3계열 9회 비교 기록, 네트워크 없는 슬라이드 분할 회귀 테스트(`test_slide_batches.py`).
- **진행/미검증**: Kaggle 상위 모델 18회 비교 결과 회수, 실제 GPU/CPU 서버 중단·전환·복구 시나리오 실전 기록, 긴 보고서 실전 GPU 생성 품질 검토.
- 무료 GPU/CPU 터널 인프라는 24시간 무중단을 보장하지 않습니다.
- 세부 제출·운영 문서는 [`harness-deploy/README.md`](./harness-deploy/README.md)를 참고하세요.

---

<div align="center">
  <sub>Built with Python, Streamlit, LangGraph, and Ollama.</sub>
</div>
