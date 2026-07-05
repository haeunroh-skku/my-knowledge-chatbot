# 하이포 챗 (하이포 학습 노트 기반 RAG 챗봇)

마크다운(`.md`)으로 정리한 개인 학습 노트를 벡터 DB로 구축하고,
LangChain + Google Gemini(`gemini-2.5-flash`)를 이용해 질문에 답변하는
개인용 RAG(검색 증강 생성) 챗봇입니다.

노트를 검색해 관련 내용을 찾은 뒤, "몇 월 며칠에 배운 어떤 키워드와
관련 있는지"를 알려주고 핵심 개념 · 수율/공정과의 연관성 · 추가로
찾아볼 키워드를 정리해 줍니다.

## 폴더 구조

```
.
├── 하이포_챗_배포용.ipynb   # 메인 노트북 (DB 구축 + 챗봇 실행)
├── requirements.txt         # 의존 패키지 목록
├── notes/                   # 개인 학습 노트 (.md), 과목별 하위 폴더로 구성 — 커밋 제외됨
└── vectorstore/              # Chroma 벡터 DB 저장 위치 — 커밋 제외됨, 자동 생성
```

`notes/` 폴더 예시:
```
notes/
├── 반도체공정/
│   └── 2026-06-10-포토리소그래피.md
└── 소자/
    └── 2026-06-12-CMOS.md
```

## 준비물

- Google AI Studio에서 발급받은 `GOOGLE_API_KEY`
  (https://aistudio.google.com/apikey)
- Python 3.10+ (Colab 또는 로컬 모두 가능)

## 실행 방법

### 1) Google Colab에서 실행

1. 이 저장소를 GitHub → Colab으로 열거나, `.ipynb` 파일을 Colab에 업로드합니다.
2. Google Drive에 노트를 올려둡니다. 노트북 상단 **설정** 셀의 `BASE_DIR`을
   본인의 Drive 경로(예: `/content/drive/MyDrive/Colab Notebooks/my knowledge bot`)로 맞춰줍니다.
3. 왼쪽 메뉴의 열쇠 아이콘(보안 비밀)에서 `GOOGLE_API_KEY`를 등록합니다.
4. 셀을 위에서부터 순서대로 실행합니다.
   - 처음 실행하거나 노트가 바뀌었을 때만 "DB 구축" 셀을 실행하면 됩니다.
   - 이미 만들어진 벡터 DB가 있다면 "DB 구축" 셀은 건너뛰고 그 아래 셀부터 실행해도 됩니다.

### 2) 로컬(내 컴퓨터)에서 실행

```bash
git clone <이 저장소 URL>
cd <저장소 폴더>
pip install -r requirements.txt
```

프로젝트 루트에 `.env` 파일을 만들고 아래처럼 API 키를 넣어주세요.

```
GOOGLE_API_KEY=your_key_here
```

노트북 상단 **설정** 셀에서 `BASE_DIR`을 로컬 경로로 바꿔주세요.

```python
BASE_DIR = "./my_knowledge_bot"
```

이후 Jupyter Notebook / JupyterLab / VS Code 등에서 노트북을 열어
셀을 순서대로 실행하면 됩니다.

## 주의사항

- `notes/`, `vectorstore/`, `.env`는 개인 정보(학습 노트, API 키 등)를
  담고 있어 `.gitignore`에 의해 커밋되지 않습니다.
- 노트 내용이 바뀌면 "DB 구축" 셀을 다시 실행해 벡터 DB를 갱신해야
  최신 내용이 답변에 반영됩니다.
- 답변의 첫 문장에 들어가는 "X월 Y일"은 노트 파일의 수정 시각(mtime)을
  기준으로 채워집니다. 파일을 다른 방식(예: git clone, zip 압축 해제)으로
  옮기면 mtime이 바뀌어 날짜가 부정확해질 수 있으니 참고하세요.
