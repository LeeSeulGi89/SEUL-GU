# 디자인 패턴 가이드 (Design Patterns Guide)

디자인 패턴은 소프트웨어 설계에서 자주 발생하는 문제들에 대한 재사용 가능한 해결책입니다.

## 생성 패턴 (Creational Patterns)

### 1. 싱글톤 패턴 (Singleton Pattern)
클래스의 인스턴스가 오직 하나만 존재하도록 보장합니다.

```python
class Singleton:
    _instance = None
    
    def __new__(cls):
        if cls._instance is None:
            cls._instance = super().__new__(cls)
        return cls._instance

# 사용 예시
s1 = Singleton()
s2 = Singleton()
print(s1 is s2)  # True
```

### 2. 팩토리 패턴 (Factory Pattern)
객체 생성 로직을 별도의 팩토리 클래스로 분리합니다.

```python
class Animal:
    def speak(self):
        pass

class Dog(Animal):
    def speak(self):
        return "멍멍!"

class Cat(Animal):
    def speak(self):
        return "야옹!"

class AnimalFactory:
    @staticmethod
    def create_animal(animal_type):
        if animal_type == "dog":
            return Dog()
        elif animal_type == "cat":
            return Cat()
        else:
            raise ValueError("Unknown animal type")

# 사용 예시
factory = AnimalFactory()
dog = factory.create_animal("dog")
print(dog.speak())  # 멍멍!
```

### 3. 빌더 패턴 (Builder Pattern)
복잡한 객체의 생성 과정을 단계별로 구성합니다.

```python
class Pizza:
    def __init__(self):
        self.dough = None
        self.sauce = None
        self.toppings = []

class PizzaBuilder:
    def __init__(self):
        self.pizza = Pizza()
    
    def set_dough(self, dough):
        self.pizza.dough = dough
        return self
    
    def set_sauce(self, sauce):
        self.pizza.sauce = sauce
        return self
    
    def add_topping(self, topping):
        self.pizza.toppings.append(topping)
        return self
    
    def build(self):
        return self.pizza

# 사용 예시
pizza = (PizzaBuilder()
         .set_dough("thin")
         .set_sauce("tomato")
         .add_topping("cheese")
         .add_topping("pepperoni")
         .build())
```

## 구조 패턴 (Structural Patterns)

### 4. 어댑터 패턴 (Adapter Pattern)
호환되지 않는 인터페이스를 가진 객체들이 협업할 수 있도록 합니다.

```python
class EuropeanSocket:
    def voltage(self):
        return 230
    
    def live(self):
        return 1
    
    def neutral(self):
        return -1

class USASocket:
    def voltage(self):
        return 120

class Adapter(USASocket):
    def __init__(self, european_socket):
        self.socket = european_socket
    
    def voltage(self):
        return 120  # 변환

# 사용 예시
eu_socket = EuropeanSocket()
adapter = Adapter(eu_socket)
print(adapter.voltage())  # 120
```

### 5. 데코레이터 패턴 (Decorator Pattern)
객체에 동적으로 새로운 기능을 추가합니다.

```python
class Coffee:
    def cost(self):
        return 5

class MilkDecorator:
    def __init__(self, coffee):
        self._coffee = coffee
    
    def cost(self):
        return self._coffee.cost() + 2

class SugarDecorator:
    def __init__(self, coffee):
        self._coffee = coffee
    
    def cost(self):
        return self._coffee.cost() + 1

# 사용 예시
coffee = Coffee()
coffee_with_milk = MilkDecorator(coffee)
coffee_with_milk_and_sugar = SugarDecorator(coffee_with_milk)
print(coffee_with_milk_and_sugar.cost())  # 8
```

### 6. 프록시 패턴 (Proxy Pattern)
다른 객체에 대한 접근을 제어하는 대리자 역할을 합니다.

```python
class RealImage:
    def __init__(self, filename):
        self.filename = filename
        self.load_from_disk()
    
    def load_from_disk(self):
        print(f"Loading {self.filename}")
    
    def display(self):
        print(f"Displaying {self.filename}")

class ProxyImage:
    def __init__(self, filename):
        self.filename = filename
        self.real_image = None
    
    def display(self):
        if self.real_image is None:
            self.real_image = RealImage(self.filename)
        self.real_image.display()

# 사용 예시
image = ProxyImage("photo.jpg")
image.display()  # 이미지 로딩 후 표시
image.display()  # 이미 로딩됨, 바로 표시
```

## 행위 패턴 (Behavioral Patterns)

### 7. 옵저버 패턴 (Observer Pattern)
객체의 상태 변화를 관찰자들에게 자동으로 알립니다.

```python
class Subject:
    def __init__(self):
        self._observers = []
    
    def attach(self, observer):
        self._observers.append(observer)
    
    def detach(self, observer):
        self._observers.remove(observer)
    
    def notify(self, message):
        for observer in self._observers:
            observer.update(message)

class Observer:
    def __init__(self, name):
        self.name = name
    
    def update(self, message):
        print(f"{self.name} received: {message}")

# 사용 예시
subject = Subject()
observer1 = Observer("Observer 1")
observer2 = Observer("Observer 2")

subject.attach(observer1)
subject.attach(observer2)
subject.notify("Hello Observers!")
```

### 8. 전략 패턴 (Strategy Pattern)
알고리즘을 캡슐화하고 상호 교환 가능하게 만듭니다.

```python
class PaymentStrategy:
    def pay(self, amount):
        pass

class CreditCardPayment(PaymentStrategy):
    def pay(self, amount):
        print(f"Paid {amount} using Credit Card")

class PayPalPayment(PaymentStrategy):
    def pay(self, amount):
        print(f"Paid {amount} using PayPal")

class ShoppingCart:
    def __init__(self, payment_strategy):
        self.payment_strategy = payment_strategy
    
    def checkout(self, amount):
        self.payment_strategy.pay(amount)

# 사용 예시
cart = ShoppingCart(CreditCardPayment())
cart.checkout(100)

cart = ShoppingCart(PayPalPayment())
cart.checkout(200)
```

### 9. 커맨드 패턴 (Command Pattern)
요청을 객체로 캡슐화하여 다양한 요청으로 클라이언트를 매개변수화합니다.

```python
class Light:
    def on(self):
        print("Light is ON")
    
    def off(self):
        print("Light is OFF")

class Command:
    def execute(self):
        pass

class LightOnCommand(Command):
    def __init__(self, light):
        self.light = light
    
    def execute(self):
        self.light.on()

class LightOffCommand(Command):
    def __init__(self, light):
        self.light = light
    
    def execute(self):
        self.light.off()

class RemoteControl:
    def __init__(self):
        self.command = None
    
    def set_command(self, command):
        self.command = command
    
    def press_button(self):
        self.command.execute()

# 사용 예시
light = Light()
light_on = LightOnCommand(light)
light_off = LightOffCommand(light)

remote = RemoteControl()
remote.set_command(light_on)
remote.press_button()  # Light is ON

remote.set_command(light_off)
remote.press_button()  # Light is OFF
```

## 패턴 선택 가이드

### 언제 사용할까?

- **싱글톤**: 설정 관리자, 로거, 데이터베이스 연결
- **팩토리**: 다양한 타입의 객체 생성
- **빌더**: 복잡한 객체 생성 (많은 선택적 매개변수)
- **어댑터**: 레거시 코드 통합
- **데코레이터**: 동적 기능 추가
- **프록시**: 지연 로딩, 접근 제어
- **옵저버**: 이벤트 시스템, 데이터 바인딩
- **전략**: 알고리즘 선택, 정렬 방법
- **커맨드**: 실행 취소/재실행, 매크로

## 학습 팁

1. 각 패턴을 직접 구현해보기
2. 실제 프로젝트에서 적용 기회 찾기
3. 오픈소스 코드에서 패턴 찾아보기
4. 패턴을 과도하게 사용하지 않기 (KISS 원칙)
