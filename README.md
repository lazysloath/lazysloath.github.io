# @somehowinjoseon · 미디어 킷 — 「어쩌다 조선」

조선 시대 배경 AI 드라마 YouTube 채널 「어쩌다 조선」(@어쩌다조선)의 크리에이터 미디어 킷입니다.
빌드가 필요 없는 정적 페이지라 GitHub Pages에 그대로 올리면 무료로 배포됩니다.

## 파일 구성

| 파일 | 역할 |
| --- | --- |
| `index.html` | 화면(디자인·코드). 보통 수정할 필요 없음 |
| `data.json` | 모든 문구·수치·채널·영상·협업 방식·이메일 (**여기만 고치면 됨**) |
| `README.md` | 이 안내문 |

## 페이지 구성

1. **Hero** — `@somehowinjoseon` · 조선 시대 배경 AI 드라마 · YouTube 「어쩌다 조선」 / 협업 문의하기 · 이메일 복사 · 우측 목차
2. **채널 지표 3칸** — YouTube 구독자 / 누적 조회수 / 업로드 수·주기 (기준일 `updatedAt`)
3. **01 대표 영상** — YouTube 「어쩌다 조선」 대표 영상 6편(썸네일·제목·조회수 배지·업로드일·길이·재생 링크) + YouTube 채널 보기 버튼 + 보조 채널 4종 칩(X·TikTok·Instagram·Facebook)
4. **02 협업 방식** — 브랜드 영상 / AI 툴 실사용 리뷰·비교 / 채널 협업 캠페인 3카드
5. **03 문의 (Work with me)** — 이메일 + 원클릭 복사 + 3줄 체크리스트
6. **Footer** — `© 2026 @somehowinjoseon · Updated 2027-01-02`

우측 상단 **KR / EN** 토글로 한국어·영어 문구를 전환합니다.

## 디자인 톤 (포근한 웜톤)

차가운 순백·파란 포인트를 걷어내고 크림·오트밀·한지 무드로 맞췄습니다.

| 용도 | 색 |
| --- | --- |
| 배경 | `#F2EDE3` |
| 카드 표면 | `#FAF6EE` |
| 보조 표면·칩 | `#EAE2D4` |
| 테두리 | `#E0D6C5` |
| 본문 | `#2D2722` |
| 보조 텍스트 | `#6E6256` |
| 포인트(버튼·아이콘) | `#A65A38` (작은 포인트 글자는 `#8C4A2B`) |

폰트는 Pretendard(CDN)입니다.

## GitHub Pages 올리는 법 (3단계)

1. GitHub에서 새 저장소(Repository)를 만듭니다. 이름은 예: `media-kit`, 공개 범위는 **Public**.
2. 저장소 화면의 **Add file → Upload files**로 이 폴더의 `index.html`, `data.json`, `README.md` 세 파일을 루트에 올리고 **Commit changes**.
3. **Settings → Pages**에서 Source를 **Deploy from a branch**, Branch를 **main / (root)**로 고르고 **Save**. 1~2분 뒤 `https://<GitHub아이디>.github.io/media-kit/` 에서 열립니다.

> 로컬에서 미리 볼 때는 `index.html`을 더블클릭하지 말고, 이 폴더에서 `python3 -m http.server 8000` 실행 후 `http://localhost:8000`으로 여세요. (`index.html`은 `data.json`을 읽어서 화면을 그립니다.)

## data.json 수정 방법 (짧게)

- **문구**는 `{ "ko": "한국어", "en": "English" }` 형식입니다. 해당 언어 값만 고치면 되고, 한 줄 문자열로 바꿔도 그대로 표시됩니다.
- **`updatedAt`**: 지표·영상 기준일. 예: `"2027-01-02"` → 지표 헤더와 푸터에 표시.
- **`email`**: 문의 이메일. 여기 한 곳만 바꾸면 메일 링크·복사 버튼·표시가 모두 바뀝니다.
- **`metrics.items`**: 채널 지표 3칸.
  - `value`에 숫자(예: `1576519`)를 넣으면 콤마가 자동으로 붙습니다.
  - `value`에 `{ "ko": "3.53천 명", "en": "3.53K" }`처럼 문구를 넣어도 됩니다.
  - `note`는 수치 아래 작은 설명입니다.
- **`channels`**
  - 유튜브(`role: "main"`): `"url"`에 채널 주소(`https://www.youtube.com/@...`)가 들어 있습니다. 비우면 “채널 링크 준비 중”으로 표시.
  - 보조 채널: `"visible": true`면 노출, `false`면 숨김. 현재 X·TikTok·Instagram·Facebook 4개 모두 노출 중입니다. `url`이 비면 “준비 중” 칩으로 표시되고, `handle`이 비어 있으면(Facebook) 이름만 표시됩니다.
- **`videos`**: 대표 영상 카드(현재 6편). 각 항목에 `title`, `tag`, `url`(유튜브 링크), `thumbnail`(썸네일 주소), `views`(예: `{ "ko": "조회수 50,329회", "en": "50,329 views" }`), `date`, `duration`을 넣습니다. 카드를 줄이려면 배열에서 항목을 지우세요.
  - 썸네일 주소는 `https://i.ytimg.com/vi/<영상ID>/hq720.jpg` 형식을 씁니다.
- **`services`**: 협업 방식 3카드의 제목·한 줄 설명·설명·태그.
- **`hero` / `sections` / `contact` / `footer`**: 각 영역의 제목·소개 문구.

> 저장은 **UTF-8**, JSON 마지막 항목 뒤에 **쉼표를 남기지 마세요**.
> 공개용 페이지입니다. 실명 등 공개하고 싶지 않은 정보는 넣지 마세요.
