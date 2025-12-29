---
title: "파이썬 클래스 3 – 메서드의 종류"
date: 2025-12-29
categories: [python, base, class]
tags: [python, base, class]
---

## 파이썬 클래스 3

앞선 글에서 `__init__`, 인스턴스 변수와 클래스 변수의 차이를 정리했다.  
이번에는 클래스에서 정의할 수 있는 **메서드의 종류**와  
**실무에서 언제 어떤 메서드를 써야 하는지**를 정리해본다.

파이썬 클래스의 메서드는 크게 세 가지로 나뉜다.

- 인스턴스 메서드
- 클래스 메서드
- 정적 메서드

문법보다 **의도와 책임**이 중요하다.

---

## 1️⃣ 인스턴스 메서드

가장 기본이 되는 메서드다.

```python
class User:
    def __init__(self, name):
        self.name = name

    def greet(self):
        return f"안녕하세요, {self.name}님"
````

### 특징

* 첫 번째 인자는 항상 `self`
* 객체의 상태(인스턴스 변수)를 사용하거나 변경
* **가장 많이 사용되는 메서드**

### 실무 기준

> 이 메서드가 **객체의 상태를 사용한다면**
> → 인스턴스 메서드

```python
user = User("철수")
user.greet()
```

---

## 2️⃣ 클래스 메서드 (`@classmethod`)

클래스 메서드는 **클래스 자체를 다루는 메서드**다.

```python
class User:
    count = 0

    def __init__(self, name):
        self.name = name
        User.count += 1

    @classmethod
    def get_count(cls):
        return cls.count
```

```python
User.get_count()  # 1
```

### 특징

* 첫 번째 인자는 `cls` (클래스 자신)
* 클래스 변수에 접근 가능
* 인스턴스 없이 호출 가능

---

### 클래스 메서드는 언제 쓰는가?

#### 1️⃣ 대체 생성자 (Factory Method)

```python
class User:
    def __init__(self, name):
        self.name = name

    @classmethod
    def from_dict(cls, data):
        return cls(data["name"])
```

```python
user = User.from_dict({"name": "철수"})
```

* 입력 형태가 다양할 때
* 생성 책임을 깔끔하게 분리할 때

---

#### 2️⃣ 클래스 단위 로직

```python
class Config:
    DEBUG = False

    @classmethod
    def enable_debug(cls):
        cls.DEBUG = True
```

* 설정 변경
* 통계 / 카운트
* 클래스 공통 상태 제어

---

## 3️⃣ 정적 메서드 (`@staticmethod`)

정적 메서드는 **클래스 안에 있지만 클래스/객체와 무관한 함수**다.

```python
class MathUtil:
    @staticmethod
    def add(a, b):
        return a + b
```

```python
MathUtil.add(1, 2)
```

### 특징

* `self`, `cls` 없음
* 상태 접근 불가
* 단순 계산 / 변환 로직

---

### 정적 메서드는 언제 쓰는가?

> 이 로직이
>
> * 클래스와 개념적으로 관련은 있지만
> * 객체 상태가 필요 없다면
    >   → 정적 메서드

```python
class PasswordValidator:
    @staticmethod
    def is_valid(password):
        return len(password) >= 8
```

---

## 세 메서드의 차이 한눈에 보기

| 구분    | 인스턴스 메서드     | 클래스 메서드        | 정적 메서드         |
| ----- | ------------ | -------------- | -------------- |
| 첫 인자  | self         | cls            | 없음             |
| 상태 접근 | 인스턴스         | 클래스            | 불가             |
| 호출 방식 | obj.method() | Class.method() | Class.method() |
| 주 용도  | 객체 동작        | 생성/공통 로직       | 유틸리티           |

---

## 실무 선택 기준 (중요)

### 이렇게 생각하면 편하다

1️⃣ **객체 상태를 쓰는가?**
→ 인스턴스 메서드

2️⃣ **클래스 전체에 대한 동작인가?**
→ 클래스 메서드

3️⃣ **상태와 무관한 기능인가?**
→ 정적 메서드

---

## 흔한 실무 실수

### ❌ 정적 메서드 남용

```python
class User:
    @staticmethod
    def greet(name):
        return f"안녕하세요, {name}"
```

이 경우 굳이 클래스에 둘 이유가 없다.
→ 그냥 함수가 더 낫다.

---

### ❌ 클래스 메서드에서 인스턴스 흉내

```python
@classmethod
def update_name(cls, name):
    cls.name = name
```

이건 객체가 아니라 클래스에 상태를 넣는 꼴이다.
대부분 의도한 코드가 아니다.

---

## 정리

* 인스턴스 메서드는 기본 선택
* 클래스 메서드는 생성/공통 로직
* 정적 메서드는 유틸리티
* 문법보다 **책임과 의도**가 중요하다

---

## 다음 글 예고

다음 편에서는:

* 상속
* 오버라이딩
* 다형성
등

을 **실무 기준으로** 정리해본다.
