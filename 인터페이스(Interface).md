## 인터페이스란?

- 추상 메서드의 집합
- 구현된 것이 전혀 없는 설계도, 껍데기(모든 멤버가 public)

### 인터페이스의 요소

- 추상 메서드
- 상수
- 디폴트 메서드
- 정적 메서드
- private 메서드

### 인터페이스의 상속

- 인터페이스의 조상은 인터페이만 가능(Object가 최고 조상 아님)
- 다중 상속이 가능

### 인터페이스선언과 구현

- 인터페이스 선언
    
    ```java
    public interface Calc {
        double PI = 3.14;
        int ERROR = -9999999;
    
        int add (int a, int b);
        int sub (int a, int b);
        int mul (int a, int b);
        int div (int a, int b);
    }
    ```
    
    - 인터페이스에서 선언한 변수는 컴파일 과정에서 상수로 변환된다.(PI, ERROR)
    - 인터페이스에서 선언한 메서드는 컴파일 과정에서 추상 메서드로 변환된다.(add, sub, mul, div)
    - 인터페이스는 구현 코드가 없기 때문에 타입 상속이라고도 한다.
- 인터페이스 구현
    - 인터페이스에 정의된 추상 메서드를 완성하는 것.
    - 일부만 구현하는 경우, 클래스 앞에 abstract를 붙여야한다.

### 인터페이스의 역활은?

- 인터페이스는 클라이언트 프로그램에 어떤 메서드를 제공하는지 알려주는 명세 또는 약속
- 클라이언트 프로그램은 실제 구현내용을 몰라도 인터페이스의 정의만 알면 그 객체를 사용할 수 있다.

### 인터페이스를 이용한 다형성

- 인터페이스 타입의 매개변수는 인터페이스를 구현한 클래스의 객체만 가능
    
    ```java
    interface Fightable {
    	void move(int x, int y);
    	void attack(Fightable f); // attack()의 매개변수로는 Fightable 인터페이스를 구현한 클래스의 객채만 받겠다.
    }
    
    class Fighter extends Unit implements Fightable {
    	public void move(int x, int y) { /* ... */ }
    	public void attack(Fightable f) { /* ... */ }
    }
    
    Unit u = new Fighter();
    Fightable f = new Fighter(); // 이렇게도 사용가능하나, Fightable에 정의된 메소드만 사용 가능하다.
    ```
    
- 인터페이스를 메서드의 리턴타입으로 지정할 수 있다.
    
    ```java
    Fightable method() { // Fightable 인터페이스를 구현한 클래스의 인스턴스를 반환
    	...
    	Fighter f = new Fighter();
    	return f;
    }
    ```
    

### 인터페이스의 장점

- 두 대상 간의 연결, 대화, 소통을 돕는 중간 역할을 한다.
- 선언(설계)과 구현을 분리시킬 수 있게 한다.
- 간접적인 관계의 두 클래스 (인터페이스 사용)
    
    ```java
    class A {
    	public void methodA(I i) {
    		i.methodB();
    	}
    }
    
    interface I { void methodB(); }
    
    class B implements I {
    	public void methodB() {
    		System.out.println("methodB()");
    	}
    }
    ```
    
    - 코드가 변경이 될때마다 필요한 부분만 변경해서 사용할 수 있어 변경이 쉽다.
- 직접적인 관계의 두 클래스 (인터페이스 미사용)
    
    ```java
    class A {
    	public void methodA(B b) {
    		b.methodB();
    	}
    }
    
    class B {
    	public void methodB() {
    		System.out.println("methodB()");
    	}
    }
    
    class InterfaceTest {
    	public static void main(String args[]) {
    		A a = new A();
    		a.methodA(new B());
    	}
    }
    ```
    
    - 일반적인 클래스의 사용으로 속도는 빠르나, 변경이 어렵고 하나를 바꾸려면 코드 전체를 바꿔야한다.
- 개발 시간을 단축할 수 있다.
- 표준화가 가능하다.
- 서로 관계없는 클래스들을 관계를 맺어줄 수 있다.

### 인터페이스의 디폴트, static메서드

- 인터페이스에 디폴트 메서드, static메서드 추가 가능(jdk1.8부터)
- 인터페이스에 새로운 메서드(추상 메서드)를 추가하기 어려움.
    - 해결책 → 디폴트 메서드
- 디폴트 메서드가 기존의 메서드와 충돌할 때의 해결책
    - 여러 인터페이스의 디폴트 메서드 간의 충돌
        - 인터페이스를 구현한 클래스에서 디폴트 메서드를 오버라이딩해야한다.
    - 디폴트 메서드와 조상 클래스의 메서드 간의 충돌
        - 조상 클래스의 메서드가 상속되고, 디폴트 메서드는 무시된다.