---
title: "파이썬 OOP 핵심 정리 – 상속, 오버라이딩, 다형성, 캡슐화"
date: 2025-12-29
categories: [python, base, class]
tags: [python, base, class]
---

## 파이썬 OOP란 무엇인가

OOP(Object Oriented Programming)는  
**코드를 객체 단위로 사고하는 방식**이다.

파이썬에서 OOP는 강제가 아니다.  
그래서 오히려 더 중요하다.

> “언제 써야 하고, 언제 안 써도 되는지”를 아는 것

이번 글에서는 파이썬 실무에서 반드시 알아야 할  
OOP 핵심 개념들을 정리한다.

- 상속 (Inheritance)
- 오버라이딩 (Overriding)
- 오버로딩 (Overloading)
- 다형성 (Polymorphism)
- 캡슐화 (Encapsulation)

---

## 1️⃣ 상속 (Inheritance)

상속은 **기존 클래스를 확장해서 새로운 클래스를 만드는 것**이다.

```python
class Animal:
    def speak(self):
        raise NotImplementedError
````

```python
class Dog(Animal):
    def speak(self):
        return "멍멍"
```

```python
class Cat(Animal):
    def speak(self):
        return "야옹"
```

### 실무에서 상속을 쓰는 이유

* 공통 인터페이스 강제
* 중복 코드 제거
* 역할 기반 구조 설계

하지만 실무에서는 **상속을 남용하지 않는다**.

> 상속은 “is-a 관계”일 때만 써야 한다.

---

## 2️⃣ 오버라이딩 (Overriding)

오버라이딩은 **부모 클래스의 메서드를 자식 클래스에서 재정의**하는 것.

```python
class Dog(Animal):
    def speak(self):
        return "멍멍"
```

* 메서드 이름 동일
* 동작만 다름
* 런타임에 실제 객체 기준으로 호출됨

### super() 사용

```python
class LoggedDog(Dog):
    def speak(self):
        base = super().speak()
        return f"[LOG] {base}"
```

`super()`는 **부모 구현을 재사용**할 때 필수다.

---

## 3️⃣ 오버로딩 (Overloading) – 파이썬은 다르다

C++, Java와 달리
**파이썬은 메서드 오버로딩을 지원하지 않는다.**

❌ 아래 코드는 마지막 메서드만 살아남는다.

```python
def add(a, b):
    return a + b

def add(a, b, c):
    return a + b + c
```

### 파이썬식 오버로딩 대안

#### 1️⃣ 기본값 사용

```python
def add(a, b, c=0):
    return a + b + c
```

#### 2️⃣ *args 사용

```python
def add(*args):
    return sum(args)
```

#### 3️⃣ 타입 분기

```python
def process(value):
    if isinstance(value, str):
        ...
    elif isinstance(value, int):
        ...
```

실무에서는 이 방식들이 **사실상의 오버로딩**이다.

---

## 4️⃣ 다형성 (Polymorphism)

다형성은
**같은 메서드 호출이 객체에 따라 다르게 동작하는 것**이다.

```python
animals = [Dog(), Cat()]

for a in animals:
    print(a.speak())
```

* 호출 코드 동일
* 실제 동작은 객체 타입에 따라 달라짐

### 실무에서 다형성이 중요한 이유

* 조건문 제거
* 확장에 열려 있음
* 코드 변경 없이 기능 추가 가능

```python
class Payment:
    def pay(self, amount):
        raise NotImplementedError
```

```python
class CardPayment(Payment):
    def pay(self, amount):
        ...
```

```python
class BankPayment(Payment):
    def pay(self, amount):
        ...
```

> 실무에서 if/elif가 늘어나면
> 다형성으로 바꿀 신호다.

---

## 5️⃣ 캡슐화 (Encapsulation)

캡슐화는
**객체 내부 상태를 외부에서 직접 건드리지 못하게 하는 것**이다.

파이썬에는 접근 제한자(private/public)가 없다.
대신 **관례 + property**를 사용한다.

---

### _ (언더스코어)의 의미

```python
class User:
    def __init__(self, age):
        self._age = age
```

* `_age`는 내부용이라는 **암묵적 약속**
* 강제는 아니지만 실무에서는 존중된다

---

### @property로 캡슐화 구현

```python
class User:
    def __init__(self, age):
        self._age = age

    @property
    def age(self):
        return self._age

    @age.setter
    def age(self, value):
        if value < 0:
            raise ValueError("age must be positive")
        self._age = value
```

```python
user.age = -1  # 에러
```

### 실무에서 property를 쓰는 이유

* 검증 로직 삽입
* 내부 구현 변경 자유
* 인터페이스 안정성

---

## OOP 핵심 개념 요약

| 개념    | 핵심 요약        |
| ----- | ------------ |
| 상속    | 공통 구조 재사용    |
| 오버라이딩 | 동작 재정의       |
| 오버로딩  | 파이썬은 지원 ❌    |
| 다형성   | 동일 호출, 다른 동작 |
| 캡슐화   | 상태 보호        |

---

## 실무에서 꼭 기억할 한 문장

> **OOP는 목적이 아니라 도구다.**
> 복잡해질 때만 쓰는 게 가장 좋다.

* 무조건 클래스 ❌
* 무조건 상속 ❌
* 읽기 쉬운 코드 ⭕
* 변경에 강한 구조 ⭕
