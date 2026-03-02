# 1. What is Object?
>> `An object is an instance of a class that represents a real-world entity and contains both attributes (data) and behaviors (methods) that operate on that data.`

# 2. What is Class?
>> `Class is a user-defined data type that contains data members and member functions that operate on those data members.`
>> `A class is a blueprint or template for creating objects which defines what attributes (data) and behaviors (methods) an object will have.` 
>> `But alone object can't do anything, until we create an object from it`

# 3. What is Padding?
>> `When the compiler adds extra bytes between data members of a class to make faster memory access.`
>> `Bcoz CPUs are faster when data is properly aligned in memory.`  

```cpp
class Example {
    char a;      // 1 byte
    int b;       // 4 bytes
};
int main() {
    cout << sizeof(Example); // Output: 8  (Due to padding)
}
```

# 4. State & Behavior or Methods in Class.

```cpp
class Animal {
  public:
    // Attributes (State)
    string name;                 💎//--> Data Member
    int age;                     💎 //--> Data Member

    // Methods (Behavior)
    void eat() {                 💎//--> Member Function
        cout <<"Eating";
    }

    void sleep() {               💎 //--> Member Function
        cout <<"Sleeping";
    }

    int main(){
        Animal a;               💎 //--> Object Creation -> using Stack
        a.age = 5;
        cout << a.age;      // 7
    }
};
``` 

# 5. Access Modifiers in OOPs.
>> `Access Modifiers define the visibility and accessibility of class members (attributes and methods) from outside the class.`
[1. Public : `Members are accessible from anywhere.`
[2. Private : `Members are accessible only within the class itself.(By default members are private in a class.)`
[3. Protected : `Members are accessible within the class and its derived classes.`


# 6. What is Getters and Setters?
>> `For Private members, we use getter and setter methods to access and modify their values from outside the class.`
```cpp
class Animal {
  private:
    int weight;  // Private attribute

  public:

    void setWeight(int weight) {   // Setter method to set the weight
        this->weight = weight;
    }
   
    int getWeight() {            // Getter method to get the weight
        return weight;
    }
};
int main() {
    💎 //--> Dynamic Memory allocation
    Animal * a = new Animal();              // Create object using heap

    a->setWeight(50);                     // Set weight using setter
    cout << a->getWeight();    // 50     // Get weight using getter
}
```

# 7. What is Constructor?
>> `Constructor is a special member function that is automatically called when an object of the class is created, it is used to initialize the object's attributes.`
>> `It has the same name as the class and does not have a return type.`
>> `Whenever an object is created either statically(stack) or dynamically(heap), constructor is called automatically.`
[1. Default Constructor : `A constructor that takes no parameters.`
[2. Parameterized Constructor : `A constructor that takes parameters to initialize the object's attributes with specific values.`
[3. Copy Constructor : `A constructor that creates a new object as a copy of an existing object. We should define copy constructor when our class has pointer members to avoid shallow copy issues.`

```cpp
class Animal {
  public:
    int age;
    string name;

    // Constructor
    Animal() {
        this->name = 0;
        this->age = "Hi";
    }
    Animal(int age, string name) {  // Parameterized Constructor
        this->age = age;
        this->name = name;
    }   
    Animal (int age) {  // Parameterized Constructor
        this->age = age;
    }
    💎 //--> If we not 👇 pass by reference it will stuck in infinite loop
    Animal(const Animal &other) {  // Copy Constructor
        this->age = other.age;
        this->name = other.name;
    }

    int main() {    
        Animal a1;               // or.              // Default Constructor
        Animal a1 = Animal();                       // Default Constructor

        Animal a2(5, "Dog");         // or.       // Parameterized Constructor
        Animal a2 = Animal(5, "Dog");            // Parameterized Constructor
        Animal a2(5);               // or.      // Parameterized Constructor
        Animal a2 = Animal(5);                 // Parameterized Constructor

        Animal a3 = a2;        // or.        // Copy Constructor (Deep Copy)
        Animal a3(a2);                      // Copy Constructor (Deep Copy)
        Animal a3 = Animal(a2);            // Copy Constructor (Deep Copy)
    }
};
```

# 7.1 Is Constructor overloading possible?
>> `Yes, Constructor overloading is possible in C++. We can define multiple constructors with different parameter lists in the same class.`
```cpp
class Animal {
    public:
        int age;
        string name;
    
        // Default Constructor
        Animal() {
            this->name = "Unknown";
            this->age = 0;
        }
    
        // Parameterized Constructor
        Animal(int age, string name) {
            this->age = age;
            this->name = name;
        }   
    
        // Parameterized Constructor
        Animal (int age) {
            this->age = age;
            this->name = "Unknown";
        }
    };
``` 

# 8. What is Destructor?
>> `A destructor is a method that is automatically called when the object goes out of scope or destroyed.`
>> `A destructor is used to clean up resources when an object’s lifetime ends.`
>> [In case of Static Object: `destructor is called automatically when the object goes out of scope.`
>> [In case of Dynamic Object:`destructor is called explicitly using the delete keyword.`
```cpp
class Animal {
  public:
    // Destructor
    ~Animal() {
        cout << "Destructor called!";
    }
};

void fun1() {
    Animal a;  // Static Object
    cout<<"Inside fun1";
} 💎//-->  Scope ends → destructor automatically called

void fun2() {
    Animal *a = new Animal();  // Dynamic Object
    cout<<"Inside fun2";
    delete a;  💎//--> Explicitly calling destructor
} 

int main() {
    fun1();
    fun2();
}
```
[OUTPUT:
Inside fun1
Destructor called!
Inside fun2
Destructor called!

# 9. What is Encapsulation? 
>> `Process of wrapping data (attributes) and methods (behaviors) together into a single unit (class), and restricting direct access of data for security.`
>> `It also help in data hiding.`
>> `Encapsulation hides internal data and exposes only necessary details to the outside world.`
>> `It helps in data security, code organization, and reusability.`
>> `In encapsulation we made data members private which can be accessed by getter/setter methods from outside the class.`

[Que. Why we need setter, if we directly set value
> `Bcoz in setter we can add validation before setting value to data member, prevent invalid data.`

```cpp
class Animal {
    private:
        int age;  
        int weight;
    public:
        void eat() {
            cout << "Eating";
        }
        void setAge(int age) {           // Setter with validation
            if (age > 0) {               // Validation
                this->age = age;
            } else {
                cout << "Invalid age!";
            }
        }
        int getAge() {              // Getter
            return age;
        }
}; 
int main() {
    Animal a;
    a.setAge(5);          // Valid age
    cout << a.getAge();   // 5

    a.setAge(-3);         // Invalid age
}
```


# 10. What is Inheritance?
class child : _____ parent
.               |
.               |--> public   
.               |--> protected
.               |--> private

>> `Inharitance is an OOPs concept where a new class (derived/child class) acquires properties and behaviors (attributes and methods) of an existing class (base/parent class).`
>> `During inheritance, firstly constructor of base(parent) class is called then constructor of derived(child) class is called.`
>> `The main purpose of Inheritance is to increase code reusability. It is also used to achieve Runtime Polymorphism (method overriding).`

```cpp
class Animal {               // Base Class
  public:
    void eat() {
        cout << "Eating";
    }
};

class Dog : public Animal {   // Derived Class
  public:
    string breed;
    void bark() {
        cout << "Barking";
    }
};

int main() {
    Dog d;                             // Creating object of derived class
    d.eat();     // Eating            // Inherited method from base class
    d.bark();   // Barking           // Method of derived class
}
```

| Base/Parent Class  |                Mode of Inheritance                            |
|     Member         | `public`          | `protected`          | `private`          |
|--------------------|-------------------|----------------------|--------------------|
| `public`           | public            | protected            | private            |
| `protected`        | protected         | protected            | private            |
| `private`          | Not accessible    | Not accessible       | Not accessible     |


[Note: For Protected & Private inheritance, we use getter/setter methods to access base class members. 
```cpp
// Example: protected --> Private (private)
class Animal {               // Base Class
  protected:
    int age;
    Animal() {
        this->age = 7;
    }
};

class Dog : protected Animal {   // Derived Class
  public:
    int getAge() {              // Getter to access protected member
        return age;
    }
    void setAge(int age) {       // Setter to modify protected member
        this->age = age;
    }
};

int main() {
    Dog d;
    💎//--> d.age ❌ NOT accessible 
    //(Protected members are accessible only within the class and its derived classes, 
    //and since main() is not derived, accessing age there is illegal.)

    cout << d.getAge();    // 7       // Accessing protected member via getter
    d.setAge(10);                     // Modifying protected member via setter
    cout << d.getAge();    // 10
}
```

# 10.1 Calling Parent Class Constructor using Child Class Constructor
```cpp
class Person{
public:
    int age;
    Person(int age){
        cout<<"Person"<<endl;
        this->age=age;
    }
};

class Student:public Person { //Inheritance 
public:
    string name;
    [Note://It we give default value to age in Person class constructor, then we can simply create Student class constructor without calling Person class constructor.

    Student(string name):Person(0){ //Because person dont have default constructor
        cout<<"Student-1"<<endl;
        this->name=name;
    }
    Student(string name,int a):Person(a){
        cout<<"Student-2"<<endl;
        this->name=name;
    }
};


int main() {
	Student s1("Rishi");
	Student s2("Rishi",5);

}
// Output:
// Person
// Student-1
// Person
// Student-2
```

# 10.2 Limits of Inheritance?
>>
[1. Tight Coupling: `Inheritance tightly couples child classes to parent classes. Any change in the base class can affect all derived classes.`
[2. Less Flexibility: `Inheritance creates fixed relationships at compile time, making behavior harder to change dynamically.`
[3. Multiple Inheritance Issues: `In C++, multiple inheritance can cause ambiguity (diamond problem), increasing complexity.`
[4. Unnecessary Feature Inheritance: `Child classes inherit all base class features, even those they don’t need.`



# 11. Types of Inheritance
>> `There are 5 types of inheritance in C++:`
[1. Single Inheritance : `A derived class inherits from a single base class.`
.           ---------
.           | Parent |              class Parent {
.           ---------                  ----- 
.               |                   }
.               |                   class Child : public Parent {
.           ---------                   -----
.           | Child  |              }
.           ---------

[2. Multiple Inheritance : `A derived class inherits from more than one base class.`
.           ---------      ---------
.           | Parent1|      |Parent2|           class A {
.           ---------      ---------              ---   
.               |              |                }    
.               |              |                class B {
.           ---------------------                 ---
.           |      Child        |               }
.           ---------------------               
.                                               class C : public A, public B {
.                                                   -----
.                                               }     

\\Note: (If we have same data member in both A & B, then how we distinguish among them in class C,
this problem is called "Diamond Problem" and we can solve it using Virtual Inheritance.
>> We use 💎 Scope Resolution Operator(::) to distinguish between them.

.               A                                B
.          -------------                    -------------
.         |  Physics   |                    |   Maths    |
.         | Chemistry  |                    | Chemistry  |
.          -------------                    -------------
.                 \                            /    
.                  \                          /
.                   \                        /
.                    \                      /
.                     \          C         /
.                      ---------------------
.                      |   Physics, Maths   |   --> How to access Chemistry of A & B?
.                      ---------------------
\\ Example:
```cpp
class A {                              class B {
  public:                                 public:
    int age;                                int age;
    A() {                                   B() {
        this->age = 10;                         this->age = 20;
    }                                       }   
};                                     };

class C : public A, public B {            
};

int main() {
    C c;
    cout << c.A::age;    // 10  --> Accessing age from class A
    cout << c.B::age;    // 20  --> Accessing age from class B

    C *c = new C();
    cout << c->A::age;    // 10  --> Accessing age from class A
    cout << c->B::age;    // 20  --> Accessing age from
}
```

[3. Multilevel Inheritance : `When a class is derived from another derived class, forming multiple levels of inheritance.`
>> `Child class derived from the class which is also derived from another base class.`
.           ---------              
.           | Parent |              class Parent {
.           ---------                   -----
.               |                   }
.               |
.           ---------               class Child : public Parent {
.           | Child  |                  -----   
.           ---------               }
.               |
.               |                   class GrandChild : public Child {
.         ---------------               -----
.         | Grand Child  |          }
.         ---------------

[4. Hierarchical Inheritance : `Multiple derived classes inherit from a single base class.`
>> `Multiple child classes derived from a single base class.`
.                       --------------                  class Parent {
.                       |   Parent   |                     -----
.                       --------------                   }
.                      /      |      \                 
.                     /       |       \                class Child1 : public Parent {
.            ---------   ---------   ---------               -----
.            | Child1|   | Child2|   | Child3|           }
.            ---------   ---------   ---------        
.                                                       class Child2 : public Parent {   
.                                                           -----
.                                                       }                        

[5. Hybrid Inheritance : `A combination of two or more types of inheritance.`
.                      ----------   
.                     |  Parent  |
.                     ----------     
.                     /        \
.                    /          \ 
.                 -------        --------              
.                | Child1 |     | Child2 |          
.                 --------       ---------
.                    |
.                    |
.              -------------
.              | GrandChild |
.              -------------
.                   |
.                   |
.             --------------                                                 
.             | GreatGrand |
.             --------------    


# 12. What is Polymorphism? (Existing in many forms)
>> `It is the property of some code to behave differently for different contexts`

>> `The ability of a single function, method, or operator to behave differently in different contexts.`

>> `Ability of object to take different forms or behave differently based on context in which they are used.`

.                  ______________________
.                 |     Polymorphism     |
.                 |______________________|
.                   /                   \
.                  /                     \
.           Compile-time                Run-time
.        (Static Polymorphism)        (Dynamic Polymorphism)
.             /           \                        \
.            /             \                        \
.           /               \                        \   
.          /                 \                        \
. Function Overloading     Operator Overloading       Method Overriding 

[1. Compile-time Polymorphism : `Achieved through function overloading and operator overloading.`
[2. Run-time Polymorphism: `Achieved through method overriding using virtual functions.`

[a. Function Overloading : `Multiple functions with the same name but different parameters,(not depend on return type).`

```cpp
int sum(int a, int b) {
    return a + b;
}
int sum(int a, int b, int c) {
    return a + b + c;
}
int sum(int  a, float b) {
    return a + b;
}
double sum(double a, double b) {
    return a + b;
}
```
[b. Operator Overloading : `Defining custom behavior for operators for user-defined types (classes).`

\\Note: 
\\[`No, Java does not support operator overloading (except + for strings) to keep code simple, readable, and avoid ambiguity.`
```cpp
return_type operator _____ (ClassName &obj){
//Implementation       |
//                     |
//                     ->(+, -, *, /, etc.)
}
class Animal {
  public:
    int age;

    // Overloading + operator to add ages of two Animal objects
    void operator + (Animal &a) {
        int val1= this->age;
        int val2= a.age;
        cout << "Total Age: " << val1 + val2;
    }
};
int main() {
    Animal a1, a2;
    a1.age = 5;
    a2.age = 7;
    a1 + a2;   // Total Age: 12
}
```
[c. Method Overriding : `Derived(Child) class provides its own implementation of a method that is already defined in its base(parent) class.`

>> `When a derived(child) class has a method with the same name, return type, and parameters as a method in its base(parent) class, it overrides the base class method.`
>> `Here method in child class overrides the method in parent class.`
>> `We use virtual keyword in base class method to achieve run-time polymorphism, to insure that method may be overridden in derived class.`
\\[Note: // If we change the sequence of parameters in child class method then it will be function overloading not overriding.
```cpp
class Animal {               // Base Class
  public:
    virtual void sound() {  // ✅ virtual function
        cout << "Animal Sound";
    }
};

class Dog : public Animal {   // Derived Class
  public:
    void sound() {            // Overriding base class method
        cout << "Barking";
    }
};

int main() {
    Animal a;
    a.sound();    // Animal Sound

    Dog d;
    d.sound();    // Barking
}
```

# 12.1 Java Don't support Multiple Inheritance using Class but support using Interface?
>> `Java does not support multiple inheritance with classes to avoid complexity and ambiguity (diamond problem).`
>> `However, Java supports multiple inheritance through interfaces, allowing a class to implement multiple interfaces without ambiguity.`

>> `After Java 8, interfaces support concrete methods (default methods, static methods)`

Default Method in Interface:`Default methods provide a concrete implementation that can be inherited or overridden. Similar to Virtual functions in C++.`

Static Method in Interface:`Static methods belong to the interface itself and can be called without an instance.`


```java
interface A {
    default void show() {
        System.out.println("A");
    }
}

interface B {
    default void show() {
        System.out.println("B");
    }
}

class C implements A, B {
    public void show() {
        A.super.show();   // or B.super.show()
    }
}
public class Main {
    public static void main(String[] args) {
        C obj = new C();
        obj.show();  // Output: A
    }
}
```

# 13. What is Virtual Function?
>> `A virtual function is a member function in the base class that you expect to override in derived classes.`
>> `It is declared using the keyword 'virtual' in the base class.`

```cpp
class Animal {               // Base Class
  public:
    virtual void sound() {    // Virtual function
        cout << "Animal Sound";
    }
};
class Dog : public Animal {   // Derived Class
  public:
    void sound() {   // Overriding virtual function
        cout << "Barking";
    }
};
int main() {
    Animal* a = new Dog(); // Upcasting // Using Pointer a we can access both class methods(Animal & Dog)
    a->sound();   // Barking  --> Run-time Polymorphism
    //💎--> If we not declare virtual in parent class then OUTPUT: Animal Sound"❌

    a->Animal::sound(); // Animal Sound  --> Compile-time Polymorphism
}

//Note: Without virtual keyword
Animal* a = new Dog();      //💎 But if we used Dog *a = new Dog(); then it will print Barking
a->sound();  // Output: Animal sound ❌
```

# 14. What is Upcasting?
>> `Converting a child class object into parent class pointer or reference.`
```cpp
class Animal {};
class Dog : public Animal {};

Animal* a = new Dog();  // Upcasting
```

# 14. What is Abstraction? (Implementation Hiding)
>> `Abstraction is the concept of hiding complex implementation details and showing only the essential features of an object.`

```cpp
class Animal {
public:
    virtual void sound() = 0;  // Abstract method 💎(Animal hides how sound is made)
};

class Dog : public Animal {
public:
    void sound() {
        cout << "Dog barks" << endl; // 💎(Dog provides the actual implementation)
    }
};

int main() {
    Animal* a = new Dog();  // Abstraction  💎(User interacts with Animal, not Dog)
    a->sound();             // Output: Dog barks
}
```

# 15. What is const keyword?
>> `Const keyword is used to declare that a variable, function or object is immutable`

# 16. What is Virtual keyword?
>> `Virtual keyword is used to achieve run-time polymorphism`
>> `It allows base class methods to be overridden in derived classes.`
>> `Virtual keyword is used in base class method to tell compiler that this method can be overridden in derived class.`

# 17. What is Interface?
>> `An interface is a concept that defines what a class should do, but not how it should do it. It contains only method declarations (no implementation).`

# 18. What is Abstract Class?
>> `An abstract class is a class that cannot be instantiated (you cannot create its object) and is used as a base class for other classes.`
>> `It is meant to be inherited by other classes.`
>> `Abstract class are used to provide a base class from which other classes can derive.`
```cpp
class Animal {
    public:
        virtual void sound() = 0;  // Pure virtual function
    };  
class Dog : public Animal {
    public:
        void sound() {
            cout << "Dog barks" << endl;
        }
};  
int main() {
    Animal* a = new Dog();  // Abstract class cannot be instantiated directly
    a->sound();             // Output: Dog barks
}
```
```java
abstract class Animal {
    abstract void sound();   // abstract method //💎--> It can have body  (// here abstract keyword is similar to virtual in C++)

    void sleep() {           // concrete method
        System.out.println("Animal is sleeping");
    }
}

class Dog extends Animal {
    void sound() {
        System.out.println("Barking");
    }
}
public class Main {
    public static void main(String[] args) {
        Animal a = new Dog();  // Abstract class cannot be instantiated directly
        a.sound();             // Output: Barking
        a.sleep();             // Output: Animal is sleeping
    }
}
```

# 19. Difference between Abstract Class and Interface?
| Abstract Class                               | Interface                              |
|----------------------------------------------|----------------------------------------|
| Can have both abstract and concrete methods. | Can only have abstract methods (pure virtual functions), but after java 8 it can have default methods. |
| One class only can be extended               | Interface support multiple interfaces. |
| It may contains Constructor                  | It not contains Constructor      

`(concrete methods): A concrete method is a method that has a body (implementation).`

# 20. Difference between Object and Instance?
>> `An instance is the creation of a class, and the object is the real entity created from that instance.`
>> `Instance refers to the creation of a class in memory.`
>> `An instance refers to the relationship between that object and its blueprint (the class)`
```cpp
class Car {
public:
    int speed;
};

Car c1;   // c1 is an instance of class Car
```

>> `Object refers to the actual entity created from a class instance, which have state and behavior.`
```cpp
class Car {
public:
    int speed;
    void accelerate() {
        speed += 10;
    }
};
Car c1;            // c1 is an object of class Car
c1.speed = 50;    // Setting state
c1.accelerate(); // Calling behavior
```

# 21. This, Final, Default, Static keyword in C++?
>> `This is a pointer that refers to the current object of the class. It is used to access members of the current object.`
>> Final: `The final keyword is used to restrict modification. Once something is declared final, it cannot be changed. Also final methods cannot be overridden by subclasses, and final classes cannot be inherited.`
`In C++, final keyword is used to prevent a class from being inherited or a virtual function from being overridden in derived classes.`
>> Default: `The default keyword (Java 8+) is used in interfaces to define a method with a body, so that implementing classes inherit the method automatically without being forced to override it.`
```java
interface A {
    default void show() {
        System.out.println("A");
    }
}

interface B {
    default void show() {
        System.out.println("B");
    }
}

class C implements A, B {
    public void show() {
        A.super.show();   // resolves ambiguity
    }
}
```
>> Static: `The static keyword is used to declare class-level variables and methods that belong to the class itself rather than to any specific instance of the class.`



# 22. Define Shallow Copy and Deep Copy?
>> `A shallow copy creates a new object, but copies only the top-level properties,and copies references for nested objects, not the actual data.`
>> `It copies all of member values from one object to another object, if object contains pointers then only pointer address is copied not the actual data. Thus both objects point to the same memory location so modifying one object will affect the other.`

>> `Deep copy means creating a completely new object and copying all data, including nested objects inside it.`
>> `It not only copies all member values from one object to another object, but also makes copies of dynamically allocated memory that the pointers point to. It copies the actual data pointed by pointer, not just pointer. Each object has its own seperate memory.`

# 23. What is Friend Function?
>> `A friend function is a function that is not a member of a class but has access to its private and protected members.`
>> `We need friend function,as it allows to access private data of a class from outside the class.`

```cpp
class Animal{
private:
    int age;

public:
    Animal(){
        age=10;
    }
    friend void showAge(Animal a); // Friend Function
};

void showAge(Animal a){ // Definition of Friend Function (it must have same signature)
    cout<<"Age="<<a.age;
}

int main() {
	Animal a;
	showAge(a); //  OUTPUT: Age=10
}
```


# 24. Static Keyword?
>> `The static keyword makes a variable or function belong to the class and retain its value throughout the program execution, it belongs to the class rather than any specific object of the class.` 
[1. In Function: `Variable declared as static in a function are created and initialized only once, and retain their value for the lifetime of the program.`

[2. In Class: `Static members (variables and methods) belong to the class itself rather than to any specific object of the class. They are shared among all instances of the class, so they can be accessed without creating an instance of the class.`

```cpp
void counterFunction() {
    static int count = 0; // Static variable
    count++;
    cout << "Count: " << count << endl;
}
int main() {
    counterFunction(); // Count: 1
    counterFunction(); // Count: 2
    counterFunction(); // Count: 3
}
```
```cpp
class Animal {
  public:
    static int animalCount; // Static variable

    Animal() {
        animalCount++;
    }

    static void getAnimalCount() { // Static method
        cout<< " Total Animals: " << animalCount;
    }
};
int Animal::animalCount = 0; // Initialize static variable

int main() {
    Animal a1;
    Animal a2;
    Animal::getAnimalCount(); // Access static function without object
}
//OUTPUT: Total Animals: 2
```

# 25. Difference between Pure Virtual Function and Virtual Function?
>> `A virtual function is a member function of a class that can be overridden in a derived class, but may also have its own implementation in the base class.`
```cpp
class Base {
public:
    virtual void show() {
        cout << "Base class show function";
    }
};
class Derived : public Base {
public:
    void show() {
        cout << "Derived class show function";
    }
};
int main() {
    Base* b = new Derived();
    b->show();  // This child class method overrides parent class method
}
// Output: Derived class show function
```
>> `A pure virtual function is a virtual function that has no implementation in the base class and must be overridden in the derived class.`
```cpp
class Base {
public:
    virtual void show() = 0;
};
class Derived : public Base {
public:
    void show() {
        cout << "Derived class show function";
    }
};
int main() {
    Base* b = new Derived();
    b->show(); // Output: Derived class show function
}
```

# 26.Explain how Polymorphism improves extensibility in large-scale systems with an example.
>>`Polymorphism means "one interface, many implementations."`
```java
interface Payment { void processPayment(); }
class CreditCardPayment implements Payment { ... }
class UPIPayment implements Payment { ... }
class PayPalPayment implements Payment { ... }
```

# 27. What is God Object antipattern in OOPs?
>> `A God Object is a class that knows too much or does too much, leading to high coupling and low cohesion.`
>> `It centralizes too much functionality, making the system hard to maintain and extend.`
```cpp
class GodObject {
public:
    void loginUser() {...}
    void processPayment() {...}
    void generateReport() {...}
    void sendEmail() {...}
    void saveToDatabase() {...}
    // Many more unrelated methods
};
```
👉 [This class is doing authentication, payment, reporting, emailing, and DB work — classic God Object.

# 28. Define Association, Aggregation, and Composition in OOPs?
>> `Association represents a general relationship between two independent classes, where one class uses or interacts with another class.`
```cpp
class Student {
public:
    string name;
};

class Teacher {
public:
    void teach(Student& s) {   // uses Student
        cout << "Teaching " << s.name << endl;
    }
};
```

>> `Aggregation is a special form of association where one class contains another, but does not own its lifetime.`
```cpp
class Teacher {
public:
    string name;
};

class Department {
private:
    vector<Teacher*> teachers;   // weak ownership
public:
    void addTeacher(Teacher* t) {
        teachers.push_back(t);
    }
};
```

>> `Composition is a strong form of aggregation where the child object’s lifecycle depends on the parent.`
```cpp
class Room {
public:
    Room() {
        cout << "Room created\n";
    }
};

class House {
private:
    Room room;   // strong ownership
};
```

# 29. Depedency Injection in OOPs?
>> `Dependency Injection is a design pattern where a class receives its dependencies from outside rather than creating them itself. This makes the code loosely coupled, easier to test, and more maintainable.`
```cpp
class Engine {
public:
    void start() {
        cout << "Engine started\n";
    }
};
class Car {
private:
    Engine engine;   // dependency injected
public:
    Car(Engine eng) : engine(eng) {} // constructor injection
    void startCar() {
        engine.start();
    }
};
int main() {
    Engine eng;
    Car car(eng);   // injecting dependency
    car.startCar();
}
``` 