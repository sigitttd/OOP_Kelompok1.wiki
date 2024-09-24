# Dasar-Dasar Python dan Konversi ke Java

## 1. Struktur Program

**Python:**
```python
def main():
    print("Hello, World!")

if __name__ == "__main__":
    main()
```

**Java:**
```java
public class Main {
    public static void main(String[] args) {
        System.out.println("Hello, World!");
    }
}
```

## 2. Variabel dan Tipe Data

**Python:**
```python
x = 10      # integer
y = 3.14    # float
name = "Alice"  # string
is_valid = True  # boolean
```

**Java:**
```java
int x = 10;              // integer
double y = 3.14;        // float
String name = "Alice";  // string
boolean isValid = true; // boolean
```

## 3. Pengkondisian

**Python:**
```python
if x > 5:
    print("x is greater than 5")
elif x == 5:
    print("x is equal to 5")
else:
    print("x is less than 5")
```

**Java:**
```java
if (x > 5) {
    System.out.println("x is greater than 5");
} else if (x == 5) {
    System.out.println("x is equal to 5");
} else {
    System.out.println("x is less than 5");
}
```

## 4. Perulangan

**Python:**
```python
for i in range(5):
    print(i)
```

**Java:**
```java
for (int i = 0; i < 5; i++) {
    System.out.println(i);
}
```

## 5. Fungsi

**Python:**
```python
def add(a, b):
    return a + b
```

**Java:**
```java
public static int add(int a, int b) {
    return a + b;
}
```

## 6. List dan Array

**Python:**
```python
my_list = [1, 2, 3, 4, 5]
```

**Java:**
```java
int[] myArray = {1, 2, 3, 4, 5};
```

## 7. Class dan Objek

**Python:**
```python
class Dog:
    def __init__(self, name):
        self.name = name

dog = Dog("Buddy")
```

**Java:**
```java
class Dog {
    String name;

    Dog(String name) {
        this.name = name;
    }
}

Dog dog = new Dog("Buddy");
```

## 8. Import Library

**Python:**
```python
import math
print(math.sqrt(16))
```

**Java:**
```java
import java.lang.Math;

System.out.println(Math.sqrt(16));
```

## Kesimpulan
Python dan Java memiliki banyak kesamaan dalam hal struktur dasar pemrograman, tetapi terdapat perbedaan signifikan, terutama dalam cara penanganan tipe data, sintaksis, dan konsep OOP. Java lebih ketat dalam penentuan tipe data dan memerlukan definisi eksplisit, sementara Python lebih fleksibel dengan tipe data dinamis.
```

Silakan salin dan tempel ke dalam editor Obsidian Anda!