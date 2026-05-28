# AI 뉴스 리포트

관심 주제를 입력하면 AI 트렌드 분석 리포트를 자동 생성하는 대시보드 웹앱입니다.  
HTML · CSS · JavaScript만으로 작성된 단일 파일로, 별도 서버 없이 브라우저에서 바로 실행됩니다.

🔗 **Live Demo**: `https://<your-username>.github.io/<repository-name>/`

---

## 주요 기능

| 기능 | 설명 |
|------|------|
| **관심 주제 입력** | 자유롭게 AI 관련 주제 입력 (최대 200자) |
| **카테고리 선택** | 전체 / LLM / 로보틱스 / AI 안전 / 연구 / 비즈니스 / 이미지 AI |
| **리포트 자동 생성** | 입력 주제 기반으로 제목·핵심 요약·주요 키워드·인사이트 3개 생성 |
| **카드형 리포트 뷰** | 섹션별로 구분된 깔끔한 대시보드 카드 레이아웃 |
| **리포트 히스토리** | `localStorage`에 최대 20개 자동 저장, 새로고침 후에도 유지 |
| **복사 / 다운로드** | 리포트를 클립보드 복사 또는 `.txt` 파일로 저장 |
| **카테고리 자동 감지** | 입력 텍스트의 키워드를 분석해 카테고리 자동 분류 |

---

## 로컬 실행 방법

### 방법 1 — 파일 직접 열기

```bash
# 저장소 클론
git clone https://github.com/<your-username>/<repository-name>.git
cd <repository-name>

# index.html을 브라우저에서 열기 (더블클릭 또는 아래 명령어)
# macOS
open index.html

# Windows
start index.html

# Linux
xdg-open index.html
```

### 방법 2 — 로컬 서버로 실행 (권장)

```bash
# Python 3
python -m http.server 8080

# Node.js (npx 사용)
npx serve .

# 브라우저에서 열기
# http://localhost:8080
```

---

## GitHub Pages 배포 방법

### 1단계 — 저장소 생성 및 푸시

```bash
git init
git add index.html README.md
git commit -m "Initial commit: AI 뉴스 리포트"

# GitHub에서 새 저장소 생성 후
git remote add origin https://github.com/<your-username>/<repository-name>.git
git branch -M main
git push -u origin main
```

### 2단계 — GitHub Pages 활성화

1. GitHub 저장소 페이지 접속
2. **Settings** 탭 클릭
3. 좌측 메뉴에서 **Pages** 선택
4. **Source** → `Deploy from a branch` 선택
5. **Branch** → `main` / `/ (root)` 선택 후 **Save**
6. 약 1~2분 후 `https://<your-username>.github.io/<repository-name>/` 접속

> **참고**: 저장소 이름을 `<your-username>.github.io`로 설정하면  
> `https://<your-username>.github.io`로 직접 접근할 수 있습니다.

---

## 사용 방법

1. **주제 입력** — 왼쪽 사이드바의 텍스트 영역에 관심 AI 주제를 입력합니다.  
   예) `GPT-5 최신 동향`, `자율주행 AI`, `AI 규제 정책`
2. **카테고리 선택** (선택사항) — 주제에 맞는 카테고리 칩을 클릭합니다.
3. **리포트 생성** — `리포트 생성` 버튼을 클릭하거나 `Ctrl + Enter`를 누릅니다.
4. **결과 확인** — 오른쪽 패널에 리포트 카드가 표시됩니다:
   - 📌 **핵심 요약** — 주제 관련 트렌드 분석 요약
   - 🔑 **주요 키워드** — 핵심 키워드 (상위 3개 강조)
   - 💡 **주요 인사이트** — 심층 분석 3가지
5. **저장 및 공유** — `복사` 버튼으로 클립보드 복사, `다운로드` 버튼으로 `.txt` 저장
6. **히스토리 관리** — 사이드바 하단 또는 메인 패널에서 이전 리포트 다시 열기·삭제

---

## 프로젝트 구조

```
.
├── index.html   # 앱 전체 (HTML + CSS + JavaScript 단일 파일)
└── README.md    # 프로젝트 문서
```

---

## 기술 스택

- **HTML5** — 시맨틱 마크업
- **CSS3** — CSS Variables, Grid, Flexbox, 애니메이션
- **Vanilla JavaScript** — 외부 라이브러리 없이 순수 JS
- **localStorage API** — 브라우저 내 리포트 영구 저장
- **Clipboard API** — 원클릭 복사

---

## 라이선스

MIT License
