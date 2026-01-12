# JVM 알아보기

이번 시간에는 JVM을 사용하는 이유와 구조에 대해서 학습해보았다.

## 1. JVM을 사용하는 이유
- JVM을 사용하는 이유는 여러 가지가 있을 수 있겠으나, 제일 중요한 이유는 바로 `플랫폼 종속성` 때문이다.
- 예전에 C언어 프로그램 등은 하드웨어나 OS에 맞게 컴파일하여서 프로그램을 실행해야 했는데, JVM과 자바가 등장하면서 바이트 코드를 하드웨어나 OS와 상관 없이 실행할 수 있게 되었다. 
- 다만, JVM은 하드웨어나 OS에 종속적이다..

## 2. JVM의 3대 구성 요소
- JVM의 3대 구성라고 하면 Class Loader, Execution Engine, Runtime Data Area가 있다.
- Class Loader : 바이트 코드를 Runtime Data Area로 로딩하는 등의 역할을 수행한다
- Execution Engine : 바이트 코드를 실행하고 가비지 컬렉션을 수행하는 등의 역할을 한다.
- Runtime Data Area : 자바 프로그램을 실행하기 위해 필요한 메모리 영역에 해당한다.

<img width="400" alt="image" src="https://github.com/user-attachments/assets/86c2b0ef-7939-45c2-ac56-e31f5e919aa3" />

## 3. Class Loader의 구조와 동작 방식

- Class Loader는 3가지로 구성된다.
1. Bootstrap Class Loader : JVM 시작 시 제일 먼저 실행되는 클래스 로더로, 가장 기본적인 클래스들을 로드한다.
2. Extension Class Loader : 확장 자바 클래스들을 로드한다 (gradle 의존성 같은 것)
3. Application Class Loader. : 자바 프로그램 실행 시 지정한 classpath에 있는 클래스들, 즉 개발자가 작성한 클래스를 로드한다.

- Class Loader가 클래스 파일을 로딩하는 작업은 3단계를 거친다 
1. Loading : 클래스 파일을 메모리에 올린다
2. Linking : 클래스 파일을 검증하는 과정이다 
3. Initialization : 클래스 변수들을 초기화한다

<img width="400" alt="image" src="https://github.com/user-attachments/assets/37642d55-8572-419b-a374-639f45928a81" />

## 4. JVM의 Runtime Data Area 구조

- Runtime Data Area는 Method Area, Heap, JVM Stack, Native Method Stack, PC Registers 5가지로 구성된다.
1. Method Area : 바이트 코드를 올릴 때 초기화되는 대상을 위한 공간 (메서드 정의, static 변수, constant pool) 
  > ⚠️ constant pool
  >
  > constant pool이란 숫자나 String 리터럴과 같이 상수를 관리하는 공간이다
2. Heap : 객체의 인스턴스와 배열이 저장되는 공간
3. JVM Stack : 스레드에서 실행할 때 지역변수와 함수호출 관련 정보를 저장하는 공간
4. PC Registers : 현재 수행 중인 JVM 명령어 주소를 저장하는 공간
5. Native Method Stack : 바이트 코드가 아닌 기계어로 작성된 프로그램을 실행하기 위한 공간 (C언어로 작성된 라이브러리 실행을 위함)

- 멀티스레딩 관점에서 볼 때,
  - 스레드끼리 공유되는 메모리 영역은 Method Area, Heap이고
  - 공유되지 않고 스레드 마다 가지는 영역은 JVM Stack, Native Method Stack, PC Registers다.

<img width="400" alt="image" src="https://github.com/user-attachments/assets/668c87d6-55c5-4779-b781-d2a91896f33d" />

