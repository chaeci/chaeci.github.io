# 채씨네 알뜰소비장터 v2.13 — 내부 서버 포팅 가이드

> 대상: `chaeci.github.io/consumer` (단일 HTML + localStorage) → 사내/개인 서버
> (Nginx + FastAPI + SQLite) 이관
> 작성: 2026-11-29 · 앱 버전 v2.13 (2026-12-01 · 비교 기준 1kg 추가)

이 문서는 지금 GitHub Pages에서 도는 **한 파일짜리 앱**(`consumer/index.html`)을
성준 님 내부 서버(Ubuntu + Nginx + Python)로 옮길 때 필요한 **아키텍처·데이터 모델·API 명세·
프런트 이관 절차·배포 예시·보안 주의사항**을 담고 있습니다.

> **v2.12부터는 파일을 따로 고칠 필요가 없습니다.** `index.html` 하나가 부팅할 때
> `./api/health`로 모드를 스스로 판별해서, GitHub Pages에서는 지금처럼 localStorage로,
> 내부 서버(같은 `index.html`을 `/consumer/`에 두고 `/api/`를 붙인 곳)에서는 자동으로
> 서버 API 모드로 동작합니다. 서버는 §3의 API만 맞춰 주면 됩니다(§1.2).

### v2.1 변경점 (2026-11-29)

구조·테이블은 v2.0과 같고, 아래 동작만 추가되었습니다. 포팅 시 서버 쪽에서도 같이 맞춰 주세요.

| 항목 | 내용 | 서버 반영 |
|---|---|---|
| 기본 구매처 | `DEFAULT_STORES`에 `쿠팡·네이버쇼핑·SSG닷컴·마켓컬리`(온라인) 포함 8곳. DB에 `storesSeeded:'v2.1'` 플래그를 두고 **한 번만** 채움(사용자가 지운 구매처는 되살리지 않음) | `stores`에 `meta`/`settings` 컬럼 또는 별도 설정 테이블로 플래그 보관 |
| 구매처 자동 등록 | 기록 저장 시 구매처명이 `stores`에 없으면 **저장과 동시에 등록**(구분은 그 기록의 `channel`) | `POST /records`에서 `stores` upsert(이름 유니크) |
| 예전 이력 구매처 | 앱 로드 시 기록에만 있던 구매처명을 `stores`로 1회 승격 | 마이그레이션 SQL 1회 |
| 구매처 목록 필터 | ~~기록 화면 `전체/온라인/오프라인` + 이름 검색 → 드롭박스·칩~~ → **v2.2에서 제거**(아래 v2.2 변경점의 자동완성 하나로 통일) | 프런트 전용 |
| 코드 관리 검색 | 제품(이름·`PRD-`코드) / 구매처(온·오프라인 + 이름) 검색 | 프런트 전용(`GET` 쿼리로 넘길 때 `q`, `channel`) |
| 뒤로가기 | 모달·상세·수정 진입을 `history.pushState` 레이어로 쌓고 `popstate`에서 한 겹씩 닫음. 수정 진입 시 원래 탭·스크롤 복귀(`history.scrollRestoration='manual'`). **v2.9부터 탭 이동은 레이어가 아니고 환경설정 서브탭만 레이어** | 프런트 전용 |

### v2.2 변경점 (2026-11-29)

데이터 구조는 그대로이고 입력 흐름만 단순해졌습니다. 서버에서 같이 맞출 것은 **영수증 매장명 정규화** 하나입니다.

| 항목 | 내용 | 서버 반영 |
|---|---|---|
| 기록 화면 구매처 | `구매 방식(온·오프라인)` 버튼·`구매처 목록` 필터·`select`·칩을 없애고 **검색 입력칸 + 자동완성 팝오버 + 「+ 신규」** 한 줄로 통일. 구분(온·오프라인)은 고른 구매처의 `channel`을 그대로 따라가고, 배지는 구매처 아래 한 줄로 표시 | 프런트 전용 |
| 미등록 구매처 | 목록에 없는 이름을 직접 쳤을 때만 `온라인/오프라인` 토글이 나타나고, 저장하면 자동 등록 | 프런트 전용(기존 upsert 그대로) |
| 구매처 관리 | 인라인 등록 폼 제거 → 우측 상단 `+ 구매처 추가` 모달(구매처명·구분·메모). 아래는 `전체/온라인/오프라인` 필터 + 거래처명 검색 + 목록만 | 프런트 전용 |
| 수정 취소 | `수정 취소`·뒤로가기 시 기록 폼을 통째로 비움(수정 id·품목·금액·쿠폰·카드·포인트·메모·URL·구매처, 구매일은 당일) | 프런트 전용 |
| 영수증 매장명 | 지점명을 떼고 대표 브랜드명으로 정규화(`롯데마트 계양점` → `롯데마트`, `이마트 성수점` → `이마트`). 같은 이름·구분 구매처는 하나로 합치고 기존 기록의 구매처명도 앱 로드 시 1회 정리 | **서버**: `POST /records` 저장 전에 같은 정규화 적용 권장(브랜드 사전 `BRANCH_BRANDS`) |

### v2.3 변경점 (2026-11-30)

카테고리가 "고정 4개 enum"에서 **사용자가 관리하는 코드 목록**이 되고, 구매 이력 필터가 정리되었습니다.
가격 감시 스케줄러는 **설계만** 넣었습니다(앱 UI에는 크롤링 버튼 없음, §8).

| 항목 | 내용 | 서버 반영 |
|---|---|---|
| 카테고리 코드화 | `db.categories`(기본 `식품·생필품·주유·육아/기타`)가 **유일한 기준**. `코드 관리`에 3번째 서브탭 `카테고리 관리`를 두고 `+ 카테고리 추가` 모달로 추가·이름 수정·삭제 | `categories` 테이블 추가, `products.category`를 `categories(name)` FK로(기존 `CHECK IN (…)` 제거) |
| 카테고리 이름 수정 | 이름을 바꾸면 그 카테고리를 쓰던 **제품 카테고리와 구매 이력 필터 결과**가 함께 바뀜(이력은 제품을 참조하므로 자동). 메모리에 있던 필터 선택값도 새 이름으로 이동 | `UPDATE categories SET name=…` + `ON UPDATE CASCADE`(또는 트랜잭션에서 `products` 일괄 UPDATE) |
| 사용 중 카테고리 삭제 | 제품·이력이 걸려 있으면 **대체 카테고리 선택 모달**을 띄워 옮긴 뒤 삭제. 미사용이면 확인만. 카테고리는 최소 1개 유지 | 서버에서도 `DELETE /api/categories/{name}?replace=…`로 트랜잭션 처리 |
| 연동 지점 | 제품 등록/수정 모달의 카테고리 `<select>`와 구매 이력의 카테고리 필터가 **같은 목록**을 다시 그린다(`fillCatSelect`). 백업 JSON에도 `categories` 포함 | 프런트 전용(가져오기 시 `categories` 없으면 기본값) |
| 구매 이력 필터 | 상단은 **날짜(시작~종료) + 검색어**만, 조회 결과 바로 위에 **온·오프라인 + 카테고리** 2개만 콤팩트하게. **포인트 전체/사용/미사용 필터 제거** | `GET /api/records`의 `point` 쿼리 파라미터는 더 이상 쓰지 않음(무시하거나 삭제) |
| 가격 감시(설계) | 앱 UI에는 넣지 않음. 메인은 **뽐뿌·알구몬 같은 핫딜 게시판 키워드 감시 + 텔레그램 알림**(§8), 보조로 구매 URL 현재가 재확인(역대 최저가 ±5%). 테이블·스케줄러·봇 차단 주의사항은 §8 | 신규 테이블 `hotdeal_watches`·`hotdeal_alerts`(메인), `price_watch`·`price_history`(보조), `GET /api/hotdeal/alerts`, `GET /api/watch/alerts` |

### v2.4 변경점 (2026-11-30)

핫딜 감지의 **앱 화면·설정**이 생겼습니다(서버 구조는 §8 그대로). 포팅 시 `products.watch`와 `alertConfig`를 서버 설정으로 옮깁니다.

| 항목 | 내용 | 서버 반영 |
|---|---|---|
| 제품별 감지 설정 | 제품 모달에 `감지 ON/OFF`·`감지 키워드`(쉼표 구분)·`제외 키워드`·`기준단가(비교 기준 단위당)` 입력. 내 역대 최저가·최근 단가를 보여 주고 `⬇ 최저가로 채우기` 제공 | `products`에 `watch_on INTEGER`, `watch_keywords TEXT`, `watch_exclude TEXT`, `watch_max_unit_price INTEGER`(또는 `hotdeal_watches`로 정규화) |
| 알림 설정 서브탭 | `코드 관리` 4번째 서브탭: 전체 알림 `/OFF`, 텔레그램 봇 토큰·챗 ID(브라우저 테스트용), 방해 금지 시간(자정 넘김), 감지 주기, 대상 게시판 | `alertConfig`를 `settings` 테이블(키·값 JSON) 또는 컬럼으로. 토큰은 `.env`로만 |
| 감지 규칙 시뮬레이터 | 제목·테스트 시각을 넣고 `가격 파싱 → 규격 환산 → 제품 매칭 → 기준단가 → 방해 금지`를 화면에서 판정 | `POST /api/hotdeal/check`(§8.11)가 같은 순서로 판정 |

### v2.5 변경점 (2026-11-30)

| 항목 | 내용 | 서버 반영 |
|---|---|---|
| 감지 주기 선택 | `1 / 3 / 5 / 10 / 15 / 30 / 60분` 중 선택(기본 15분) | 스케줄러 주기와 같은 값 사용(§8.1) |
| 전체 알림 OFF | OFF여도 판정 테스트는 끝까지 하고 `텔레그램 발송만 끔`으로 표시 | `POST /api/hotdeal/check`는 `dryRun` 개념으로 항상 판정 반환 |
| 감지 제품 → 시뮬레이터 | 감지 대상 목록의 제품을 누르면 그 제품 기준으로 시뮬레이터를 채움 | 프런트 전용 |
| 네이버 스타일 달력 | 구매일·이력 기간을 월/년 이동 달력으로 선택 | 프런트 전용 |
| 품목 행 슬림화 | 품목 행을 2줄로 줄이고 `초기화`를 탭 아래 고정 바로 이동 | 프런트 전용 |

### v2.6 변경점 (2026-11-30)

| 항목 | 내용 | 서버 반영 |
|---|---|---|
| ⚙️ 환경설정 분리 | 메인 탭을 `기록 / 리포트 / 구매 이력` 3개로 두고, `⚙️`가 제품코드·구매처·카테고리·알림 설정 4서브탭 + 데이터 관리를 **레이어**로 연다. 뒤로가기·`← 돌아가기`로 직전 메인 탭 복귀 — **v2.9에서 메인 4번째 탭으로 복원(레이어 폐지)** | 프런트 전용 |
| 판정 결과 링크 | 결과 카드에 `뽐뿌 핫딜에서 직접 확인하기 ↗`·`내 제품 리포트 보기 →`·`제품 수정` | 프런트 전용 |
| 시뮬레이터 제목 | 등록한 키워드 + 비교 기준단위 1단위로만 생성(`[쿠팡]`·`× 6입` 같은 임의 표기 제거) | 프런트 전용 |

### v2.7 변경점 (2026-11-30)

화면·검증만 바뀌었습니다. **데이터 구조와 API는 v2.6과 동일**해서 서버에서 맞출 것은 없습니다.

| 항목 | 내용 | 서버 반영 |
|---|---|---|
| 판정 결과 즉시 노출 | 감지 제품 카드를 누르거나 `판정 테스트`를 누르면 결과 카드(`#simOut`)로 부드럽게 스크롤하고, 카드 맨 위에 **`🕒 방금 판정 완료 · HH:MM:SS`** 배지 + **1초 하이라이트**(`animation: simFlash`)를 준다 | 프런트 전용 |
| 뽐뿌 검색 링크 | `www.ppomppu.co.kr/zboard/zboard.php?...&keyword=` 는 **모바일 UA에서 `m.ppomppu.co.kr/new/bbs_list.php?id=ppomppu&extref=1` 로 302 리다이렉트되며 `keyword`가 사라짐**(실측). 앱은 **`https://m.ppomppu.co.kr/new/bbs_list.php?id=ppomppu&search_type=sub_memo&keyword=<UTF-8 인코딩>`** 을 쓴다(EUC-KR 인코딩도 먹지만 UTF-8로 충분, 검색창에 키워드가 들어가고 결과가 걸러지는 것을 확인) | 알림 본문의 `link` 필드도 같은 모바일 주소 형식으로 생성 권장 |
| 품목 행(오프라인 3줄) | **온라인**은 v2.6 그대로 2줄(`수량 [ ] [단위] × [ ] 개 \| 금액 [ ] 원`). **오프라인**은 2줄=수량, **3줄=`금액 [ ] 원 \| 할인 [ ] 원`** 을 2칸 균등 그리드로 나란히 둔다(할인은 오프라인 전용, 온라인으로 바꾸면 값 0 + 줄 자체가 사라짐 → 행 재렌더) | 프런트 전용 |
| 상단 바 고정 | 헤더(`.appbar`: 브랜드 + 탭 + 기록 도구 바)를 `position:sticky` → **`position:fixed`** 로 바꾸고, 실제 높이를 `--hdr-h` 로 재서 `body{padding-top:var(--hdr-h)}` 에 반영한다(`syncHeaderHeight()` + `ResizeObserver`). 신규/수정 모드·구매처 선택·영수증 박스 여닫기·맨 아래 스크롤에서도 항상 상단 고정 | 프런트 전용(포팅 시 레이아웃도 동일하게) |

### v2.8 변경점 (2026-11-30)

감지 규칙의 **기준**이 실제 뽐뿌 동작에 맞춰졌습니다. 데이터 구조에는 `alertConfig.lookbackMultiplier` 하나가 늘었고, 서버 스케줄러는 **조회 범위·중복 방지**를 반드시 같이 맞춰야 합니다(§8.1·§8.11).

| 항목 | 내용 | 서버 반영 |
|---|---|---|
| 가짜 가격 자동 채움 제거 | 감지 대상 카드를 누르면 **등록 키워드의 `,`를 공백으로 바꾼 문자열만** 시뮬레이터 제목에 넣는다(`난각번호1번, 유정란` → `난각번호1번 유정란`). 임의 가격(`기준가 × 0.85` 꼴)을 만들지 않고, 가격·수량은 사용자가 직접 넣는다 | 프런트 전용 |
| 정적 웹앱 고지 | 시뮬레이터에 「정적 웹앱에서는 실제 뽐뿌를 조회하지 않고 규칙만 테스트합니다. 실제 최근 7일 조회는 서버 포팅 후 동작합니다.」를 상시 표시 | 프런트 전용(서버 포팅 후 이 문구 교체) |
| 뽐뿌 링크 = 키워드 전체 | 첫 키워드만이 아니라 **등록 키워드 전체**를 공백(→ `+`) AND 로 넘긴다: `m.ppomppu.co.kr/new/bbs_list.php?id=ppomppu&search_type=sub_memo&keyword=<encodeURIComponent(키워드).replace(/%20/g,'+')>` | 알림 본문 `link`도 같은 형식(§8.11 `ppomppu_search_url`) |
| 판정 테스트 = 최근 7일 | 시뮬레이터에 **게시글 작성 시점**(방금 전 / 1일 / 3일 / 6일 / 7일 / 8일 전) 선택기를 두고 **최근 7일(7×24h) 이내 글만** 통과. 8일 전은 `⏭ 최근 7일 초과 글`로 탈락 사유 표시 | `POST /api/hotdeal/check`의 `since = now - 7d`(§8.11) |
| 스케줄러 조회 범위 | `lookback_sec = interval_sec × 1.5` (1분 → 90초, 15분 → 22분 30초, 1시간 → 90분). 실행 오차로 글을 놓치지 않기 위한 여유 | `alertConfig.lookbackMultiplier`(기본 `1.5`)를 `hotdeal_watches`/`settings`에 저장하고 스케줄러가 같은 값을 씀 |
| 중복 알림 방지 | 같은 게시글 ID는 한 번만 발송. 앱 안내에도 「동일 게시글 ID 중복 알림 제외」 표기 | `sent_alerts(source, post_id)` UNIQUE + `hotdeal_alerts` 발송 로그(§8.2) |
| 설정 저장 | `alertConfig.lookbackMultiplier: 1.5`를 export/import 백업에 포함(없는 백업은 1.5로 보정) | `GET/PUT /api/settings`에도 같은 키 |
| 달걀 `20구` 환산 | 판정 파서가 `20구`·`60구`를 개수로 인식(20구 8,990원 → 450원/개). 뽐뿌 실제 난각번호 글 제목으로 확인 | 서버 `unit_price()`도 `구` 단위를 개수로 취급 |

### v2.9 변경점 (2026-11-30)

**메인 탭 4개 복원 + 헤더 `⚙️` 오버레이 제거.** 화면 구조만 바뀌었고 **데이터 구조·저장 키(`consumerReport.v2`)·API는 v2.8과 완전히 동일**합니다. 서버에서 새로 맞출 것은 없습니다.

| 항목 | 내용 | 서버 반영 |
|---|---|---|
| 메인 탭 4개 | `.tabs` 를 `기록 / 리포트 / 구매 이력 / 환경설정` 4개로 구성(`grid-template-columns:repeat(4,minmax(0,1fr))`, 12px·`padding:9px 2px`). 412px·360px 에서 줄바꿈·가로 넘침·라벨 잘림 0 | 포팅 화면도 같은 탭 구성 |
| 환경설정 = 탭 패널 | `#panel-codes` 를 `role="tabpanel"` 인 일반 메인 탭 패널로 변경. 환경설정에서 값을 바꾼 뒤 **뒤로가기 없이 상단 탭만 눌러** 기록·리포트·구매 이력에서 바로 확인한다 | 프런트 전용 |
| 헤더 ⚙️ 제거 | 헤더 오른쪽 `.icon-btn.gear`(`#btnSettings`) 버튼과 패널 안의 `← 돌아가기`(`#btnSettingsBack`)·`.set-head` 를 삭제. `showSettingsView()`·`openSettings()`·`closeSettingsAll()`·`settingsLayer` 상태 변수도 제거 | 프런트 전용 |
| 뒤로가기 정리 | 탭끼리의 이동은 기록·리포트·구매 이력과 똑같이 **히스토리를 쌓지 않는다**. 환경설정 안의 서브탭 전환만 공통 레이어 스택(`pushLayer`, `type:'subtab'`)에 한 칸씩 쌓여 `popstate` 에서 직전 서브탭으로 돌아오고, 환경설정 탭을 떠나면 `dropSubtabLayers()` 가 그 칸을 `history.go(-n)` 으로 함께 걷어내 뒤로가기가 빈 칸에 걸리지 않는다(안전장치: `popGuard` 600ms 해제) | 프런트 전용 |
| 모달 뒤로가기 유지 | 제품 등록/수정·구매처·카테고리·감지 설정·확인(`confirmDialog`) 모달은 종전처럼 레이어로 쌓여 뒤로가기에서 모달만 닫히고 환경설정 탭·서브탭이 그대로 유지된다 | 프런트 전용 |
| 헤더 높이 | 4탭에서도 `syncHeaderHeight()` + `--hdr-h` + `body{padding-top}` 이 그대로 동작(412px 헤더 164px·본문 겹침 0) | 레이아웃 동일하게 |

### v2.10 변경점 (2026-11-30)

**제품코드 관리 = 진입 즉시 전체 목록 + 검색창 옆 「전체 조회」 버튼.** 데이터 구조·저장 키(`consumerReport.v2`)·API 경로·요청 형식은 v2.9와 같습니다. 서버에서 새로 맞출 것은 **「`q` 없이 호출하면 전체 목록」** 하나뿐입니다.

| 항목 | 내용 | 서버 반영 |
|---|---|---|
| 진입 시 전체 조회 | 환경설정 → 제품코드 관리로 들어올 때(첫 페이지 로드 포함) `renderSubView('products')` 가 `loadAllProducts()` 를 불러 **검색어(`#prodSearch`·`ui.prodQuery`)를 비우고 전체 제품**을 그린다. 다른 서브탭·다른 탭을 다녀와도 직전 검색어가 남아 빈 화면이 되지 않는다 | `GET /api/products`(**`q` 생략**)가 **전체 `[{product}]`** 를 반환해야 한다. 빈 테이블이면 빈 배열 `[]`(오류 아님) |
| 「전체 조회」 버튼 | 검색창 오른쪽 `#btnProdAll`(「전체 조회」). 누르면 같은 `loadAllProducts({toast:true})` 가 검색어를 비우고 목록을 다시 조회해 그린 뒤 `전체 제품 N개를 조회했어요` 토스트를 띄운다 | `GET /api/products` 1회(파라미터 없음). `Cache-Control: no-store` 권장 |
| 서버 모드 교체 지점 | 이 함수 하나만 바꾸면 진입 조회·버튼이 모두 서버 기준이 된다: `db.products = await api('/products'); ui.prodQuery=''; el.prodSearch.value=''; renderProducts();` | §4.1 표의 `loadAllProducts()` 행 |
| 건수 표시 | `#prodCount` = 전체 `N개`, 검색 중 `N개 중 M개` | 프런트 전용 |
| 레이아웃 | 412px·360px 모두 검색창 + 「전체 조회」 + 건수가 **한 줄**(입력 38px·버튼 38px·건수 세로 중앙), 가로 넘침 0 · 버튼 줄바꿈 0 | 같은 CSS(`.codes-search .btn`) 사용 |

### v2.11 변경점 (2026-11-30)

**환경설정 = 서브탭 5개(제품코드 · 구매처 · 카테고리 · 알림 설정 · 데이터 관리) + 하단 버전 변경 내역 제거.**
데이터 구조·저장 키(`consumerReport.v2`)·API·DB 스키마는 v2.10과 같습니다. 서버에서 새로 맞출 것은 없습니다.

| 항목 | 내용 | 서버 반영 |
|---|---|---|
| 데이터 관리 = 5번째 서브탭 | 종전에는 `#panel-codes` 맨 아래 `<div class="card">`(데이터 관리)가 **4개 서브탭 어디서나 따라다녔다**. v2.11에서 `id="subData"` 카드로 바꿔 `SUBTABS=['products','stores','categories','alerts','data']` 의 마지막 서브탭으로 넣고, 다른 서브탭에서는 `hidden` 으로 감춘다 | 포팅 화면도 환경설정 안에 데이터 관리 서브탭 하나로 |
| 서브탭 배치 | `.subtabs` 를 `display:grid;grid-template-columns:repeat(5,minmax(0,1fr));gap:6px` 로. 라벨은 `제품코드 / 구매처 / 카테고리 / 알림 설정 / 데이터 관리`(접근성 이름은 `aria-label` 로 「제품코드 관리」 등 원래 이름 유지). 412px·360px(320px까지) 한 줄 · 가로 넘침 0 · 라벨 잘림/겹침 0. 400px 이하에서는 10.5px 로 줄여 한 줄 유지 | 같은 CSS |
| `renderSubView('data')` | `el.subData.hidden = ui.subTab!=='data'` 로 토글하고, 이 서브탭에서는 `renderStats()` 로 `#statRow`(제품·구매처·카테고리·기록·누적)를 다시 그린다 | 프런트 전용(건수는 서버 `COUNT` 응답으로 대체 가능) |
| 뒤로가기 | `showSub('data')` 도 다른 서브탭과 똑같이 `pushLayer({type:'subtab'})` 한 칸 — 뒤로가기에서 직전 서브탭으로 돌아오고, 환경설정 탭을 떠나면 `dropSubtabLayers()` 가 정리한다 | 프런트 전용 |
| 하단 버전 내역 제거 | 화면 맨 아래 `<p class="foot">`(v2.10 = … v2.9 = … 식 변경 내역 장문 + 더미 고지)를 **삭제**. 버전은 `<title>`·`APP_VERSION='2.11'`·`window.ConsumerApp.version` 에만 남긴다(테스트·진단용) | 프런트 전용 |

### v2.12 변경점 (2026-11-30) — 듀얼 모드 (정적 · 서버 자동 전환)

**`index.html` 수정 없이 `git pull`만으로 정적/서버가 전환됩니다.** 앱이 부팅할 때 모드를 스스로 판별합니다.
데이터 모델·DB 스키마는 v2.11과 같고, 아래 엔드포인트를 서버가 맞춰 주면 됩니다.

| 항목 | 내용 | 서버 반영 |
|---|---|---|
| 모드 감지 | `file:` · `*.github.io` → 바로 정적 모드(probe 생략, 개발자도구 404 로그 없음). 그 밖의 호스트는 `GET ./api/health`를 **1.8초 타임아웃**으로 한 번 호출해 **200 JSON이면 서버 모드**, 실패/비200이면 정적 모드 | `GET /api/health` 200 JSON 필수(§3.1) |
| 상대경로 | 모든 호출이 `./api/...` — `/consumer/` 같은 **서브패스에서도 그대로** 동작(절대경로 `/api` 금지) | Nginx `location /consumer/api/` 또는 `root` 아래 `api/` 프록시 |
| 서버 모드 부팅 | `GET ./api/state` 하나로 `products`·`stores`·`categories`·`records`·`alertConfig`+`server`(텔레그램/핫딜 상태)를 받아 화면 구성. `localStorage`는 **읽지도 쓰지도 않음** | `GET /api/state`에 `server.telegramConfigured`·`server.hotdeal` 포함 |
| 모드 표시 | 헤더 브랜드 옆 배지 `서버`(서버 모드만) · 부제에 `· 서버 저장`. 부팅 실패 시 `#modeErr` 배너 + 「다시 시도」(`GET /api/state` 재조회) | 프런트 전용 |
| 쓰기 | 기록 `POST/PATCH/DELETE ./api/records`, 제품 `POST/PATCH/DELETE ./api/products`, 구매처 `POST/PATCH/DELETE ./api/stores`, 카테고리 `POST/PATCH/DELETE ./api/categories` — **성공 후 서버 응답으로 화면 갱신**, 실패하면 폼을 비우지 않고 토스트/모달 오류 표시 | §3.2~§3.5 |
| 알림 설정 | 서버 모드에서는 **토큰·챗 ID 입력칸을 숨기고 서버 `.env` 상태 배지** 표시. `alertConfig`만 `PUT ./api/settings`로 저장(토큰은 전송하지 않음) | `PUT /api/settings`(텔레그램 키 무시) · `GET /api/health`·`/api/state`의 `telegramConfigured` |
| 텔레그램 테스트 | 「텔레그램 테스트 발송」 → `POST ./api/telegram/test` → 결과를 카드에 표시(성공/미설정/오류) | `POST /api/telegram/test` → `{ok:true,chatId,at}` 또는 409 |
| RSS 즉시 확인 | 「뽐뿌 RSS 지금 확인」 → `POST ./api/hotdeal/tick` → `신규 알림 N건`·차단 표시 | `POST /api/hotdeal/tick` → `{status:'ok',checked,matched,sent,newAlerts,skippedOld}` / `{status:'blocked',http:403}` |
| 실시간 조회(최근 7일) | 정적 모드의 「판정 테스트」 버튼이 서버 모드에서는 **「뽐뿌 실시간 조회 (최근 7일)」** 로 바뀌고 `POST ./api/hotdeal/check`를 호출해 **실제 게시글 목록**(제목·작성일·가격·기준단가·통과 여부·원문 링크)을 카드로 그린다. `skippedOld`(7일 이전 제외)와 `blocked`(봇 차단)도 표시. 시뮬레이터의 제목·작성시점 입력은 숨긴다(서버가 7일을 판정) | §8.11 |
| 발송 내역 | 「최근 핫딜 발송 내역」 = `GET ./api/hotdeal/alerts?limit=20`, 원문 링크·가격/단가·발송 시각·읽음 처리(`POST ./api/hotdeal/alerts/{id}/read`) | §8.8 |
| 백업 | 내보내기 = `GET ./api/backup` 응답을 JSON 파일로 저장. 가져오기 = `POST ./api/backup/import` 후 `GET ./api/state` 재조회 | 경로가 **`/backup/import`로 통일**(옛 `/backup/restore`는 받지 않아도 됨) |
| 시드 정리 | `POST ./api/seed/purge` 후 `/api/state` 재조회. 응답의 `removed`로 삭제 건수 토스트 | 경로가 **`/seed/purge`로 통일**(옛 `/admin/seed-data` 호환 유지) |

### v2.13 변경점 (2026-12-01) — 비교 기준 `1kg` 추가

데이터 구조는 그대로이고, `basis`가 쓸 수 있는 값이 하나 늘었습니다. **DB 제약·서버 검증·단위 자동 규칙만 맞춰 주면** 됩니다.

| 항목 | 내용 | 서버 반영 |
|---|---|---|
| 비교 기준 | `BASES` = `1개` `100g` **`1kg`** `100ml` `1L` `1매`. 제품 모달 `비교 기준 단위` 선택지에도 `1kg`(100g 바로 뒤) | `basis` enum·`CHECK`·Pydantic `Literal`에 `1kg` 추가(§2.2·§2.3·§4) |
| 단가 계산 | `1kg`은 `BASE_INFO`의 `{dim:'mass', v:1000}` — 단가 = `net ÷ (총 g ÷ 1,000)`. 100g 기준 제품과 같은 이력으로 `×10` 관계가 자동 유지 | 서버 `unit_price(title, price, basis)`의 `base` 맵에 `1kg: ('mass', 1000)`(이미 있음, 유지) |
| 단위 자동 | `1kg→kg`, `100g→g`, `1L→L`, `100ml→ml`, `1개→개`, `1매→매` | 앱 `naturalUnit()`에 `1kg→kg` 추가(서버는 `basis`→기본 단위 매핑에 `1kg→kg`) |
| 기준 제안 | 품목 행 단위·검색어가 `kg`면 `1kg`, `g`/`100g`이면 `100g`을 제안(기존 `L`/`ml`와 동일 규칙). 이전에는 `1kg` 제품도 `100g`으로 제안되던 것을 바로잡음 | 프런트 전용 |
| 기존 데이터 | `basis`가 `1kg`인 제품이 없으면 아무 것도 바뀌지 않음. 저장된 기록 단가는 캐시하지 않으므로 기준 변경 즉시 재계산(기존 방식 그대로) | 마이그레이션 불필요 |


---

## 1. 지금 구조 (v2.13 · 듀얼 모드)

```
consumer/index.html
├─ <style>   모바일 우선(412px) CSS, 삼성 인터넷 강제 다크모드 대응(라이트 고정)
├─ <body>    메인 탭 4개 패널 + 모달 3개
│   ├─ #panel-record   통합 기록(1행=단건, N행=다건 일괄) + 탭 아래 고정 바(새 기록 작성·초기화)
│   ├─ #panel-report   제품별 단가 리포트(최근 구매 제품 기본 선택 + SVG 차트)
│   ├─ #panel-history  구매 이력(필터·수정·삭제)
│   └─ #panel-codes    환경설정 탭(제품코드 / 구매처 / 카테고리 / 알림 설정 / 데이터 관리 5서브탭)
└─ <script>  IIFE 한 덩어리
    ├─ 모드 감지  detectServerMode()  ./api/health 200 → SERVER_MODE=true
    ├─ API       api(path,opt) · fetchTimeout(1.8s~) · 상대경로 API_BASE='./api'
    ├─ 계산      unitPrice(금액, 총량, 단위, 비교기준, 개수)
    ├─ 저장      정적: localStorage 'consumerReport.v2' / 서버: ./api/state·CRUD 호출
    ├─ 파서      롯데마트 스마트영수증(001~ 블록) · 품목 줄 · 쿠팡/주유 문자
    └─ 화면      renderReport / renderHistory / renderProducts / renderStores …
```

### 1.1 저장 키 (정적 모드)

| 키 | 용도 | 비고 |
|---|---|---|
| `consumerReport.v2` | v2.0 데이터 전체 | `{version:2, products:[], stores:[], records:[]}` |
| `consumerReport.v1` | v1.x 원본 | **지우지 않음**. v2 키가 없을 때 한 번 읽어 이관 |
| `consumerReport.v1.cartDraft` 등 | v1.x 임시값 | v2에서 사용하지 않음 |

> 서버 모드에서는 **이 키를 읽지도 쓰지도 않습니다**(이중 저장으로 인한 불일치 방지).

### 1.2 듀얼 모드 동작 (v2.12)

```
부팅(boot)
 ├─ location.protocol==='file:'                 → 정적
 ├─ hostname이 *.github.io                     → 정적(health probe 생략)
 └─ 그 외 → GET ./api/health (timeout 1.8s)
      ├─ 200 JSON  → SERVER_MODE=true → GET ./api/state 로 db 구성 → init()
      └─ 실패/비200 → 정적 → loadDB() localStorage → init()
```

* 서버 모드에서 화면이 바뀌는 곳: 알림 설정(토큰칸 → `.env` 상태 배지·테스트·RSS 확인·발송 내역),
  판정 버튼(→ 최근 7일 실제 조회), 데이터 관리 안내문(서버 SQLite), 헤더 배지 `서버`.
* 서버 모드에서 쓰기는 **먼저 API 호출 → 성공 응답으로 화면 갱신** 순서입니다. 실패하면 입력 폼을 비우지 않고
  토스트/모달 오류로 알립니다(정적 모드의 "저장 실패 시 입력 보존"과 같은 원칙).
* `/api/state`가 실패하면 `#modeErr` 배너 + 「다시 시도」가 뜨고, 그동안 빈 상태로 동작합니다
  (localStorage로 물래 되돌아가 저장을 잃는 일을 막기 위해).

### 데이터 흐름

```
[기록 폼 입력] → recalc() (할인 배분·단가 미리보기)
        ↓ 저장
collectRecords() → normalizeRecord()
        ↓ 정적: db.records.push() → saveDB() (localStorage)
        ↓ 서버: await POST ./api/records {records:[…]} → 응답 records로 db 갱신
        ↓
renderReport()/renderHistory() 는 저장된 값이 아니라
"현재 제품의 basis"로 unitPrice()를 매번 다시 계산한다
   → 제품 비교 기준을 1개 → 100g 으로 바꾸면 기존 이력 단가가 즉시 재계산되는 이유
```

---

## 2. v2.0 데이터 모델

### 2.1 개념

| 개체 | 의미 | 앱 내 배열 |
|---|---|---|
| `categories` | **카테고리 코드 목록**(식품·생필품·주유·육아/기타 기본) | `db.categories[]` (문자열 배열) |
| `products` | 제품 코드 마스터(비교 기준 포함) | `db.products[]` |
| `stores` | 구매처 마스터(온라인/오프라인) | `db.stores[]` |
| `records` | **품목 1건의 구매 기록** | `db.records[]` |
| `record_coupons` | 한 기록에 적용된 쿠폰(멀티 쿠폰) | `records[].coupons[]` |

> 다건 일괄 저장은 `records` 여러 행을 같은 `group_id`로 묶은 것입니다.
> (화면의 「🧺 N건 묶음」 배지, 이력의 묶음 표시)

### 2.2 필드 정의 (앱 JSON = API JSON)

#### category (v2.3)

앱에서는 **이름 문자열의 배열**로 저장합니다(`{version:2, categories:["식품",…], …}`).
서버는 순서(`sort_order`)와 생성일을 가진 테이블로 두는 것을 권장합니다.

| 필드 | 타입 | 설명 |
|---|---|---|
| `name` | string | 카테고리명(20자, 중복 불가, PK) |
| `sort_order` | int | 목록 표시 순서(기본값 1~4) |
| `created_at` | string | `YYYY-MM-DD` |

> 기본 카테고리 4개는 DB가 비었을 때만 넣습니다(사용자가 지운 것을 되살리지 않음).
> 카테고리는 최소 1개를 유지하고, 사용 중인 카테고리를 지울 때는 대체 카테고리로 제품을 옮긴 뒤 삭제합니다.

#### product

| 필드 | 타입 | 설명 |
|---|---|---|
| `code` | string | `PRD-0001` 형식. 자동 채번 |
| `name` | string | 표준 제품명(40자) |
| `category` | string | `categories.name` (v2.3부터 자유 목록, 기본 `식품` `생필품` `주유` `육아/기타`) |
| `basis` | enum | 비교 기준: `1개` `100g` `1kg` `100ml` `1L` `1매` (`1kg`은 v2.13) |
| `memo` | string | 메모(60자) |
| `createdAt` | string | `YYYY-MM-DD` |
| `watch` | object | **v2.4** 제품별 핫딜 감지 설정(아래) |

#### watch (제품별 핫딜 감지, v2.4)

| 필드 | 타입 | 설명 |
|---|---|---|
| `on` | bool | 감지 ON/OFF |
| `keywords` | string | 감지 키워드. **쉼표로 대체 표현을 나열**(`난각번호1번, 유정란`). 뽐뿌 수동 검색은 목록 전체를 공백 **AND**로 넘기고(§8.11), 스케줄러 매칭은 목록 중 **하나라도** 걸리면 후보(OR, 앱 시뮬레이터와 동일) |
| `exclude` | string | 제외 키워드(쉼표 구분) |
| `maxUnitPrice` | int | 기준단가 상한(비교 기준 단위당, 원). 0이면 미설정 |

#### alertConfig (알림 공통 설정, v2.4~v2.8)

| 필드 | 타입 | 설명 |
|---|---|---|
| `enabled` | bool | 전체 알림 스위치. OFF여도 판정은 끝까지 하고 발송만 끔 |
| `telegramToken` / `telegramChatId` | string | 브라우저 테스트용 저장. 서버에서는 `.env`의 `TELEGRAM_BOT_TOKEN`·`TELEGRAM_CHAT_ID`만 사용 |
| `quietOn` / `quietStart` / `quietEnd` | bool / `HH:MM` | 방해 금지(자정 넘김 지원, 기본 23:00~07:00) |
| `intervalMin` | int | 감지 주기 `1·3·5·10·15·30·60`(기본 15) |
| `lookbackMultiplier` | number | **v2.8** 스케줄러 조회 범위 배수(기본 `1.5`). `lookback_sec = intervalMin × 60 × lookbackMultiplier` → 1분 주기 90초 |
| `sources.ppomppu` | bool | 대상 게시판(뽐뿌 핫딜) |

#### store

| 필드 | 타입 | 설명 |
|---|---|---|
| `id` | string | `st-…` |
| `name` | string | 구매처명(40자, 중복 불가) |
| `channel` | enum | `online` `offline` |
| `memo` | string | 메모(60자) |
| `createdAt` | string | `YYYY-MM-DD` |

#### record (품목 1건)

| 필드 | 타입 | 설명 |
|---|---|---|
| `id` | string | `r-…` |
| `groupId` | string | 다건 묶음 id. 단건이면 빈 문자열 |
| `productCode` | string | FK → product.code |
| `channel` | enum | `online` `offline` |
| `store` | string | 구매처 **이름**(마스터 삭제와 무관하게 이력 보존) |
| `date` | string | `YYYY-MM-DD` |
| `url` | string | 온라인 구매 URL |
| `memo` | string | 메모(80자, 다건이면 `[할인배분]` 태그 포함) |
| `unitAmount` | number | 낱개 용량(예: 628, 2) |
| `packCount` | number | 개수(예: 1, 6) |
| `qty` | number | 총량 = unitAmount × packCount |
| `unit` | enum | `개` `g` `kg` `ml` `L` `매` |
| `gross` | int | 품목 금액(품목 할인 반영 후) |
| `listAmount` | int | 품목 할인 전 정가(할인 없으면 0) |
| `itemDiscount` | int | 품목 개별 할인(영수증 `[L_할인]`·`[번들]`) |
| `coupon` / `couponAmount` | int | 이 기록에 배분된 쿠폰 합계 |
| `coupons` | array | `[{name, amount}]` (최대 10장) |
| `card` | int | 배분된 카드 할인 |
| `cardName` | string | 카드명 |
| `ship` | int | 배분된 배송비 |
| `shipFree` | bool | 무료 배송 여부 |
| `net` | int | **단가 기준 금액**(실질 구매금액) |
| `paid` | int | 카드/현금 실지출(포인트 제외) |
| `priceMode` | enum | `receipt`(구매 후·영수증) `list`(구매 전·정가) |
| `usePoint` / `usedPoints` | bool/int | 포인트 사용 여부·금액 |
| `fuelType` / `fuelLiters` | string/number | 주유 유종·주유량 |
| `allocation` | string | 다건 배분 방식 설명(예: `품목수 균등 /9`) |
| `createdAt` | string | ISO 시각 |

#### 금액 계산 규칙 (반드시 서버·클라이언트 동일하게)

```
line = gross            (이미 품목 할인이 반영된 값)
공통 할인 배분:
  쿠폰/카드/포인트/배송비를 품목 line 비중으로 배분
  - 기본: 품목수 균등(/N) — 1원 나머지는 마지막 품목
  - 선택: 금액 비율 배분
receipt(구매 후):
  paid = line + 배송비배분
  net  = line + 포인트배분 + 배송비배분     ← 쿠폰·카드는 금액에 이미 반영(기록만)
list(구매 전):
  paid = line − 쿠폰배분 − 카드배분 + 배송비배분
  net  = paid − 포인트배분
단가:
  unitPrice = net ÷ (qty를 비교 기준 단위로 환산한 값)
  qty = unitAmount × packCount        (g·ml 기준으로 저장되는 총량)

  비교 기준    qty 환산            예 (net 10,000원)
  1개 · 1매    qty ÷ packCount    750ml×5병 → ÷5 → 2,000원/개
  100g         qty(g) ÷ 100       628g     → ÷6.28 → 1,592.4원/100g
  1kg          qty(g) ÷ 1000      628g     → ÷0.628 → 15,923.6원/1kg
  100ml        qty(ml) ÷ 100      750ml    → ÷7.5 → 1,333.3원/100ml
  1L           qty(ml) ÷ 1000     750ml    → ÷0.75 → 13,333.3원/1L

  기준끼리 환산 (같은 차원이면 자동 · 저장 값은 그대로, 표시 단가만 달라짐)
    100g  ↔ 1kg   : 1kg = 1,000g → 1kg당 = 100g당 × 10, 100g당 = 1kg당 ÷ 10
    100ml ↔ 1L    : 1L = 1,000ml → 1L당 = 100ml당 × 10, 100ml당 = 1L당 ÷ 10
    g     ↔ kg    : 1kg = 1,000g  (수량을 어느 단위로 넣어도 단가는 같다 · 500 g = 0.5 kg)
    1개   ↔ 1매   : 둘 다 개수 기준(÷ packCount) — 서로 바꿔도 값이 같다

  입력 단위 호환
    · 비교 기준이 100g·1kg이면 수량 단위는 g·kg 아무거나(자동 환산)
    · 비교 기준이 100ml·1L이면 수량 단위는 ml·L 아무거나(자동 환산)
    · 비교 기준이 1개·1매면 개·매로 세고, 중량·부피로 적은 기록은 packCount로 나눠 1개당 단가

  기준 차원이 바뀌면(예: 1개 → 100g, 1개 → 1kg) 기존 이력의 수량 단위(개)가 중량과 맞지 않아
  단가가 표시되지 않을 수 있습니다. 이력은 보존되며, 그 기록을 열어 수량 단위(g·kg)를
  다시 입력하면 새 기준으로 계산됩니다. (개수 ↔ 중량은 묶음 중량 정보가 없어 자동 환산 불가)
```

### 2.3 SQLite DDL

```sql
PRAGMA journal_mode = WAL;
PRAGMA foreign_keys = ON;
PRAGMA busy_timeout = 5000;

CREATE TABLE IF NOT EXISTS categories (
  name        TEXT PRIMARY KEY,              -- 20자 이내
  sort_order  INTEGER NOT NULL DEFAULT 0,
  created_at  TEXT NOT NULL
);

INSERT OR IGNORE INTO categories(name, sort_order, created_at) VALUES
  ('식품', 1, date('now')),
  ('생필품', 2, date('now')),
  ('주유', 3, date('now')),
  ('육아/기타', 4, date('now'));

CREATE TABLE IF NOT EXISTS products (
  code        TEXT PRIMARY KEY,
  name        TEXT NOT NULL,
  category    TEXT NOT NULL DEFAULT '육아/기타'
              REFERENCES categories(name) ON UPDATE CASCADE,   -- v2.3: 고정 enum → 카테고리 코드
  basis       TEXT NOT NULL DEFAULT '1개'
              CHECK (basis IN ('1개','100g','1kg','100ml','1L','1매')),
  memo        TEXT NOT NULL DEFAULT '',
  watch_on            INTEGER NOT NULL DEFAULT 0,   -- v2.4: 제품별 핫딜 감지
  watch_keywords      TEXT NOT NULL DEFAULT '',     -- 쉼표 = 대체 표현
  watch_exclude       TEXT NOT NULL DEFAULT '',
  watch_max_unit_price INTEGER NOT NULL DEFAULT 0,
  created_at  TEXT NOT NULL
);

CREATE TABLE IF NOT EXISTS stores (
  id          TEXT PRIMARY KEY,
  name        TEXT NOT NULL UNIQUE,
  channel     TEXT NOT NULL CHECK (channel IN ('online','offline')),
  memo        TEXT NOT NULL DEFAULT '',
  created_at  TEXT NOT NULL
);

CREATE TABLE IF NOT EXISTS records (
  id            TEXT PRIMARY KEY,
  group_id      TEXT NOT NULL DEFAULT '',
  product_code  TEXT NOT NULL REFERENCES products(code) ON DELETE CASCADE,
  channel       TEXT NOT NULL CHECK (channel IN ('online','offline')),
  store         TEXT NOT NULL,
  date          TEXT NOT NULL,                 -- YYYY-MM-DD
  url           TEXT NOT NULL DEFAULT '',
  memo          TEXT NOT NULL DEFAULT '',
  unit_amount   REAL NOT NULL CHECK (unit_amount >= 0),
  pack_count    REAL NOT NULL DEFAULT 1 CHECK (pack_count >= 1),
  qty           REAL NOT NULL CHECK (qty >= 0),
  unit          TEXT NOT NULL CHECK (unit IN ('개','g','kg','ml','L','매')),
  gross         INTEGER NOT NULL CHECK (gross >= 0),
  list_amount   INTEGER NOT NULL DEFAULT 0,
  item_discount INTEGER NOT NULL DEFAULT 0,
  coupon        INTEGER NOT NULL DEFAULT 0,
  card          INTEGER NOT NULL DEFAULT 0,
  card_name     TEXT NOT NULL DEFAULT '',
  ship          INTEGER NOT NULL DEFAULT 0,
  ship_free     INTEGER NOT NULL DEFAULT 1,
  net           INTEGER NOT NULL CHECK (net >= 0),
  paid          INTEGER NOT NULL CHECK (paid >= 0),
  price_mode    TEXT NOT NULL CHECK (price_mode IN ('receipt','list')),
  use_point     INTEGER NOT NULL DEFAULT 0,
  used_points   INTEGER NOT NULL DEFAULT 0,
  fuel_type     TEXT NOT NULL DEFAULT '',
  fuel_liters   REAL NOT NULL DEFAULT 0,
  allocation    TEXT NOT NULL DEFAULT '',
  created_at    TEXT NOT NULL
);

CREATE INDEX IF NOT EXISTS ix_records_product_date ON records(product_code, date);
CREATE INDEX IF NOT EXISTS ix_records_date         ON records(date DESC, created_at DESC);
CREATE INDEX IF NOT EXISTS ix_records_group        ON records(group_id);
CREATE INDEX IF NOT EXISTS ix_records_store        ON records(store);

CREATE TABLE IF NOT EXISTS record_coupons (
  id         INTEGER PRIMARY KEY AUTOINCREMENT,
  record_id  TEXT NOT NULL REFERENCES records(id) ON DELETE CASCADE,
  name       TEXT NOT NULL DEFAULT '',
  amount     INTEGER NOT NULL DEFAULT 0 CHECK (amount >= 0)
);

CREATE INDEX IF NOT EXISTS ix_record_coupons_record ON record_coupons(record_id);

-- v2.4: 알림 공통 설정(alertConfig: enabled·intervalMin·lookbackMultiplier·quiet…)
CREATE TABLE IF NOT EXISTS settings (
  key   TEXT PRIMARY KEY,
  value TEXT NOT NULL                             -- JSON 문자열
);
INSERT OR IGNORE INTO settings(key, value) VALUES ('alertConfig', '{}');
```

> `products.code`를 바꾸지 않는 한 이력은 FK로 안전하게 묶입니다.
> 제품 삭제 시 이력까지 지우려면 `ON DELETE CASCADE`(위 DDL) 그대로,
> 제품만 지우고 이력은 남기려면 FK를 `ON DELETE RESTRICT`로 바꾸고 앱에서 먼저 막으세요.
> 현재 앱 동작은 **제품 삭제 = 이력 함께 삭제**(확인 모달)입니다.

---

## 3. API 명세

공통:

* Base URL: `https://<서버>/api`
* Content-Type: `application/json; charset=utf-8`
* 인증: `Authorization: Bearer <TOKEN>` (1장의 단일 사용자 토큰, 4.5 참고)
* 오류 형식: `{"error": {"code": "...", "message": "..."}}`
* 시각은 `YYYY-MM-DD` / ISO 8601 문자열

### 3.1 상태

| Method | Path | 설명 |
|---|---|---|
| GET | `/api/state` | 앱이 한 번에 받는 전체 상태(`products`·`stores`·`records`·`categories`·`alertConfig`) + **v2.12** `server`(아래 `server` 객체) |
| GET | `/api/settings` | **v2.4** `alertConfig`(JSON). v2.8은 `lookbackMultiplier` 포함 |
| PUT | `/api/settings` | `alertConfig` 통째로 저장. `telegramToken`·`telegramChatId`는 받지 말고 `.env`만 쓰도록 무시 |

**v2.12 `GET /api/health`** — 모드 판별용. 200 JSON이면 앱이 서버 모드로 들어간다(1.8초 안에 와야 함).

```json
{ "ok": true, "app": "consumer-report", "version": "2.12", "mode": "server",
  "db": "sqlite", "telegram": true, "telegramConfigured": true,
  "hotdeal": {"sources": ["ppomppu"], "lastTickAt": "2026-11-30 13:20:00", "lastStatus": "ok"},
  "time": "2026-11-30 13:46:42" }
```

**v2.12 `GET /api/state`** — 응답에 `server`를 함께 넣으면 앱이 토큰 입력칸 대신 `.env` 배지를 그린다.

```json
{ "products": [...], "stores": [...], "categories": ["식품", ...], "records": [...],
  "alertConfig": {...},
  "server": { "version": "2.12", "mode": "server",
              "telegramConfigured": true,          /* ← 필수(또는 /api/health의 telegramConfigured) */
              "hotdeal": {"lastTickAt": "2026-11-30 13:20:00", "lastStatus": "ok", "sent": 3},
              "counts": {"products": 4, "stores": 8, "records": 12, "categories": 4} } }
```

> `telegramConfigured`는 `TELEGRAM_BOT_TOKEN`·`TELEGRAM_CHAT_ID`가 둘 다 있는지 여부(**값은 절대 내리지 않음**).
> 배열은 모두 앱 JSON 그대로(카멜케이스)로 내린다. `categories`는 **이름 문자열 배열**을 가장 간단하게 쓴다.

### 3.2 제품

| Method | Path | Body / Query | 응답 |
|---|---|---|---|
| GET | `/api/products` | `?q=` (이름·코드 부분 일치 검색) — **생략하면 전체 목록**(v2.10: 제품코드 관리 진입·「전체 조회」가 파라미터 없이 이 호출을 쓴다) | `[{product}]` — 없으면 `[]`(404 아님) |
| POST | `/api/products` | `{name, category, basis, memo, code?}` | `201 {product}` (code 생략 시 서버 채번) |
| PATCH | `/api/products/{code}` | `{name?, category?, basis?, memo?}` | `{product}` — basis 변경 시 이력 재계산은 클라이언트/조회 시 계산 |
| DELETE | `/api/products/{code}` | `?with_records=true` | `204` (기본: 이력 있으면 `409`) |

### 3.3 카테고리 (v2.3)

| Method | Path | Body / Query | 응답 |
|---|---|---|---|
| GET | `/api/categories` | — | `[{name, sortOrder, createdAt}]` (`sort_order` asc) |
| POST | `/api/categories` | `{name, sortOrder?}` | `201 {category}` (중복 이름 `409`, 20자 제한) |
| PATCH | `/api/categories/{name}` | `{name}` (이름 변경) | `{category, movedProducts:n}` — `products.category`도 함께 갱신 |
| DELETE | `/api/categories/{name}` | `?replace=생필품` | `204` — 사용 중이면 `replace` 필수(`409 {inUse:{products,records}}`), 트랜잭션에서 제품을 옮긴 뒤 삭제. 마지막 1개는 `409` |

이름 변경·대체 삭제는 **한 트랜잭션**으로 처리하세요. 기록(`records`)에는 카테고리를 저장하지 않고
`product_code`로 제품을 거쳐 읽으므로, 제품만 바꾸면 구매 이력 필터에도 바로 반영됩니다.

### 3.4 구매처

| Method | Path | Body | 응답 |
|---|---|---|---|
| GET | `/api/stores` | — | `[{store}]` |
| POST | `/api/stores` | `{name, channel, memo}` | `201 {store}` (중복 이름 `409`) |
| PATCH | `/api/stores/{id}` | `{name?, channel?, memo?}` | `{store}` |
| DELETE | `/api/stores/{id}` | — | `204` (이력의 store 문자열은 그대로 유지) |

### 3.5 기록

| Method | Path | Body / Query | 응답 |
|---|---|---|---|
| GET | `/api/records` | `product, from, to, channel, store, category, q, limit(30), offset(0)` (v2.3: `point` 제거) | `{total, records:[{record}]}` (date desc, createdAt desc) |
| GET | `/api/records/{id}` | — | `{record}` |
| POST | `/api/records` | `{record}` 또는 `{records:[…]}` (다건 일괄, 트랜잭션 1회) | `201 {records:[…]}` |
| PATCH | `/api/records/{id}` | `{record}` (부분 수정) | `{record}` |
| DELETE | `/api/records/{id}` | — | `204` |
| GET | `/api/records/latest-product` | — | `{"code":"PRD-0003"}` (리포트 기본 선택용) |
| GET | `/api/products/{code}/report` | — | `{product, rows:[{record, unitPrice}], kpi:{min,avg3,last,delta}}` (선택 구현) |

`POST /api/records`는 `records[].coupons`를 `record_coupons`에 함께 저장합니다.

### 3.6 백업/복원

| Method | Path | Body | 설명 |
|---|---|---|---|
| GET | `/api/backup` | — | `{app:"consumer-report", version:2, exportedAt, categories, products, stores, records, alertConfig}` (앱이 JSON 파일로 저장) |
| POST | `/api/backup/import` | 위와 같은 JSON | **현재 데이터를 교체**(트랜잭션). v1 백업(`purchases`)도 허용 |

> **v2.12에서 경로 통일**: 옛 문서의 `POST /api/backup/restore` 대신 **`/api/backup/import`** 를 쓴다
> (앱이 호출하는 경로). `restore`도 같이 받아 두면 기존 서버 구현과 호환된다.

### 3.7 시드 데이터 정리

* 앱 호출: **`POST /api/seed/purge`** (v2.12에서 경로 통일 · 옛 `/api/admin/seed-data`도 호환 수용 권장)
* 응답: `{"ok":true, "removed":{"records":2, "products":2}}` → 앱이 `기록 N건 · 제품 M개 삭제` 토스트를 띄우고 `GET /api/state`로 재조회
* 지우는 범위: v1.x 예시 데이터만. 시드 기록 ID `b-1001~b-1006, b-1101~b-1106, b-1201~b-1205, b-1301~b-1305, b-1401~b-1405` 와, 시드 제품 코드 `PRD-0001~PRD-0006`(생성일 `2026-05-01` + 남은 이력 0건)만. 사용자 데이터는 보존 |

### 3.9 텔레그램 테스트 (v2.12)

| Method | Path | Body | 응답 |
|---|---|---|---|
| POST | `/api/telegram/test` | — | `200 {ok:true, chatId:"****4921", at:"2026-11-30 13:52:41"}` · 토큰 미설정/발송 실패는 `409 {error:{message:"TELEGRAM_BOT_TOKEN…"}}` |

* 서버 `.env`의 `TELEGRAM_BOT_TOKEN`/`TELEGRAM_CHAT_ID`로 **짧은 테스트 메시지 한 통**을 보낸다.
* 앱은 응답을 `✅`/`⚠️`로 표시하고 토스트를 띄운다. 실패해도 앱은 계속 동작해야 한다(다른 저장 경로 영향 없음).
* 토큰·chat id는 **응답에 그대로 담지 않는다**(chat id는 마지막 4자리만).


### 3.8 예시 (FastAPI)

```python
# app/main.py
from contextlib import contextmanager
import sqlite3, os
from fastapi import FastAPI, HTTPException, Depends, Header
from pydantic import BaseModel, Field
from typing import Literal, Optional

DB = os.environ.get("CONSUMER_DB", "/var/lib/consumer/app.db")
TOKEN = os.environ["CONSUMER_TOKEN"]

app = FastAPI(title="consumer-report", version="2.0")

def conn():
    c = sqlite3.connect(DB, isolation_level=None)
    c.row_factory = sqlite3.Row
    c.execute("PRAGMA foreign_keys=ON")
    c.execute("PRAGMA journal_mode=WAL")
    c.execute("PRAGMA busy_timeout=5000")
    return c

@contextmanager
def tx():
    c = conn()
    try:
        c.execute("BEGIN IMMEDIATE")
        yield c
        c.execute("COMMIT")
    except Exception:
        c.execute("ROLLBACK")
        raise
    finally:
        c.close()

def auth(authorization: str = Header(default="")):
    if authorization != f"Bearer {TOKEN}":
        raise HTTPException(401, "unauthorized")

class Product(BaseModel):
    code: Optional[str] = None
    name: str = Field(min_length=1, max_length=40)
    # v2.3: 고정 Literal 대신 categories 테이블에 존재하는 이름인지 트랜잭션 안에서 확인
    category: str = Field(default="육아/기타", min_length=1, max_length=20)
    basis: Literal["1개", "100g", "1kg", "100ml", "1L", "1매"] = "1개"
    memo: str = ""

class Store(BaseModel):
    name: str = Field(min_length=1, max_length=40)
    channel: Literal["online", "offline"] = "offline"
    memo: str = ""

class Record(BaseModel):
    id: Optional[str] = None
    groupId: str = ""
    productCode: str
    channel: Literal["online", "offline"]
    store: str
    date: str            # YYYY-MM-DD
    url: str = ""
    memo: str = ""
    unitAmount: float = Field(ge=0)
    packCount: float = Field(default=1, ge=1)
    qty: float = Field(ge=0)
    unit: Literal["개", "g", "kg", "ml", "L", "매"]
    gross: int = Field(ge=0)
    listAmount: int = Field(default=0, ge=0)
    itemDiscount: int = Field(default=0, ge=0)
    coupon: int = Field(default=0, ge=0)
    coupons: list[dict] = []
    card: int = Field(default=0, ge=0)
    cardName: str = ""
    ship: int = Field(default=0, ge=0)
    shipFree: bool = True
    net: int = Field(ge=0)
    paid: int = Field(ge=0)
    priceMode: Literal["receipt", "list"]
    usePoint: bool = False
    usedPoints: int = Field(default=0, ge=0)
    fuelType: str = ""
    fuelLiters: float = 0
    allocation: str = ""

@app.post("/api/products", dependencies=[Depends(auth)])
def create_product(p: Product):
    with tx() as c:
        if not c.execute("SELECT 1 FROM categories WHERE name=?", (p.category,)).fetchone():
            raise HTTPException(422, "unknown category")
        code = p.code or c.execute(
            "SELECT 'PRD-'||printf('%04d', COALESCE(MAX(CAST(substr(code,5) AS INTEGER)),0)+1) FROM products"
        ).fetchone()[0]
        c.execute(
            "INSERT INTO products(code,name,category,basis,memo,created_at) VALUES(?,?,?,?,?,date('now'))",
            (code, p.name, p.category, p.basis, p.memo),
        )
    return {"code": code, **p.dict(exclude={"code"})}

@app.get("/api/records", dependencies=[Depends(auth)])
def list_records(product: str = "", from_: str = "", to: str = "", channel: str = "",
                 q: str = "", limit: int = 30, offset: int = 0):
    w, a = ["1=1"], []
    if product: w.append("product_code=?"); a.append(product)
    if from_:   w.append("date>=?"); a.append(from_)
    if to:      w.append("date<=?"); a.append(to)
    if channel: w.append("channel=?"); a.append(channel)
    if q:       w.append("(store LIKE ? OR memo LIKE ?)"); a += [f"%{q}%", f"%{q}%"]
    sql = ("SELECT * FROM records WHERE " + " AND ".join(w) +
           " ORDER BY date DESC, created_at DESC LIMIT ? OFFSET ?")
    with tx() as c:
        rows = [dict(r) for r in c.execute(sql, a + [limit, offset])]
        for r in rows:
            r["coupons"] = [dict(x) for x in c.execute(
                "SELECT name, amount FROM record_coupons WHERE record_id=?", (r["id"],))]
            r["shipFree"] = bool(r["shipFree"])
            r["usePoint"] = bool(r["usePoint"])
            r["groupId"] = r["groupId"] or ""
    return {"records": rows}
```

> 위 코드는 골격입니다. 실제 배포 시에는 `POST /api/records`의 다건 트랜잭션,
> `PATCH`, `/api/backup/import`, `/api/seed/purge`, `/api/hotdeal/check`를 같은 패턴으로 채우면 됩니다.
> SQL은 **항상 파라미터 바인딩**만 사용하세요(문자열 조합 금지).

---

## 4. 프런트엔드 dual mode — 이미 들어가 있음 (v2.12)

### 4.1 적용 완료된 지점 (더 고칠 필요 없음)

v2.12에서 `index.html` 안에 이관이 **이미 끝났습니다**. 서버만 §3 API를 맞추면 됩니다.

| 함수/위치 | 정적 모드 | 서버 모드 |
|---|---|---|
| `boot()` / `detectServerMode()` | `loadDB()`(localStorage) | `GET ./api/health` → `GET ./api/state` |
| `loadAllProducts()` | 로컬 목록 | `GET ./api/products`(파라미터 없음 = 전체) |
| `saveDB()` | `localStorage.setItem` | **아무것도 하지 않음**(각 저장 경로가 API 사용) |
| `recordForm` submit | `db.records.push`+`saveDB()` | `POST ./api/records {records}` / 수정은 `PATCH ./api/records/{id}` → 응답 `records`로 갱신 |
| `deleteRecord()` | 로컬 필터 | `DELETE ./api/records/{id}` |
| `saveProduct()` / `deleteProduct()` | 로컬 | `POST ./api/products` / `PATCH ./api/products/{code}` / `DELETE ?with_records=true` |
| `saveStoreEdit()` / 구매처 삭제 | 로컬 | `POST ./api/stores` / `PATCH ./api/stores/{id}` / `DELETE ./api/stores/{id}` (기록 저장 시 미등록 구매처 자동 등록도 `POST`) |
| `saveCategory()` / `removeCategory()` / `confirmCategoryDelete()` | 로컬 | `POST ./api/categories` / `PATCH ./api/categories/{name}` / `DELETE ./api/categories/{name}?replace=` |
| `persistAlert()` | `saveDB()` | `PUT ./api/settings` (`alertConfig`만 · 토큰 미전송) |
| `runSim()` | 규칙 시뮬레이터 | `runServerCheck()` = `POST ./api/hotdeal/check` (최근 7일) |
| `exportJSON()` / `fileImport` | 파일 | `GET ./api/backup` / `POST ./api/backup/import` + `GET ./api/state` 재조회 |
| `purgeSeedData()` | 시드만 삭제 | `POST ./api/seed/purge` + 재조회 |

계산·렌더·파서는 양쪽 모드가 **같은 코드**를 씁니다. 서버는 저장만 담당하고,
단가·KPI·차트는 지금처럼 클라이언트가 현재 `basis`로 계산해 “기준 변경 즉시 재계산”이 유지됩니다.

### 4.2 앱 안의 어댑터 (참고 코드 · 실제 구현과 동일)

```js
var SERVER_MODE=false, API_BASE='./api';

function apiUrl(path){ return API_BASE + path; }        // './api' + '/state' → 서브패스에서도 OK

async function api(path, opt){
  opt = opt || {};
  var o = {method: opt.method||'GET', headers:{'Accept':'application/json'}, cache:'no-store'};
  if(opt.body !== undefined){ o.headers['Content-Type']='application/json; charset=utf-8';
                              o.body = JSON.stringify(opt.body); }
  var res = await fetchTimeout(apiUrl(path), o, opt.timeout||12000);   // AbortController로 타임아웃
  var body = res.status===204 ? null : await res.json().catch(()=>null);
  if(!res.ok){ var e=new Error((body&&body.error&&body.error.message)||('HTTP '+res.status));
               e.status=res.status; e.body=body; throw e; }
  return body;
}

async function boot(){
  SERVER_MODE = await detectServerMode();          // file:/github.io→false, 그 외 ./api/health 200
  if(SERVER_MODE) await loadServerState();         // GET ./api/state → db 교체
  init();                                          // 기존 렌더 그대로
}
```

### 4.3 서버를 붙일 때 확인 순서

1. `GET /api/health` → 200 JSON (§3.1). 브라우저에서 `/consumer/api/health` 직접 열어 확인.
2. `GET /api/state` → `products`·`stores`·`categories`·`records`·`alertConfig`·`server`.
3. 앱을 열면 헤더에 `서버` 배지가 뜨고 부제에 `· 서버 저장`이 붙는지.
4. 기록 1건 저장 → 새로고침해도 남는지(+ 브라우저 localStorage에 아무것도 안 쌓이는지).
5. 알림 설정에서 토큰칸 대신 `.env` 배지가 보이고, 「텔레그램 테스트 발송」이 `✅`로 끝나는지.
6. 「뽐뿌 RSS 지금 확인」·「뽐뿌 실시간 조회 (최근 7일)」 결과가 실제 게시글로 나오는지.
7. 실패 처리: 서버를 잠시 내리고 앱을 열면 `#modeErr` 배너 + 「다시 시도」가 뜨고, 저장이 조용히 사라지지 않는지.

### 4.4 이관 시 주의

* `records[].id`는 서버가 발급해도 되지만, 프런트가 만든 `r-…`를 그대로 받아도 됩니다(충돌만 방지).
* `coupons`는 `record_coupons`로 분리 저장 → 조회 시 다시 합쳐 내려주세요(프런트 수정 최소화).
* `groupId`는 다건 저장 시 서버에서 한 번만 생성해 모든 행에 같은 값을 넣습니다.
* 날짜(`date`)는 **사용자 로컬 날짜** 기준 `YYYY-MM-DD`. 서버에서 UTC로 변환하지 마세요.
* 백업/복원은 반드시 **트랜잭션 1회**로(중간 실패 시 기존 데이터 보존).
* **경로 인코딩**: 카테고리 이름에 `/`가 들어갈 수 있습니다(예: `육아/기타`). 앱은 `encodeURIComponent`로 보내므로
  서버도 `%2F`를 분리하지 말고 **세그먼트 단위로 디코딩**해야 합니다(프레임워크 기본 동작은 대개 OK).
* **기본 구매처 시드**: 정적 모드는 앱이 8곳을 한 번 채우지만, 서버 모드는 서버가 채운 목록을 그대로 씁니다.
  서버 DB가 비었을 때만 기본 구매처를 넣으세요(사용자가 지운 것을 되살리지 않도록).

### 4.5 로그인·토큰 (v2.12 기준 · 중요)

**v2.12 앱은 `Authorization` 헤더를 보내지 않습니다**(로그인 UI가 없음). 그래서 인증은 **앱 전체를 감싸는 층**에서 해야 합니다:

* 권장: **Nginx Basic Auth** 또는 **Cloudflare Access** 또는 **WireGuard/Tailscale**로 `/consumer/` 전체를 잠그고,
  FastAPI는 `127.0.0.1:8010`만 listen. 브라우저가 한 번 인증하면 `./api/...` 요청에도 같은 세션이 붙습니다.
* 토큰을 따로 쓰고 싶다면 Nginx에서 `/consumer/api/` 에 `proxy_set_header Authorization "Bearer <TOKEN>";` 를 고정으로 넣으면
  앱 코드를 바꾸지 않고도 서버만 토큰으로 막을 수 있습니다(토큰은 `.env`·Nginx 설정에만).
* 토큰·비밀번호를 URL 쿼리에 넣지 마세요(액세스 로그·브라우저 히스토리에 남습니다).

---

## 5. 배포 예시 (Ubuntu + Nginx + FastAPI + SQLite WAL)

### 5.1 디렉터리

```
/opt/consumer/
├─ app/main.py
├─ app/requirements.txt      # fastapi, uvicorn[standard]
└─ .venv/
/var/lib/consumer/app.db     # SQLite (WAL)
/etc/consumer.env            # CONSUMER_DB, CONSUMER_TOKEN
```

### 5.2 systemd

```ini
# /etc/systemd/system/consumer.service
[Unit]
Description=consumer-report API
After=network.target

[Service]
User=www-data
WorkingDirectory=/opt/consumer
EnvironmentFile=/etc/consumer.env
ExecStart=/opt/consumer/.venv/bin/uvicorn app.main:app --host 127.0.0.1 --port 8010 --workers 1
Restart=always
RestartSec=3
# SQLite는 단일 프로세스가 안전합니다(workers=1)

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now consumer
```

### 5.3 Nginx

```nginx
server {
    listen 443 ssl http2;
    server_name consumer.example.com;

    ssl_certificate     /etc/letsencrypt/live/consumer.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/consumer.example.com/privkey.pem;
    add_header Strict-Transport-Security "max-age=31536000" always;

    root /var/www/consumer;          # index.html (정적)
    index index.html;

    client_max_body_size 2m;

    # v2.12: 앱이 같은 index.html을 /consumer/ 서브패스에 두고 './api/...'를 부르는 경우
    #   /consumer/api/health → 앱이 빨리 찾는 주소
    location /consumer/api/ {
        proxy_pass http://127.0.0.1:8010/api/;      # ★ 끝의 /api/ 로 경로를 바꿔 넘김
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_read_timeout 30s;
        add_header Cache-Control "no-store";
    }
    # (도메인 루트에 바로 붙이는 경우)
    location /api/ {
        proxy_pass http://127.0.0.1:8010;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_read_timeout 30s;
        add_header Cache-Control "no-store";
    }

    location / {
        add_header Cache-Control "no-cache";
        try_files $uri $uri/ /index.html;
    }

    add_header X-Content-Type-Options "nosniff" always;
    add_header Referrer-Policy "no-referrer" always;
    add_header X-Frame-Options "DENY" always;
    add_header Content-Security-Policy "default-src 'self'; img-src 'self' data:; style-src 'self' 'unsafe-inline'; script-src 'self' 'unsafe-inline'" always;
}
server { listen 80; server_name consumer.example.com; return 301 https://$host$request_uri; }
```

### 5.4 백업 (매일 새벽)

```bash
# /etc/cron.d/consumer-backup
15 3 * * * www-data sqlite3 /var/lib/consumer/app.db ".backup '/var/backups/consumer/app-$(date +\%F).db'" \
  && find /var/backups/consumer -name 'app-*.db' -mtime +30 -delete
```

* `.backup`은 WAL과 함께 일관된 스냅샷을 만듭니다(`cp` 금지).
* 백업 파일은 암호화(`age`/`gpg`) 후 보관하고, 복원 절차를 분기마다 한 번 테스트하세요.

### 5.5 확인

```bash
curl -s https://consumer.example.com/api/health
curl -s https://consumer.example.com/consumer/api/health      # 서브패스 배치일 때
curl -s https://consumer.example.com/consumer/api/state | head -c 300
```

> 응답이 HTML(404·인덱스 페이지)이면 앱은 **정적 모드**로 떨어집니다. `/api/health`가 JSON 200인지부터 확인하세요.

---

## 6. 보안·개인정보 주의사항

1. **민감도**: 이 앱의 데이터는 성준 님의 **소비·구매 이력**(구매처, 금액, 날짜, 카드명, 메모)입니다.
   공개 인터넷에 인증 없이 노출하지 마세요. GitHub Pages 버전도 `noindex` + 개인 데이터 0건(시드 제거)입니다.
2. **인증 없는 쓰기 금지**: `POST/PATCH/DELETE`는 반드시 토큰/세션 필요. 읽기도 개인정보이므로 함께 잠그세요.
   v2.12 앱은 `Authorization` 헤더를 보내지 않으므로 **Nginx Basic Auth / Cloudflare Access / VPN 중 하나로 `/consumer/` 전체를 잠그는 것이 기본**입니다(§4.5).
3. **전송 구간**: HTTPS만. HSTS. HTTP는 301.
4. **SQL 주입**: 모든 쿼리 파라미터 바인딩. `q` 검색은 `LIKE` + 이스케이프(`%`, `_`), 길이 제한.
5. **입력 검증**: 서버에서 enum(`unit`, `basis`, `channel`, `priceMode`)·금액 음수·날짜 형식 검증.
   클라이언트 검증은 편의일 뿐 신뢰하지 않습니다.
6. **XSS**: 응답은 JSON 전용(`application/json`). 프런트는 `esc()`로 모든 사용자 문자열 이스케이프.
   CSP에서 외부 스크립트 허용 금지.
7. **로그**: Nginx/FastAPI 액세스 로그에 토큰·메모 본문을 남기지 않도록 쿼리 스트링 로깅 최소화.
8. **기기 분실·토큰 유출**: 토큰 회전(환경변수 교체 + 재배포)으로 즉시 무효화. 기기별 토큰을 원하면
   `tokens` 테이블(해시 저장)로 확장.
9. **백업 암호화**: 구매 이력은 개인정보입니다. 백업 파일 접근 권한 600, 암호화 보관.
10. **데이터 삭제권**: 「기존 테스트 데이터만 삭제」는 시드만 지웁니다. 전체 삭제가 필요하면
    `DELETE /api/records` + `DELETE /api/products`를 별도 확인 절차로 제공하고, 백업을 먼저 받으세요.
11. **다중 사용자 확장 시**: 지금 모델은 1인 사용 전제입니다. 가족 공유를 하려면 `owner_id`를
    `products/stores/records`에 추가하고 모든 쿼리에 `WHERE owner_id = :me`를 강제하세요.

---

## 7. 앱 기능 참고 (이관 후에도 유지해야 하는 동작)

* **통합 기록**: 1행=단건, `+ 품목 추가`=다건. 저장 시 1건이면 단건, N건이면 같은 `group_id`로 일괄 저장.
* **영수증 자동 분석**: ①롯데마트 `001~` 블록(품목별 `[L_할인]`·`[번들]`) ②품목 줄 텍스트
  ③쿠팡/주유 문자. 다품목이면 **정가 기준(list)**, 1건이면 **영수증 기준(receipt)**으로 채움.
* **구매처 연동**: 기록 화면은 **검색 입력 + 자동완성 팝오버 + 「+ 신규」** 한 줄. 구분(온·오프라인)은 고른 구매처의 `channel`을 따라가고, 미등록 이름만 토글로 고른다. 저장 시 미등록 구매처는 `stores`에 자동 등록.
* **환경설정 = 메인 4번째 탭(v2.9) · 서브탭 5개(v2.11)**: 메인 탭은 **기록 / 리포트 / 구매 이력 / 환경설정** 4개이고, `#panel-codes`(제품코드·구매처·카테고리·알림 설정·**데이터 관리** 5서브탭 — 데이터 관리는 `#subData` 로 분리되어 그 탭에서만 보인다)는 `role="tabpanel"` 인 일반 탭 패널이다. 헤더 `⚙️` 오버레이와 `← 돌아가기` 는 없어졌고, 환경설정에서 값을 바꾼 뒤 **탭만 눌러** 다른 화면에서 바로 확인한다. 탭 사이 이동은 히스토리를 쌓지 않고, 환경설정 안의 **서브탭 전환만** `pushLayer(type:'subtab')` 한 칸으로 쌓여 뒤로가기에서 직전 서브탭으로 돌아온다. 환경설정 탭을 떠나면 `dropSubtabLayers()` 가 그 칸을 `history.go(-n)` 으로 정리한다. (v2.6의 3탭 + `⚙️` 레이어 방식은 폐지)
* **품목 행(v2.7)**: 1줄=제품 검색·선택·`+`(신규)·`✎`(제품 수정)·`✕`. **온라인 2줄**=`수량 [ ] [단위] × [ ] 개 | 금액 [ ] 원`, **오프라인 3줄**=수량 줄 + `금액 [ ] 원 | 할인 [ ] 원`(2칸 균등, 할인은 오프라인 전용 — 온라인으로 바뀌면 값 0으로 비우고 줄을 없앤다).
* **감지 규칙 시뮬레이터(v2.8)**: 감지 대상 카드를 누르면 **등록 키워드의 `,`를 공백으로 바꾼 문자열만** 제목에 넣는다(가짜 가격 없음). ①~③ 예시 버튼만 규칙 확인용 **가상 가격**을 붙인다. 시뮬레이터에는 「정적 웹앱에서는 실제 뽐뿌를 조회하지 않고 규칙만 테스트합니다(실제 최근 7일 조회는 서버 포팅 후 동작)」를 상시 표시하고, **게시글 작성 시점(최근 7일 이내만 통과)** 선택기로 `⏭ 최근 7일 초과 글`을 걸러 낸다. 판정 결과는 자동 스크롤 + `🕒 방금 판정 완료 · HH:MM:SS` 배지 + 1초 하이라이트로 보여 주고, **뽐뿌 키워드 검색 직링크**(`keyword=` + 키워드 전체를 공백 AND)와 **내 제품 리포트 보기 →**·**제품 수정**을 붙인다. 감지 주기 아래에는 `주기 × 1.5배` 조회 범위(1분 → 1분 30초)와 「동일 게시글 ID 중복 알림 제외」를 표시한다.
* **상단 바(v2.7)**: 헤더는 `position:fixed` + `body{padding-top:var(--hdr-h)}`. 탭·기록 도구 바 표시/숨김에 맞춰 높이를 다시 재므로 어느 상태에서도 본문이 바 밑에서 시작한다.
* **제품코드 관리 전체 조회(v2.10)**: `환경설정 → 제품코드 관리`로 들어올 때마다 검색어를 비우고 **전체 제품**을 그린다(첫 페이지 로드 포함). 검색창 오른쪽 `#btnProdAll`「전체 조회」를 누르면 같은 `loadAllProducts()`가 검색어를 지우고 전체 목록을 다시 조회해 `전체 제품 N개를 조회했어요` 토스트를 띄운다. 412px·360px에서 검색창 + 버튼 + 건수(`#prodCount`)가 한 줄·넘침 0.
* **카테고리 코드화(v2.3)**: `환경설정` 탭의 서브탭(제품코드·구매처·카테고리). `카테고리 관리`에서 추가·이름 수정·삭제하고, 이름을 바꾸면 제품 카테고리와 이력 필터가 함께 바뀐다. 사용 중인 카테고리는 **대체 카테고리로 옮긴 뒤** 삭제. 제품 모달의 카테고리 `<select>`와 이력의 카테고리 필터가 같은 `db.categories`를 본다.
* **구매 이력 필터(v2.3)**: 상단은 **날짜 + 검색어**, 결과 바로 위에 **온·오프라인 + 카테고리** 2개만. 포인트 사용/미사용 필터는 없다.
* **뒤로가기(레이어)**: 모달·수정 진입마다 `history.pushState` 한 칸, `popstate`에서 맨 위 레이어 하나만 닫는다. 화면에서 닫을 때는 `history.back()`으로 되돌린다. 뒤로가기 대상: 제품 모달, 구매처 모달, **카테고리 모달, 카테고리 삭제 모달**, 확인 모달, 이력·리포트의 수정 진입. 구매처 자동완성 팝오버는 레이어가 아니라 Esc로만 닫힌다.
* **리포트 기본 선택**: 가장 최근 구매일(`date` desc, 동일 날짜면 `createdAt` desc)의 제품.
* **단위 자동**: 제품 선택/신규 등록 시 `basis`에 맞춰 `1kg→kg, 100g→g, 100ml→ml, 1L→L, 1매→매, 1개→개`.
  품목 행 단위·검색어가 `kg`이면 비교 기준도 `1kg`을 먼저 제안한다(v2.13).
* **기준 변경 재계산**: 저장 단가를 캐시하지 말고 조회 시 `basis`로 계산(현재 방식).
* **저장 후 초기화**: 쿠폰 배열·토글·입력·카드·포인트·메모·URL·품목 할인까지 모두 초기화.
  (구매처·구매 방식·구매일은 유지)
* **시드 0건**: `products`, `records` 기본값은 빈 배열. `stores`만 쿠팡/이마트/롯데마트.
* **듀얼 모드(v2.12)**: 부팅 시 모드를 자동 판별한다. 정적 모드에서는 위 동작 그대로(localStorage),
  서버 모드에서는 `./api/...`로 읽고 쓰며 헤더에 `서버` 배지가 붙는다. 알림 설정이 서버 모드에서는
  **토큰칸 → `.env` 배지 + 「텔레그램 테스트 발송」/「뽐뿌 RSS 지금 확인」/「최근 핫딜 발송 내역」** 으로,
  판정 버튼이 **「뽐뿌 실시간 조회 (최근 7일)」**(실제 게시글 카드) 로 바뀐다. 데이터 관리 안내문도 서버 SQLite 기준으로 바뀌고,
  내보내기/가져오기/시드 정리는 `GET ./api/backup`·`POST ./api/backup/import`·`POST ./api/seed/purge`를 쓴다.

---

## 8. 핫딜 게시판 키워드 감시 + 텔레그램 알림 (v2.3 메인 자동화 · v2.8 기준)

> **방향 전환**: 내가 산 상품 URL을 계속 다시 긁는 방식(§8.9 보조안)보다,
> **뽐뿌·알구몬 같은 핫딜 게시판을 1~30분마다 가볍게 훑어 키워드·기준가에 맞는 글만 텔레그램으로 받는 것**이
> 훨씬 안정합니다. 가격을 이미 사람이 정리해 올리고, 게시판 목록/RSS 수준이라 봇 차단 부담도 적습니다.
> 감시는 **내부 서버(Ubuntu + Nginx + Python)** 에서 돌고, 앱(`index.html`)은 v2.4부터 설정·판정 UI만
> 갖고 있습니다(실제 크롤링·발송은 하지 않음 — §8.11의 `POST /api/hotdeal/check`로 판정만 받는 구조).

### 8.1 동작 흐름

```
[앱] 제품별 감지 설정                products.watch (on, keywords, exclude, max_unit_price)
[앱] 알림 설정                      alertConfig (enabled, interval_min, lookback_multiplier=1.5 …)
        ↓  interval_min 마다 (cron 최소 1분 또는 APScheduler)
[서버] 뽐뿌 RSS / (수동 테스트는) 모바일 검색 목록 — 도메인당 1요청, ETag 사용
        ↓
조회 범위 = 지금 - (interval_sec × 1.5)      ← 실행 오차로 글을 놓치지 않기 위한 여유
        ↓
키워드 AND 매칭(쉼표 = 공백) → 제외어 → 가격 파싱 → 20구/용량·묶음 환산 → 기준단가 이하
        ↓
중복 제외 (sent_alerts(source, post_id) UNIQUE) → hotdeal_alerts 발송 로그
        ↓
텔레그램 sendMessage (내부 서버 .env의 TELEGRAM_BOT_TOKEN / TELEGRAM_CHAT_ID)
```

* **감지 주기**: 앱에서 `1 / 3 / 5 / 10 / 15 / 30 / 60분` 중 고른 값(기본 15분). cron은 최소 1분이 한계입니다.
* **조회 범위 = 주기 × 1.5배**: 1분 → 90초, 3분 → 270초, 15분 → 22분 30초, 60분 → 90분.
  RSS 항목의 `published`(있을 때)로 `게시글 시각 ≥ 지금 - lookback_sec` 인 글만 본다. `published`가 없으면 RSS 최신 목록을 그대로 쓴다(대신 중복 방지가 중복을 막는다).
* **알림은 한 번만**: `sent_alerts(source, post_id)`에 먼저 예약(`INSERT OR IGNORE`)해서 **같은 게시글 ID는 두 번 알리지 않는다**.
  텔레그램 발송이 실패하면 예약 행을 지워 다음 주기에 다시 시도한다. 키워드 쿨다운(기본 6시간, `hotdeal_watches.cooldown_min`)은 그 위에 한 겹 더 둔다.
* **가격 없는 글**: `[나눔]`, `[정보]`처럼 가격이 없으면 `max_price`/`max_unit_price` 조건이 있는 감시에서는 건너뛴다.

### 8.2 테이블 (SQLite, 앱 DB와 같은 파일)

```sql
-- 감시 키워드. product_code는 선택(내 제품과 연결하면 단가 비교·이력에 함께 표시)
CREATE TABLE IF NOT EXISTS hotdeal_watches (
  id             INTEGER PRIMARY KEY AUTOINCREMENT,
  keyword        TEXT    NOT NULL,                 -- 예: '삼다수', '기저귀 4팩'
  exclude_words  TEXT    NOT NULL DEFAULT '',       -- 쉼표 구분. 예: '중고,리퍼'
  product_code   TEXT    REFERENCES products(code) ON DELETE SET NULL,
  max_price      INTEGER,                           -- 총액 상한(원). NULL이면 가격 조건 없음
  max_unit_price REAL,                              -- 기준단가 상한(원). 예: 1L당 700
  basis          TEXT    NOT NULL DEFAULT '',       -- '100g' '1kg' '100ml' '1L' '1개' '1매' (제품 basis와 동일)
  enabled        INTEGER NOT NULL DEFAULT 1,
  interval_min   INTEGER NOT NULL DEFAULT 15,
  cooldown_min   INTEGER NOT NULL DEFAULT 360,      -- 같은 키워드 재알림 최소 간격
  last_checked_at TEXT,
  created_at     TEXT    NOT NULL
);

-- 발송한 알림. (source, post_key) UNIQUE가 중복 알림 방지의 핵심
CREATE TABLE IF NOT EXISTS hotdeal_alerts (
  id              INTEGER PRIMARY KEY AUTOINCREMENT,
  watch_id        INTEGER NOT NULL REFERENCES hotdeal_watches(id) ON DELETE CASCADE,
  source          TEXT    NOT NULL,                 -- 'ppomppu' | 'algumon' | …
  post_key        TEXT    NOT NULL,                  -- 게시글 번호 또는 URL 해시
  url             TEXT    NOT NULL,
  title           TEXT    NOT NULL,
  price           INTEGER,                           -- 파싱된 가격(원). 실패 시 NULL
  unit_price      REAL,                              -- 기준단가로 환산한 값(가능할 때)
  matched_keyword TEXT    NOT NULL,
  sent_at         TEXT,                              -- NULL이면 발송 실패/대기
  created_at      TEXT    NOT NULL,
  UNIQUE(source, post_key)
);

CREATE INDEX IF NOT EXISTS ix_hotdeal_alerts_recent ON hotdeal_alerts(created_at DESC);
CREATE INDEX IF NOT EXISTS ix_hotdeal_alerts_watch  ON hotdeal_alerts(watch_id, created_at DESC);

-- v2.8: 발송 예약(중복 알림 방지). 같은 게시글 ID는 여기서 한 번만 통과한다.
CREATE TABLE IF NOT EXISTS sent_alerts (
  source    TEXT    NOT NULL,                 -- 'ppomppu'
  post_id   TEXT    NOT NULL,                 -- 게시판 글번호(예: 752479)
  sent_at   TEXT    NOT NULL,
  PRIMARY KEY (source, post_id)
);
```

> `hotdeal_alerts`는 **발송 기록(로그)**, `sent_alerts`는 **중복 방지용 최소 테이블**입니다.
> 처리 순서: `INSERT OR IGNORE INTO sent_alerts` → `rowcount==0`이면 이미 보낸 글이라 건너뜀 →
> `hotdeal_alerts` 기록 → 텔레그램 발송 → 실패 시 `sent_alerts` 행 삭제(다음 주기 재시도).
> 워커가 여러 개여도 `sent_alerts`의 PRIMARY KEY가 최종 방어선입니다.

### 8.3 소스: 무엇을 어떻게 볼까

| 소스 | 방법 | 확인 결과 (2026-11-30) |
|---|---|---|
| **뽐뿌게시판** | RSS `https://www.ppomppu.co.kr/rss.php?id=ppomppu` | ✅ 공개 RSS 정상. 제목에 `(22,910원/무배)`처럼 가격이 들어옴 |
| **알구몬** | ❌ HTML 긁기 비추천 — 사이트가 `잠시만요, 요청을 확인중이에요` 봇 확인 페이지를 반환. `/rss`는 404 | 알구몬은 자체 **키워드 알림(텔레그램 연동)** 기능이 있으니 그쪽에 키워드를 걸고, 우리 서버는 뽐뿌 RSS를 본다 |
| 클리앙/루리웹 등 | 각 사이트가 제공하는 RSS가 있으면 `SOURCES`에 추가 | RSS 경로는 개편으로 바뀔 수 있어 `.env`/DB 설정값으로 둔다 |

* RSS 주소는 코드에 박지 말고 `SOURCES`/환경변수로 두세요(사이트 개편 대응).
* **알구몬 자체 알림을 쓰면** 우리 스케줄러는 뽐뿌만 돌려도 충분합니다. 두 알림이 겹치지 않게
  알구몬 쪽 키워드와 `hotdeal_watches` 키워드를 같은 목록으로 관리하세요.

### 8.4 파이썬 스케줄러 — `app/hotdeal.py` (복붙용)

`pip install httpx feedparser beautifulsoup4 apscheduler`

```python
# app/hotdeal.py — v2.8 핫딜 게시판 키워드 감시 → 텔레그램
import os, re, html, sqlite3, asyncio, hashlib, logging
from datetime import datetime, timedelta, timezone
from urllib.parse import urlparse, parse_qs, quote_plus

import httpx, feedparser

log = logging.getLogger("hotdeal")
KST = timezone(timedelta(hours=9))

DB       = os.environ.get("CONSUMER_DB", "/var/lib/consumer/app.db")
TG_TOKEN = os.environ.get("TELEGRAM_BOT_TOKEN", "")     # ★ 내부 서버 .env에 이미 있는 값
TG_CHAT  = os.environ.get("TELEGRAM_CHAT_ID", "")       # ★ 내부 서버 .env에 이미 있는 값
UA       = os.environ.get("HOTDEAL_UA", "consumer-hotdeal-watch/1.0 (personal use)")
LOOKBACK_MULT = float(os.environ.get("HOTDEAL_LOOKBACK_MULT", "1.5"))   # v2.8: 주기 × 1.5배 조회
MANUAL_DAYS   = int(os.environ.get("HOTDEAL_MANUAL_DAYS", "7"))          # v2.8: 수동 판정은 최근 7일

SOURCES = {
    # 뽐뿌게시판 RSS — 제목 예: "[G마켓] … 1kg x 3팩 (22,910원/무배)"
    "ppomppu": os.environ.get("PPOMPPU_RSS", "https://www.ppomppu.co.kr/rss.php?id=ppomppu"),
}


def ppomppu_search_url(keyword: str) -> str:
    """v2.8: 등록 키워드 전체를 공백(→ `+`) AND 로 넘기는 모바일 검색 주소.
    쉼표는 공백으로 바꾼다(`난각번호1번, 유정란` → `난각번호1번 유정란`).
    실측(2026-11-30): 검색창에 키워드가 들어가고 두 단어가 모두 걸린 글만 나온다."""
    kw = " ".join(p for p in re.split(r"[,\uff0c\s]+", keyword or "") if p)
    return ("https://m.ppomppu.co.kr/new/bbs_list.php?id=ppomppu&search_type=sub_memo&keyword="
            + quote_plus(kw))

SCHEMA = """
CREATE TABLE IF NOT EXISTS hotdeal_watches (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  keyword TEXT NOT NULL,
  exclude_words TEXT NOT NULL DEFAULT '',
  product_code TEXT REFERENCES products(code) ON DELETE SET NULL,
  max_price INTEGER,
  max_unit_price REAL,
  basis TEXT NOT NULL DEFAULT '',
  enabled INTEGER NOT NULL DEFAULT 1,
  interval_min INTEGER NOT NULL DEFAULT 15,
  cooldown_min INTEGER NOT NULL DEFAULT 360,
  last_checked_at TEXT,
  created_at TEXT NOT NULL
);
CREATE TABLE IF NOT EXISTS hotdeal_alerts (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  watch_id INTEGER NOT NULL REFERENCES hotdeal_watches(id) ON DELETE CASCADE,
  source TEXT NOT NULL,
  post_key TEXT NOT NULL,
  url TEXT NOT NULL,
  title TEXT NOT NULL,
  price INTEGER,
  unit_price REAL,
  matched_keyword TEXT NOT NULL,
  sent_at TEXT,
  created_at TEXT NOT NULL,
  UNIQUE(source, post_key)
);
CREATE INDEX IF NOT EXISTS ix_hotdeal_alerts_recent ON hotdeal_alerts(created_at DESC);
CREATE INDEX IF NOT EXISTS ix_hotdeal_alerts_watch ON hotdeal_alerts(watch_id, created_at DESC);
CREATE TABLE IF NOT EXISTS sent_alerts (
  source TEXT NOT NULL,
  post_id TEXT NOT NULL,
  sent_at TEXT NOT NULL,
  PRIMARY KEY (source, post_id)
);
"""


def now_kst() -> str:
    return datetime.now(KST).strftime("%Y-%m-%d %H:%M:%S")


def conn():
    c = sqlite3.connect(DB, timeout=5)
    c.row_factory = sqlite3.Row
    c.execute("PRAGMA journal_mode=WAL")
    c.execute("PRAGMA busy_timeout=5000")
    return c


def init_db():
    with conn() as c:
        c.executescript(SCHEMA)


def load_watches():
    with conn() as c:
        return [dict(r) for r in c.execute("SELECT * FROM hotdeal_watches WHERE enabled=1")]


# ---------- 가격·수량 파싱 ----------
def parse_price(text: str):
    """제목/요약에서 첫 번째 '12,900원' 형태를 뽑는다. (22,910원/무배) → 22910"""
    if not text:
        return None
    m = re.search(r"([0-9][0-9,]{2,})\s*원", text)
    return int(m.group(1).replace(",", "")) if m else None


def unit_price(title: str, price: int, basis: str):
    """제목의 '1kg x 3팩'·'20구' 같은 표기로 기준단가를 계산. 불가능하면 None."""
    if not price or not basis:
        return None
    # v2.8: 개수 기준(달걀 '20구' 포함). 여러 개수 표기가 있으면 첫 번째를 쓴다.
    if basis in ("1개", "1매"):
        m_cnt = re.search(r"(\d+)\s*(?:개|구|입|매|팩|병|봉|세트)", title)
        return price / int(m_cnt.group(1)) if m_cnt and int(m_cnt.group(1)) > 0 else None
    m = re.search(r"(\d+(?:\.\d+)?)\s*(kg|g|ml|l)\s*[x×*]\s*(\d+)", title, re.I)
    if m:
        amt, unit, n = float(m.group(1)), m.group(2).lower(), float(m.group(3))
        total = amt * n * (1000 if unit in ("kg", "l") else 1)   # g·ml 로 환산
        dim = "mass" if unit in ("kg", "g") else "vol"
    else:
        m2 = re.search(r"(\d+(?:\.\d+)?)\s*(kg|g|ml|l)\b", title, re.I)
        if not m2:
            return None
        amt, unit = float(m2.group(1)), m2.group(2).lower()
        total = amt * (1000 if unit in ("kg", "l") else 1)
        dim = "mass" if unit in ("kg", "g") else "vol"
    base = {"100g": ("mass", 100), "100ml": ("vol", 100), "1L": ("vol", 1000), "1kg": ("mass", 1000)}
    if basis not in base or base[basis][0] != dim or total <= 0:
        return None
    return price / (total / base[basis][1])


# ---------- 소스 읽기 ----------
async def fetch_posts(client: httpx.AsyncClient, url: str):
    """RSS 1회 조회. 304면 빈 목록."""
    r = await client.get(url, headers={"User-Agent": UA})
    if r.status_code == 304:
        return []
    if r.status_code in (403, 429):
        raise RuntimeError(f"blocked:{r.status_code}")
    r.raise_for_status()
    feed = feedparser.parse(r.content)
    out = []
    for e in feed.entries:
        link = e.get("link", "")
        q = parse_qs(urlparse(link).query)
        key = q.get("no", [""])[0] or hashlib.sha1(link.encode()).hexdigest()
        pp = e.get("published_parsed") or e.get("updated_parsed")
        ts = datetime(*pp[:6], tzinfo=timezone.utc).timestamp() if pp else None
        out.append({"key": key, "title": html.unescape(e.get("title", "")),
                    "summary": html.unescape(e.get("summary", "")), "link": link, "posted_ts": ts})
    return out


# ---------- 매칭·중복 ----------
def keyword_tokens(keyword: str):
    """쉼표로 나눈 키워드 목록(대체 표현). 예: '난각번호1번, 유정란' → ['난각번호1번','유정란']"""
    return [t.strip().lower() for t in re.split(r"[,\uff0c]", keyword or "") if t.strip()]


def matches(w, post):
    """스케줄러: 목록 중 **하나라도** 제목/요약에 있으면 후보(OR).
    수동 판정(§8.11)은 뽐뿌를 키워드 전체 AND 로 검색한 뒤 그 안에서 같은 규칙을 적용한다."""
    hay = (post["title"] + " " + post["summary"]).lower()
    toks = keyword_tokens(w["keyword"])
    if not toks or not any(t in hay for t in toks):
        return False
    for ex in [x.strip().lower() for x in (w["exclude_words"] or "").split(",") if x.strip()]:
        if ex in hay:
            return False
    return True


def reserve_alert(source: str, post_key: str) -> bool:
    """v2.8: 게시글 ID 중복 방지. 이미 예약(발송)된 글이면 False."""
    with conn() as c:
        cur = c.execute("INSERT OR IGNORE INTO sent_alerts(source, post_id, sent_at) VALUES(?,?,?)",
                        (source, post_key, now_kst()))
        return cur.rowcount > 0


def release_alert(source: str, post_key: str):
    """발송 실패 시 예약 취소 — 다음 주기에 다시 시도한다."""
    with conn() as c:
        c.execute("DELETE FROM sent_alerts WHERE source=? AND post_id=?", (source, post_key))


def save_alert(w, source, post, price, uprice) -> bool:
    """쿨다운(기본 6시간) 안의 같은 키워드는 False. 중복 예약은 호출부에서 먼저 검사한다."""
    with conn() as c:
        last = c.execute(
            "SELECT created_at FROM hotdeal_alerts WHERE watch_id=? AND sent_at IS NOT NULL "
            "ORDER BY id DESC LIMIT 1", (w["id"],)).fetchone()
        if last:
            t = datetime.strptime(last["created_at"], "%Y-%m-%d %H:%M:%S").replace(tzinfo=KST)
            if datetime.now(KST) - t < timedelta(minutes=int(w["cooldown_min"] or 360)):
                return False
        c.execute(
            "INSERT OR IGNORE INTO hotdeal_alerts"
            "(watch_id, source, post_key, url, title, price, unit_price, matched_keyword, created_at)"
            " VALUES(?,?,?,?,?,?,?,?,?)",
            (w["id"], source, post["key"], post["link"], post["title"][:200],
             price, uprice, w["keyword"], now_kst()))
        return True


# ---------- 텔레그램 ----------
async def send_telegram(text: str, disable_preview: bool = True) -> bool:
    """내부 서버 .env의 TELEGRAM_BOT_TOKEN / TELEGRAM_CHAT_ID 사용. 토큰은 로그에 남기지 않는다."""
    if not TG_TOKEN or not TG_CHAT:
        log.warning("TELEGRAM_BOT_TOKEN / TELEGRAM_CHAT_ID 가 없습니다 — 발송 건너뜀")
        return False
    url = f"https://api.telegram.org/bot{TG_TOKEN}/sendMessage"
    payload = {"chat_id": TG_CHAT, "text": text, "parse_mode": "HTML",
               "disable_web_page_preview": disable_preview}
    for attempt in range(3):
        try:
            async with httpx.AsyncClient(timeout=10) as c:
                r = await c.post(url, json=payload)
            body = r.json() if r.headers.get("content-type", "").startswith("application/json") else {}
            if r.status_code == 200 and body.get("ok"):
                return True
            if r.status_code == 429:                      # 초당/분당 제한
                wait = int(body.get("parameters", {}).get("retry_after", 3))
                log.warning("telegram 429 — %ss 대기", wait)
                await asyncio.sleep(wait)
                continue
            log.error("telegram %s: %s", r.status_code, r.text[:200])
            return False
        except Exception as e:                            # 네트워크 오류만 재시도
            log.warning("telegram 오류(%s회): %s", attempt + 1, e)
            await asyncio.sleep(2 ** attempt)
    return False


def alert_text(w, post, price, uprice):
    lines = [f"🔥 <b>{html.escape(post['title'][:140])}</b>"]
    if price:
        tail = f" · {w['basis']}당 {uprice:,.0f}원" if uprice else ""
        lines.append(f"가격 <b>{price:,}원</b>{tail}")
    cond = []
    if w["max_price"]:
        cond.append(f"상한 {w['max_price']:,}원")
    if w["max_unit_price"]:
        cond.append(f"기준단가 {w['max_unit_price']:,.0f}원 이하")
    lines.append(f"키워드 «{html.escape(w['keyword'])}»" + (" · " + " / ".join(cond) if cond else ""))
    lines.append(html.escape(post["link"]))
    return "\n".join(lines)


# ---------- 1회 실행 ----------
async def tick():
    watches = load_watches()
    if not watches:
        return
    now_ts = datetime.now(KST).timestamp()
    async with httpx.AsyncClient(follow_redirects=True, timeout=20) as client:
        for source, url in SOURCES.items():
            if not url:
                continue
            try:
                posts = await fetch_posts(client, url)
            except Exception as e:
                log.warning("소스 %s 조회 실패: %s", source, e)
                continue
            for w in watches:
                # v2.8: 조회 범위 = 주기 × 1.5배 (1분 → 90초, 15분 → 22분 30초)
                interval_sec = int(w["interval_min"] or 15) * 60
                lookback_sec = int(interval_sec * LOOKBACK_MULT)
                cutoff = now_ts - lookback_sec
                for post in posts:
                    if post.get("posted_ts") and post["posted_ts"] < cutoff:
                        continue                     # 조회 범위 밖(RSS가 오래된 글을 섞을 때)
                    if not matches(w, post):
                        continue
                    price = parse_price(post["title"]) or parse_price(post["summary"])
                    if w["max_price"] and (price is None or price > w["max_price"]):
                        continue
                    up = unit_price(post["title"], price, w["basis"])
                    if w["max_unit_price"] and (up is None or up > w["max_unit_price"]):
                        continue
                    if not reserve_alert(source, post["key"]):
                        continue                     # 이미 알린 게시글 ID
                    if not save_alert(w, source, post, price, up):
                        continue                     # 쿨다운
                    ok = await send_telegram(alert_text(w, post, price, up))
                    if ok:
                        with conn() as c:
                            c.execute("UPDATE hotdeal_alerts SET sent_at=? WHERE source=? AND post_key=?",
                                      (now_kst(), source, post["key"]))
                    else:
                        release_alert(source, post["key"])   # 실패 → 다음 주기 재시도
                    await asyncio.sleep(1.2)          # 텔레그램 초당 제한 회피


if __name__ == "__main__":
    logging.basicConfig(level=logging.INFO)
    init_db()
    asyncio.run(tick())
```

### 8.5 스케줄러에 거는 두 가지 방법

**① cron (추천 — 장애가 앱 프로세스와 분리됨)**

```cron
# /etc/cron.d/consumer-hotdeal
# 1분 주기면 `* * * * *`. 주기 × 1.5배만큼 거슬러 보므로 cron이 몇 초 늦어도 글이 빠지지 않는다.
*/15 * * * * www-data cd /opt/consumer && flock -n /tmp/hotdeal.lock \
  .venv/bin/python -m app.hotdeal >> /var/log/consumer/hotdeal.log 2>&1
```

```bash
sudo mkdir -p /var/log/consumer && sudo chown www-data /var/log/consumer
set -a; . /etc/consumer.env; set +a   # 수동 테스트
cd /opt/consumer && .venv/bin/python -m app.hotdeal
```

**② APScheduler (FastAPI 안에서)**

```python
# app/main.py 에 추가
import os
from apscheduler.schedulers.asyncio import AsyncIOScheduler
import app.hotdeal as hotdeal

sched = AsyncIOScheduler(timezone="Asia/Seoul")
sched.add_job(hotdeal.tick, "interval",
              minutes=int(os.environ.get("HOTDEAL_INTERVAL_MIN", 15)),
              jitter=180, max_instances=1, coalesce=True)

@app.on_event("startup")
def _start():
    hotdeal.init_db()
    sched.start()

@app.on_event("shutdown")
def _stop():
    sched.shutdown(wait=False)
```

> uvicorn을 `--workers 1`로 두세요. 워커가 여러 개면 같은 알림이 중복으로 나갑니다
> (그래도 `UNIQUE(source, post_key)`가 최종 방어선입니다).

### 8.6 텔레그램 환경변수 (내부 서버 `.env`)

성준 님 내부 서버의 `/etc/consumer.env`에 이미 있는 두 값을 그대로 읽습니다. **코드·깃·문서에 토큰을 쓰지 마세요.**

```ini
# /etc/consumer.env  (chmod 600, 소유자 root)
CONSUMER_DB=/var/lib/consumer/app.db
CONSUMER_TOKEN=<앱 API 토큰>
TELEGRAM_BOT_TOKEN=<봇 토큰>
TELEGRAM_CHAT_ID=<성준 님 chat id 또는 알림방 id>
HOTDEAL_INTERVAL_MIN=15
HOTDEAL_LOOKBACK_MULT=1.5
HOTDEAL_MANUAL_DAYS=7
PPOMPPU_RSS=https://www.ppomppu.co.kr/rss.php?id=ppomppu
```

```ini
# /etc/systemd/system/consumer.service 안
EnvironmentFile=/etc/consumer.env
```

```bash
# 적용·확인 (토큰이 화면에 남지 않게 주의)
sudo systemctl restart consumer
set -a; . /etc/consumer.env; set +a
curl -s "https://api.telegram.org/bot${TELEGRAM_BOT_TOKEN}/getMe" | head -c 300; echo
# 실제 발송 테스트
curl -s -X POST "https://api.telegram.org/bot${TELEGRAM_BOT_TOKEN}/sendMessage" \
  -d chat_id="${TELEGRAM_CHAT_ID}" -d text="알뜰소비장터 감시 테스트 ✅" | head -c 300; echo
```

* 값이 비어 있으면 `send_telegram()`이 경고만 남기고 건너뜁니다(스케줄러는 계속 돎).
* 봇 토큰·chat id가 서버에 아직 없다면: BotFather에서 `/newbot` → 토큰 발급 → 봇에게 `/start` →
  `https://api.telegram.org/bot<TOKEN>/getUpdates`의 `chat.id`를 `TELEGRAM_CHAT_ID`에 넣습니다.
  단체방이면 chat id가 `-100…`처럼 음수이고, 봇을 방에 먼저 초대해야 합니다.
* 토큰이 새면 BotFather `/revoke`로 즉시 교체하고 `.env`를 바꾼 뒤 재시작하세요.
* **전송 제한**: 같은 채팅에 초당 1건·분당 20건 수준. 위 코드처럼 발송 사이 `sleep(1.2)`를 둡니다.

### 8.7 봇 차단·약관 주의 (핫딜 게시판)

1. **RSS 우선**. 뽐뿌처럼 공개 RSS가 있으면 HTML 목록을 긁지 마세요. 요청 1회로 끝나 부하가 가장 적습니다.
2. **간격**: 10~30분에 1회, 도메인당 동시 1요청. 새벽에 몰아 돌리지 말고 `jitter`를 둡니다.
3. **조건부 GET**: `If-None-Match`/`If-Modified-Since`로 304면 파싱을 건너뜁니다(트래픽 절감).
4. **차단 신호**: 403·429·캡차 페이지(`잠시만요, 요청을 확인중이에요`)를 만나면 그 소스를 **30분 → 2시간 → 6시간**
   백오프하고, 3회 연속이면 자동 비활성 + 텔레그램으로 상태를 알립니다. 조용한 실패가 가장 위험합니다.
5. **로그인·유료 게시판 금지**: 회원 전용·비공개 게시판은 대상이 아닙니다. 공개 목록만 봅니다.
6. **저장 범위**: 제목·가격·링크만 저장하고 본문 전체를 복제하지 않습니다. 알림에는 원문 링크를 답니다.
7. **User-Agent**: 용도가 드러나는 값을 쓰고, IP 회전·프록시 우회는 약관 위반 소지가 있어 기본 미사용.
8. **사이트 개편**: 파서가 깨지면 `last_status`/실패 카운트를 남겨 다음 날 바로 알 수 있게 합니다.

### 8.8 API (서버 → 앱·관리자)

| Method | Path | Body / Query | 설명 |
|---|---|---|---|
| GET | `/api/hotdeal/watches` | — | 감시 키워드 목록 + 최근 알림 수 |
| POST | `/api/hotdeal/watches` | `{keyword, excludeWords?, productCode?, maxPrice?, maxUnitPrice?, basis?, intervalMin?}` | 키워드 등록 |
| PATCH | `/api/hotdeal/watches/{id}` | `{enabled?, maxPrice?, maxUnitPrice?, excludeWords?}` | 켜기/끄기·조건 변경 |
| DELETE | `/api/hotdeal/watches/{id}` | — | 삭제(알림 기록은 CASCADE) |
| GET | `/api/hotdeal/alerts` | `unread=1&limit=20` | `{alerts:[{id, productCode, productName?, keyword, title, price, unitPrice, basis?, url, sentAt, createdAt?, read}], total}` — 앱은 `title·price·unitPrice·basis·url·sentAt·read`를 그대로 표시 |
| POST | `/api/hotdeal/alerts/{id}/read` | — | 읽음 처리(앱 배지용) · `204` |
| POST | `/api/hotdeal/tick` | — | 즉시 1회 조회(앱 「뽐뿌 RSS 지금 확인」). 429/403이면 `{status:"blocked", http:403}` |
| POST | `/api/hotdeal/check` | `{keyword, basis?, maxUnitPrice?, excludeWords?, at?}` | **v2.12 앱 「뽐뿌 실시간 조회 (최근 7일)」**. 최근 7일 글만 실제 조회해 `posts[{key,title,posted,price,unitPrice,pass,url}]`·`searchUrl`·`skippedOld`·`blocked` 반환(발송 없음, §8.11) |
| POST | `/api/telegram/test` | — | **v2.12 앱 「텔레그램 테스트 발송」**(§3.9). `{ok:true,chatId,at}` 또는 `409` |

**`POST /api/hotdeal/tick` 응답 예** (앱이 이 필드로 결과 문구를 만든다)

```json
{ "status": "ok", "checked": 20, "matched": 2, "sent": 1, "newAlerts": 1, "skippedOld": 18,
  "server": {"hotdeal": {"lastTickAt": "2026-11-30 13:52:41", "lastStatus": "ok", "sent": 12}} }
```

> 차단(403/429)이면 `{"status":"blocked","http":403}` — 앱은 「봇 차단 — 잠시 후 다시 시도」로 표시하고 멈추지 않습니다.
> `newAlerts`가 없어도 되면 `sent`를 쓴다.

### 8.9 (보조) 구매 URL 현재가 재확인 — `price_watch`

핫딜 게시판에 잘 안 올라오는 품목만 쓰는 **2순위** 설계입니다. 쿠팡·네이버는 봇 차단과 동적 렌더링이 강해서
`httpx` → (실패 시) Playwright 순으로 시도하고, 실패는 정상 상태로 기록합니다.

```sql
CREATE TABLE IF NOT EXISTS price_watch (
  id             TEXT PRIMARY KEY,               -- pw-…
  product_code   TEXT NOT NULL REFERENCES products(code) ON DELETE CASCADE,
  url            TEXT NOT NULL,
  store          TEXT NOT NULL DEFAULT '',
  selector       TEXT NOT NULL DEFAULT '',        -- 가격 텍스트 CSS 선택자(비우면 JSON-LD/meta)
  enabled        INTEGER NOT NULL DEFAULT 1,
  interval_min   INTEGER NOT NULL DEFAULT 360,
  alert_ratio    REAL NOT NULL DEFAULT 0.05,      -- 역대 최저가 대비 +5%
  last_price     INTEGER,
  last_status    TEXT NOT NULL DEFAULT 'new',     -- new|ok|oos|blocked|parse_fail|error
  last_checked_at TEXT,
  last_alert_at  TEXT,
  fail_count     INTEGER NOT NULL DEFAULT 0,
  created_at     TEXT NOT NULL
);
CREATE TABLE IF NOT EXISTS price_history (
  id         INTEGER PRIMARY KEY AUTOINCREMENT,
  watch_id   TEXT NOT NULL REFERENCES price_watch(id) ON DELETE CASCADE,
  price      INTEGER NOT NULL,
  status     TEXT NOT NULL DEFAULT 'ok',
  checked_at TEXT NOT NULL
);
```

* 규칙: `last_price <= MIN(price_history.price) * (1 + alert_ratio)` 이고 `last_price < COALESCE(last_alert_price, 1e12)`일 때만 알림.
  같은 watch는 24시간에 1회. `품절`이면 `status='oos'`로 기록하고 알림에서 제외.
* 파싱 순서: `JSON-LD offers.price` → `meta[property=product:price:amount]` → 사용자가 지정한 `selector`.
  정가/판매가가 같이 있으면 **판매가**를 쓰고, 통화·천 단위를 검증합니다.
* `GET /api/watch/alerts?unread=1` → `{alerts:[{productCode, productName, store, price, minPrice, ratio, unitPrice, url, checkedAt}]}`.
  문구 예: `제주삼다수 2L×6 · 쿠팡 8,900원 (역대 최저 9,000원의 99%)`.
* Playwright 폴백은 `headless=True`, 모바일 UA·viewport, `wait_until="domcontentloaded"` 후 0.8~1.8초 랜덤 대기.
  로그인 필요한 회원가는 다루지 않습니다(계정 공유·약관 위반 위험).

### 8.10 앱 연동 상태 (v2.12)

`index.html`은 설정·판정 UI와 함께, **서버 모드에서는 실제 API를 직접 호출**합니다(가짜 크롤링·가짜 발송 없음).

| 앱 화면 | 상태 | 서버에서 붙일 것 |
|---|---|---|
| 제품 모달 `🔔 핫딜 가격 감지` | 완료(v2.4) | `products.watch` 저장·불러오기(`POST/PATCH /api/products`의 `watch`) |
| `환경설정 탭 → 알림 설정` — 서버 모드: `.env` 배지·테스트·RSS 확인·발송 내역 | **완료(v2.12)** | `GET/PUT /api/settings` · `POST /api/telegram/test` · `POST /api/hotdeal/tick` · `GET /api/hotdeal/alerts` |
| `환경설정 탭 → 알림 설정` — 정적 모드: 토큰·챗 ID·규칙 시뮬레이터 | 완료(v2.4~v2.9) | 토큰·챗 ID는 `.env`로만 옮기고 앱에는 남기지 않음 |
| `🔎 뽐뿌 실시간 조회 (최근 7일)` | **완료(v2.12)** | `POST /api/hotdeal/check`(§8.11) — 실제 게시글 목록 렌더 |
| `🔔 최근 핫딜 발송 내역` | **완료(v2.12)** | `GET /api/hotdeal/alerts?limit=20` + `POST /api/hotdeal/alerts/{id}/read` |
| 발송 알림 배지(구매 이력 탭) | 미연동(선택) | `GET /api/hotdeal/alerts?unread=1` → 배지, 지금은 알림 설정 안의 목록으로 확인 |

### 8.11 수동 판정 테스트 — 최근 7일 (`POST /api/hotdeal/check`)

앱의 `🔎 뽐뿌 실시간 조회 (최근 7일)`(정적 모드에서는 `🧪 판정 테스트`)와 **같은 규칙**을 서버에서 돌리는 API입니다. 발송은 하지 않습니다(dry-run).

**규칙**

1. **검색**: `ppomppu_search_url(keyword)` — 등록 키워드의 `,`를 공백으로 바꾼 **전체 키워드**를
   `quote_plus` 로 넘긴다. 뽐뿌는 공백을 `+`(AND)로 처리하므로 `난각번호1번, 유정란` → `난각번호1번+유정란`.
   실측(2026-11-30): 검색창 값이 `난각번호1번 유정란`으로 들어가고 두 단어가 모두 걸린 글만 나온다.
   > **v2.12 주의**: 앱은 `keyword`를 상황에 따라 **쉼표(`난각번호1번, 유정란`)로 보내기도 하고
   > 이미 공백으로 합친 값(`난각번호1번 유정란`)으로 보내기도 한다. 서버는 **쉼표와 공백 모두로 쪼개** 토큰 배열을 만들 것.
2. **조회 범위**: `now - 7일`(`MANUAL_DAYS=7`) **이내 글만** 판정 대상. 그보다 오래된 글은 목록에 있어도 `skip`.
3. **매칭**: AND 검색 결과 안에서 제목에 키워드가 모두 있는지 확인하고, 제외어가 있으면 버린다.
4. **단가**: `parse_price` → `unit_price`(질량·부피 + **개수 `20구`·`40구`·`60구` 포함**) → 기준단가 `≤ max_unit_price` 이면 통과.
   제목에 `60구/40구`처럼 여러 개수가 있으면 **첫 번째**를 기준으로 계산한다.
5. **방해 금지 시간**은 앱 판정에만 쓰고, 이 API는 `inQuietHours` 값을 같이 돌려줘 앱이 「보류」를 표시한다.

**요청·응답**

```json
POST /api/hotdeal/check
{ "keyword": "난각번호1번, 유정란", "basis": "1개", "maxUnitPrice": 450,
  "excludeWords": "", "at": "2026-11-30T10:50:00+09:00" }
```

```json
{ "keyword": "난각번호1번 유정란",
  "searchUrl": "https://m.ppomppu.co.kr/new/bbs_list.php?id=ppomppu&search_type=sub_memo&keyword=%EB%82%9C...",
  "since": "2026-11-23", "lookbackNote": "판정 테스트는 최근 7일 이내 글만", "blocked": false,
  "posts": [
    { "key": "752479", "title": "[롯데온] 난각번호1번 HACCP 무항생제 당일산란 유정란 20구 (8,990원/무료)",
      "posted": "2026-11-28", "price": 8990, "unitPrice": 449.5, "pass": true,
      "url": "https://m.ppomppu.co.kr/new/bbs_view.php?id=ppomppu&no=752479" },
    { "key": "751033", "title": "[SK스토아] 난각번호1번 무항생제 유정란 60구/40구 (페이코 17,992원/무료)",
      "posted": "2026-11-23", "price": 17992, "unitPrice": 299.9, "pass": true,
      "url": "https://m.ppomppu.co.kr/new/bbs_view.php?id=ppomppu&no=751033" }
  ],
  "skippedOld": 18 }
```

> 앱은 `posts[].url`(없으면 `key`로 `bbs_view.php` 조립)로 「원문 보기 ↗」을 그리고,
> `skippedOld`를 「7일 이전 N건 제외」로, `blocked:true`/HTTP 403을 「봇 차단」으로 표시한다.

**목록 파서** — 2026-11-30 실제 모바일 목록 HTML로 확인한 코드(BeautifulSoup 불필요).
목록 구조가 바뀌면 이 함수만 고치고 `last_status='parse_fail'` 을 남긴다.

```python
LIST_SPLIT = re.compile(r'<li class="[^"]*bbs_list[^"]*"[^>]*>')

def parse_ppomppu_list(src: str):
    """모바일 게시판 목록 → [{key(글번호), title, posted(YYYY-MM-DD), link}]"""
    out = []
    for blk in LIST_SPLIT.split(src)[1:]:
        m = re.search(r'href="([^"]*bbs_view\.php[^"]*)"', blk)
        if not m:
            continue
        href = html.unescape(m.group(1))
        no = re.search(r'[?&]no=(\d+)', href)
        t = re.search(r'<li class="title"[^>]*>(.*?)</li>', blk, re.S)
        if not (no and t):
            continue
        title = re.sub(r'<span class="rp">.*?</span>', '', t.group(1), flags=re.S)   # 댓글 수 제거
        title = re.sub(r'\s+', ' ', html.unescape(re.sub(r'<[^>]+>', '', title))).strip()
        tm = re.search(r'<time[^>]*>(\d{2})-(\d{2})-(\d{2})</time>', blk)
        posted = f"20{tm.group(1)}-{tm.group(2)}-{tm.group(3)}" if tm else None
        out.append({"key": no.group(1), "title": title, "posted": posted,
                    "link": "https://m.ppomppu.co.kr/new/bbs_view.php?id=ppomppu&no=" + no.group(1)})
    return out


async def check_now(keyword, basis="1개", max_unit_price=None, exclude_words="", at=None):
    """앱 「판정 테스트」 — 실제 뽐뿌 최근 7일 글만 보고 발송은 하지 않는다."""
    url = ppomppu_search_url(keyword)
    async with httpx.AsyncClient(follow_redirects=True, timeout=20) as c:
        r = await c.get(url, headers={"User-Agent": UA})
        r.raise_for_status()
        posts = parse_ppomppu_list(r.text)
    base_day = (at or datetime.now(KST)).date()
    since_day = base_day - timedelta(days=MANUAL_DAYS)
    rows, skipped = [], 0
    for p in posts:
        if p["posted"]:
            d = datetime.strptime(p["posted"], "%Y-%m-%d").date()
            if d < since_day:
                skipped += 1
                continue                      # 최근 7일 밖
        hay = p["title"].lower()
        if any(x.strip().lower() in hay for x in exclude_words.split(",") if x.strip()):
            continue
        price = parse_price(p["title"])
        up = unit_price(p["title"], price, basis) if price else None
        ok = price is not None and (max_unit_price is None or (up is not None and up <= max_unit_price))
        rows.append({**p, "price": price, "unitPrice": up, "pass": ok})
    return {"keyword": " ".join(keyword_tokens(keyword)), "searchUrl": url,
            "since": since_day.isoformat(), "posts": rows, "skippedOld": skipped}
```

```bash
# 서버에서 바로 확인 (FastAPI 없이)
cd /opt/consumer && .venv/bin/python -c "
import asyncio, json, app.hotdeal as h
print(json.dumps(asyncio.run(h.check_now('난각번호1번, 유정란', basis='1개', max_unit_price=450)), ensure_ascii=False, indent=2))"
```

> **실측 결과(2026-11-30 10:50)**: `난각번호1번 유정란` 검색 → 목록 20건 중 최근 7일은 2건.
> ① 11-28 롯데온 `20구 8,990원` → **450원/개** (기준 450원 이하 통과), ② 11-23 SK스토아 `60구/40구 17,992원` → 300원/개.
> 11-19 이전 글 18건은 `skippedOld`로 제외된다.
> **봇 차단**: `curl`(모바일 UA)로는 `m.ppomppu`가 **403**을 돌려줬고, 같은 주소를 실제 브라우저(Playwright)로 열면 **200**이었다(2026-11-30 실측).
> 서버에서 `httpx`만으로 돌리다 403이 나면 `{"status":"blocked","http":403}` 로 돌려주고, 스케줄러는 RSS(§8.3)로 계속 돌린다.
> 수동 판정은 앱의 「뽐뿌 핫딜에서 직접 확인하기」 직링크로 눈으로 보는 것이 가장 안전하다.

---

## 9. 체크리스트

### 9.1 v2.12 듀얼 모드 (서버를 붙일 때 먼저)

- [ ] `GET /consumer/api/health` → 200 JSON(`ok`, `telegramConfigured`)
- [ ] `GET /consumer/api/state` → `products`·`stores`·`categories`·`records`·`alertConfig`·`server`
- [ ] 앱을 열면 헤더 `서버` 배지 · 부제에 `· 서버 저장` · **localStorage에 아무것도 안 쌓임**
- [ ] 기록 저장/수정/삭제 → 새로고침 후에도 유지(`POST/PATCH/DELETE /records`)
- [ ] 제품·구매처·카테고리 CRUD와 설정 저장(`PUT /settings`, 토큰 미전송)
- [ ] `POST /telegram/test` → 텔레그램 수신 · 미설정이면 409와 경고 배지
- [ ] `POST /hotdeal/tick` → `newAlerts` 표시 · 차단 시 `blocked`
- [ ] `POST /hotdeal/check` → 최근 7일 실제 게시글 카드(제목·작성일·가격·단가·원문 링크)
- [ ] `GET /hotdeal/alerts` + `POST /hotdeal/alerts/{id}/read`
- [ ] `POST /backup/import` · `POST /seed/purge` 후 `GET /state` 재조회
- [ ] 서버를 내리고 앱을 열면 `#modeErr` 배너 + 「다시 시도」 (입력이 조용히 사라지지 않음)
- [ ] GitHub Pages는 여전히 정적 모드(콘솔 오류 0 · 412px 가로 넘침 0)

### 9.2 서버·데이터

- [ ] SQLite DDL 적용 + `PRAGMA journal_mode=WAL` 확인
- [ ] 카테고리 CRUD(추가·이름 변경 시 `products.category` 동반 갱신·사용 중 삭제는 `replace` 트랜잭션)
- [ ] `/api/health` 200 (못 띄우면 앱은 조용히 정적 모드로 떨어짐)
- [ ] 제품/구매처/기록 CRUD + 다건 트랜잭션
- [ ] `/api/backup` → `/api/backup/import` 왕복 후 데이터 동일
- [ ] localStorage v2 백업을 1회 업로드해 이관
- [ ] 리포트 기준 변경(1개→100g) 후 기존 이력 단가 재계산 확인
- [ ] 저장 후 폼 초기화(쿠폰 포함) 확인
- [ ] HTTPS·토큰·CSP·`noindex` 확인
- [ ] `.backup` 크론 + 복원 리허설
- [ ] 412px 모바일에서 가로 스크롤 0 확인
- [ ] 모달·수정 진입 **모든 레이어가 뒤로가기 1번에 닫히고 앱을 나가지 않는지** 확인
- [ ] 핫딜 스케줄러: `python -m app.hotdeal` 수동 1회 → 텔레그램 수신 확인, 같은 글 2번 실행 시 중복 발송 0건
- [ ] 조회 범위 `interval_sec × 1.5`(설정 `lookbackMultiplier`)가 실제 `hotdeal_watches.interval_min`과 맞는지 확인
- [ ] `sent_alerts(source, post_id)` 존재 + 같은 글 2회 실행 시 1행만 남는지 확인(발송 실패 시 행이 지워져 재시도되는지도)
- [ ] `POST /api/hotdeal/check`로 난각번호 상품을 판정: 20구 8,990원 → 450원/개, 7일 밖 글 수만큼 `skippedOld`
- [ ] `/etc/consumer.env`에 `TELEGRAM_BOT_TOKEN`·`TELEGRAM_CHAT_ID` 존재(권한 600), 코드에 토큰 없음
- [ ] 뽐뿌 RSS 304/차단(403·429) 시 백오프·자동 비활성 동작 확인
