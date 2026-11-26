# Pydantic Field(0)과 Field(default=0)의 차이

기본값 설정을 위해 `Field(0)`이렇게 코딩을 했더니 Pyright가 빨간색 에러를 표시했다. 분명 기본값을 설정했는데 기본값 관련 에러가 보이기 이상해서 클로드에게 뭐가 문제인지 찾으라고 했다.

## 한 줄 요약

`Field(0)`과 `Field(default=0)`은 런타임 동작이 같지만, Pyright(Pylance)는 `default=` 키워드로 넘긴 경우만 기본값으로 인식한다. Pyright를 쓴다면 `default=`로 통일하자.

## 궁금했던 것

아래 두 코드는 기본값 설정이 똑같은 게 아닌가?

```python
age: int = Field(default=0, description="나이")
age: int = Field(0, description="나이")
```

## 런타임에서는 완전히 같다

`Field`의 시그니처는 대략 이렇게 생겼다.

```python
def Field(default=PydanticUndefined, *, default_factory=..., description=..., ...)
```

첫 번째 위치 인자가 곧 `default`라서, `Field(0)`은 `Field(default=0)`을 위치 인자로 넘긴 것일 뿐이다. 참고로 `default`만 위치 인자로 받을 수 있고, 나머지(`description`, `ge`, `alias` 등)는 전부 키워드 전용이다.

## 그런데 Pyright는 에러를 낸다

```python
from pydantic import BaseModel, Field
 
 
class User(BaseModel):
    age: int = Field(0, description="나이")
 
 
User()  # 런타임: 정상 / Pyright: Argument missing for parameter "age"
```

실행은 잘 되는데 Pyright만 `age` 인수가 없다고 한다.

## 원인: dataclass_transform (PEP 681)

Pyright는 Pydantic 모델을 `dataclass_transform`이라는 표준 규칙으로 해석한다. 이 규칙에서는 필드 지정 함수의 `default`, `default_factory` 같은 **키워드 인자만** 보고 기본값 유무를 판단한다.

그래서 위치 인자로 넘긴 `Field(0)`의 `0`은 기본값으로 인식되지 않고, `age`는 필수 필드로 취급된다.

Pydantic 공식 문서에도 dataclass transform의 한계라서 Pydantic 쪽에서는 고칠 수 없다고 나와 있다. 관련 이슈(#3617)에서도 메인테이너가 `Field`의 시그니처는 바꾸지 않고 문서로 안내하는 것으로 정리했다.

## 해결

키워드 인자로 쓰면 된다.

```python
class User(BaseModel):
    age: int = Field(default=0, description="나이")
 
 
User()  # 런타임, Pyright 모두 OK
```

## 정리

| 작성 방식 | 런타임 | Pyright |
| --- | --- | --- |
| `Field(0, ...)` | 기본값 0 | 필수 필드로 인식 (에러) |
| `Field(default=0, ...)` | 기본값 0 | 기본값 있는 필드로 인식 |

- 런타임 동작이 같다고 해서 타입 체커의 해석까지 같은 것은 아니다.
- 가독성 면에서도 `default=0`이 기본값이라는 의도가 더 잘 드러난다.

## 참고

- [Pydantic 공식 문서: Visual Studio Code 통합 (Adding a default with Field)](https://docs.pydantic.dev/latest/integrations/visual_studio_code/)
- [pydantic/pydantic 이슈 #3617](https://github.com/pydantic/pydantic/issues/3617)
- [PEP 681: Data Class Transforms](https://peps.python.org/pep-0681/)
