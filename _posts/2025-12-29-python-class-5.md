---
title: "파이썬 매직 메서드(Dunder Method) 정리"
date: 2025-12-29
categories: [python, base, class]
tags: [python, base, class]
---

## 매직 메서드란 무엇인가

파이썬에서 매직 메서드(Magic Method)는  
앞뒤에 `__`(더블 언더스코어)가 붙은 **특수 메서드**를 말한다.
Dunder Method으로 말하기도 한다.
```python
__init__
__str__
__repr__
__eq__
````

이 메서드들의 특징은 하나다.

> **파이썬이 특정 상황에서 자동으로 호출한다**

우리가 직접 호출하는 게 아니라,
`print()`, `==`, `+`, `len()` 같은 **언어 문법에 의해 호출**된다.

---

## 왜 매직 메서드를 쓰는가 (실무 관점)

매직 메서드를 쓰면
**내가 만든 클래스가 파이썬 기본 타입처럼 동작**한다.

* print(obj)
* obj1 == obj2
* len(obj)
* obj + obj2

이게 되면 코드의 **자연스러움**이 완전히 달라진다.

---

## 가장 많이 쓰는 매직 메서드 TOP 5

### 1️⃣ `__init__` – 객체 생성 시 초기화

```python
class User:
    def __init__(self, name):
        self.name = name
```

* 객체 생성 직후 자동 호출
* 상태 초기화 전용
* 실무에서 가장 많이 쓰임

---

### 2️⃣ `__str__` – 사용자용 문자열

```python
class User:
    def __str__(self):
        return f"User({self.name})"
```

```python
print(user)
```

* 사람이 보는 출력용
* 로그, 디버깅, 콘솔 출력에 중요

---

### 3️⃣ `__repr__` – 개발자용 문자열

```python
class User:
    def __repr__(self):
        return f"User(name={self.name!r})"
```

* 객체의 **정체성 표현**
* 디버깅 시 매우 중요
* 가능하면 객체를 재생성할 수 있는 형태 추천

💡 실무 팁

> `__str__` 없으면 `__repr__`이 대신 사용된다

---

### 4️⃣ `__eq__` – 동등성 비교

```python
class User:
    def __eq__(self, other):
        if not isinstance(other, User):
            return False
        return self.name == other.name
```

```python
user1 == user2
```

* 기본 비교는 객체 id
* 실무에서는 **값 기준 비교**가 필요한 경우가 많다

⚠️ 주의
`__eq__`를 구현하면 `__hash__`도 신경 써야 한다
(불변 객체가 아니면 보통 hash는 구현하지 않는다)

---

### 5️⃣ `__len__` – 길이 표현

```python
class Cart:
    def __init__(self, items):
        self.items = items

    def __len__(self):
        return len(self.items)
```

```python
len(cart)
```

* 컬렉션 느낌의 객체에서 유용
* list, dict처럼 자연스럽게 동작

---

## 연산자 오버로딩 (실무에서 가끔 쓰임)

### `__add__` – `+`

```python
class Vector:
    def __init__(self, x):
        self.x = x

    def __add__(self, other):
        return Vector(self.x + other.x)
```

```python
v1 + v2
```

* 수학적 의미가 명확할 때만 사용
* 실무에서는 **남용 금지**

---

## 컨테이너 관련 매직 메서드

| 메서드            | 의미               |
| -------------- | ---------------- |
| `__len__`      | len(obj)         |
| `__getitem__`  | obj[key]         |
| `__setitem__`  | obj[key] = value |
| `__contains__` | value in obj     |

```python
class Bag:
    def __init__(self, items):
        self.items = items

    def __contains__(self, item):
        return item in self.items
```

```python
"apple" in bag
```

---

## 호출 관련 매직 메서드

### `__call__` – 객체를 함수처럼

```python
class Greeter:
    def __call__(self, name):
        return f"Hello {name}"
```

```python
g = Greeter()
g("Python")
```

* 함수 객체 대체
* 설정을 가진 callable 객체 만들 때 유용

---

## 컨텍스트 매니저 (`with` 문)

```python
class FileManager:
    def __enter__(self):
        print("enter")
        return self

    def __exit__(self, exc_type, exc, tb):
        print("exit")
```

```python
with FileManager():
    print("working")
```

* 자원 관리
* 파일, DB, 락(lock) 처리
* 실무에서 매우 중요

---

## 매직 메서드 남용하면 안 되는 이유

❌ 읽기 어려워진다
❌ 동작 추적이 힘들다
❌ 팀원이 이해 못 할 수 있다

### 실무 기준 한 줄 요약

> **“파이썬 기본 타입처럼 동작하게 만들고 싶을 때만 써라”**

---

## 실무에서 추천하는 사용 우선순위

1️⃣ `__init__`
2️⃣ `__repr__`, `__str__`
3️⃣ `__eq__`
4️⃣ `__len__`, `__contains__`
5️⃣ `__enter__`, `__exit__`

이 정도만 제대로 써도 충분히 고급 파이썬 코드다.

---

## 정리

* 매직 메서드는 파이썬 언어와 연결되는 지점
* 객체를 “자연스럽게” 만든다
* 과하면 독이 된다
* 필요한 곳에만 정확히 쓰는 게 실무의 미덕
