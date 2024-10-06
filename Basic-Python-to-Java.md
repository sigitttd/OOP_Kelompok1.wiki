# Dasar-Dasar Python dan Konversi ke Java

## 1. Intro Java

Berikut merupakan penjelasan singkat mengenai perbedaan Java dan Python dari beberapa aspek.

| Aspek                    | Java                                       | Python                                      |
|--------------------------|--------------------------------------------|---------------------------------------------|
| **Tipe Bahasa**           | Bahasa statis (compiled)                   | Bahasa dinamis (interpreted)                |
| **Sintaks**               | Lebih ketat dan verbose                    | Lebih ringkas dan mudah dibaca              |
| **Kecepatan Eksekusi**    | Lebih cepat karena terkompilasi            | Lebih lambat karena diinterpretasi          |
| **Pengelolaan Memori**    | Memiliki garbage collection                | Memiliki garbage collection                 |
| **Platform**              | Dapat berjalan di mana saja dengan JVM     | Dapat berjalan di berbagai platform         |
| **Penggunaan**            | Banyak digunakan dalam aplikasi enterprise | Banyak digunakan untuk pengembangan web dan data science |
| **Ketersediaan Library**  | Banyak library untuk pengembangan enterprise| Banyak library untuk analisis data dan pengembangan web |
| **Multithreading**        | Mendukung multithreading secara native     | Multithreading kurang efisien karena GIL    |
| **Komunitas**             | Komunitas besar dan mapan                  | Komunitas besar dan terus berkembang        |
| **Aplikasi**              | Aplikasi desktop, web, mobile, dan enterprise | Aplikasi web, scripting, data analysis, dan machine learning |

## 2. Konsep Variabel dan Tipe Data

### Variabel
Variabel adalah tempat untuk menyimpan data dalam program. Setiap variabel memiliki nama yang unik dan dapat menyimpan nilai dari tipe data tertentu. Di Java, sebelum menggunakan variabel, Anda harus mendeklarasikan tipe data dan nama variabel.

### Tipe Data
Tipe data mendefinisikan jenis nilai yang dapat disimpan dalam variabel. Java memiliki beberapa tipe data, yang dibagi menjadi dua kategori utama: *tipe data primitif* dan *tipe data referensi*.

#### 1. Tipe Data Primitif
Tipe data primitif adalah tipe data dasar yang disediakan oleh Java. Berikut adalah tipe data primitif yang umum digunakan:

| Tipe Data  | Ukuran (bytes) | Rentang Nilai                          |
|------------|----------------|----------------------------------------|
| int      | 4              | -2.147.483.648 hingga 2.147.483.647   |
| double   | 8              | ±1.79769313486231570E+308              |
| float    | 4              | ±3.40282347E+38                        |
| char     | 2              | 0 hingga 65.535 (karakter Unicode)     |
| boolean  | 1              | true atau false                   |

#### 2. Tipe Data Referensi
Tipe data referensi menyimpan referensi (alamat) ke objek di memori. Tipe data ini termasuk array, string, dan objek yang dibuat dari kelas. Contoh tipe data referensi adalah String, Array, dan objek dari kelas yang dibuat pengguna.
##### Contoh Deklarasi dan Penggunaan Variabel

```java
public class VariableExample {
    public static void main(String[] args) {
        // Tipe data primitif
        int age = 25;                      // integer
        double salary = 5000.50;          // float
        char initial = 'A';                // karakter
        boolean isEmployed = true;         // boolean

        // Tipe data referensi
        String name = "Alice";             // string

        // Mencetak nilai variabel
        System.out.println("Name: " + name);
        System.out.println("Age: " + age);
        System.out.println("Salary: " + salary);
        System.out.println("Initial: " + initial);
        System.out.println("Employed: " + isEmployed);
    }
}
```
## 3. Print 

Untuk melakukan ***print*** di Java, terdapat beberapa metode yang biasa digunakan, yaitu:
1. `System.out.print()`: Metode ini mencetak teks tanpa menambahkan baris baru di akhir.
2. `System.out.println()`: Metode ini mencetak teks dan menambahkan baris baru di akhir (newline).
3. `System.out.printf()`: Metode ini mencetak teks dengan format yang lebih fleksibel, mirip dengan `printf` di bahasa C.
#### Contoh Penggunaan di Java:

```java
public class Main {
    public static void main(String[] args) {
        // System.out.print(): mencetak tanpa menambahkan newline
        System.out.print("Hello, ");
        System.out.print("World!");

        // System.out.println(): mencetak dengan menambahkan newline
        System.out.println("Hello, World!");

        // System.out.printf(): mencetak dengan format tertentu
        int age = 25;
        System.out.printf("My age is %d years.\n", age);
    }
}
```



Java memerlukan penulisan yang lebih panjang dengan `System.out`, sementara Python menawarkan cara yang lebih ringkas dan sederhana.

Di Java, string formatting seperti pada Python (dengan **f-string**, **`format()`**, atau **`%`**) tidak ada secara langsung. Namun, Java memiliki beberapa cara untuk melakukan **string formatting** yang serupa dengan Python seperti:
- **`System.out.printf()`**: Mirip dengan `%` formatting di Python.
- **`String.format()`**: Alternatif untuk memformat string, mirip dengan **`format()`** di Python.
- **`MessageFormat.format()`**: Alternatif lain untuk memformat string dengan cara yang lebih mudah dibaca.

| Java                            | Python                           |
|----------------------------------|----------------------------------|
| `System.out.printf("Hello %s", name)` | `print("Hello {}".format(name))` |
| `String.format("Hello %s", name)` | `f"Hello {name}"`                |
| `MessageFormat.format("Hello {0}", name)` | `format()` atau `f-string`     |
Berikut adalah penjelasan dan contoh dari masing-masing metode:

### 1. `System.out.printf()`
Metode ini memungkinkan kita untuk mencetak teks dengan format menggunakan placeholder seperti `%d` untuk integer, `%s` untuk string, dan `%f` untuk floating point.

**Contoh:**
```java
public class Main {
    public static void main(String[] args) {
        int age = 25;
        String name = "John";
        double height = 1.75;

        // Menggunakan printf dengan format
        System.out.printf("Name: %s, Age: %d, Height: %.2f meters\n", name, age, height);
    }
}
```
**Output:**
```
Name: John, Age: 25, Height: 1.75 meters
```

### 2. `String.format()`
Ini serupa dengan `printf()`, tetapi tidak mencetak langsung ke output. Sebaliknya, ia mengembalikan string yang sudah diformat. Ini mirip dengan metode `format()` di Python.

**Contoh:**
```java
public class Main {
    public static void main(String[] args) {
        int age = 25;
        String name = "John";
        double height = 1.75;

        // Menggunakan String.format
        String formattedString = String.format("Name: %s, Age: %d, Height: %.2f meters", name, age, height);
        System.out.println(formattedString);
    }
}
```

**Output:**
```
Name: John, Age: 25, Height: 1.75 meters
```

### 3. `MessageFormat.format()`
Metode ini memungkinkan kita memformat string dengan cara yang lebih readable. Placeholder-nya berbentuk `{0}`, `{1}`, dan seterusnya, mirip dengan cara `format()` di Python.

**Contoh:**
```java
import java.text.MessageFormat;

public class Main {
    public static void main(String[] args) {
        int age = 25;
        String name = "John";
        double height = 1.75;

        // Menggunakan MessageFormat.format
        String message = MessageFormat.format("Name: {0}, Age: {1}, Height: {2} meters", name, age, height);
        System.out.println(message);
    }
}
```

**Output:**
```
Name: John, Age: 25, Height: 1.75 meters
```


## 4. Pengkondisian
### Percabangan if-else
```java
public class IfElseExample {
    public static void main(String[] args) {
        int angka = 10;

        if (angka > 0) {
            System.out.println("Angka positif");
        } else {
            System.out.println("Angka negatif atau nol");
        }
    }
}

```
### If-Else If-Else Statement
```java
public class IfElseIfExample {
    public static void main(String[] args) {
        int nilai = 85;

        if (nilai >= 90) {
            System.out.println("A");
        } else if (nilai >= 80) {
            System.out.println("B");
        } else if (nilai >= 70) {
            System.out.println("C");
        } else {
            System.out.println("D");
        }
    }
}

```

### Switch Statement
```java
public class SwitchExample {
    public static void main(String[] args) {
        int hari = 3;

        switch (hari) {
            case 1:
                System.out.println("Senin");
                break;
            case 2:
                System.out.println("Selasa");
                break;
            case 3:
                System.out.println("Rabu");
                break;
            case 4:
                System.out.println("Kamis");
                break;
            case 5:
                System.out.println("Jumat");
                break;
            case 6:
                System.out.println("Sabtu");
                break;
            case 7:
                System.out.println("Minggu");
                break;
            default:
                System.out.println("Hari tidak valid");
        }
    }
}

```
### Operator Ternary
```java
public class TernaryExample {
    public static void main(String[] args) {
        int angka = -5;

        String hasil = (angka > 0) ? "Positif" : "Negatif atau Nol";
        System.out.println(hasil);
    }
}

```
### Penggunaan Operator Logika dalam If-Else
```java
public class LogicalOperatorsExample {
    public static void main(String[] args) {
        int umur = 25;
        boolean isMember = true;

        if (umur > 18 && isMember) {
            System.out.println("Anda dapat masuk ke klub");
        } else {
            System.out.println("Anda tidak bisa masuk");
        }
    }
}

```
#### **Kesimpulan dari Fungsi Masing-masing Kode:**

* **If-Else:** Membuat keputusan sederhana antara dua kemungkinan.
* **If-Else If-Else:** Membuat keputusan dengan lebih dari dua kemungkinan berdasarkan beberapa kondisi.
* **Switch: Mengambil** keputusan berdasarkan nilai diskret atau kategori dengan banyak pilihan.
* **Operator Ternary:** Cara singkat untuk membuat keputusan sederhana, biasanya digunakan untuk menetapkan nilai.
* **Penggunaan Operator Logika dalam If-Else:** Menggabungkan beberapa kondisi dengan operator logika (AND, OR) untuk membuat keputusan yang lebih kompleks.







| Aspek                  | Java                                          | Python                                                        |
| ---------------------- | --------------------------------------------- | ------------------------------------------------------------- |
| *Tipe Bahasa*          | Bahasa statis (compiled)                      | Bahasa dinamis (interpreted)                                  |
| *Sintaks*              | Lebih ketat dan verbose                       | Lebih ringkas dan mudah dibaca                                |
| *Kecepatan Eksekusi*   | Lebih cepat karena terkompilasi               | Lebih lambat karena diinterpretasi                            |
| *Pengelolaan Memori*   | Memiliki garbage collection                   | Memiliki garbage collection                                   |
| *Platform*             | Dapat berjalan di mana saja dengan JVM        | Dapat berjalan di berbagai platform                           |
| *Penggunaan*           | Banyak digunakan dalam aplikasi enterprise    | Banyak digunakan untuk pengembangan web dan data science      |
| *Ketersediaan Library* | Banyak library untuk pengembangan enterprise  | Banyak library untuk analisis data dan pengembangan web       |
| *Multithreading*       | Mendukung multithreading secara native        | Multithreading kurang efisien karena GIL                      |
| *Komunitas*            | Komunitas besar dan mapan                     | Komunitas besar dan terus berkembang                          |
| *Aplikasi*             | Aplikasi desktop, web, mobile, dan enterprise | Aplikasi web, scripting, data analysis, dan machine learning  |



## 5. Fungsi

Di Java, fungsi dikenal sebagai **metode** dan biasanya dideklarasikan di dalam kelas. Java adalah bahasa yang **statis dan berorientasi objek**, sehingga setiap fungsi harus menjadi bagian dari kelas. Metode di Java juga membutuhkan deklarasi **tipe kembalian** dan **tipe parameter** secara eksplisit. 

Setiap metode dapat berupa **`static`** atau **`non-static`**:
- **Metode static**: Dapat dipanggil tanpa membuat objek dari kelas.
- **Metode non-static**: Hanya bisa dipanggil setelah membuat objek dari kelas.

#### Perbedaan dengan Python
1. **Deklarasi tipe**: Java membutuhkan tipe kembalian dan tipe parameter yang spesifik, sementara Python tidak.
2. **Struktur**: Java memerlukan semua metode untuk berada dalam kelas, sedangkan di Python, fungsi bisa berdiri sendiri tanpa kelas.
3. **Kompilasi**: Java adalah bahasa yang dikompilasi, sedangkan Python adalah bahasa yang diinterpretasi.

#### Contoh Penggunaan Fungsi di Java

```java
public class Example {
    // Metode static
    public static void printMessage() {
        System.out.println("Hello from Java!");
    }

    // Metode non-static
    public int addNumbers(int a, int b) {
        return a + b;
    }

    public static void main(String[] args) {
        // Memanggil metode static tanpa membuat objek
        printMessage();

        // Membuat objek untuk memanggil metode non-static
        Example example = new Example();
        int result = example.addNumbers(5, 10);
        System.out.println("Sum: " + result);
    }
}
```

## 6. Kelas dan Objek
1. Kelas (buah)
Kelas ini memiliki atribut seperti `nama`, `warna`, dan `harga`, serta beberapa metode untuk mendapatkan informasi tentang buah.
```java
// Kelas Buah
public class Buah {
    // Atribut
    private String nama;
    private String warna;
    private double harga;
    
    // Konstruktor
    public Buah(String nama, String warna, double harga) {
        this.nama = nama;
        this.warna = warna;
        this.harga = harga;
    }
    
    // Metode untuk mendapatkan nama
    public String getNama() {
        return nama;
    }
    
    // Metode untuk mendapatkan warna
    public String getWarna() {
        return warna;
    }
    
    // Metode untuk mendapatkan harga
    public double getHarga() {
        return harga;
    }
    
    // Metode untuk menampilkan informasi buah
    public String infoBuah() {
        return "Nama: " + nama + ", Warna: " + warna + ", Harga: " + harga + " IDR";
    }
}
```

2. Kelas `Main` untuk Menggunakan Objek
Kelas ini akan membuat objek dari kelas `Buah` dan menampilkan informasi tentang buah-buahan tersebut.

```java
// Kelas Main
public class Main {
    public static void main(String[] args) {
        // Membuat objek Buah
        Buah apel = new Buah("Apel", "Merah", 10000);
        Buah pisang = new Buah("Pisang", "Kuning", 8000);
        Buah jeruk = new Buah("Jeruk", "Oranye", 12000);
        
        // Menampilkan informasi tentang buah
        System.out.println(apel.infoBuah());   // Output: Nama: Apel, Warna: Merah, Harga: 10000.0 IDR
        System.out.println(pisang.infoBuah());  // Output: Nama: Pisang, Warna: Kuning, Harga: 8000.0 IDR
        System.out.println(jeruk.infoBuah());   // Output: Nama: Jeruk, Warna: Oranye, Harga: 12000.0 IDR
    }
}
```
### Penjelasan

- **Kelas `Buah`**:
    
    - Memiliki atribut `nama`, `warna`, dan `harga`.
    - Konstruktor digunakan untuk menginisialisasi atribut-atribut tersebut.
    - Metode `getNama()`, `getWarna()`, dan `getHarga()` digunakan untuk mengakses nilai dari atribut.
    - Metode `infoBuah()` mengembalikan string yang berisi informasi lengkap tentang buah.
- **Kelas `Main`**:
    
    - Di dalam metode `main()`, beberapa objek `Buah` dibuat (apel, pisang, jeruk).
    - Metode `infoBuah()` dipanggil untuk menampilkan informasi tentang masing-masing buah.

### Cara Menjalankan Kode

1. Salin kedua kelas di atas ke dalam file Java terpisah, `Buah.java` dan `Main.java`.
2. Kompilasi dan jalankan kelas `Main`.

Dengan mengikuti langkah-langkah ini, Anda akan melihat output yang menunjukkan informasi tentang buah-buahan yang telah dibuat sebagai objek dalam program Java.
## 7. Import Modul/Library 

Untuk memahami **import library dasar Python** dan bagaimana konsep serupa diterapkan atau dikonversi ke Java, mari kita bandingkan kedua bahasa ini dalam hal manajemen pustaka (library) dan struktur kode.

### **Dasar-dasar Import Library di Python**
Python menggunakan modul dan pustaka eksternal untuk memperluas fungsionalitasnya. Anda dapat mengimpor pustaka dengan menggunakan kata kunci `import`.

#### **Contoh Import di Python:**
```python
import math  # Mengimpor library built-in untuk matematika
import os  # Mengimpor library built-in untuk operasi sistem
from datetime import datetime  # Mengimpor kelas tertentu dari modul
```

- **Library Built-in**: Contohnya adalah `math`, `os`, `sys`, `datetime`.
- **Library Pihak Ketiga**: Anda bisa menginstal dan mengimpor library eksternal menggunakan **pip**.

#### **Penggunaan Library dalam Python:**
Setelah diimpor, Anda bisa menggunakan fungsi atau kelas dari library tersebut:
```python
import math

print(math.sqrt(16))  # Output: 4.0
```

### **Konversi Konsep Import ke Java**
Java juga mendukung penggunaan **library** atau **package**. Namun, caranya berbeda dengan Python. Dalam Java, Anda menggunakan kata kunci `import` untuk membawa kelas atau package ke dalam ruang lingkup.

#### **Contoh Import di Java:**
```java
import java.util.Scanner;  // Mengimpor Scanner untuk input pengguna
import java.util.Date;     // Mengimpor kelas Date
```

- **Library Built-in**: Java memiliki pustaka standar yang luas seperti `java.util`, `java.io`, dan `java.math`.
- **Library Pihak Ketiga**: Anda dapat menambahkan library pihak ketiga (biasanya dalam bentuk JAR file) menggunakan **Maven**, **Gradle**, atau menambahkannya secara manual.

#### **Penggunaan Library di Java:**
Setelah Anda mengimpor kelas, Anda dapat langsung menggunakannya dalam kode Anda:
```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);  // Membuat instance dari Scanner
        System.out.println("Enter a number: ");
        int number = scanner.nextInt();  // Membaca input pengguna
        System.out.println("You entered: " + number);
    }
}
```

### **Perbedaan Utama antara Python dan Java dalam Hal Import:**
1. **Namespace**: 
   - Di **Python**, seluruh modul dapat diimpor dan Anda dapat mengakses fungsi atau kelas dengan notasi titik (`math.sqrt`).
   - Di **Java**, Anda mengimpor kelas atau seluruh package, dan tidak perlu menggunakan notasi titik setelah diimpor (`Date` langsung digunakan tanpa `java.util.Date` setelah diimpor).
   
2. **Modul vs. Package**: 
   - **Python**: Modul adalah file `.py` yang berisi kode Python, dan package adalah direktori yang berisi modul.
   - **Java**: Package adalah kumpulan dari kelas dan interface.

3. **Manajemen Pustaka Pihak Ketiga**:
   - **Python** menggunakan **pip** untuk mengelola library eksternal.
   - **Java** umumnya menggunakan **Maven** atau **Gradle** untuk mengelola dependensi dalam proyek.

### **Contoh Konversi Python ke Java**

#### Python Code:
```python
import math

def calculate_circle_area(radius):
    return math.pi * radius ** 2

print(calculate_circle_area(5))
```

#### Java Code:
```java
import java.lang.Math;  // Import Math class

public class CircleArea {
    public static double calculateCircleArea(double radius) {
        return Math.PI * Math.pow(radius, 2);  // Menggunakan Math.PI dan Math.pow
    }

    public static void main(String[] args) {
        System.out.println(calculateCircleArea(5));  // Output: 78.53981633974483
    }
}
```

### **Kesimpulan:**
- **Python** menggunakan `import` untuk memuat modul dan package yang berisi fungsi, kelas, atau variabel yang ingin digunakan.
- **Java** menggunakan `import` untuk memuat kelas atau package, dan Java lebih spesifik tentang mana yang diimpor.
- Meskipun konsep dasarnya mirip (mengimpor dan menggunakan pustaka), mekanisme di balik pengelolaan pustaka eksternal dan struktur package berbeda antara Python dan Java.