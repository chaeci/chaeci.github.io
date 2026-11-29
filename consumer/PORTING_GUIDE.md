# 채씨네 알뜰소비장터 v2.0 — 내부 서버 포팅 가이드

> 대상: `chaeci.github.io/consumer` (단일 HTML + localStorage) → 사내/개인 서버
> (Nginx + FastAPI + SQLite) 이관
> 작성: 2026-11-29 · 앱 버전 v2.0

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

---

## 1. 지금 구조 (v2.0)

```
consumer/index.html
├─ <style>   모바일 우선(412px) CSS, 삼성 인터넷 강제 다크모드 대응(라이트 고정)
├─ <body>    탭 4개 패널 + 모달 3개
│   ├─ #panel-record   통합 기록(1행=단건, N행=다건 일괄)
│   ├─ #panel-report   제품별 단가 리포트(최근 구매 제품 기본 선택 + SVG 차트)
│   ├─ #panel-history  구매 이력(필터·수정·삭제)
│   └─ #panel-codes    코드 관리(제품코드 / 구매처 / 데이터 관리)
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
| `products` | 제품 코드 마스터(비교 기준 포함) | `db.products[]` |
| `stores` | 구매처 마스터(온라인/오프라인) | `db.stores[]` |
| `records` | **품목 1건의 구매 기록** | `db.records[]` |
| `record_coupons` | 한 기록에 적용된 쿠폰(멀티 쿠폰) | `records[].coupons[]` |

> 다건 일괄 저장은 `records` 여러 행을 같은 `group_id`로 묶은 것입니다.
> (화면의 「🧺 N건 묶음」 배지, 이력의 묶음 표시)

### 2.2 필드 정의 (앱 JSON = API JSON)

#### product

| 필드 | 타입 | 설명 |
|---|---|---|
| `code` | string | `PRD-0001` 형식. 자동 채번 |
| `name` | string | 표준 제품명(40자) |
| `category` | enum | `식품` `생필품` `주유` `육아/기타` |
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

CREATE TABLE IF NOT EXISTS products (
  code        TEXT PRIMARY KEY,
  name        TEXT NOT NULL,
  category    TEXT NOT NULL DEFAULT '육아/기타'
              CHECK (category IN ('식품','생필품','주유','육아/기타')),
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

### 3.3 구매처

| Method | Path | Body | 응답 |
|---|---|---|---|
| GET | `/api/stores` | — | `[{store}]` |
| POST | `/api/stores` | `{name, channel, memo}` | `201 {store}` (중복 이름 `409`) |
| PATCH | `/api/stores/{id}` | `{name?, channel?, memo?}` | `{store}` |
| DELETE | `/api/stores/{id}` | — | `204` (이력의 store 문자열은 그대로 유지) |

### 3.4 기록

| Method | Path | Body / Query | 응답 |
|---|---|---|---|
| GET | `/api/records` | `product, from, to, channel, store, category, point(yes/no), q, limit(30), offset(0)` | `{total, records:[{record}]}` (date desc, createdAt desc) |
| GET | `/api/records/{id}` | — | `{record}` |
| POST | `/api/records` | `{record}` 또는 `{records:[…]}` (다건 일괄, 트랜잭션 1회) | `201 {records:[…]}` |
| PATCH | `/api/records/{id}` | `{record}` (부분 수정) | `{record}` |
| DELETE | `/api/records/{id}` | — | `204` |
| GET | `/api/records/latest-product` | — | `{"code":"PRD-0003"}` (리포트 기본 선택용) |
| GET | `/api/products/{code}/report` | — | `{product, rows:[{record, unitPrice}], kpi:{min,avg3,last,delta}}` (선택 구현) |

`POST /api/records`는 `records[].coupons`를 `record_coupons`에 함께 저장합니다.

### 3.5 백업/복원

| Method | Path | Body | 설명 |
|---|---|---|---|
| GET | `/api/backup` | — | `{app:"consumer-report", version:2, exportedAt, products, stores, records}` (다운로드) |
| POST | `/api/backup/restore` | 위와 같은 JSON | **현재 데이터를 교체**(트랜잭션). v1 백업(`purchases`)도 허용 |

### 3.6 시드 데이터 정리

| Method | Path | 설명 |
|---|---|---|
| DELETE | `/api/admin/seed-data` | v1.x 예시 데이터만 삭제. 시드 기록 ID `b-1001~b-1006, b-1101~b-1106, b-1201~b-1205, b-1301~b-1305, b-1401~b-1405` 와, 시드 제품 코드 `PRD-0001~PRD-0006`(생성일 `2026-05-01` + 남은 이력 0건)만. 사용자 데이터는 보존 |

### 3.7 예시 (FastAPI)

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
    category: Literal["식품", "생필품", "주유", "육아/기타"] = "육아/기타"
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
* **구매처 연동**: `stores`에서 현재 구분(온/오프라인)의 구매처를 칩·드롭다운으로 제공, 직접 입력 허용.
* **리포트 기본 선택**: 가장 최근 구매일(`date` desc, 동일 날짜면 `createdAt` desc)의 제품.
* **단위 자동**: 제품 선택/신규 등록 시 `basis`에 맞춰 `100g→g, 100ml→ml, 1L→L, 1매→매, 1개→개`.
* **기준 변경 재계산**: 저장 단가를 캐시하지 말고 조회 시 `basis`로 계산(현재 방식).
* **저장 후 초기화**: 쿠폰 배열·토글·입력·카드·포인트·메모·URL·품목 할인까지 모두 초기화.
  (구매처·구매 방식·구매일은 유지)
* **시드 0건**: `products`, `records` 기본값은 빈 배열. `stores`만 쿠팡/이마트/롯데마트.

---

## 8. 체크리스트

- [ ] SQLite DDL 적용 + `PRAGMA journal_mode=WAL` 확인
- [ ] `/api/health` 200
- [ ] 제품/구매처/기록 CRUD + 다건 트랜잭션
- [ ] `/api/backup` → `/api/backup/restore` 왕복 후 데이터 동일
- [ ] localStorage v2 백업을 1회 업로드해 이관
- [ ] 리포트 기준 변경(1개→100g) 후 기존 이력 단가 재계산 확인
- [ ] 저장 후 폼 초기화(쿠폰 포함) 확인
- [ ] HTTPS·토큰·CSP·`noindex` 확인
- [ ] `.backup` 크론 + 복원 리허설
- [ ] 412px 모바일에서 가로 스크롤 0 확인
