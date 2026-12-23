# MongoDB: 몰랐던 것과 알게 된 것

공부하면서 헷갈렸던 동작을 내 말로 정리했다. 예제는 동네 책방(`shop`)을 가정하고 직접 만들었고, 실행 결과는 따로 돌려 확인하지 않았다.
모델링과 인덱스는 [mongodb_modeling_index.md](mongodb_modeling_index.md)에 있다.

## 1. 쓰기

### insertMany는 중간에 실패해도 앞의 것은 남는다
- **몰랐던 것**: 하나라도 실패하면 전체가 취소되는 줄 알았다.
- **알게 된 것**: 기본값은 `ordered: true`다. 앞에서부터 하나씩 넣다가 에러가 나면 **거기서 멈추고**, 이미 들어간 문서는 그대로 둔다. `ordered: false`면 실패한 것만 빼고 끝까지 시도한다. 전부 아니면 전무가 필요하면 트랜잭션을 쓴다.

```javascript
db.members.insertMany(
  [{ _id: "m1" }, { _id: "m1" }, { _id: "m2" }],
  { ordered: false }   // m1, m2가 남는다. ordered: true였다면 m1만 남는다
)
```

### upsert에서 `$set`과 `$setOnInsert`
- **몰랐던 것**: upsert로 새로 만들 때만 넣고 싶은 값도 `$set`에 적었다. 그러면 이미 있는 문서의 값까지 덮어쓴다.
- **알게 된 것**: 매번 바꿀 값은 `$set`/`$inc`, 처음 만들 때만 넣을 값은 `$setOnInsert`에 적는다.

```javascript
db.visits.updateOne(
  { memberId: "m1" },
  { $inc: { count: 1 }, $set: { lastAt: new Date() }, $setOnInsert: { firstAt: new Date() } },
  { upsert: true }
)
```

### 줄이는 연산자는 따로 없다
- **몰랐던 것**: `$dec`가 있을 줄 알았다.
- **알게 된 것**: `$inc`에 음수를 준다. "남아 있을 때만 줄이기"는 조건을 **필터에 같이** 넣어야 확인과 차감이 한 번에 일어난다. 먼저 읽고 나중에 줄이면 그 사이에 다른 요청이 끼어들 수 있다.

```javascript
db.coupons.findOneAndUpdate(
  { code: "SPRING", left: { $gte: 1 } },   // 남은 게 없으면 아무것도 찾지 못한다
  { $inc: { left: -1 } },
  { returnDocument: "after" }              // 빼면 바꾸기 전 문서를 돌려준다
)
```

`findAndModify`라면 `new: true`가 같은 역할이고, `remove: true`를 주면 찾은 문서 하나를 지운다.

### 같은 문서를 두 요청이 동시에 건드리면
문서 하나에 대한 쓰기는 원자적이라 차례로 처리된다. 먼저 끝난 쪽이 문서를 지웠다면, 뒤의 수정은 조건에 맞는 문서를 찾지 못하고 그냥 끝난다. `upsert`가 아니면 새로 생기지도 않는다.

### 배열 안의 한 칸만 고치기
- **몰랐던 것**: `"lines.qty"`라고 쓰면 조건에 맞는 칸이 알아서 골라지는 줄 알았다.
- **알게 된 것**: 필터에 맞은 첫 번째 칸을 가리키는 **`$`** 를 넣는다. 여러 칸이면 `$[이름]`과 `arrayFilters`를 쓴다.

```javascript
db.carts.updateOne(
  { _id: "c1", "lines.isbn": "978-1" },
  { $set: { "lines.$.qty": 3 } }
)
db.carts.updateOne(
  { _id: "c1" },
  { $set: { "lines.$[big].gift": true } },
  { arrayFilters: [{ "big.qty": { $gte: 5 } }] }
)
```

## 2. 찾기

### 배열 조건 네 가지

| 하고 싶은 것 | 쿼리 |
|---|---|
| 값 하나가 들어 있나 | `{ tags: "소설" }` |
| 여러 값 중 하나라도 있나 | `{ tags: { $in: ["소설", "시"] } }` (`$in`에는 꼭 배열) |
| 여러 값이 모두 있나 | `{ tags: { $all: ["소설", "신간"] } }` |
| **한 칸**이 여러 조건을 함께 만족하나 | `{ lines: { $elemMatch: { isbn: "978-1", qty: { $gte: 2 } } } }` |

- **몰랐던 것**: `{ "lines.isbn": "978-1", "lines.qty": { $gte: 2 } }`도 마지막 줄과 같은 뜻인 줄 알았다.
- **알게 된 것**: 이 쿼리는 ISBN은 첫째 칸, 수량은 둘째 칸이 맞아도 통과한다. 같은 칸이어야 하면 `$elemMatch`다.
- 숫자 배열에 `{ scores: { $gt: 90 } }`을 쓰면 **하나라도** 90을 넘으면 나온다. "모두 90 초과"는 반대 경우를 뺀다: `{ scores: { $not: { $lte: 90 } } }`. 이러면 배열이 비었거나 필드가 없는 문서도 나온다.

### 안에 든 문서는 점으로 찾는다
`{ address: { city: "포항" } }`은 `address`가 **정확히 그 모양**일 때만 맞는다. 다른 필드가 더 있거나 순서가 다르면 안 나온다. 도시만 볼 때는 `{ "address.city": "포항" }`.

### 정렬
- `sort({ scores: -1 })`은 배열의 가장 큰 값으로, `sort({ "scores.0": -1 })`은 첫 번째 값으로 정렬한다.
- `sort`는 필드 순서가 결과를 바꾼다. `find`의 필드 순서는 결과와 상관없다.

### 글자 찾기

| 방법 | 언제 |
|---|---|
| `/^봄/` | 앞부분이 정해져 있을 때. 인덱스를 잘 쓴다 |
| `/꽃$/`, `/날/` | 끝이나 중간. 인덱스가 있어도 키를 거의 다 봐야 한다 |
| `.collation({ locale: "en", strength: 2 })` | 대소문자를 무시하고 값 전체를 비교. 같은 collation의 인덱스가 있으면 빠르다 |
| `{ $text: { $search: "봄 여행" } }` | 단어 검색. text 인덱스가 먼저 있어야 한다 |
| Atlas Search | 오타 허용(`fuzzy`), 자동 완성(`edgeGram`으로 단어 앞부분을 잘라 둠) |

- **몰랐던 것**: `$text`에서 대소문자를 무시하려면 collation을 붙여야 하는 줄 알았다.
- **알게 된 것**: `$text`는 원래 대소문자를 구분하지 않고, text 인덱스는 collation을 지원하지 않는다. collation은 일반 비교용이다.

## 3. 집계

### `$group`의 `_id`가 묶는 기준이다
필드를 주면 값마다, `null`을 주면 전체를 하나로 묶는다. 필드 값을 쓸 때는 `"$price"`처럼 `$`를 붙인다. `$`가 없으면 그냥 글자다.

```javascript
db.sales.aggregate([
  { $match: { branch: "포항" } },
  { $group: { _id: null, top: { $max: "$price" }, avg: { $avg: "$price" } } }
])
```

가장 비싼 **값**이 필요하면 위처럼 `$max`를, 가장 비싼 **판매 문서**가 필요하면 `find().sort({ price: -1 }).limit(1)`을 쓴다.

### 배열을 세려면 먼저 펼친다
`$unwind`는 배열 한 칸마다 문서를 하나씩 만든다. 그다음 `$group`으로 센다.

```javascript
db.books.aggregate([
  { $unwind: "$tags" },
  { $group: { _id: "$tags", n: { $sum: 1 } } },
  { $sort: { n: -1 } }
])
```

### `$lookup` 결과는 늘 배열이다
- **몰랐던 것**: 짝이 하나뿐이면 객체로 나올 줄 알았다.
- **알게 된 것**: 0개면 `[]`, 1개여도 칸이 하나인 배열이다. 객체로 바꿀 때 `$unwind`를 그냥 쓰면 짝이 없는 문서가 결과에서 빠진다. 남기려면 옵션을 준다.

```javascript
{ $unwind: { path: "$member", preserveNullAndEmptyArrays: true } }
```

### 결과 저장: `$out`과 `$merge`
`$out`은 대상 컬렉션의 내용을 **통째로 바꾼다.** 기존 문서를 살려 두고 더하거나 고치려면 `$merge`를 쓰고, `whenMatched`와 `whenNotMatched`로 동작을 정한다.

### 뷰
`db.createView("이름", "원본 컬렉션", [파이프라인])`으로 만든다. 컬렉션이 아니라 `db`의 메서드다. 데이터를 따로 저장하지 않고 조회할 때마다 파이프라인을 돌리는 읽기 전용이다.

## 4. 규칙으로 막기

| | 스키마 검증 | 고유 인덱스 |
|---|---|---|
| 보는 범위 | 문서 하나의 모양 | 컬렉션 전체의 값 |
| 막는 것 | 빠진 필드, 틀린 타입, 범위를 벗어난 값 | 이미 있는 값 |
| 설정 | `validator: { $jsonSchema: ... }` | `createIndex({ email: 1 }, { unique: true })` |

- 고유 인덱스를 걸면 **그 필드가 없는 문서**도 하나까지만 들어간다. 없는 값을 `null`로 보기 때문이다. 있는 것만 검사하려면 `partialFilterExpression`을 쓴다.
- 배열 필드에 걸면 **다른 문서**와 겹치는 값을 막는다. 한 문서의 배열 안에서 같은 값이 두 번 나오는 것은 막지 못한다.

## 5. 서버와 운영

### 레플리카 셋과 연결 문자열
같은 데이터를 여러 노드가 나눠 갖는다. 쓰기는 프라이머리가 받고, 프라이머리가 죽으면 남은 노드가 새로 뽑는다. 연결할 때는 `replicaSet` 이름을 적어서 드라이버가 셋으로 다루게 한다.

```
mongodb://db1.shop.example,db2.shop.example/?replicaSet=shopSet&tls=true&w=majority
```

`w=majority`는 과반수에 기록된 뒤 성공으로 치겠다는 뜻이다. 방금 쓴 것을 이어서 읽는 순서까지 지키려면 세션을 인과적 일관성으로 열고 읽기와 쓰기 모두 `majority`를 쓴다.

### 샤딩
데이터를 여러 샤드에 나눠서 쓰기와 저장 용량을 늘린다. 샤드 키는 **자주 조회하는 조건**에 들어 있고 값이 고르게 퍼지는 필드가 좋다. 조건에 샤드 키가 있으면 해당 샤드만, 없으면 모든 샤드를 뒤진다. 인덱스는 샤드 안에서 빨리 찾는 도구라 역할이 다르다.

### 크기로 지우기와 시간으로 지우기

| | Capped Collection | TTL 인덱스 |
|---|---|---|
| 기준 | 전체 크기(`size`), 문서 수(`max`) | 날짜 필드에서 지난 시간 |
| 만들기 | `createCollection("logs", { capped: true, size: 1048576 })` | `createIndex({ createdAt: 1 }, { expireAfterSeconds: 86400 })` |

- `max`만 줄 수는 없고 `size`는 꼭 필요하다.
- **몰랐던 것**: capped의 크기는 절대 못 바꾸는 줄 알았다. **알게 된 것**: 6.0부터 `collMod`의 `cappedSize`로 바꿀 수 있다. 그 전 버전은 새로 만들어 옮긴다.

### 도구

| 도구 | 하는 일 |
|---|---|
| `mongodump` / `mongorestore` | BSON으로 백업하고 되돌리기. 타입이 그대로 남는다 |
| `mongoexport` / `mongoimport` | JSON, CSV로 주고받기. 백업용은 아니다 |
| `mongostat` / `mongotop` | 서버 전체의 초당 작업 수 / 컬렉션별 읽기·쓰기 시간 |
| `mongod` / `mongosh` | 서버 프로세스 / 접속해서 명령을 치는 셸 |

`admin` 데이터베이스에는 사용자와 권한 정보가 있고, 서버 전체에 대한 명령은 여기서 실행한다.
