# 채씨네 소파 · 서버 이관 가이드 (v1.7)

`sofa/index.html` **한 파일**이 정적 모드와 서버 모드로 같이 동작한다. 같은 파일을 그대로 두고, 같은 오리진에 `./api/*`(아래 계약)만 붙이면 서버 모드로 전환된다. 앱은 부팅 때 스스로 판단하므로 HTML을 고칠 필요가 없다.

```
/sofa/
  index.html          ← 앱 전체 (CSS·JS·거실 SVG·소파 SVG 인라인, 외부 파일 0) — 아이들 보기 전용
  PORTING_GUIDE.md    ← 이 문서
/sofa/api/*           ← 서버가 제공 (FastAPI + SQLite 예시는 §6)
/sofa_admin/          ← (선택) 같은 index.html 을 한 번 더 서빙 — 부모 관리자 모드
```

> v1.6은 다시 **단일 파일**이다. 소파 그림은 인라인 SVG `<path>`(실제 일룸 밴쿠버 4인 소파를 카툰으로 그린 벡터)이고, 외부 PNG·`<image>` 태그가 없다. `index.html` 하나만 복사하면 그대로 동작한다(빌드 없음).

## v1.7 변경점 (v1.6.1 → v1.7, 2026-11-30) — `/sofa` 보기 전용 · `/sofa_admin` 관리자 분리 + 차차 말풍선 설정

> **저장 데이터 불변**: 키(`chassiSofa.v1` / 서버 `settings`)·기존 필드(`name`·`photo`·`transform`·`history`)와 `chassiSofa.v14.lights`는 그대로다. **추가된 것은 `children.c.bubble` 한 필드뿐**이고, 옛 백업·옛 서버 state 에 없으면 빈 값(=기본 문구)으로 읽는다. 사진·위치·기록은 한 글자도 초기화하지 않는다.

1. **URL 로 관리자/보기 전용을 나눈다** — 앱 안에 PIN·로그인이 없다.
   - **관리자(`ADMIN_MODE = true`)**: `location.pathname` 이 `/sofa_admin` 으로 시작(`/sofa_admin`, `/sofa_admin/`, `/sofa_admin/index.html`) **또는** 쿼리에 `admin=1`(GitHub Pages·정적 호스팅에서 바로 쓸 수 있는 대체 경로).
   - **보기 전용(기본 `/sofa/`)**: 헤더 ⚙ 설정, 「캐릭터 위치·크기 편집」과 그 패널, 「오늘 자리 확정」·「좌↔우 바꾸기」, 「+ 지난 기록 추가」, 최근 이력의 「수정」·「삭제」를 모두 숨긴다(`[data-admin-only]` + `html.view-only` CSS, 함수 입구에서도 한 번 더 차단).
   - 보기 전용에서도 **오늘 추천/확정 배지, 소파 무대(꼬마전구 On/Off·윤슬/한슬 덩실덩실·차차 말풍선), 마지막 기록, 공평성, 최근 이력(더 보기 포함)** 은 그대로 보이고 눌린다. 드래그·편집은 막는다.
2. **`/sofa_admin` 에서도 기존 `/sofa/api` 백엔드에 자동 연결** — 부팅 시 `./api/health`(= `/sofa_admin/api/health`)를 먼저 시도하고, **경로가 `/sofa_admin` 으로 시작하는데 그 요청이 실패(404)** 하면 `/sofa/api/health` 를 **한 번만** 폴백 시도한다. 성공하면 `API_BASE = '/sofa/api'` 로 바꿔 이후 `state`·`assign`·`settings`·`backup/import` 모두 그 기준으로 호출한다. 덕분에 Nginx 에 `/sofa_admin` 정적 경로만 붙여도 API 복제가 필요 없다.
3. **차차(강아지) 말풍선 한마디** — `children.c.bubble` (문자열, 0~60자). 설정 모달의 「차차 말풍선 한마디」 칸에서 바꾸고, 비우면 기본 문구 `{강아지 이름} 만지지 말고 집중해`(이름이 기본 `시츄`면 `차차 만지지 말고 집중해`)로 보인다. 보기·관리자 양쪽에서 차차를 누르면 저장된 문구가 말풍선으로 나온다. 백업 JSON · `PUT ./api/settings` · `POST ./api/backup/import` 에 `children.c.bubble` 로 함께 실린다.

## v1.6.1 변경점 (v1.6 → v1.6.1, 2026-11-30) — 백업 가져오기 직후 설정 모달·무대 갱신

> **저장 데이터 불변**: 키(`chassiSofa.v1` / 서버 `settings`)·JSON 백업 형식·API 계약은 하나도 바꾸지 않았다. 앱 동작만 고친 패치다.

1. **「가져오기」 직후 설정 모달 얼굴 미리보기·이름이 옛 값으로 남던 버그** — 설정 모달을 연 채 `가져오기`를 하면 `state`만 새 백업으로 바뀌고 모달의 초안(`draftChildren`)·이름 `<input>`은 이전 값이어서 사진이 보이지 않았고, 이어서 「저장」을 누르면 그 옛 초안이 `state`·서버를 덮어써 방금 가져온 사진이 사라졌다. 이제 가져오기 성공 직후 `draftChildren`을 새 `state.children` 복사본으로 바꾸고 이름 입력칸(`[data-name]`)을 다시 채운 뒤 `renderSettingsFaces()`를 부른다.
2. **화면 전역 `state` 가 저장소의 새 state 를 따라가지 않던 문제** — `Store._apply()`/`replaceAll()` 은 `normalize()` 결과를 **새 객체**로 `Store.state` 에 넣는데, 화면 전역 `state` 는 부팅 때 붙든 옛 객체를 계속 가리켰다(정적 모드의 기록 확정·삭제는 `this.state` 를 제자리에서 고쳐 드러나지 않았고, 가져오기·서버 모드에서 드러났다). 이제 `syncFromState()` 첫 줄에서 `Store.state !== state` 면 갈아 끼운 뒤 그린다.
3. **확인·완료 문구에 사진 건수 추가** — `사진 N장 · 기록 M건` 형식. 기록이 0건인 백업(사진·이름만 옮기는 경우)에도 무엇이 들어갔는지 알 수 있다.
4. **`{"ok":true}` 만 오는 서버 응답** — `Store._apply()` 가 `GET ./api/state` 로 다시 읽는 경로는 그대로이며, 두 응답 모양 모두에서 가져오기 후 사진·transform·기록이 유지되는 것을 Playwright(412px)로 검증했다.

## 0. v1.6 변경점 (v1.5 → v1.6) — 실사 누끼 제거, 카툰 SVG 소파

> **저장 데이터 불변 원칙**: `photo`·`name`·`transform`·`history`(= `chassiSofa.v1` / 서버 `settings`)와 `chassiSofa.v14.lights`는 v1.6에서 **한 글자도 건드리지 않는다**. 마이그레이션·키 변경 없음. 좌석 좌표(SEATS)만 새 소파 그림에 맞춰 바뀌므로, 저장된 `dx`/`dy` 오프셋(±12%)은 그대로 적용된다.

1. **v1.5의 실사 누끼 PNG(`sofa-main.png`·`sofa-module.png`)와 `<image>` 태그를 완전히 제거** — `git rm`으로 두 PNG도 저장소에서 삭제하고 단일 `sofa/index.html`로 복귀.
2. **무대 소파 = 카툰 일러스트 SVG** (`<g id="sofa2">` / `<g id="sofaMod">`)
   - 사용자가 보낸 두 사진(`attachments/2026-11-30/1000000627-….jpg`, `1000042080-….jpg`)의 일룸 밴쿠버 4인 소파 형태·비율을 본떠 그린 플랫 카툰을 **경로(path)만** 인라인으로 넣었다(래스터 흔적 0).
   - 색: 따뜻한 오트밀/라이트 베이지그레이 — 밝은 면 `#F7EFDE` / 중간 `#F0E4D0`·`#E4D7C0` / 앞면 `#D7CAB0` / 그늘 `#C3B599` / 다리 `#1E1E21`.
   - **왼쪽 2인 본체** (`<g id="sofa2" transform="translate(43.83,94.01) scale(0.11079)">`, 무대 좌표 x 44~230 · y 100~204): 정면으로 TV를 바라본다. **왼쪽에만** 좌석과 거의 같은 높이의 낮고 납작·넓적한 볼스터형 팔걸이가 있고 **오른쪽에는 팔걸이가 없다**. 등받이 쿠션 2분할, 두툼한 방석 2개, 얇은 하부 베이스, 슬림 블랙 사선 다리.
   - **오른쪽 1인 ㄱ자 모듈** (`<g id="sofaMod" transform="translate(234.49,129.31) scale(0.08917)">`, 무대 좌표 x 244~336 · y 130~228): 시계 90° 돌린 3/4 뷰 — **등받이는 오른쪽(바깥)**, **낮고 넓적한 팔걸이는 TV 쪽(앞/아래)**, **좌석은 왼쪽(거실 안쪽)을 향하고**, 블랙 슬림 다리로 서 있다.
   - 두 조각은 **바운딩 박스가 겹치지 않는다**(2인 본체 x≤230, 모듈 x≥244). 바닥 그림자도 두 덩어리로 나눠 각각 아래에 둔다(`cx 137` / `cx 290`).
3. **좌석 좌표 = 카툰 소파 방석 중앙**
   - `SEATS = { left (0.2895, 0.5758), right (0.4789, 0.5758), module (0.7263, 0.6136) }` — 창가 방석 중심(x≈110) · 안쪽 방석 중심(x≈182) · 모듈 좌석 중심(x≈276).
   - `.avatar` 폭 15.5% 그대로. 캐릭터 발끝이 방석 앞면에 닿아 '앉은' 모습이 된다.
4. **그대로 유지**: 유광 밝은 회색 대리석 아트월, 회색 포세린 타일 바닥, 천장 꼬마전구만 On/Off(`chassiSofa.v14.lights`), 이름표 없는 무대, 2등신 아담한 몸통, 덩실덩실 댄스, 차차 말풍선, 좌↔우 바꾸기.

## 0-0. v1.5 변경점 (v1.4 → v1.5) — 실사 소파 사진 (v1.6에서 되돌림, 기록용)


> **저장 데이터 불변 원칙**: `photo`·`name`·`transform`·`history`(= `chassiSofa.v1` / 서버 `settings`)는 v1.5에서 **한 글자도 건드리지 않는다**. 마이그레이션·키 변경 없음. 좌석 좌표(SEATS)만 사진에 맞춰 바뀌므로, 저장된 `dx`/`dy` 오프셋(±12%)은 그대로 적용된다.

1. **실제 일룸 밴쿠버 소파 정면 사진을 무대에 얹음** (`sofa/sofa-main.png`, 925×286 RGBA)
   - 사용자가 잘라 준 정면 사진(`attachments/2026-11-30/1000000625-….jpg`)에서 배경 흰색을 제거: 흰색·중성색 플러드필(테두리에서 연결된 영역만) → 경계 3px는 밝기·색온도로 알파 페더 → 행/열 실루엣 정리 → 알파 모폴로지 클로징(3px)으로 톱니 제거.
   - SVG 안에서 `<image href="sofa-main.png" x="48" y="116.34" width="290" height="89.66" preserveAspectRatio="none"/>` — 벽 22~184 / 바닥 185~264 위, 다리 끝(y≈206)이 바닥 앞쪽에 닿는다.
   - 실제 소파의 **낮고 넓적한 팔걸이·아담한 등받이·슬림 블랙 다리**가 사진 그대로 살아난다(SVG 기둥·높은 등받이 제거).
2. **오른쪽 앞 ㄱ자 1인 모듈** (`sofa/sofa-module.png`, 318×276 RGBA)
   - 같은 컷아웃에서 **왼쪽 팔걸이+왼쪽 방석 블록(원본 x 0~455)** 을 잘라 **좌우 반전** → 오른쪽에 낮은 팔걸이가 오는 1인 모듈이 된다(가운데 방석 이음새가 모듈의 왼쪽 끝).
   - 모듈 왼쪽 끝 12px은 알파를 페이드해 2인 본체에 자연스럽게 붙고, 가로를 **0.70로 압축**(455→318)해 ㄱ자로 꺾여 앞으로 나온 모습을 만든다.
   - `<image href="sofa-module.png" x="272" y="145.7" width="104" height="90.26"/>`. 2인 본체의 오른쪽 팔걸이는 모듈 뒤로 들어가므로 따로 자르지 않는다(실제 거실 배치와 같다).
3. **좌석 좌표 = 사진 위 실제 방석 중앙**
   - `SEATS = { left (0.367, 0.580), right (0.642, 0.580), module (0.828, 0.621) }` — 왼쪽/오른쪽 방석 중앙, 모듈 방석 중앙.
   - `.avatar` 폭 17% → **15.5%**(사진 소파가 낮아져 캐릭터가 소파를 덮지 않게). 캐릭터 발끝이 방석 앞단에 닿아 '앉은' 모습이 된다.
4. **소파 그림 위 이름표 제거**
   - `#stage` 안의 `.tag` pill(`윤슬`·`한슬`·`시츄`)과 `renderAvatar`의 이름표 갱신, 관련 CSS를 모두 삭제. 편집 패널 탭·기록·공평성·추천 배지의 이름은 그대로.
5. **유광 밝은 회색빛 대리석 아트월 (금 간 선 제거)**
   - v1.4의 결 8줄·판 이음새·`#marbleSoft` 번짐을 전부 삭제. `#F8F8F7 → #EDEDEB → #E4E4E2 → #DBDBD9` 그라데이션 + 사선 하이라이트 3줄·어두운 경계 3줄(`filter#sheenBlur`, stdDeviation 6.5) + 천장 반사광 `#ceilSpill`(위→아래로 사라짐) + 하단 음영 `#wallFoot`만 남긴다.
   - 바닥은 v1.4의 회색 포세린 타일 원근 줄눈 그대로.
6. **천장은 꼬마전구만 On/Off**
   - 가로 코브 조명줄(`rect.cove` + `.cove` CSS) 삭제. 전구 5개만 켜짐(`#FFE6A0`+후광)/꺼짐(`#E2DFD7`, 후광 0). `.warmth`는 opacity **.55**로 낮춰 사진 소파 색이 뜨지 않게.
   - 전구 그룹 포커스: UA 기본 5px 포커스 고리가 천장 띠 전체(380×36)에 그려지던 문제 → `#bulbs:focus{outline:none}`, 키보드 포커스는 전구 알맹이 테두리(`.bulb` stroke)로 표시.
7. **카툰 몸통을 얼굴 대비 더 작고 아담하게 (2등신)**
   - 얼굴 원 44% → **52%** (`FACE_BOX a/b = [24,5,52,52]`, `c = [24,4,52,52]`), 몸통·팔·다리·스커트/반바지를 그만큼 축소(어깨 y=55, 팔 길이 10, 발 y≈86).
   - 어깨 회전축 `.arm-l` **38px 55.5px** / `.arm-r` **62px 55.5px** (`transform-box:view-box`). 덩실덩실 댄스·시츄 말풍선·개 까딱은 v1.4와 동일하게 동작.

## 0-1. v1.4 변경점 (v1.3 → v1.4) — 거실 디테일 + 인터랙션

> **저장 데이터 불변 원칙**: 업로드한 `photo`, `name`, `transform`, `history`(=`chassiSofa.v1` / 서버 `settings`)는 v1.4에서 **한 글자도 건드리지 않는다**. 새로 생기는 저장값은 천장 불 상태 하나뿐이고, 그것도 **별도 키**(`chassiSofa.v14.lights`)에만 쓴다.

1. **거실 배경 = 실제 거실 사진 반영 (SVG, viewBox 380×264)**
   - 세로 구역: **천장 0~22** (코브 조명 라인 y=20.2) / **대리석 아트월 22~186** / **포세린 타일 바닥 186~264**.
   - 벽: `#FBFAF9 → #E5E5E2` 화이트·라이트그레이 그라데이션 + `filter#marbleSoft`(feGaussianBlur 4.5)로 번진 결 3줄 + 날카로운 결 8줄 + 판 이음새(가로 y=104, 세로 x=252).
   - 바닥: `#F5F4F1 → #E2E2DE` + **원근 줄눈** — 가로 5줄(y=195·206·220·238·260, 아래로 갈수록 간격↑), 세로 6줄(소실점 (190,186)에서 아래로 부챗살). 줄눈색 `#D1D2CE`.
2. **천장 꼬마전구 On/Off**
   - `<g id="bulbs" role="button" tabindex="0" aria-pressed="true" aria-label="천장 꼬마전구 불 끄기">` 안에 전구 5개(줄 + 후광 + 전구). 누를 수 있는 판은 무대 위쪽 **x 0~380 · y 0~36**(투명 rect, `pointer-events:all`).
   - 클릭/터치/Enter/Space → `stage.classList` 가 `lights-on` ↔ `lights-off`. 켜짐: 전구 `#FFE6A0` + 후광 + `.warmth`(따뜻한 오버레이 opacity 1). 꺼짐: 전구 `#E2DFD7` + 후광 0 + `.calm`(차분한 회색빛 opacity 1).
   - 상태는 `localStorage['chassiSofa.v14.lights']` = `"1"`/`"0"` (없으면 켜짐). 서버 `settings`와 무관하므로 API·DB 변경 없음.
3. **보기 모드에서 캐릭터 클릭(드래그는 여전히 금지)**
   - `.stage:not(.edit-on) .avatar{pointer-events:auto;cursor:pointer}` — 보기 모드에서도 탭은 받는다. `bindDrag`의 `pointerdown`은 `panelOpen`(편집 모드)일 때만 드래그를 시작하므로 **보기 모드에서는 좌표가 절대 바뀌지 않는다**.
   - 보기 모드에서 10px 넘게 문지른 경우는 탭으로 치지 않는다(`data-tap-moved`) → 실수로 문질러도 댄스가 터지지 않음. 편집 모드에서는 클릭 재미요소를 끄고 끌기·선택만.
   - **윤슬(a)·한슬(b) 탭** → `.char-dance` 1.85초. 몸통 랩퍼 `.anim` 이 `danceBob`(1.8s, 위아래 -15% + 좌우 ±4% + 기울기), 양팔은 어깨 기준 그룹(`.arm-l` origin 33.5px 58px / `.arm-r` 66.5px 58px, `transform-box:view-box`)으로 `armSwingL/R`(0.45s × 4회, 최대 ±56°). 저장된 `rotate`는 바깥 `.char`에 있어 댄스와 섞이지 않는다.
   - **시츄(c) 탭** → `#chachaBubble`(`role="status" aria-live="polite"`)이 1인 모듈 등받이 위에서 2.5초 표시. 문구는 **「차차 만지지 말고 집중해」**(강아지 이름이 기본값 `시츄`면 `차차`로 부른다. 이름을 바꾸면 그 이름으로). 강아지는 `.char-bob`으로 살짝 까딱.
4. **소파 비율 한 번 더 낮춤 (정면 높이)**
   - 등받이: y=50/h=36 → **y=64/h=24**, 등받이 쿠션 y=66/h=20 (대리석·창가가 시원하게 드러남).
   - 왼쪽 팔걸이: 기둥형(46,70,30×84) 제거 → **넓적한 팔받침(34,78,52×18)** + 낮은 옆판(42,88,38×52). 팔받침 상단(78)은 등받이 상단(64)보다 14 아래, 좌석 쿠션(84)보다 6 위.
   - 좌석 쿠션·1인 모듈·좌석 좌표는 그대로(`left (0.287,0.421)` / `right (0.571,0.421)` / `module (0.813,0.625)`) → 저장된 `transform`이 그대로 맞는다.

## 0-2. v1.3 변경점 (v1.2 → v1.3)

1. **등록된 사진 클릭 → 회전·크롭 다시 맞추기**
   - 설정(`아이들 이름과 얼굴`)에서 **이미 사진이 있는 원형 얼굴(`.ce-face`)을 누르면** 파일을 다시 고르지 않고 저장된 `photo`(256×256 data URL)로 크롭 모달이 바로 열린다(제목 `… 사진 · 다시 맞추기`). 같은 동작의 `사진 조정` 버튼도 사진이 있을 때만 보인다.
   - 사진이 없는 캐릭터는 예전처럼 `사진 선택`(파일 고르기)으로 연결된다.
   - 이미 원형으로 잘린 사진을 회전해도 가운데 원은 내접원이라 항상 사진으로 덮이고, 저장 시 바깥은 `#F7F1E6` 배경으로 다시 채운다(모서리 픽셀 `[248,242,230]` 확인). 세부 회전 +20° → 저장본 경계선 -19.65°.
2. **한슬 = 남자아이 카툰 몸통 / 윤슬 = 여자아이 카툰 몸통**
   - `b`(한슬): 스카이블루 맨투맨(`#8FD0EA`) + 데님 반바지(`#5C7FA8`) + 흰 스니커즈, 기본 머리도 짧은 남자아이 머리(양갈래·노랑 치마 제거).
   - `a`(윤슬): 민트 원피스 + 라벤더 가디건 + 플레어 스커트(`#B0A3DE`) + 단정한 맨다리/메리제인.
   - 몸통 SVG만 바뀌고 저장된 `photo`·`name`·`transform`·`history`는 손대지 않는다(사진 얼굴은 그대로 붙는다).
3. **소파 비율을 실제 거실 사진에 맞춤**
   - 왼쪽 팔걸이: 위로 솟은 기둥(y=44) → 좌석보다 살짝만 높은 낮고 넓은 쿠션형(상단 y=62).
   - 등받이: y=38 → y=50, 쿠션 높이 44 → 31 (벽 여백이 넓어짐).
   - 2인 본체 좌석 폭 92 → 98, 좌석 간격 8 → 8(중심 0.287 / 0.571).
   - 1인 모듈: `x=276, y=114`로 오른쪽·앞으로 띄워 독립 모듈로 보이게 하고 시츄 좌표를 `module (0.813, 0.625)`로 이동.
4. **새로고침 시 캐릭터가 한 바퀴 도는 문제 수정**
   - `.avatar`·`.char`의 `transition`을 상시 → **`.seat-anim` 클래스일 때만**(좌석 left/top 0.46s, 회전 0.3s)으로 바꿨다. 첫 렌더·슬라이더·드래그는 즉시 반영.
   - `.seat-anim`은 **「좌↔우 바꾸기」를 누를 때만** 760ms 동안 붙였다 떨어진다.
   - `rotate`는 저장값도 `-180~+180`으로 **정규화**(클램프 아님): `300° → -60°`, `200° → -160°`.

## 0-3. v1.2 변경점 (v1.1 → v1.2) — 실기기 QA 피드백 3건

1. **편집 패널 세로 스크롤 시 슬라이더 값이 휙 바뀌는 문제**
   - `<input type=range>`는 `pointer-events:none`으로 두고, 그 위에 `.sl-touch` 판(`touch-action:pan-y`)을 깐다. 값은 **가로 우세 + 4px 이상** 움직였을 때만 바뀌고, 세로로 끌면 페이지(또는 시트) 스크롤만 된다. 트랙을 톡 쳐도 값이 튀지 않는다(이전에는 톡 치면 그 위치로 점프했다).
   - 모든 슬라이더(크기·회전·좌우·위아래 / 크롭 확대·회전) 옆에 **−·+ 스텝 버튼**을 두어 1칸씩 정확하게 맞출 수 있다.
   - 소파 위 캐릭터 직접 드래그는 편집 모드에서만, 임계치를 **10px**(v1.1은 5px)로 올려 실수 터치를 줄였다.
2. **`↺ -90°` / `↻ +90°` 정각(90° 배수) 스냅**
   - 현재 각도와 무관하게 `floor(각도/90)*90+90`(↻) / `ceil(각도/90)*90-90`(↺)으로 맞춘다. 예: `15°`에서 ↻ → **90°**, `15°`에서 ↺ → **0°**, `-135°`에서 ↻ → **-90°**.
   - `0° 정보`(정면) 버튼을 추가해 언제든 `0°`로 복귀. 미세 조정은 세부 각도 슬라이더로 한다. 크롭 모달의 ↺/↻도 같은 규칙.
3. **사진 업로드(원형 크롭) 세부 회전**
   - 크롭 모달에 세부 회전 슬라이더 `-180° ~ +180°`(1° 단위) + `0° 정보` 버튼 추가. 확대 슬라이더도 같은 터치 안전장치 적용.
   - 회전값은 미리보기 캔버스와 저장 `256×256` JPEG에 같은 변환(`paintCrop`)으로 적용된다(검증: 12° 저장본 경계선 각도 -12.09°, 미리보기 -11.98°).

## 0-4. v1.1 변경점 (v1.0 → v1.1)

- **카툰 몸통 캐릭터**: 동그란 얼굴 대신 소파에 앉은 몸통 SVG(윤슬=민트/연보라, 한슬=코랄/노랑, 시츄=복슬 강아지) 위에 **얼굴 원(마스크)만** 사진 또는 기본 얼굴을 얹는다. 회전·크기는 몸통+얼굴 전체에 적용된다.
- **사진 원형 크롭**: `사진 선택` → 크롭 모달(확대 1.0~4.0x, 드래그 이동, ↺/↻ 90° 회전) → 「적용」 시 **256×256 JPEG(원형 영역만, 바깥은 `#F7F1E6` 배경)** 로 저장.
- **transform 범위**: `dx`·`dy`는 **±12%**(자리 중심 기준), `rotate`는 **±180°**. 저장된 값이 범위를 벗어나 있으면 불러올 때 잘라 낸다.
- **편집 모드**: 보기 모드에서는 캐릭터 드래그가 잠기고(`pointer-events:none`), 「캐릭터 위치·크기 편집」을 켰을 때만 5px 임계치로 드래그된다. 편집 중에는 소파 그림이 앱바 아래에 `position:fixed`로 고정되고 그 아래 패널을 스크롤한다.
- **회전 조작**: `↺ -90°` / `↻ +90°` 버튼 + 세부 각도 슬라이더(-180~+180, 1°).
- **좌↔우 바꾸기**: 새 자리 중심 + 미세 오프셋(±6%)으로 정돈해 소파 끝으로 날아가지 않는다.

## 1. 모드 자동 감지

| 조건 | 모드 | 저장 위치 | 화면 배지 |
|---|---|---|---|
| `file://` | 정적 | `localStorage['chassiSofa.v1']` | `이 기기` |
| `GET ./api/health` 200 (타임아웃 1.8초) | 서버 | `./api/*` | `서버` |
| `/sofa_admin…` 이고 `./api/health` 실패 → `GET /sofa/api/health` 200 | 서버 | `/sofa/api/*` | `서버` |
| health 404·실패·타임아웃 (예: `chaeci.github.io`) | 정적 | `localStorage` | `이 기기` |

- `health` 응답 본문이 `{"ok":false}` 이면 정적 모드로 남는다.
- 서버 모드에서 `./api/state` 가 실패하면 정적 모드로 폴백한다(기존 localStorage 자료 유지).
- 정적 모드에서 `./api/health` 404는 브라우저 콘솔에 네트워크 오류 한 줄을 남긴다(정상 동작).
- **v1.7 폴백은 `/sofa_admin` 경로에서만** 일어나고 **딱 한 번**이다. `/sofa` 는 예전처럼 `./api` 만 본다.

## 2. 데이터 모델 (`settings`)

```jsonc
{
  "children": {
    "a": { "name": "윤슬", "photo": null,
           "transform": { "dx": 0, "dy": 0, "scale": 1, "rotate": 0 } },
    "b": { "name": "한슬", "photo": null,
           "transform": { "dx": 0, "dy": 0, "scale": 1, "rotate": 0 } },
    "c": { "name": "시츄", "photo": null,
           "transform": { "dx": 0, "dy": 0, "scale": 0.88, "rotate": 0 },
           "bubble": "오늘은 윤슬이가 창가! 한슬아 내일은 네 차례야" }
  },
  "history": [
    { "date": "2026-11-30", "left": "b", "right": "a" },
    { "date": "2026-11-29", "left": "a", "right": "b" }
  ]
}
```

| 키 | 설명 |
|---|---|
| `children.a` | 큰애. `2인 본체`의 왼쪽(창가)·오른쪽(안쪽) 자리를 번갈아 쓴다. |
| `children.b` | 작은애. a와 반대 자리. |
| `children.c` | 강아지(기본 이름 `시츄`). **항상 오른쪽 앞 ㄱ자 1인 모듈**에 앉는다. 자리 교대와 무관. |
| `photo` | `data:image/jpeg;base64,...` (256×256, 크롭 모달이 원형 영역만 canvas로 렌더). `null`이면 기본 캐릭터 얼굴. |
| `transform` | 캐릭터를 소파 위 어디에 얼마 크기·회전으로 얹을지. **자리(좌석)가 아니라 캐릭터에 붙는 값**이라 좌↔우 교대해도 각자 값이 따라간다. |
| `children.c.bubble` | (v1.7) 차차 말풍선에 나갈 그날의 한마디. **문자열 0~60자**, 없거나 빈 문자열이면 기본 문구 `{강아지 이름} 만지지 말고 집중해`. a·b 에는 쓰지 않는다(있어도 무시). |
| `history[].left/right` | 그날 `창가(left)`·`안쪽(right)`에 앉은 캐릭터 id. `date`는 `YYYY-MM-DD`, 하루 1건(같은 날짜는 덮어쓰기). |

### transform 단위 (서버에서도 그대로 보관)

| 필드 | 범위 | 단위 | 기본값 |
|---|---|---|---|
| `dx` | -12 … 12 | 무대 폭의 % (오른쪽 +) | 0 |
| `dy` | -12 … 12 | 무대 높이의 % (아래 +) | 0 |
| `scale` | 0.5 … 2.2 | 배율 | a·b = 1, c = 0.88 |
| `rotate` | -180 … 180 | 도(°), 몸통+얼굴 전체 회전 | 0 |

무대(viewBox 380×264)에서 기본 좌석 중심은 `left (0.287, 0.421)`, `right (0.571, 0.421)`, `module (0.813, 0.625)` 비율이다. 화면 좌표는 `x% = 좌석x*100 + dx`, `y% = 좌석y*100 + dy`, CSS는 `translate(-50%,-50%) scale(scale)` + 몸통 컨테이너 `rotate(rotate)`.

- `dx`·`dy`는 좌석 중심에서 ±12%까지만 저장·렌더된다(서버에 옛 ±30 값이 있어도 불러올 때 클램프).
- 「좌↔우 바꾸기」는 자리만 바꾸고 오프셋은 ±6%로 정돈한다.

### 규칙

- **오늘 추천** = 오늘 이전 날짜 중 가장 최근 기록의 반대. `recommend(today) = { left: last.right, right: last.left }`, 기록이 없으면 `{left:'a', right:'b'}`.
- **공평성** = 전체 이력에서 캐릭터별 `창가`/`안쪽` 횟수 합계.
- 백업 JSON = 위 `children` + `history` (+ `app`, `version`, `exportedAt`).

## 3. API 계약

모든 경로는 앱 기준 상대경로(`./api/...`)다. JSON UTF-8, 인증은 서버 정책에 맡긴다(가족용이면 `/소파` 앞단 암호·세션으로 충분).

| 메서드 | 경로 | 요청 | 응답 |
|---|---|---|---|
| GET | `./api/health` | – | `{"ok":true,"mode":"server","version":"1.7"}` |
| GET | `./api/state` | – | `{"ok":true,"state":{"children":{…},"history":[…]}}` (`children.c.bubble` 포함) |
| GET | `./api/today` | – | `{"ok":true,"date":"2026-11-30","assignment":{"left":"b","right":"a"}\|null,"recommendation":{"left":"b","right":"a"},"last":{"date":"2026-11-29","left":"a","right":"b"}\|null,"counts":{"a":{"win":1,"inn":1},"b":{"win":1,"inn":1}}}` |
| POST | `./api/assign` | `{"date":"2026-11-30","left":"b","right":"a"}` | `{"ok":true,"state":{…}}` |
| DELETE | `./api/history/{date}` | – | `{"ok":true,"state":{…}}` |
| PUT | `./api/settings` | `{"children":{"a":{…},"b":{…},"c":{…,"bubble":"한마디"}}}` | `{"ok":true,"state":{…}}` |
| POST | `./api/backup/import` | `{"children":{…},"history":[…]}` (`children.c.bubble` 포함 가능) | `{"ok":true,"state":{…}}` |

- `children.c.bubble` 는 **별도 엔드포인트가 아니라 `children` 안에 실려** 온다. 서버는 `children` 을 통째로 저장·반환하기만 하면 되고, 모르는 필드를 버리면 말풍선도 같이 사라진다(보존할 것).

- 앱은 변경 응답에 `state`가 있으면 그대로 쓰고, 없으면 `GET ./api/state`로 다시 읽는다. 즉 `{"ok":true}`만 돌려줘도 동작한다.
- `history`는 항상 **날짜 내림차순**으로 내려주면 화면과 순서가 일치한다.
- `children`은 객체(`a`,`b`,`c`) 또는 배열(`[a,b,c]`) 모두 허용된다.

## 4. `/소파` 연동용 조회

다른 앱(가족 대시보드, 아침 브리핑 등)에서 오늘 자리만 필요하면 `GET ./api/today` 하나면 된다.

```bash
curl -s https://내서버/sofa/api/today
```

```json
{"ok":true,"date":"2026-11-30",
 "assignment":{"left":"b","right":"a"},
 "recommendation":{"left":"b","right":"a"},
 "last":{"date":"2026-11-29","left":"a","right":"b"},
 "counts":{"a":{"win":1,"inn":1},"b":{"win":1,"inn":1}}}
```

`assignment`가 `null`이면 아직 오늘 확정 전이고, `recommendation`이 그때 눌러야 할 자리다.

## 5. SQLite 스키마

```sql
CREATE TABLE IF NOT EXISTS children (
  id         TEXT PRIMARY KEY,          -- 'a' | 'b' | 'c'
  name       TEXT NOT NULL,
  photo      TEXT,                      -- data:image/jpeg;base64,... (256x256) 또는 NULL
  dx         REAL NOT NULL DEFAULT 0,   -- 무대 폭 %
  dy         REAL NOT NULL DEFAULT 0,
  scale      REAL NOT NULL DEFAULT 1,
  rotate     REAL NOT NULL DEFAULT 0,
  sort       INTEGER NOT NULL DEFAULT 0,
  bubble     TEXT NOT NULL DEFAULT '',  -- v1.7: children.c(차차) 말풍선 한마디 (0~60자, ''=기본 문구)
  updated_at TEXT NOT NULL
);

CREATE TABLE IF NOT EXISTS history (
  date        TEXT PRIMARY KEY,         -- 'YYYY-MM-DD'
  left_child  TEXT NOT NULL REFERENCES children(id),   -- 창가
  right_child TEXT NOT NULL REFERENCES children(id),   -- 안쪽
  updated_at  TEXT NOT NULL
);

-- 공평성·최근 이력 조회용
CREATE INDEX IF NOT EXISTS idx_history_date_desc ON history(date DESC);
```

초기값:

```sql
INSERT OR IGNORE INTO children(id,name,dx,dy,scale,rotate,sort,updated_at) VALUES
 ('a','윤슬',0,0,1,0,0,datetime('now')),
 ('b','한슬',0,0,1,0,1,datetime('now')),
 ('c','시츄',0,0,0.88,0,2,datetime('now'));
```

> **v1.7 기존 DB 마이그레이션** — 이미 `sofa.db` 가 있으면 아래 한 줄만 실행한다(새 DB는 위 CREATE 에 이미 포함).
>
> ```sql
> ALTER TABLE children ADD COLUMN bubble TEXT NOT NULL DEFAULT '';
> ```
>
> 컬럼을 늘리기 싫으면 `kv(key TEXT PRIMARY KEY, value TEXT)` 같은 테이블에 `chacha_bubble` 로 보관하고 `read_state()` 에서 `children.c.bubble` 로 실어 보내도 계약은 같다. **필드를 빠뜨려도 앱이 깨지지는 않고 기본 문구가 나온다**, 다만 그동안 설정한 말풍선은 저장되지 않는다.

## 6. FastAPI + SQLite 예시

```python
# pip install fastapi uvicorn
import sqlite3
from datetime import date
from pathlib import Path
from fastapi import FastAPI, HTTPException
from fastapi.responses import FileResponse
from fastapi.staticfiles import StaticFiles
from pydantic import BaseModel

DB = Path(__file__).with_name("sofa.db")
app = FastAPI()

def db():
    c = sqlite3.connect(DB)
    c.row_factory = sqlite3.Row
    return c

DEFAULTS = {"a": "윤슬", "b": "한슬", "c": "시츄"}

def read_state() -> dict:
    with db() as c:
        rows = c.execute("SELECT * FROM children ORDER BY sort").fetchall()
        kids = {}
        for r in rows:
            kid = {"name": r["name"], "photo": r["photo"],
                   "transform": {"dx": r["dx"], "dy": r["dy"],
                                 "scale": r["scale"], "rotate": r["rotate"]}}
            if r["id"] == "c":
                # v1.7: bubble 컬럼이 없거나(마이그레이션 전) 비었으면 빈 문자열
                kid["bubble"] = (r["bubble"] if "bubble" in r.keys() else "") or ""
            kids[r["id"]] = kid
        for cid, name in DEFAULTS.items():
            kid = {"name": name, "photo": None,
                   "transform": {"dx": 0, "dy": 0, "scale": 1 if cid != "c" else 0.88, "rotate": 0}}
            if cid == "c":
                kid["bubble"] = ""
            kids.setdefault(cid, kid)
        hist = [{"date": r["date"], "left": r["left_child"], "right": r["right_child"]}
                for r in c.execute("SELECT * FROM history ORDER BY date DESC")]
    return {"children": kids, "history": hist}

@app.get("/sofa/api/health")
def health():
    return {"ok": True, "mode": "server", "version": "1.7"}

@app.get("/sofa/api/state")
def state():
    return {"ok": True, "state": read_state()}

@app.get("/sofa/api/today")
def today():
    s = read_state()
    t = date.today().isoformat()
    hist = s["history"]
    now = next((h for h in hist if h["date"] == t), None)
    before = [h for h in hist if h["date"] < t]
    rec = {"left": before[0]["right"], "right": before[0]["left"]} if before else {"left": "a", "right": "b"}
    counts = {k: {"win": 0, "inn": 0} for k in ("a", "b")}
    for h in hist:
        if h["left"] in counts: counts[h["left"]]["win"] += 1
        if h["right"] in counts: counts[h["right"]]["inn"] += 1
    return {"ok": True, "date": t,
            "assignment": {"left": now["left"], "right": now["right"]} if now else None,
            "recommendation": rec, "last": hist[0] if hist else None, "counts": counts}

class AssignIn(BaseModel):
    date: str
    left: str
    right: str | None = None

@app.post("/sofa/api/assign")
def assign(body: AssignIn):
    if body.left not in ("a", "b"):
        raise HTTPException(400, "left must be a or b")
    right = body.right if body.right in ("a", "b") else ("b" if body.left == "a" else "a")
    with db() as c:
        c.execute("INSERT INTO history(date,left_child,right_child,updated_at) VALUES(?,?,?,datetime('now')) "
                  "ON CONFLICT(date) DO UPDATE SET left_child=excluded.left_child, "
                  "right_child=excluded.right_child, updated_at=excluded.updated_at",
                  (body.date, body.left, right))
    return {"ok": True, "state": read_state()}

@app.delete("/sofa/api/history/{d}")
def drop(d: str):
    with db() as c:
        c.execute("DELETE FROM history WHERE date=?", (d,))
    return {"ok": True, "state": read_state()}

class SettingsIn(BaseModel):
    children: dict

@app.put("/sofa/api/settings")
def settings(body: SettingsIn):
    with db() as c:
        for cid, v in body.children.items():
            tr = v.get("transform") or {}
            # v1.7: 차차(a·b 는 빈 값) 말풍선 한마디 — children 을 통째로 저장해야 설정이 산다
            bubble = str(v.get("bubble") or "")[:60] if cid == "c" else ""
            c.execute("INSERT INTO children(id,name,photo,dx,dy,scale,rotate,sort,bubble,updated_at) "
                      "VALUES(?,?,?,?,?,?,?,?,?,datetime('now')) "
                      "ON CONFLICT(id) DO UPDATE SET name=excluded.name, photo=excluded.photo, "
                      "dx=excluded.dx, dy=excluded.dy, scale=excluded.scale, rotate=excluded.rotate, "
                      "bubble=excluded.bubble, updated_at=excluded.updated_at",
                      (cid, v.get("name") or DEFAULTS.get(cid, "아이"), v.get("photo"),
                       tr.get("dx", 0), tr.get("dy", 0), tr.get("scale", 1), tr.get("rotate", 0),
                       {"a": 0, "b": 1, "c": 2}.get(cid, 9), bubble))
    return {"ok": True, "state": read_state()}

class ImportIn(BaseModel):
    children: dict
    history: list

@app.post("/sofa/api/backup/import")
def backup_import(body: ImportIn):
    with db() as c:
        c.execute("DELETE FROM history")
        for h in body.history:
            c.execute("INSERT OR REPLACE INTO history(date,left_child,right_child,updated_at) "
                      "VALUES(?,?,?,datetime('now'))", (h["date"], h["left"], h["right"]))
    settings(SettingsIn(children=body.children))
    return {"ok": True, "state": read_state()}

# 정적 파일: 반드시 API 라우트 뒤에 마운트 (API가 먼저 잡히도록)
app.mount("/sofa", StaticFiles(directory="/srv/sofa", html=True), name="sofa")
# v1.7: 관리자는 같은 파일·같은 폴더를 /sofa_admin 에 한 번 더 마운트(API 복제 없음 — 앱이 /sofa/api 로 폴백)
app.mount("/sofa_admin", StaticFiles(directory="/srv/sofa", html=True), name="sofa_admin")
```

nginx 예시(같은 오리진·상대경로 유지) — **v1.7 은 `/sofa_admin` 블록만 한 줄 더** 붙이면 된다. 같은 정적 폴더(`/srv/sofa`)를 그대로 서빙하고, API 는 앱이 `/sofa/api` 로 폴백해 부른다(백엔드 복제 없음).

```nginx
# 아이들 보기 전용
location /sofa/ {
    alias /srv/sofa/;
    index index.html;
    try_files $uri $uri/ /srv/sofa/index.html;
}

# 부모 관리자 (v1.7) — /sofa 와 같은 정적 폴더
location = /sofa_admin { return 301 /sofa_admin/; }
location /sofa_admin/ {
    alias /srv/sofa/;
    index index.html;
    try_files $uri $uri/ /srv/sofa/index.html;
}

# 백엔드 (FastAPI) — /sofa_admin 에서도 여기로 폴백된다
location /sofa/api/ {
    proxy_pass http://127.0.0.1:8000;
    proxy_set_header Host $host;
}
```

- `alias` 를 쓸 때 `try_files` 의 마지막 값은 **파일 시스템 경로**로 쓴다(위처럼 `/srv/sofa/index.html`).
- FastAPI 가 정적 파일까지 서빙하는 구성이면 예전처럼 `location /sofa/ { proxy_pass … }` 한 블록으로도 되고, `/sofa_admin/` 은 `app.mount("/sofa_admin", StaticFiles(directory="/srv/sofa", html=True))` 로 붙이면 된다(같은 파일, API 복제 없음).
- **GitHub Pages** 처럼 `/sofa_admin` 경로가 없는 곳은 `https://…/sofa/?admin=1` 로 들어가면 된다(`admin=1` 은 앱이 읽는 쿼리라 서버 설정 불필요).
- `/sofa` 와 `/sofa_admin` 은 **같은 `index.html`** 이므로, 앞단에 암호를 걸고 싶으면 `/sofa_admin/` 에만 `auth_basic` 을 걸어도 된다(앱 안에 PIN 이 없다).

## 7. 이관 절차 (기존 기록 옮기기)

1. 지금 쓰는 기기에서 **설정 → 백업 → 내보내기**로 `채씨네-소파-백업-YYYY-MM-DD.json`을 받는다.
2. 서버를 붙인 뒤 같은 주소에서 앱을 열면 배지가 `서버`로 바뀐다.
3. **설정 → 가져오기**로 그 JSON을 올리면 기록·이름·사진·캐릭터 위치가 서버 DB로 들어간다.
4. 이후로는 서버 저장. 정적 페이지(`chaeci.github.io/sofa/`)는 그대로 남아 백업·오프라인용으로 쓸 수 있다.

## 8. 배포 체크리스트

- [ ] `/sofa/` 보기 전용: ⚙·캐릭터 편집·확정·좌우 바꾸기·지난 기록 추가·수정/삭제 버튼이 숨겨지고, 전구 토글·덩실덩실·차차 말풍선·더 보기는 동작
- [ ] `/sofa_admin/`(또는 `?admin=1`) 관리자: 편집·설정·확정·기록 CRUD·백업 가져오기가 모두 동작
- [ ] 내부 서버에서 `/sofa_admin/` 으로 열어도 배지가 `서버`로 바뀌고 데이터가 저장·새로고침 유지(Nginx 에 `/sofa_admin` 정적 경로만 있어도 `/sofa/api/health` 폴백)
- [ ] 설정 → 「차차 말풍선 한마디」 저장 → 새로고침 후 유지, `/sofa/` 에서 차차를 누르면 그 문구가 말풍선으로 표시(비우면 기본 문구)
- [ ] 서버 DB 에 `children.bubble` 컬럼(`ALTER TABLE`)이 있고 `GET ./api/state`·`PUT ./api/settings`·백업 가져오기에서 말풍선이 보존됨
- [ ] `/sofa/api/health` 200 JSON
- [ ] `GET /sofa/api/state` → `{"ok":true,"state":{...}}`
- [ ] 오늘 확정 후 새로고침 → 기록 유지
- [ ] 캐릭터 슬라이더 조절 후 새로고침 → `transform` 유지
- [ ] 설정 모달을 연 채 「가져오기」 → 얼굴 3개가 즉시 사진으로 바뀌고, 「저장」·새로고침 뒤에도 사진·transform·기록 유지(`사진 N장 · 기록 M건`)
- [ ] 편집 모드에서 소파 미리보기가 앱바 아래 고정, `↺/↻ 90°`·세부 각도 반영
- [ ] 휴대폰에서 편집 패널을 슬라이더 위에서 위아래로 밀어도 값이 그대로(화면만 스크롤)
- [ ] `15°`에서 `↻ +90°` → `90°`, `↺ -90°` → `0°` 정각 스냅, `0° 정보` 동작
- [ ] 사진 선택 → 크롭 모달(확대·이동·90° 회전·세부 회전) → 256×256 원형 저장에 회전 반영
- [ ] 이미 등록된 사진(동그란 얼굴)을 눌러 파일 선택 없이 크롭/회전 모달이 열리고, +20° 적용이 저장 이미지에 반영
- [ ] 한슬 = 남자아이(스카이블루 맨투맨·데님 반바지), 윤슬 = 여자아이(민트 원피스·라벤더 가디건·플레어 스커트)
- [ ] 새로고침해도 캐릭터가 한 바퀴 돌지 않음(첫 렌더 transition 0s), 「좌↔우 바꾸기」에서만 좌석 이동 애니메이션
- [ ] 벽이 매끈한 유광 라이트그레이 대리석(금 간 선 없음), 바닥이 회색 포세린 타일(원근 줄눈)로 보임
- [ ] 소파가 실제 사진(낮고 넓적한 팔걸이·슬림 블랙 다리)으로 보이고, 오른쪽 앞 ㄱ자 1인 모듈이 함께 보임(이미지 깨짐 0)
- [ ] 캐릭터가 소파 그림 위에 이름표 없이 얼굴·몸통만 보이고, 얼굴이 몸통 대비 큼직한 2등신
- [ ] 천장 꼬마전구를 눌러 불 켜짐/꺼짐이 바뀌고, 새로고침해도 그 상태 유지(`chassiSofa.v14.lights`)
- [ ] 보기 모드에서 윤슬·한슬을 누르면 덩실덩실(양팔 흔들기), 끌어도 위치가 바뀌지 않음
- [ ] 보기 모드에서 시츄를 누르면 「차차 만지지 말고 집중해」 말풍선이 2.5초 뒤 사라지고, 다시 누르면 재표시
- [ ] 편집 모드 드래그·슬라이더·사진 크롭은 v1.3과 동일하게 동작(기존 `photo`·`transform`·`history` 유지)
- [ ] 휴대폰 412·360px에서 가로 스크롤 없음
- [ ] `/sofa/` 보기 전용에서 설정·편집·확정·수정/삭제가 **숨은 버튼 강제 클릭으로도** 열리지 않음(함수 입구 차단)
- [ ] `/sofa_admin` 으로 열어도 기존 `chassiSofa.v1` 의 사진·위치·기록이 그대로 보이고 한 번도 초기화되지 않음
