<!-- ramani: app/learn/programming/15-classes-and-inheritance.md -->
⬅️ [Back to Python Notes](README.md)

---

# Python: Classes and Objects, Inheritance

## Contents

- [Classes and Objects](#classes-and-objects)
- [Instance Attributes and Methods](#instance-attributes-and-methods)
- [Class Attributes](#class-attributes)
- [Instance Properties](#instance-properties)
  - [Method A: Using `__init__`](#method-a-using-__init__)
  - [Method B: Using `@property` Decorator](#method-b-using-property-decorator)
- [Class Methods](#class-methods)
- [Static Methods](#static-methods)
- [Quick Reference](#quick-reference)
- [Inheritance](#inheritance)
- [Overriding Methods and super()](#overriding-methods-and-super)
- [References](#references)

---

## Classes and Objects

A **class** is a blueprint. An **object** (instance) is created from a class.

```py
class Person:
    def __init__(self, name: str) -> None:
        self.name = name


p = Person("Chris")
print(p.name)
```

[↑ Back to Contents](#contents)

---

## Instance Attributes and Methods

```py
class Person:
    def __init__(self, name: str) -> None:
        self.name = name

    def greet(self) -> str:
        return f"Hi, I am {self.name}"


p = Person("Ada")
print(p.greet())
```

[↑ Back to Contents](#contents)

---

## Class Attributes

Class attributes are shared by all instances. Prefer modifying them via `cls` inside a `@classmethod` rather than directly, so subclasses work correctly.

```py
class Counter:
    total_created = 0

    def __init__(self) -> None:
        Counter.total_created += 1


c1 = Counter()
c2 = Counter()
print(Counter.total_created)  # 2
```

[↑ Back to Contents](#contents)

---

## Instance Properties

Instance properties are attributes that belong to individual objects. They can be defined in two ways.

### Method A: Using `__init__`

```py
class Profile:
    def __init__(self) -> None:
        self.name = "Kevin"
        self.alias = "christianwhocodes"


my_profile = Profile()  # Parentheses required to instantiate
print(my_profile.name)   # Kevin
print(my_profile.alias)  # christianwhocodes
```

### Method B: Using `@property` Decorator

Use `@property` when you need a computed or controlled attribute. It is accessed like an attribute, not called like a method.

```py
class Profile:
    @property
    def motto(self) -> str:
        return "A child of the Most High God, highly favored and adored!"


my_profile = Profile()
print(my_profile.motto)  # not my_profile.motto()
```

[↑ Back to Contents](#contents)

---

## Class Methods

Class methods operate on class-level data rather than instance data. They use `cls` instead of `self` and are decorated with `@classmethod`.

**When to use:**

- When you need to modify class-level variables
- For alternative constructors
- When the method needs access to the class itself

### Calling a class method before instantiation

```py
from typing import Optional


class Profile:
    _name: Optional[str] = None  # class-level variable, private by convention

    def __init__(self) -> None:
        self.name = self._name  # set instance attribute from class variable
        self.alias = "christianwhocodes"

    @classmethod
    def set_name(cls, provided_name: str) -> None:
        cls._name = provided_name


Profile.set_name("Kevin")  # call on the class, before instantiation
my_profile = Profile()
print(my_profile.name)   # Kevin
print(my_profile.alias)  # christianwhocodes
```

### Calling a class method from a `@property`

You can also call a class method from inside a property to set class-level state lazily:

```py
from typing import Optional


class Profile:
    _name: Optional[str] = None

    def __init__(self) -> None:
        self.alias = "christianwhocodes"

    @classmethod
    def set_name(cls, provided_name: str) -> None:
        cls._name = provided_name

    @property
    def name(self) -> str:
        self.set_name("Kevin")  # sets class-level _name on first access
        assert self._name is not None
        return self._name


my_profile = Profile()
print(my_profile.name)   # Kevin
print(my_profile.alias)  # christianwhocodes
```

[↑ Back to Contents](#contents)

---

## Static Methods

Static methods are regular functions grouped within a class for organisational purposes. They don't access instance or class data — no `self` or `cls`.

**When to use:**

- For utility functions conceptually related to the class
- When you don't need access to `self` or `cls`
- To namespace related functions together

```py
class Profile:
    @staticmethod
    def name() -> str:
        return "Kevin"

    @staticmethod
    def alias() -> str:
        return "christianwhocodes"

    @staticmethod
    def motto() -> str:
        return "A child of the Most High God, highly favored and adored!"


# Call directly on the class — no instantiation needed
print(Profile.name())   # Kevin
print(Profile.alias())  # christianwhocodes
print(Profile.motto())  # A child of the Most High God, highly favored and adored!
```

[↑ Back to Contents](#contents)

---

## Quick Reference

| Type                  | Decorator           | First Parameter | Access To             | Called On         | Use Case                                           |
| --------------------- | ------------------- | --------------- | --------------------- | ----------------- | -------------------------------------------------- |
| **Instance Property** | `@property` or none | `self`          | Instance data         | Instance          | Object-specific data/behaviour                     |
| **Class Method**      | `@classmethod`      | `cls`           | Class & instance data | Class or Instance | Modify class-level data, alternative constructors  |
| **Static Method**     | `@staticmethod`     | None            | Nothing in class      | Class or Instance | Utility functions needing no class/instance access |

> **Remember:** Always use parentheses when instantiating: `my_obj = MyClass()` not `my_obj = MyClass`

[↑ Back to Contents](#contents)

---

## Inheritance

A child class can inherit behaviour from a parent class.

```py
class Animal:
    def speak(self) -> str:
        return "..."


class Dog(Animal):
    def speak(self) -> str:
        return "woof"


d = Dog()
print(d.speak())  # woof
```

[↑ Back to Contents](#contents)

---

## Overriding Methods and super()

Use `super()` to call the parent's implementation.

```py
class Base:
    def __init__(self, name: str) -> None:
        self.name = name


class Child(Base):
    def __init__(self, name: str, age: int) -> None:
        super().__init__(name)
        self.age = age


c = Child("Chris", 25)
print(c.name, c.age)  # Chris 25
```

[↑ Back to Contents](#contents)

---

## References

- https://docs.python.org/3/tutorial/classes.html
