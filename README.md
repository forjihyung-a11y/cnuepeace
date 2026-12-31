# 통일교육 선도대학 사업단 홈페이지 — 연구원용 수정 안내

- 홈페이지 주소: <https://peace.cnue.ac.kr/>
- 소스 저장소: <https://github.com/forjihyung-a11y/cnuepeace>
- 파일은 `index.html`(홈페이지 한 장)과 `README.md`(이 안내) 두 개뿐입니다.
- **홈페이지 내용은 모두 `index.html` 안의 `SITE_DATA` 한 곳에 모여 있습니다.**
  HTML 태그나 디자인은 건드리지 않고, `SITE_DATA` 안의 글자·항목만 고치면
  화면·상단 메뉴·아카이브·신청 폼이 저절로 바뀝니다.

---

## 1. 3분 수정 가이드 (GitHub 웹에서 연필 아이콘만)

1. <https://github.com/forjihyung-a11y/cnuepeace> 를 엽니다. (GitHub 로그인 필요)
2. 파일 목록에서 **`index.html`** 을 클릭합니다.
3. 파일 오른쪽 위(모바일은 연필 아이콘 메뉴)의 **연필 모양 `Edit this file`** 를 클릭합니다.
4. 편집 화면에서 `Ctrl + F` (맥은 `⌘ + F`)를 눌러 **`SITE_DATA`** 를 검색합니다.
   `<script>` 바로 아래에 `const SITE_DATA = { ... };` 가 보입니다.
5. 아래 표를 보고 고칠 값을 찾아 글자만 바꿉니다.
   - 따옴표(`" "`)와 쉼표(`,`)는 지우지 마세요.
   - 항목을 추가하려면 3장의 **복붙용 템플릿**을 해당 목록의 `]` 바로 앞에 붙여넣습니다.
6. 오른쪽 위 초록색 **`Commit changes...`** 버튼을 누릅니다.
   - 커밋 메시지 예: `12월 20일 현장체험 기록 추가`
   - **`Commit changes`** 를 한 번 더 누르면 저장 끝입니다.
7. **1~2분 뒤** <https://peace.cnue.ac.kr/> 를 새로고침해 확인합니다.
   (컴퓨터는 `Ctrl + Shift + R`, 아이폰 Safari는 아래로 당겨 새로고침)

> 잘못 고쳐서 화면 일부가 안 보이면: GitHub 저장소의 **`Commits`** (또는 `History`) 에서
> 직전 커밋을 찾아 **`Revert`** 하거나, 피클에게 "홈페이지 직전 버전으로 되돌려 줘"라고 하면 됩니다.

---

## 2. 무엇을 바꾸려면 어디를 고치나

| 바꾸고 싶은 것 | `SITE_DATA` 안 찾을 곳 | 고칠 값 |
|---|---|---|
| 사업단 이름·단장·최근 수정 날짜 | `site` | `name`, `director`, `deputyDirector`, `researcher`, `org`, `updated` |
| 전화·이메일·주소 (바닥글 문의) | `site` | `phone`, `email`, `address` |
| **메일 접수 버튼이 열 주소** | `site` | `email` (여기에 주소를 넣으면 `메일로 접수하기`가 그 주소로 연결됩니다) |
| 첫 화면 문구·버튼 | `hero` | `eyebrow`, `title`, `titleSub`, `subtitle`, `lead`, `ctas` |
| 상단 메뉴 | `nav` | `id`는 섹션 id 그대로 두고 `label`만 바꾸면 됩니다 |
| 대상별 4카드 (예비교사/현장교사/강원·접경/유학생·시민) | `audience.cards` | `title`, `sub`, `desc`, `links` |
| 1~4단계·계속 지정 발전계획 표 | `about.plan.rows` | `stage`, `name`, `year`, `goal`, `kpi`, `current`, `tbd` |
| **사업단 구성원 (단장·부단장·전임 연구원)** | `about.members` | `kicker`, `title`, `lead`, `list` (`role`, `name`, `org`) |
| 영문 소개 1단락 | `about.en` | `text` |
| 단장 인사 | `greeting` | `quote`, `name`, `role` |
| 프로그램 (신청 폼 선택지도 자동 반영) | `programs.items` | `kind`, `title`, `action`, `meta` |
| 확산 패키지형 자료 나눔 카드 | `materials.packages` | `title`, `summary`, `forWho`, `howTo`, `contact`, `link` |
| 선도대학 모델 활용 안내 문단 | `materials.modelNote` | `text` |
| **사업 기록·영상/VR·공지 아카이브** | `archive.items` | `type`, `date`, `tag`, `title`, `summary`, `link`, `tbd` |
| 설문 | `survey.items` | `title`, `desc`, `href`, `state` |
| 회신 기한 안내 | `apply` | `reply`, `replySub` |
| 신청서 내려받기 버튼 이름·파일명 | `apply.forms` | `label`, `filename` |
| 신청서 양식 내용 자체(.hwp/.docx) | `FORM_FILES` (고정 원본) | 피클에게 "신청서 양식 고쳐 줘"라고 요청 |

### 기억할 규칙 4가지

1. **문장은 큰따옴표로**: `"여기에 문장"`. 문장 안에 따옴표를 쓸 때는 작은따옴표 `'` 를 씁니다.
2. **항목 사이엔 쉼표**: `{ ... },` 처럼 항목 끝에 쉼표를 붙입니다. 목록의 마지막 쉼표는 있어도 괜찮습니다.
3. **아직 모르는 값은 `""`**: 화면에 점선 밑줄 `입력 필요` / `확인 필요` 로 표시됩니다.
4. **확인 전 예시에는 `tbd: true`**: 화면에 `예시 · 확인 필요` 배지가 붙습니다.
   사업단이 확인해 주면 그 줄의 `tbd: true` (또는 `, tbd: true`)를 지우면 배지가 사라집니다.

### 아카이브 `type` 세 가지

| type | 화면 이름 | 쓰임 |
|---|---|---|
| `"record"` | 사업기록 | 행사 1건 = 기록 1건 (특강·포럼·현장체험·캠페인 등) |
| `"video"` | 영상/VR | 영상 1편 = 기록 1건 (KOCW 강의·VR 등) |
| `"notice"` | 공지 | 안내·공고 |

날짜는 `"2026-12-20"` 처럼 적으면 최신순으로 자동 정렬됩니다. 날짜를 모르면 `""` 로 둡니다.
같은 `archive.items` 목록에만 넣으면 `전체 · 사업기록 · 영상/VR · 공지` 탭과 개수도 저절로 바뀝니다.

---

## 3. 복붙용 템플릿

> 넣을 곳: `SITE_DATA` 안의 해당 목록에서 마지막 항목과 `]` 사이.
> 붙여넣은 뒤 글자만 바꾸면 됩니다. (끝의 쉼표는 그대로 둬도 됩니다.)

### ① 새 행사(사업기록) — `archive.items` 안에

```js
      {
        type: "record", date: "2026-12-20", tag: "특강",
        title: "여기에 행사 이름",
        summary: "여기에 행사 설명을 한두 줄로 적습니다.",
        place: "", people: "",
        link: { label: "자세히 보기", href: "" }
      },
```

### ② 새 영상·VR — `archive.items` 안에

```js
      {
        type: "video", date: "2026-12-20", tag: "영상",
        title: "여기에 영상 제목",
        summary: "여기에 영상 설명을 한 줄로 적습니다.",
        link: { label: "영상 보기", href: "https://여기에-영상-주소" }
      },
```

### ③ 새 공지 — `archive.items` 안에

```js
      {
        type: "notice", date: "2026-12-20", tag: "공지",
        title: "여기에 공지 제목",
        summary: "여기에 안내 문장을 적습니다."
      },
```

### ④ 새 자료(확산 패키지) — `materials.packages` 안에

```js
      {
        no: "5", title: "새 자료 이름",
        summary: "무엇인지 한두 줄 설명.",
        forWho: "누가 쓸 수 있나 (대상)",
        howTo: "어떻게 쓰나 (활용법)",
        contact: "사업단 문의",
        link: { label: "내려받기", href: "https://여기에-자료-주소" }
      },
```

### ⑤ 새 프로그램 — `programs.items` 안에

```js
      {
        kind: "교사 연수", title: "새 프로그램 이름", action: "신청",
        meta: ["대상 초·중등 교사", { text: "일정 확인 필요", tbd: true }]
      },
```

> 일정이 아직 정해지지 않은 프로그램은 `action: "안내 예정"` 으로 두세요. 카드 버튼에 ‘안내 예정’이 표시되고,
> 신청 폼의 선택지에는 제목 뒤에 `(운영 예정)` 이 붙습니다. 일정이 확정되면 `action` 을 `"신청"` 으로 바꾸고
> 해당 `tbd: true` 를 지우면 됩니다.

### ⑥ 새 설문 — `survey.items` 안에

```js
      {
        title: "설문 이름", desc: "설문 설명을 한 줄로 적습니다.",
        href: "https://여기에-설문-주소", state: "진행 중"
      },
```

### ⑦ 새 대상 카드 — `audience.cards` 안에 (보통 4개 그대로 두면 됩니다)

```js
      {
        id: "new-card", no: "5",
        title: "새 대상 이름", sub: "한 줄 설명",
        desc: "이 대상에게 보여 줄 안내 문장.",
        links: [
          { label: "프로그램", href: "#programs" },
          { label: "자료 나눔", href: "#materials" }
        ]
      },
```

---

## 4. 자주 묻는 것

- **신청서 양식(.hwp / .docx)은 어떻게 바뀌나요?**
  두 파일은 `index.html` 안 `FORM_FILES` 에 통째로 들어 있습니다(자동 생성 원본).
  양식 내용(항목·문구)을 새로 만들려면 피클에게 "신청서 양식에 ○○ 칸 추가해 줘"라고 하면
  새 `.hwp`·`.docx`를 만들어 넣어 드립니다. 버튼 이름·저장 파일명은 `apply.forms` 에서 바꿉니다.
- **신청 폼으로 실제 접수가 되나요?**
  서버가 따로 없어서, 폼에 쓴 내용은 `메일로 접수하기`(또는 `메일 앱으로 접수하기`)를 누르면
  메일 앱 본문에 담겨 열립니다. 발송은 메일 앱에서 해야 접수가 됩니다.
  `site.email` 에 접수용 주소를 넣어야 메일 앱의 받는 사람에 자동으로 들어갑니다.
- **통일온라인 학습여행 영상 링크를 새 플랫폼 주소로 바꾸려면?**
  KOCW 서비스가 2026년 12월 30일부로 종료되어, 지금은 `archive.items`의 `통일온라인 학습여행` video 항목 2건에
  강원일보 기사 링크가 걸려 있습니다. 새 플랫폼(온국민평생배움터·YouTube 등) 주소가 정해지면 그 두 항목의
  `link: { label: "영상 보기", href: "https://..." }` 줄만 바꾸면 바로 영상 버튼이 열립니다.
- **인쇄·PDF 저장**은 상단 오른쪽 `인쇄·PDF` 버튼(또는 첫 화면의 `인쇄 · PDF 저장`)을 누르면 됩니다.
- **모바일 앱(피클 미니앱)에도 같은 내용이 보이나요?**
  홈페이지 `index.html` 을 그대로 미니앱에 올려 두어, 같은 파일을 고치고 커밋하면 같습니다.
  미니앱 쪽에 바로 반영이 필요하면 피클에게 "미니앱에도 최신 홈페이지 반영해 줘"라고 하면 됩니다.
- **실수로 지웠을 때**: GitHub `Commits` 에서 이전 커밋의 `index.html` 을 열어 복사하거나,
  피클에게 "직전 버전으로 되돌려 줘"라고 하면 됩니다.

---

## 5. 파일 구조 메모 (참고)

- `index.html` 한 파일에 구조(HTML)·디자인(CSS)·내용(SITE_DATA)·동작(JS)이 모두 들어 있습니다.
  외부 이미지·외부 스크립트·외부 글꼴을 쓰지 않아 파일만 복사해도 그대로 열립니다.
- `index.html` 맨 위 주석 → 파일 안내
- `<script>` 맨 위 `const SITE_DATA = { ... };` → **연구원이 고치는 내용 전부**
- `const FORM_FILES = { hwp: "data:...", docx: "data:..." };` → 신청서 양식 파일 원본(고정)
- 그 아래 함수들 → 화면 그리기 코드 (고칠 필요 없음)
