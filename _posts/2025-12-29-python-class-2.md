---
title: "파이썬 클래스 2 – __init__와 클래스내 변수의 종류"
date: 2025-12-29
categories: [python, base, class]
tags: [python, base, class]
---

## 파이썬 클래스 2

1편에서는 클래스가 왜 필요한지,  
그리고 `self`가 무엇인지에 대해 정리했다.

이번 글에서는 실무에서 가장 많이 쓰는 요소인

- `__init__`
- 인스턴스 변수
- 클래스 변수

를 중심으로 정리해본다.

---

## __init__은 언제 호출되는가

`__init__`은 **객체가 생성되는 순간 자동으로 호출되는 메서드**다.

```python
class User:
    def __init__(self, name):
        self.name = name
````

```python
user = User("철수")
```

이 한 줄에서 실제로 일어나는 일은 다음과 같다.

1. 메모리에 `User` 객체가 생성된다
2. `__init__(self, name)`가 자동으로 호출된다
3. `self.name = name`으로 초기 상태가 세팅된다

즉, `__init__`의 역할은 **객체의 초기 상태를 정의하는 것**이다.

---

## 인스턴스 변수란 무엇인가

인스턴스 변수는 **객체마다 따로 가지는 변수**다.

```python
class User:
    def __init__(self, name):
        self.name = name
```

여기서 `self.name`이 인스턴스 변수다.

```python
user1 = User("철수")
user2 = User("영희")

print(user1.name)  # 철수
print(user2.name)  # 영희
```

* 같은 클래스에서 만들어졌지만
* 값은 서로 독립적이다

실무에서는 **상태(state)** 라고 부르는 대부분의 값들이
인스턴스 변수에 해당한다.

---

## 클래스 변수란 무엇인가

클래스 변수는 **모든 인스턴스가 공유하는 변수**다.

```python
class User:
    count = 0   # 클래스 변수

    def __init__(self, name):
        self.name = name
        User.count += 1
```

```python
user1 = User("철수")
user2 = User("영희")

print(User.count)   # 2
```

* 클래스 변수는 클래스 정의 시점에 생성된다
* 모든 객체가 **같은 값을 본다**

---

## 인스턴스 변수 vs 클래스 변수 (중요)

실무에서 가장 많이 헷갈리는 부분이다.

| 구분    | 인스턴스 변수 | 클래스 변수     |
| ----- | ------- | ---------- |
| 저장 위치 | 객체      | 클래스        |
| 공유 여부 | ❌       | ⭕          |
| 주 용도  | 상태 관리   | 공통 설정, 카운트 |

### 실무 팁

* 상태 값 → **인스턴스 변수**
* 공통 상수/설정 → **클래스 변수**

```python
class Config:
    DEBUG = False
    TIMEOUT = 30
```

이런 경우는 클래스 변수가 자연스럽다.

---

## self.count를 쓰면 안 되는 이유

아래 코드는 **버그를 만들기 쉬운 코드**다.

```python
class User:
    count = 0

    def __init__(self):
        self.count += 1
```

이렇게 하면:

* `self.count`가 **인스턴스 변수로 새로 생성**
* 클래스 변수 `User.count`는 그대로

즉, 의도와 다른 동작을 하게 된다.

### 클래스 변수 수정은 항상 클래스 기준으로

```python
User.count += 1
```

이 습관이 중요하다.

---

## __init__에서 하면 좋은 것 / 나쁜 것

### 👍 좋은 것

* 필수 상태 값 초기화
* 타입 검증
* 기본 값 설정

```python
class Order:
    def __init__(self, price):
        if price < 0:
            raise ValueError("price must be positive")
        self.price = price
```

### 👎 나쁜 것

* 무거운 로직
* DB 접근
* 외부 API 호출

`__init__`은 **가볍게 유지**하는 게 좋다.

---

## 실무에서 자주 보는 패턴

### 1️⃣ 기본값 + 선택 인자

```python
class User:
    def __init__(self, name, active=True):
        self.name = name
        self.active = active
```

### 2️⃣ 생성 책임을 메서드로 분리

```python
class User:
    def __init__(self, name):
        self.name = name

    @classmethod
    def from_dict(cls, data):
        return cls(data["name"])
```

이 패턴은 이후 클래스 메서드에서 더 중요해진다.

---

## 정리

* `__init__`은 객체 생성 시 자동 호출
* 인스턴스 변수는 객체의 상태
* 클래스 변수는 공통 데이터
* 클래스 변수 수정은 항상 클래스 기준으로
* `__init__`은 가볍게 유지

---

## 다음 글 예고

다음 편에서는:

* 인스턴스 메서드
* 클래스 메서드
* 정적 메서드
* 언제 무엇을 써야 하는지

를 **실무 기준으로** 정리해볼 예정이다.

```

---

원하면 다음으로 바로:

- **파이썬 클래스 3 – 메서드의 종류와 실무 선택 기준**
- **파이썬 클래스 4 – 상속과 다형성**
- **파이썬 클래스 5 – 실무 설계 패턴**

중에서 이어서 써줄게요.
```
