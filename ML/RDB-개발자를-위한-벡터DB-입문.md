# RDB 개발자를 위한 벡터DB 입문

Dec 1, 2026 · @wally

## 1. RDB와 무엇이 다른가

RDB는 조건에 **일치하는** 행을 찾고, 벡터DB는 질문과 **의미가 가까운** 항목을 순위대로 찾습니다. 저장 단위와 CRUD는 거의 그대로 대응되므로, 달라지는 것은 조회 방식 하나라고 보면 됩니다.

| RDB | 벡터DB | 설명 |
| --- | --- | --- |
| 테이블 | 컬렉션(collection) | 데이터를 담는 단위 |
| 행(row) | 레코드(항목) | 데이터 한 건 |
| PK | id | 문자열 고유 키 |
| 컬럼 | metadata | 키-값 형태의 부가 정보. 스키마가 고정되지 않음 |
| 텍스트 컬럼 | document | 임베딩의 원본이 되는 텍스트 |
| 없음 | 벡터(embedding) | document의 의미를 담은 숫자 배열. 검색의 기준 |
| `WHERE 컬럼 = 값` | `where` 필터 | metadata에 거는 정확한 조건 |
| `LIKE '%단어%'` | 유사도 검색 | 단어가 달라도 뜻이 비슷하면 찾음 |
| `ORDER BY` | 거리(distance) 순 | 가까운 순서로 자동 정렬 |
| B-tree 인덱스 | ANN 인덱스(HNSW 등) | 가까운 벡터를 빠르게 찾는 구조 |

예를 들어 "운동을 좋아하는 학생"을 찾을 때 RDB의 `LIKE '%운동%'`은 소개글에 "운동"이라는 글자가 있어야 합니다. 벡터DB는 "축구부 주장", "매일 아침 달리기"처럼 글자가 달라도 뜻이 가까운 학생을 찾아 줍니다.

## 2. 핵심 개념 다섯 가지

벡터DB는 텍스트를 숫자 배열로 바꿔 저장하고, 질문도 같은 방식으로 바꾼 뒤 숫자끼리 가까운 것을 찾습니다. 아래 다섯 용어만 알면 나머지는 RDB 지식으로 읽힙니다.

- **임베딩(embedding)**: 텍스트를 숫자 배열로 바꾸는 일, 또는 그 결과물입니다. 임베딩 모델이 이 변환을 담당합니다.
- **벡터(vector)**: 그 숫자 배열입니다. 보통 수백 개에서 수천 개의 실수로 이루어지고, 이 개수를 차원이라고 부릅니다.
- **거리(distance)**: 두 벡터가 얼마나 떨어져 있는지를 나타내는 값입니다. 작을수록 뜻이 비슷합니다. 코사인 거리를 가장 많이 씁니다.
- **컬렉션(collection)**: RDB의 테이블에 해당합니다. 한 컬렉션 안의 벡터는 모두 같은 모델로 만들어야 합니다.
- **metadata**: 벡터 옆에 붙여 두는 키-값 정보입니다. 이름, 학년, 전공처럼 정확한 조건으로 거르고 싶은 값을 넣습니다.

### 벡터가 가깝다는 것

실제 벡터는 수백 차원이지만, 2차원으로 줄여 보면 감이 옵니다. 각 숫자가 "운동과 관련된 정도", "공부와 관련된 정도"라고 가정한 예시입니다.

| 문장 | 벡터(가정) |
| --- | --- |
| 축구부 주장이다 | \[0.9, 0.1\] |
| 매일 아침 달리기를 한다 | \[0.8, 0.2\] |
| 수학 경시대회를 준비한다 | \[0.1, 0.9\] |

"운동을 좋아하는 학생"이라는 질문이 \[0.85, 0.1\]로 바뀐다면, 앞의 두 문장이 가깝고 세 번째는 멉니다. 실제 모델은 각 차원의 의미를 사람이 정하지 않고 학습으로 알아서 만듭니다.

### 저장과 검색의 흐름

1. 저장할 텍스트(document)를 임베딩 모델에 넣어 벡터를 얻습니다.
2. id, 벡터, document, metadata를 한 묶음으로 컬렉션에 저장합니다.
3. 검색할 때 질문 문장도 **같은 모델**로 벡터로 바꿉니다.
4. 질문 벡터와 가까운 순서로 상위 k개를 돌려받습니다.

RDB에 없는 단계는 1번과 3번입니다. Chroma 같은 도구는 이 변환을 내부에서 대신 해 주므로, 코드에서는 텍스트만 넘기면 됩니다.

## 3. 실습 준비

실습은 Chroma로 합니다. SQLite처럼 서버 없이 로컬 폴더에 저장되고, 임베딩까지 내부에서 처리해 줘서 입문용으로 가장 단순합니다. 아래 코드의 API 동작은 chromadb 1.5.9에서 확인했습니다.

### 설치

```bash
pip install chromadb sentence-transformers
```

`sentence-transformers`는 한국어를 이해하는 임베딩 모델을 쓰기 위해 설치합니다. Chroma의 기본 모델은 영어 위주라 한국어 문장에서는 검색 품질이 떨어집니다.

### 예제 데이터

RDB라면 이런 테이블입니다.

```sql
CREATE TABLE students (
    id     VARCHAR(10) PRIMARY KEY,
    name   VARCHAR(20),
    grade  INT,
    major  VARCHAR(30),
    intro  TEXT
);
```

| id | name | grade | major | intro |
| --- | --- | --- | --- | --- |
| S001 | 김민준 | 2 | 체육교육 | 축구부 주장이고 주말마다 조기축구를 한다 |
| S002 | 이서연 | 1 | 수학 | 수학 경시대회 준비 중이며 퍼즐을 좋아한다 |
| S003 | 박지호 | 3 | 디자인 | 그림 그리기와 웹툰 감상이 취미다 |
| S004 | 최유나 | 2 | 컴퓨터공학 | 코딩 동아리에서 파이썬으로 게임을 만든다 |
| S005 | 정도윤 | 1 | 체육교육 | 매일 아침 달리기를 하고 마라톤 완주가 목표다 |

벡터DB로 옮길 때는 컬럼을 두 종류로 나눕니다.

- **의미로 찾고 싶은 텍스트**는 document로 넣습니다. 여기서는 `intro`입니다. 이 값이 벡터로 변환됩니다.
- **정확한 값으로 거르고 싶은 컬럼**은 metadata로 넣습니다. 여기서는 `name`, `grade`, `major`입니다.

### 컬렉션 만들기 (CREATE TABLE)

```python
import chromadb
from chromadb.utils import embedding_functions

# 로컬 폴더에 저장되는 클라이언트. SQLite의 파일 경로에 해당
client = chromadb.PersistentClient(path="./student_db")

# 한국어를 지원하는 다국어 임베딩 모델
embed_fn = embedding_functions.SentenceTransformerEmbeddingFunction(
    model_name="paraphrase-multilingual-MiniLM-L12-v2"
)

# 컬렉션 생성. 이미 있으면 가져옴 (CREATE TABLE IF NOT EXISTS)
students = client.get_or_create_collection(
    name="students",
    embedding_function=embed_fn,
    configuration={"hnsw": {"space": "cosine"}},  # 거리 계산 방식: 코사인
)
```

처음 실행할 때 모델 파일을 내려받으므로 시간이 조금 걸립니다. 컬럼 정의가 없다는 점이 RDB와 다릅니다. metadata는 넣는 대로 저장됩니다.

## 4. INSERT: 데이터 넣기

`add()`가 INSERT입니다. id, document, metadata를 **같은 순서의 리스트**로 넘기면 Chroma가 document를 벡터로 바꿔 함께 저장합니다.

```sql
INSERT INTO students (id, name, grade, major, intro)
VALUES ('S001', '김민준', 2, '체육교육', '축구부 주장이고 주말마다 조기축구를 한다'),
       ...;
```

```python
students.add(
    ids=["S001", "S002", "S003", "S004", "S005"],
    documents=[
        "축구부 주장이고 주말마다 조기축구를 한다",
        "수학 경시대회 준비 중이며 퍼즐을 좋아한다",
        "그림 그리기와 웹툰 감상이 취미다",
        "코딩 동아리에서 파이썬으로 게임을 만든다",
        "매일 아침 달리기를 하고 마라톤 완주가 목표다",
    ],
    metadatas=[
        {"name": "김민준", "grade": 2, "major": "체육교육"},
        {"name": "이서연", "grade": 1, "major": "수학"},
        {"name": "박지호", "grade": 3, "major": "디자인"},
        {"name": "최유나", "grade": 2, "major": "컴퓨터공학"},
        {"name": "정도윤", "grade": 1, "major": "체육교육"},
    ],
)

print(students.count())  # 5  (SELECT COUNT(*))
```

RDB와 다른 점은 세 가지입니다.

- **행 단위가 아니라 열 단위로 넘깁니다.** `ids[0]`, `documents[0]`, `metadatas[0]`이 한 학생입니다. 세 리스트의 길이와 순서가 맞아야 합니다.
- **id는 문자열이고 직접 정합니다.** auto increment가 없습니다.
- **중복 id를 넣어도 오류가 나지 않습니다.** 이미 있는 id는 조용히 무시되고 기존 데이터가 유지됩니다. PK 중복 오류에 기대는 로직은 쓸 수 없습니다.

`commit()`도 없습니다. 호출이 끝나면 바로 `./student_db` 폴더에 저장됩니다.

## 5. SELECT: 조회하기

조회 메서드는 두 개입니다. `get()`은 RDB의 SELECT처럼 조건에 일치하는 것을 가져오고, `query()`는 질문과 뜻이 가까운 것을 순위대로 가져옵니다. 벡터DB를 쓰는 이유는 `query()`입니다.

|  | `get()` | `query()` |
| --- | --- | --- |
| 찾는 기준 | id 또는 metadata 조건 | 질문 문장과의 유사도 |
| 결과 개수 | 조건에 맞는 전부 | 상위 `n_results`개 |
| 정렬 | 순서 의미 없음 | 가까운 순 |
| 거리 값 | 없음 | 있음 |

### 5.1 id로 조회

```sql
SELECT * FROM students WHERE id = 'S001';
```

```python
result = students.get(ids=["S001"])
```

```python
{
    "ids": ["S001"],
    "documents": ["축구부 주장이고 주말마다 조기축구를 한다"],
    "metadatas": [{"name": "김민준", "grade": 2, "major": "체육교육"}],
}
```

결과가 row의 리스트가 아니라 **필드별 리스트**로 나옵니다. 넣을 때와 같은 열 단위 구조이고, 같은 인덱스끼리 한 학생입니다.

### 5.2 조건으로 조회

```sql
SELECT * FROM students WHERE grade = 2;
SELECT * FROM students WHERE grade >= 2 AND major = '체육교육';
SELECT * FROM students WHERE major IN ('수학', '디자인') LIMIT 10 OFFSET 0;
```

```python
students.get(where={"grade": 2})

students.get(where={"$and": [
    {"grade": {"$gte": 2}},
    {"major": "체육교육"},
]})

students.get(where={"major": {"$in": ["수학", "디자인"]}}, limit=10, offset=0)
```

| SQL | where 연산자 |
| --- | --- |
| `=` | `{"grade": 2}` 또는 `{"grade": {"$eq": 2}}` |
| `!=` | `$ne` |
| `>`, `>=`, `<`, `<=` | `$gt`, `$gte`, `$lt`, `$lte` |
| `IN`, `NOT IN` | `$in`, `$nin` |
| `AND`, `OR` | `$and`, `$or` |

조건이 두 개 이상이면 반드시 `$and`나 `$or`로 묶어야 합니다. document 본문에 특정 글자가 들어 있는지는 `where_document={"$contains": "축구"}`로 거릅니다. 이것이 `LIKE '%축구%'`에 해당합니다.

### 5.3 유사도 검색

SQL에는 대응되는 문장이 없습니다. "운동을 좋아하는 학생"이라는 문장과 뜻이 가까운 학생 3명을 찾습니다.

```python
result = students.query(
    query_texts=["운동을 좋아하는 학생"],
    n_results=3,
)
```

```python
{
    "ids": [["S005", "S001", "S004"]],
    "documents": [[
        "매일 아침 달리기를 하고 마라톤 완주가 목표다",
        "축구부 주장이고 주말마다 조기축구를 한다",
        "코딩 동아리에서 파이썬으로 게임을 만든다",
    ]],
    "metadatas": [[
        {"name": "정도윤", "grade": 1, "major": "체육교육"},
        {"name": "김민준", "grade": 2, "major": "체육교육"},
        {"name": "최유나", "grade": 2, "major": "컴퓨터공학"},
    ]],
    "distances": [[0.41, 0.47, 0.78]],
}
```

위 순서와 거리 값은 형태를 보여 주기 위한 예시입니다. 실제 값은 임베딩 모델에 따라 달라집니다. 읽을 때 알아야 할 것은 세 가지입니다.

- **리스트가 한 겹 더 감싸져 있습니다.** `query_texts`에 질문을 여러 개 넣을 수 있어서, 질문별 결과가 바깥 리스트에 담깁니다. 질문이 하나면 `result["ids"][0]`을 씁니다.
- **`distances`는 작을수록 비슷합니다.** 코사인 거리는 0에 가까우면 거의 같은 뜻이고, 값이 커질수록 관련이 적습니다.
- **관련이 없어도 3개를 채워서 돌려줍니다.** 예시의 세 번째 학생은 운동과 무관하지만 결과에 들어 있습니다. 거리 기준값을 정해 직접 걸러야 합니다.

### 5.4 조건과 유사도를 함께

"1학년 중에서 운동을 좋아하는 학생"처럼 정확한 조건과 의미 검색을 섞을 수 있습니다. `where`로 먼저 거른 범위 안에서 유사도 순위를 매깁니다.

```python
result = students.query(
    query_texts=["운동을 좋아하는 학생"],
    n_results=3,
    where={"grade": 1},
    include=["metadatas", "distances"],  # SELECT 절처럼 받을 필드 선택
)
```

1학년은 2명뿐이므로 `n_results=3`이어도 2건만 나옵니다.

### 5.5 결과를 row 형태로 바꾸기

API 응답으로 내려주거나 RDB 결과와 합칠 때는 row 리스트가 편합니다. 거리 기준값으로 거르는 처리도 여기서 합니다.

```python
def to_rows(result, max_distance=0.6):
    rows = []
    for id_, doc, meta, dist in zip(
        result["ids"][0],
        result["documents"][0],
        result["metadatas"][0],
        result["distances"][0],
    ):
        if dist <= max_distance:
            rows.append({"id": id_, "intro": doc, "distance": dist, **meta})
    return rows

rows = to_rows(students.query(query_texts=["운동을 좋아하는 학생"], n_results=3))
# [{"id": "S005", "intro": "매일 아침...", "distance": 0.41, "name": "정도윤", "grade": 1, "major": "체육교육"}, ...]
```

`max_distance`에 정답은 없습니다. 실제 데이터로 검색해 보면서 관련 있는 결과와 없는 결과가 갈리는 지점을 찾아 정합니다.

## 6. UPDATE: 수정하기

`update()`는 id를 지정해 고칩니다. metadata만 바꾸면 벡터는 그대로이고, document를 바꾸면 벡터가 자동으로 다시 계산됩니다.

### metadata 수정

```sql
UPDATE students SET grade = 2 WHERE id = 'S002';
```

```python
students.update(
    ids=["S002"],
    metadatas=[{"grade": 2}],
)
```

넘긴 키만 바뀌고 나머지는 유지됩니다. 위 호출 뒤에도 `name`과 `major`는 그대로 남습니다.

### document 수정

```sql
UPDATE students SET intro = '요즘은 헬스장에서 근력 운동에 빠져 있다' WHERE id = 'S003';
```

```python
students.update(
    ids=["S003"],
    documents=["요즘은 헬스장에서 근력 운동에 빠져 있다"],
)
```

이제 "운동을 좋아하는 학생"으로 검색하면 박지호가 상위에 나옵니다. RDB에서는 값만 바뀌지만, 벡터DB에서는 텍스트가 바뀌면 **검색 결과에서의 위치**가 바뀝니다.

### upsert

있으면 수정하고 없으면 추가합니다. RDB의 `MERGE`나 `INSERT ... ON CONFLICT DO UPDATE`에 해당합니다.

```python
students.upsert(
    ids=["S006"],
    documents=["기타 동아리에서 밴드 공연을 준비한다"],
    metadatas=[{"name": "한소희", "grade": 3, "major": "음악"}],
)
```

RDB 데이터를 주기적으로 벡터DB에 반영하는 배치에서는 `add()`보다 `upsert()`를 씁니다. 같은 배치를 다시 돌려도 결과가 같기 때문입니다.

### RDB와 다른 점

- **조건으로 일괄 수정할 수 없습니다.** `UPDATE ... WHERE grade = 1` 같은 문장이 없습니다. `get(where=...)`으로 id를 먼저 얻은 뒤 그 id로 `update()`를 호출합니다.
- **없는 id를 수정해도 오류가 나지 않습니다.** 조용히 무시됩니다. 영향받은 행 수를 돌려주지도 않으므로, 확인이 필요하면 `get()`으로 다시 조회합니다.

## 7. DELETE: 삭제하기

`delete()`는 id 또는 조건으로 지웁니다. UPDATE와 달리 조건 삭제가 됩니다.

```sql
DELETE FROM students WHERE id = 'S006';
DELETE FROM students WHERE grade = 1;
DROP TABLE students;
```

```python
students.delete(ids=["S006"])            # id로 삭제
students.delete(where={"grade": 1})      # 조건으로 삭제
client.delete_collection("students")     # 컬렉션 전체 삭제
```

- **조건 없는 `delete()`는 오류가 납니다.** `DELETE FROM students`처럼 실수로 전부 지우는 일을 막아 줍니다. 전부 지우려면 컬렉션을 삭제하고 다시 만듭니다.
- **롤백이 없습니다.** 트랜잭션 개념이 없어서 지운 데이터는 되돌릴 수 없습니다. 원본은 RDB에 두고 벡터DB는 다시 만들 수 있는 사본으로 다루는 것이 안전합니다.

## 8. RDB 개발자가 자주 빠지는 함정

벡터DB는 RDB를 대체하지 않고, RDB 옆에 두는 검색 인덱스에 가깝습니다. 아래 여섯 가지는 RDB의 습관대로 생각하면 틀리기 쉬운 부분입니다.

- **결과가 0건인 경우가 거의 없습니다.** 관련이 없어도 가장 가까운 k개를 돌려줍니다. "없음"을 판단하려면 거리 기준값이 필요합니다.
- **저장과 검색에 같은 임베딩 모델을 써야 합니다.** 모델이 다르면 벡터끼리 비교가 되지 않습니다. 모델을 바꾸면 전체 데이터를 다시 임베딩해야 합니다.
- **정확한 값 찾기는 RDB가 낫습니다.** 학번이나 이름처럼 일치 여부가 중요한 조회는 RDB로 합니다. 벡터DB는 "비슷한 것"을 찾을 때 씁니다.
- **JOIN과 트랜잭션이 없습니다.** 여러 컬렉션을 묶어 조회하거나 여러 작업을 한 번에 되돌릴 수 없습니다.
- **document에 넣는 텍스트가 검색 품질을 결정합니다.** 학번이나 코드처럼 뜻이 없는 값은 벡터로 만들어도 쓸모가 없습니다. 의미가 담긴 문장을 넣습니다.
- **대용량에서는 결과가 근사치입니다.** 속도를 위해 모든 벡터를 비교하지 않는 근사 검색(ANN)을 쓰므로, 정확한 상위 k개와 조금 다를 수 있습니다.

### RDB와 함께 쓰는 기본 패턴

원본은 RDB에 두고, 벡터DB에는 id와 검색용 텍스트만 넣는 구성이 가장 흔합니다.

```python
# 1. 벡터DB에서 비슷한 학생의 id와 거리를 얻는다
result = students.query(query_texts=["운동을 좋아하는 학생"], n_results=3)
ids = result["ids"][0]
distances = dict(zip(ids, result["distances"][0]))

# 2. RDB에서 최신 원본을 조회한다
#    SELECT * FROM students WHERE id IN ('S005', 'S001', 'S004')
rows = fetch_students_by_ids(ids)

# 3. IN 조회는 순서를 보장하지 않으므로 거리 순으로 다시 정렬한다
rows.sort(key=lambda r: distances[r["id"]])
```

## 9. 한 장 요약과 연습문제

| 하려는 일 | SQL | Chroma |
| --- | --- | --- |
| 테이블 생성 | `CREATE TABLE` | `client.get_or_create_collection()` |
| 추가 | `INSERT` | `add()` |
| id 조회 | `SELECT ... WHERE id =` | `get(ids=[...])` |
| 조건 조회 | `SELECT ... WHERE` | `get(where={...})` |
| 글자 포함 | `LIKE '%단어%'` | `get(where_document={"$contains": ...})` |
| 의미 검색 | 없음 | `query(query_texts=[...], n_results=k)` |
| 조건 + 의미 검색 | 없음 | `query(..., where={...})` |
| 건수 | `SELECT COUNT(*)` | `count()` |
| 수정 | `UPDATE` | `update(ids=[...])` |
| 있으면 수정, 없으면 추가 | `MERGE` | `upsert()` |
| 삭제 | `DELETE` | `delete(ids=[...])` 또는 `delete(where={...})` |
| 테이블 삭제 | `DROP TABLE` | `client.delete_collection()` |

### 연습문제

3장부터 7장까지의 코드를 실행한 뒤 풀어 봅니다.

- [ ] 학생 3명을 직접 만들어 `add()`로 추가하고 `count()`로 건수를 확인한다.
- [ ] "컴퓨터를 잘 다루는 학생"으로 검색해 상위 3명과 거리 값을 출력한다.
- [ ] 같은 질문을 2학년으로 한정해 검색하고, 결과가 어떻게 달라지는지 비교한다.
- [ ] "요리를 좋아하는 학생"처럼 관련 학생이 없는 질문으로 검색하고, 거리 값이 앞의 검색과 얼마나 다른지 본다.
- [ ] 위 결과를 근거로 `to_rows()`의 `max_distance` 값을 정해 본다.
- [ ] 한 학생의 소개글을 `update()`로 바꾼 뒤, 같은 질문의 검색 순위가 바뀌는지 확인한다.
- [ ] 체육교육 전공 학생의 id를 `get(where=...)`으로 얻어, 그 학생들의 학년을 한 번에 수정한다.
- [ ] `client.delete_collection()`으로 컬렉션을 지우고 처음부터 다시 만들어 본다.
