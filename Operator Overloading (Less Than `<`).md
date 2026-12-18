# 🐍 Python OOP: Operator Overloading (Less Than `<`)

## 🎯 AIM

To write a Python program that demonstrates **operator overloading** by overloading the **less than (`<`)** operator using a custom class.

---

## 🧠 ALGORITHM

1. **Create Class `A`**:
   - Define the `__init__()` method to initialize the object with a value `a`.

2. **Overload the `<` Operator**:
   - Define the `__lt__()` method with logic:
     - If `self.a < o.a`, return `"ob1 is less than ob2"`
     - Else, return `"ob2 is less than ob1"`

3. **Create Objects**:
   - Instantiate two objects `ob1` and `ob2` with values.

4. **Use `<` Operator**:
   - Use `print(ob1 < ob2)` to trigger the overloaded behavior.

---

## 💻 Program
class A:
    def __init__(self, a):
        self.a = a

    def __lt__(self, o):
        if self.a < o.a:
            return "ob1 is less than ob2"
        elif self.a > o.a:
            return "ob2 is less than ob1"
        else:
            return "Both objects are equal"

ob1 = A(10)
ob2 = A(20)

print(ob1 < ob2)
## Output
<img width="1265" height="215" alt="image" src="https://github.com/user-attachments/assets/63f1fd3d-ae3c-4d20-8ca1-d973e1066f5f" />
## Result
Thus, the Python program to demonstrate operator overloading using the less than operator and __lt__() method was implemented successfully.
