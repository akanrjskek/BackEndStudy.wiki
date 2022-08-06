# 06-4. 오버로딩(overloading)

## 4.1 오버로딩이란?
> 한 클래스 내에 같은 이름의 메서드를 여러 개 정의하는 것을 '오버로딩'이라 한다.
> 하나의 메서드 이름으로 여러 기능을 구현하기 때문에 붙여진 이름인 듯 하다.

## 4.2 오버로딩의 조건
> 1. 메서드 이름이 같아야 한다.
> 2. 매개변수의 개수 또는 타입이 달라야 한다.
- 오버로딩된 메서드들은 매개변수에 의해서만 구별될 수 있으므로 반환 타입은 오버로딩 구현과는 무관하다.

## 4.3 오버로딩의 예
> 오버로딩의 대표적인 예로는 println메서드가 있다. println메서드를 호출할 때 매개변수로 지정하는 값의 타입에 따라서 호출되는 println메서드가 달라진다.
> PrintStream클래스에는 어떤 종류의 매개변수를 지정해도 출력할 수 있도록 10개의 오버로딩된 println메서드를 정의해놓고 있다.
```
void println()
void println(boolean x)
void println(char x)
void println(char[] x)
void println(double x)
void println(float x)
void println(int x)
void println(long x)
void println(Object x)
void println(String x)
```

## 4.4 오버로딩의 장점
1) 메서드의 가독성 증가
2) 메서드의 이름을 절약