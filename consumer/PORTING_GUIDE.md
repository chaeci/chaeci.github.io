# 채씨네 알뜰소비장터 v2.3 — 내부 서버 포팅 가이드

> 대상: `chaeci.github.io/consumer` (단일 HTML + localStorage) → 사내/개인 서버
> (Nginx + FastAPI + SQLite) 이관
> 작성: 2026-11-29 · 앱 버전 v2.7 (2026-11-30)

이 문서는 지금 GitHub Pages에서 도는 **한 파일짜리 앱**(`consumer/index.html`)을
성준 님 내부 서버(Ubuntu + Nginx + Python)로 옮길 때 필요한 **아키텍처·데이터 모델·API 명세·
프런트 이관 절차·배포 예시·보안 주의사항**을 담고 있습니다.

### v2.1 변경점 (2026-11-29)

구조·테이블은 v2.0과 같고, 아래 동작만 추가되었습니다. 포팅 시 서버 쪽에서도 같이 맞춰 주세요.

| 항목 | 내용 | 서버 반영 |
|---|---|---|
| 기본 구매처 | `DEFAULT_STORES`에 `쿠팡·네이버쇼핑·SSG닷컴·마켓컬리`(온라인) 포함 8곳. DB에 `storesSeeded:'v2.1'` 플래그를 두고 **한 번만** 채움(사용자가 지운 구매처는 되살리지 않음) | `stores`에 `meta`/`settings` 컬럼 또는 별도 설정 테이블로 플래그 보관 |
| 구매처 자동 등록 | 기록 저장 시 구매처명이 `stores`에 없으면 **저장과 동시에 등록**(구분은 그 기록의 `channel`) | `POST /records`에서 `stores` upsert(이름 유니크) |
| 예전 이력 구매처 | 앱 로드 시 기록에만 있던 구매처명을 `stores`로 1회 승격 | 마이그레이션 SQL 1회 |
| 구매처 목록 필터 | ~~기록 화면 `전체/온라인/오프라인` + 이름 검색 → 드롭박스·칩~~ → **v2.2에서 제거**(아래 v2.2 변경점의 자동완성 하나로 통일) | 프런트 전용 |
| 코드 관리 검색 | 제품(이름·`PRD-`코드) / 구매처(온·오프라인 + 이름) 검색 | 프런트 전용(`GET` 쿼리로 넘길 때 `q`, `channel`) |
| 뒤로가기 | 모달·상세·수정 진입을 `history.pushState` 레이어로 쌓고 `popstate`에서 한 겹씩 닫음. 수정 진입 시 원래 탭·스크롤 복귀(`history.scrollRestoration='manual'`) | 프런트 전용 |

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

### v2.7 변경점 (2026-11-30)

화면·검증만 바뀌었습니다. **데이터 구조와 API는 v2.6과 동일**해서 서버에서 맞출 것은 없습니다.

| 항목 | 내용 | 서버 반영 |
|---|---|---|
| 판정 결과 즉시 노출 | 감지 제품 카드를 누르거나 `판정 테스트`를 누르면 결과 카드(`#simOut`)로 부드럽게 스크롤하고, 카드 맨 위에 **`🕒 방금 판정 완료 · HH:MM:SS`** 배지 + **1초 하이라이트**(`animation: simFlash`)를 준다 | 프런트 전용 |
| 뽐뿌 검색 링크 | `www.ppomppu.co.kr/zboard/zboard.php?...&keyword=` 는 **모바일 UA에서 `m.ppomppu.co.kr/new/bbs_list.php?id=ppomppu&extref=1` 로 302 리다이렉트되며 `keyword`가 사라짐**(실측). 앱은 **`https://m.ppomppu.co.kr/new/bbs_list.php?id=ppomppu&search_type=sub_memo&keyword=<UTF-8 인코딩>`** 을 쓴다(EUC-KR 인코딩도 먹지만 UTF-8로 충분, 검색창에 키워드가 들어가고 결과가 걸러지는 것을 확인) | 알림 본문의 `link` 필드도 같은 모바일 주소 형식으로 생성 권장 |
| 품목 행(오프라인 3줄) | **온라인**은 v2.6 그대로 2줄(`수량 [ ] [단위] × [ ] 개 \| 금액 [ ] 원`). **오프라인**은 2줄=수량, **3줄=`금액 [ ] 원 \| 할인 [ ] 원`** 을 2칸 균등 그리드로 나란히 둔다(할인은 오프라인 전용, 온라인으로 바꾸면 값 0 + 줄 자체가 사라짐 → 행 재렌더) | 프런트 전용 |
| 상단 바 고정 | 헤더(`.appbar`: 브랜드 + 탭 + 기록 도구 바)를 `position:sticky` → **`position:fixed`** 로 바꾸고, 실제 높이를 `--hdr-h` 로 재서 `body{padding-top:var(--hdr-h)}` 에 반영한다(`syncHeaderHeight()` + `ResizeObserver`). 신규/수정 모드·구매처 선택·영수증 박스 여닫기·맨 아래 스크롤에서도 항상 상단 고정 | 프런트 전용(포팅 시 레이아웃도 동일하게) |

---

## 1. 지금 구조 (v2.7)

```
consumer/index.html
├─ <style>   모바일 우선(412px) CSS, 삼성 인터넷 강제 다크모드 대응(라이트 고정)
├─ <body>    메인 탭 3개 패널 + ⚙️ 환경설정 레이어 + 모달 3개
│   ├─ #panel-record   통합 기록(1행=단건, N행=다건 일괄) + 탭 아래 고정 바(새 기록 작성·초기화)
│   ├─ #panel-report   제품별 단가 리포트(최근 구매 제품 기본 선택 + SVG 차트)
│   ├─ #panel-history  구매 이력(필터·수정·삭제)
│   └─ #panel-codes    ⚙️ 환경설정 레이어(제품코드 / 구매처 / 카테고리 / 알림 설정) + 데이터 관리
└─ <script>  IIFE 한 덩어리
    ├─ 계산      unitPrice(금액, 총량, 단위, 비교기준, 개수)
    ├─ 저장      localStorage 'consumerReport.v2' (JSON 한 덩어리)
    ├─ 파서      롯데마트 스마트영수증(001~ 블록) · 품목 줄 · 쿠팡/주유 문자
    └─ 화면      renderReport / renderHistory / renderProducts / renderStores …
```

### 저장 키

| 키 | 용도 | 비고 |
|---|---|---|
| `consumerReport.v2` | v2.0 데이터 전체 | `{version:2, products:[], stores:[], records:[]}` |
| `consumerReport.v1` | v1.x 원본 | **지우지 않음**. v2 키가 없을 때 한 번 읽어 이관 |
| `consumerReport.v1.cartDraft` 등 | v1.x 임시값 | v2에서 사용하지 않음 |

### 데이터 흐름

```
[기록 폼 입력] → recalc() (할인 배분·단가 미리보기)
        ↓ 저장
collectRecords() → normalizeRecord() → db.records.push() → saveDB() (localStorage)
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
| `basis` | enum | 비교 기준: `1개` `100g` `100ml` `1L` `1매` |
| `memo` | string | 메모(60자) |
| `createdAt` | string | `YYYY-MM-DD` |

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
  · 비교 기준 100g, 수량 628g → net ÷ 6.28
  · 비교 기준 1개, 수량 750ml×5병 → net ÷ 5 (1개당)
기준 차원이 바뀌면(예: 1개 → 100g) 기존 이력의 수량 단위(개)가 중량과 맞지 않아
단가가 표시되지 않을 수 있습니다. 이력은 보존되며, 그 기록을 열어 수량 단위(g)를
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
              CHECK (basis IN ('1개','100g','100ml','1L','1매')),
  memo        TEXT NOT NULL DEFAULT '',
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
| GET | `/api/health` | `{"ok":true,"version":"2.0"}` |

### 3.2 제품

| Method | Path | Body / Query | 응답 |
|---|---|---|---|
| GET | `/api/products` | `?q=` (이름·코드 검색) | `[{product}]` |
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
| GET | `/api/backup` | — | `{app:"consumer-report", version:2, exportedAt, categories, products, stores, records}` (다운로드) |
| POST | `/api/backup/restore` | 위와 같은 JSON | **현재 데이터를 교체**(트랜잭션). v1 백업(`purchases`)도 허용 |

### 3.7 시드 데이터 정리

| Method | Path | 설명 |
|---|---|---|
| DELETE | `/api/admin/seed-data` | v1.x 예시 데이터만 삭제. 시드 기록 ID `b-1001~b-1006, b-1101~b-1106, b-1201~b-1205, b-1301~b-1305, b-1401~b-1405` 와, 시드 제품 코드 `PRD-0001~PRD-0006`(생성일 `2026-05-01` + 남은 이력 0건)만. 사용자 데이터는 보존 |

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
    basis: Literal["1개", "100g", "100ml", "1L", "1매"] = "1개"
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
> `PATCH`, `/api/backup/restore`, `/api/admin/seed-data`를 같은 패턴으로 채우면 됩니다.
> SQL은 **항상 파라미터 바인딩**만 사용하세요(문자열 조합 금지).

---

## 4. 프런트엔드 localStorage → `fetch` 이관

### 4.1 바꿔야 하는 지점 (한 파일 안에서)

| 현재 함수/위치 | 역할 | 이관 후 |
|---|---|---|
| `loadDB()` | 시작 시 localStorage 읽기 + v1 이관 | `await GET /api/state`(products·stores·records) 또는 각 목록 병렬 호출 |
| `saveDB()` | 매번 전체 DB 쓰기 | **호출부별 개별 API**: 기록 저장 `POST/PATCH /api/records`, 제품 `POST/PATCH/DELETE`, 구매처 동일 |
| `purgeSeedData()` | 시드만 삭제 | `DELETE /api/admin/seed-data` |
| `exportJSON()` / `pickImport()` | 파일 내보내기/가져오기 | `GET /api/backup` / `POST /api/backup/restore` (+ 파일은 그대로 유지 가능) |
| `storageOK` | 저장 실패 표시 | 네트워크/서버 오류 배너로 대체 |

계산·렌더·파서는 **그대로 재사용**합니다. 서버는 저장만 담당하고, 단가·KPI·차트는
지금처럼 클라이언트가 현재 `basis`로 계산하면 “기준 변경 즉시 재계산”이 유지됩니다.

### 4.2 최소 어댑터 예시

```js
const API = '/api';
const TOKEN = window.__CONSUMER_TOKEN__;   // 로그인 후 주입(또는 HttpOnly 쿠키 세션)

async function api(path, opt = {}) {
  const res = await fetch(API + path, {
    ...opt,
    headers: {
      'Content-Type': 'application/json',
      'Authorization': 'Bearer ' + TOKEN,
      ...(opt.headers || {}),
    },
  });
  if (res.status === 204) return null;
  const body = await res.json().catch(() => ({}));
  if (!res.ok) throw new Error(body?.error?.message || ('HTTP ' + res.status));
  return body;
}

/* 시작 */
async function bootstrap() {
  const [products, stores, records] = await Promise.all([
    api('/products'), api('/stores'), api('/records?limit=100000'),
  ]);
  db = { version: 2, products, stores, records: records.records };
  // 첫 이관: 서버가 비어 있고 브라우저에 v2 데이터가 있으면 1회 업로드
  if (!db.products.length) {
    const local = localStorage.getItem('consumerReport.v2');
    if (local) await api('/backup/restore', { method: 'POST', body: local });
  }
}

/* 저장: 다건이면 한 트랜잭션 */
async function saveRecords(recs, editingId) {
  if (editingId) return api('/records/' + editingId, { method: 'PATCH', body: JSON.stringify(recs[0]) });
  return api('/records', { method: 'POST', body: JSON.stringify({ records: recs }) });
}
```

### 4.3 화면 코드 수정 순서

1. `bootstrap()`을 `init()` 앞에 두고, 로딩 스피너/실패 배너 추가.
2. `recordForm` submit 핸들러: `db.records.push()` 대신 `await saveRecords(recs, ui.editing)` 성공 후
   로컬 `db.records` 갱신(서버 응답 사용).
3. `deleteRecord`, `saveProduct`, `deleteProduct`, `saveStoreEdit`, `btnAddStore` → 개별 API 호출.
4. `renderReport()`의 `latestProductCode()`는 `GET /api/records/latest-product`로 대체 가능(선택).
5. 실패 처리: 저장 실패 시 **입력 폼을 절대 비우지 않고**(현재 코드와 동일 원칙) 오류 배너 표시.
6. 오프라인 임시 저장이 필요하면 localStorage에 `pending` 큐를 두고 재전송(선택).

### 4.4 이관 시 주의

* `records[].id`는 서버가 발급해도 되지만, 프런트가 만든 `r-…`를 그대로 받아도 됩니다(충돌만 방지).
* `coupons`는 `record_coupons`로 분리 저장 → 조회 시 다시 합쳐 내려주세요(프런트 수정 최소화).
* `groupId`는 다건 저장 시 서버에서 한 번만 생성해 모든 행에 같은 값을 넣습니다.
* 날짜(`date`)는 **사용자 로컬 날짜** 기준 `YYYY-MM-DD`. 서버에서 UTC로 변환하지 마세요.
* 백업/복원은 반드시 **트랜잭션 1회**로(중간 실패 시 기존 데이터 보존).

### 4.5 로그인·토큰

가장 단순한 형태(성준 님 1인 사용):

* 서버 환경변수 `CONSUMER_TOKEN`(32자 이상 랜덤) → 기기에 한 번 입력해 localStorage 보관.
* 더 안전하게: Cloudflare Access / Nginx Basic Auth / WireGuard 중 하나로 **앱 전체를 먼저 잠그고**,
  FastAPI는 `127.0.0.1`만 listen.
* 토큰은 URL 쿼리에 넣지 말고 `Authorization` 헤더로만.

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
curl -s -H "Authorization: Bearer $CONSUMER_TOKEN" https://consumer.example.com/api/products
```

---

## 6. 보안·개인정보 주의사항

1. **민감도**: 이 앱의 데이터는 성준 님의 **소비·구매 이력**(구매처, 금액, 날짜, 카드명, 메모)입니다.
   공개 인터넷에 인증 없이 노출하지 마세요. GitHub Pages 버전도 `noindex` + 개인 데이터 0건(시드 제거)입니다.
2. **인증 없는 쓰기 금지**: `POST/PATCH/DELETE`는 반드시 토큰/세션 필요. 읽기도 개인정보이므로 함께 잠그세요.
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
* **환경설정 분리(v2.6)**: 메인 탭은 **기록 / 리포트 / 구매 이력** 3개. 헤더 오른쪽 `⚙️`가 `#panel-codes`(4서브탭 + 데이터 관리)를 **레이어**로 열고, 뒤로가기(`popstate`)·`← 돌아가기`로 직전 메인 탭에 복귀한다. 서브탭 전환도 히스토리 한 칸으로 쌓여 뒤로가기에서 직전 서브탭으로 돌아온다. 헤더의 JSON ⬇/⬆ 아이콘은 데이터 관리 안으로 합쳤다.
* **품목 행(v2.7)**: 1줄=제품 검색·선택·`+`(신규)·`✎`(제품 수정)·`✕`. **온라인 2줄**=`수량 [ ] [단위] × [ ] 개 | 금액 [ ] 원`, **오프라인 3줄**=수량 줄 + `금액 [ ] 원 | 할인 [ ] 원`(2칸 균등, 할인은 오프라인 전용 — 온라인으로 바뀌면 값 0으로 비우고 줄을 없앤다).
* **감지 규칙 시뮬레이터(v2.7)**: 제목은 등록한 **감지 키워드 + 비교 기준단위 1단위 + 가격**으로만 생성(`[쿠팡]`·`× 6입` 같은 임의 표기 없음). 판정 결과 카드로 **자동 스크롤**하고 `🕒 방금 판정 완료 · HH:MM:SS` 배지 + 1초 하이라이트를 준다. 판정 결과에 **뽐뿌 키워드 검색 직링크**(`m.ppomppu.co.kr/new/bbs_list.php?id=ppomppu&search_type=sub_memo&keyword=…`)와 **내 제품 리포트 보기 →**·**제품 수정** 바로가기를 붙인다.
* **상단 바(v2.7)**: 헤더는 `position:fixed` + `body{padding-top:var(--hdr-h)}`. 탭·기록 도구 바 표시/숨김에 맞춰 높이를 다시 재므로 어느 상태에서도 본문이 바 밑에서 시작한다.
* **카테고리 코드화(v2.3)**: `코드 관리` 3서브탭(제품코드·구매처·카테고리). `카테고리 관리`에서 추가·이름 수정·삭제하고, 이름을 바꾸면 제품 카테고리와 이력 필터가 함께 바뀐다. 사용 중인 카테고리는 **대체 카테고리로 옮긴 뒤** 삭제. 제품 모달의 카테고리 `<select>`와 이력의 카테고리 필터가 같은 `db.categories`를 본다.
* **구매 이력 필터(v2.3)**: 상단은 **날짜 + 검색어**, 결과 바로 위에 **온·오프라인 + 카테고리** 2개만. 포인트 사용/미사용 필터는 없다.
* **뒤로가기(레이어)**: 모달·수정 진입마다 `history.pushState` 한 칸, `popstate`에서 맨 위 레이어 하나만 닫는다. 화면에서 닫을 때는 `history.back()`으로 되돌린다. 뒤로가기 대상: 제품 모달, 구매처 모달, **카테고리 모달, 카테고리 삭제 모달**, 확인 모달, 이력·리포트의 수정 진입. 구매처 자동완성 팝오버는 레이어가 아니라 Esc로만 닫힌다.
* **리포트 기본 선택**: 가장 최근 구매일(`date` desc, 동일 날짜면 `createdAt` desc)의 제품.
* **단위 자동**: 제품 선택/신규 등록 시 `basis`에 맞춰 `100g→g, 100ml→ml, 1L→L, 1매→매, 1개→개`.
* **기준 변경 재계산**: 저장 단가를 캐시하지 말고 조회 시 `basis`로 계산(현재 방식).
* **저장 후 초기화**: 쿠폰 배열·토글·입력·카드·포인트·메모·URL·품목 할인까지 모두 초기화.
  (구매처·구매 방식·구매일은 유지)
* **시드 0건**: `products`, `records` 기본값은 빈 배열. `stores`만 쿠팡/이마트/롯데마트.

---

## 8. 핫딜 게시판 키워드 감시 + 텔레그램 알림 (v2.3 메인 자동화)

> **방향 전환**: 내가 산 상품 URL을 계속 다시 긁는 방식(§8.9 보조안)보다,
> **뽐뿌·알구몬 같은 핫딜 게시판을 10~30분마다 가볍게 훑어 키워드·기준가에 맞는 글만 텔레그램으로 받는 것**이
> 훨씬 안정입니다. 가격을 이미 사람이 정리해 올리고, 게시판 목록/RSS 수준이라 봇 차단 부담도 적습니다.
> 이 감시는 **내부 서버(Ubuntu + Nginx + Python)** 에서 돌고, 앱(`index.html`)에는 아직 UI를 넣지 않습니다
> (가짜 크롤링·텔레그램 버튼 금지). 앱 연동은 v2.4에서 `GET /api/hotdeal/alerts` 배지로 붙입니다.

### 8.1 동작 흐름

```
[앱/관리자] 감시 키워드 등록        hotdeal_watches (키워드, 상한가, 기준단가, 활성)
        ↓  10~30분마다 (cron 또는 APScheduler)
[서버] 뽐뿌 RSS / (가능하면) 목록 조회 — 도메인당 1요청, ETag 사용
        ↓
키워드 매칭(제목+요약, 제외어 지원) → 가격 파싱 → 상한가/기준단가 이하인지
        ↓
중복 제외 (source + 게시글 번호/URL UNIQUE) → hotdeal_alerts 기록
        ↓
텔레그램 sendMessage (내부 서버 .env의 TELEGRAM_BOT_TOKEN / TELEGRAM_CHAT_ID)
```

* **감시 주기**: 10~30분(기본 15분). 뽐뿌 RSS는 한 번에 수십 건이라 15분이면 충분합니다.
* **알림은 한 번만**: 같은 게시글(`source`+`post_key`)은 `UNIQUE`로 막고, 같은 키워드는 쿨다운(기본 6시간)을 둡니다.
* **가격 없는 글**: `[나눔]`, `[정보]`처럼 가격이 없으면 `max_price` 조건이 있는 감시에서는 건너뜁니다.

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
  basis          TEXT    NOT NULL DEFAULT '',       -- '100g' '100ml' '1L' '1개' (제품 basis와 동일)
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
```

> `hotdeal_alerts`는 **발송 기록이자 중복 방지 장치**입니다. `INSERT OR IGNORE` 후 `rowcount==0`이면
> 이미 보낸 글이므로 텔레그램을 보내지 않습니다.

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
# app/hotdeal.py — v2.3 핫딜 게시판 키워드 감시 → 텔레그램
import os, re, html, sqlite3, asyncio, hashlib, logging
from datetime import datetime, timedelta, timezone
from urllib.parse import urlparse, parse_qs

import httpx, feedparser

log = logging.getLogger("hotdeal")
KST = timezone(timedelta(hours=9))

DB       = os.environ.get("CONSUMER_DB", "/var/lib/consumer/app.db")
TG_TOKEN = os.environ.get("TELEGRAM_BOT_TOKEN", "")     # ★ 내부 서버 .env에 이미 있는 값
TG_CHAT  = os.environ.get("TELEGRAM_CHAT_ID", "")       # ★ 내부 서버 .env에 이미 있는 값
UA       = os.environ.get("HOTDEAL_UA", "consumer-hotdeal-watch/1.0 (personal use)")

SOURCES = {
    # 뽐뿌게시판 RSS — 제목 예: "[G마켓] … 1kg x 3팩 (22,910원/무배)"
    "ppomppu": os.environ.get("PPOMPPU_RSS", "https://www.ppomppu.co.kr/rss.php?id=ppomppu"),
}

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
    """제목의 '1kg x 3팩' 같은 표기로 기준단가를 계산. 불가능하면 None."""
    if not price or not basis:
        return None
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
        out.append({"key": key, "title": html.unescape(e.get("title", "")),
                    "summary": html.unescape(e.get("summary", "")), "link": link})
    return out


# ---------- 매칭·중복 ----------
def matches(w, post):
    hay = (post["title"] + " " + post["summary"]).lower()
    if w["keyword"].lower() not in hay:
        return False
    for ex in [x.strip().lower() for x in (w["exclude_words"] or "").split(",") if x.strip()]:
        if ex in hay:
            return False
    return True


def save_alert(w, source, post, price, uprice) -> bool:
    """중복이면 False. 쿨다운(기본 6시간) 안에 같은 키워드로 보낸 적이 있어도 False."""
    with conn() as c:
        last = c.execute(
            "SELECT created_at FROM hotdeal_alerts WHERE watch_id=? AND sent_at IS NOT NULL "
            "ORDER BY id DESC LIMIT 1", (w["id"],)).fetchone()
        if last:
            t = datetime.strptime(last["created_at"], "%Y-%m-%d %H:%M:%S").replace(tzinfo=KST)
            if datetime.now(KST) - t < timedelta(minutes=int(w["cooldown_min"] or 360)):
                return False
        cur = c.execute(
            "INSERT OR IGNORE INTO hotdeal_alerts"
            "(watch_id, source, post_key, url, title, price, unit_price, matched_keyword, created_at)"
            " VALUES(?,?,?,?,?,?,?,?,?)",
            (w["id"], source, post["key"], post["link"], post["title"][:200],
             price, uprice, w["keyword"], now_kst()))
        return cur.rowcount > 0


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
    async with httpx.AsyncClient(follow_redirects=True, timeout=20) as client:
        for source, url in SOURCES.items():
            if not url:
                continue
            try:
                posts = await fetch_posts(client, url)
            except Exception as e:
                log.warning("소스 %s 조회 실패: %s", source, e)
                continue
            for post in posts:
                for w in watches:
                    if not matches(w, post):
                        continue
                    price = parse_price(post["title"]) or parse_price(post["summary"])
                    if w["max_price"] and (price is None or price > w["max_price"]):
                        continue
                    up = unit_price(post["title"], price, w["basis"])
                    if w["max_unit_price"] and (up is None or up > w["max_unit_price"]):
                        continue
                    if not save_alert(w, source, post, price, up):
                        continue
                    ok = await send_telegram(alert_text(w, post, price, up))
                    if ok:
                        with conn() as c:
                            c.execute("UPDATE hotdeal_alerts SET sent_at=? WHERE source=? AND post_key=?",
                                      (now_kst(), source, post["key"]))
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
| GET | `/api/hotdeal/alerts` | `unread=1&limit=20` | `{alerts:[{id, productCode, keyword, title, price, unitPrice, url, sentAt, read}]}` |
| POST | `/api/hotdeal/alerts/{id}/read` | — | 읽음 처리(앱 배지용) |
| POST | `/api/hotdeal/tick` | — | 즉시 1회 조회(관리자·테스트). 429/403이면 `{status:"blocked"}` |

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

### 8.10 앱 연동은 다음 버전에

이번 v2.3의 `index.html`에는 **감시·텔레그램 UI를 넣지 않았습니다**. v2.4에서:

1. 앱을 열 때 `GET /api/hotdeal/alerts?unread=1` 1회 → 구매 이력 탭 배지·상단 배너.
2. `코드 관리 → 카테고리 관리` 옆에 `가격 감시` 서브탭(키워드·상한가·기준단가 등록, 켜기/끄기).
3. 알림을 누르면 원문 링크 + 내 제품 리포트(단가 추이)로 연결.

---

## 9. 체크리스트

- [ ] SQLite DDL 적용 + `PRAGMA journal_mode=WAL` 확인
- [ ] 카테고리 CRUD(추가·이름 변경 시 `products.category` 동반 갱신·사용 중 삭제는 `replace` 트랜잭션)
- [ ] `/api/health` 200
- [ ] 제품/구매처/기록 CRUD + 다건 트랜잭션
- [ ] `/api/backup` → `/api/backup/restore` 왕복 후 데이터 동일
- [ ] localStorage v2 백업을 1회 업로드해 이관
- [ ] 리포트 기준 변경(1개→100g) 후 기존 이력 단가 재계산 확인
- [ ] 저장 후 폼 초기화(쿠폰 포함) 확인
- [ ] HTTPS·토큰·CSP·`noindex` 확인
- [ ] `.backup` 크론 + 복원 리허설
- [ ] 412px 모바일에서 가로 스크롤 0 확인
- [ ] 모달·수정 진입 **모든 레이어가 뒤로가기 1번에 닫히고 앱을 나가지 않는지** 확인
- [ ] 핫딜 스케줄러: `python -m app.hotdeal` 수동 1회 → 텔레그램 수신 확인, 같은 글 2번 실행 시 중복 발송 0건
- [ ] `/etc/consumer.env`에 `TELEGRAM_BOT_TOKEN`·`TELEGRAM_CHAT_ID` 존재(권한 600), 코드에 토큰 없음
- [ ] 뽐뿌 RSS 304/차단(403·429) 시 백오프·자동 비활성 동작 확인
