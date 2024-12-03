Dalam **Object-Oriented Programming (OOP)**, konsep-konsep seperti **abstraction**, **encapsulation**, **inheritance**, dan **polymorphism** sangat relevan dalam penerapan **concurrent programming** dan **multithreading**.

- **Encapsulation (Enkapsulasi):** Dalam multithreading, setiap thread dapat memiliki tugas spesifik dengan data dan logikanya sendiri yang tersembunyi di dalam objek. Enkapsulasi ini membantu mengelola data dan menghindari konflik antar thread.
- **Inheritance (Pewarisan):** Java mendukung multithreading dengan memungkinkan thread dibuat melalui pewarisan kelas `Thread`. Pewarisan ini memungkinkan pengembang menambahkan logika spesifik dalam thread dengan cara yang modular.
- **Polymorphism:** Multithreading sering memanfaatkan **interface `Runnable`**. Dengan menggunakan interface ini, berbagai implementasi dapat dikerjakan dalam thread tanpa tergantung pada implementasi tertentu.
- **Abstraction (Abstraksi):** Dengan memanfaatkan framework seperti `ExecutorService`, detail tentang bagaimana thread dikelola (pooling, lifecycle) menjadi tersembunyi, sehingga pengembang dapat fokus pada logika aplikasi, bukan pengelolaan thread.

---
## **1. Pengertian Multithreading dan Concurrency**

### **Thread**

**Thread** adalah unit eksekusi terkecil dalam suatu program yang berjalan secara terpisah tetapi berbagi sumber daya (seperti memori) dengan thread lainnya dalam proses yang sama. Setiap program minimal memiliki satu thread utama yang menjalankan kode program secara berurutan.

### **Multithreading**

**Multithreading** adalah implementasi **concurrent programming** yang memungkinkan sebuah program menjalankan beberapa thread secara bersamaan, baik dalam mode paralel (di prosesor multicore) atau multitasking (bergantian di satu prosesor). Thread-thread ini bekerja secara independen untuk menyelesaikan tugas-tugas tertentu.

### **Concurrency**

**Concurrency** adalah model pemrograman di mana beberapa tugas dapat dilakukan secara bersamaan, baik secara **bergantian (interleaving)** pada satu prosesor maupun secara **paralel (parallelism)** pada beberapa inti prosesor. Concurrency bertujuan untuk meningkatkan efisiensi dan performa dengan memanfaatkan sumber daya secara optimal.

---
### **Fungsi Thread**

- **Peningkatan Efisiensi:** Thread memungkinkan pembagian tugas besar menjadi sub-tugas yang lebih kecil dan independen.
- **Responsivitas:** Dalam aplikasi berbasis GUI, thread dapat digunakan untuk menjaga antarmuka pengguna tetap responsif meskipun ada tugas berat di latar belakang.
- **Parallelism:** Pada perangkat dengan prosesor multicore, thread memungkinkan tugas berjalan secara paralel, sehingga mempercepat eksekusi.

### **Fungsi Concurrency**

- **Manajemen Banyak Tugas:** Concurrency membantu menjalankan banyak tugas secara bersamaan, sehingga cocok untuk aplikasi seperti server, di mana banyak permintaan perlu diproses secara bersamaan.
- **Penggunaan Sumber Daya Optimal:** Concurrency memungkinkan aplikasi memanfaatkan waktu idle (seperti saat menunggu I/O) untuk menjalankan tugas lain.

### **Manfaat Thread dan Multithreading**

1. **Efisiensi Tinggi:** Thread memungkinkan tugas berat dibagi, sehingga program dapat menyelesaikannya lebih cepat.
2. **Responsivitas Aplikasi:** Multithreading menjaga antarmuka pengguna tetap responsif saat tugas berat berjalan di latar belakang.
3. **Memanfaatkan Perangkat Keras:** Multithreading memanfaatkan sepenuhnya kemampuan prosesor multicore untuk menjalankan tugas secara paralel.

---
#### **Kapan Menggunakan Thread ?**

- **Aplikasi yang Membutuhkan Parallelism:** Ketika aplikasi berjalan pada perangkat dengan prosesor multicore dan ada tugas yang dapat dibagi menjadi sub-tugas independen, seperti pemrosesan data atau rendering grafis.
    
- **Tugas Berat di Latar Belakang:** Misalnya, pemrosesan file besar atau operasi jaringan dalam aplikasi GUI agar antarmuka tetap responsif.
    
- **Operasi I/O yang Lambat:** Thread dapat digunakan untuk menunggu operasi I/O (seperti membaca file atau menerima data jaringan) agar tidak menghalangi eksekusi tugas lain.

#### **Kapan Menggunakan Concurrency ?**

- **Aplikasi Server:** Server web, aplikasi API, atau server database yang menangani banyak permintaan pengguna secara bersamaan.
    
- **Pemrosesan Paralel:** Ketika tugas dapat dipecah menjadi bagian independen yang tidak saling bergantung, seperti algoritma pembelajaran mesin atau simulasi ilmiah.
    
- **Streaming Data:** Untuk aplikasi yang menangani data secara real-time, seperti streaming video atau pengolahan data sensor.
---

## **2. Multithreading di Java**

---
### **Dasar Multithreading**

Multithreading adalah kemampuan sebuah program untuk menjalankan beberapa tugas (_threads_) secara bersamaan. Java mendukung multithreading melalui dua pendekatan utama:
1. **Kelas `Thread`**: Membuat thread baru dengan mewarisi kelas ini.
2. **Interface `Runnable`**: Memisahkan logika tugas dari implementasi thread.

### **Siklus Hidup (_Lifecycle_) Thread**

![](https://scaler.com/topics/images/life-cycle-of-thread-in-java.webp)

Siklus hidup thread di Java terdiri dari lima tahap utama:

```text
New → Runnable → Running → Terminated
          ↘ Waiting/Blocked ↗
```

1. **New**: Thread dibuat tetapi belum dijalankan (`new Thread()`).
2. **Runnable**: Thread siap dijalankan oleh CPU setelah metode `start()` dipanggil.
3. **Running**: Thread sedang dieksekusi oleh CPU.
4. **Blocked/Waiting**: Thread menunggu sumber daya tersedia atau operasi selesai.
5. **Terminated**: Thread selesai menjalankan tugasnya.

---
### **Membuat Thread Menggunakan Kelas `Thread`**

```java
class MyThread extends Thread {
    @Override
    public void run() {
        System.out.println("Thread sedang berjalan...");
    }
}

public class Main {
    public static void main(String[] args) {
        MyThread thread = new MyThread(); // Membuat thread
        thread.start(); // Memulai eksekusi thread
    }
}
```

**Penjelasan:**

- **`extends Thread`:** Membuat kelas baru yang mewarisi kelas `Thread`.
- **`run()`:** Metode ini digunakan untuk mendefinisikan logika yang akan dijalankan oleh thread.
- **`start()`:** Memulai eksekusi thread baru. Metode ini memanggil `run()` di thread baru, bukan di thread utama.

### **Membuat Thread Menggunakan Interface `Runnable`**

```java
class MyRunnable implements Runnable {
    @Override
    public void run() {
        System.out.println("Thread sedang berjalan...");
    }
}

public class Main {
    public static void main(String[] args) {
        Thread thread = new Thread(new MyRunnable()); // Membuat thread
        thread.start(); // Memulai eksekusi thread
    }
}
```

**Penjelasan:**

- **`implements Runnable`:** Membuat kelas yang mengimplementasikan interface `Runnable`.
- **`Thread(new MyRunnable())`:** Membuat objek thread dengan tugas yang didefinisikan dalam `Runnable`.

---
### **Metode Penting untuk Mengelola Thread**

|**Metode**|**Deskripsi**|
|---|---|
|`start()`|Memulai eksekusi thread.|
|`run()`|Berisi kode yang akan dijalankan oleh thread.|
|`sleep(milliseconds)`|Menunda eksekusi thread selama waktu tertentu.|
|`join()`|Memastikan thread utama menunggu thread lain selesai sebelum melanjutkan eksekusi.|
|`setPriority(int)`|Mengatur prioritas thread (nilai antara 1 hingga 10).|

---

### **Contoh Implementasi**

#### **a. Menggunakan `sleep()`**

```java
public class Main {
    public static void main(String[] args) {
        Thread thread = new Thread(() -> {
            for (int i = 1; i <= 5; i++) {
                System.out.println("Iterasi: " + i);
                try {
                    Thread.sleep(1000); // Menunda selama 1 detik
                } catch (InterruptedException e) {
                    e.printStackTrace();
                }
            }
        });

        thread.start();
    }
}
```

**Penjelasan:**

- `Thread.sleep(1000)`: Menunda eksekusi thread selama 1 detik.

---

#### **b. Menggunakan `join()`**

```java
public class Main {
    public static void main(String[] args) throws InterruptedException {
        Thread thread1 = new Thread(() -> System.out.println("Thread 1 selesai"));
        Thread thread2 = new Thread(() -> System.out.println("Thread 2 selesai"));

        thread1.start();
        thread1.join(); // Thread utama menunggu hingga thread1 selesai
        thread2.start();
    }
}
```

**Penjelasan:**

- `join()`: Memastikan thread utama menunggu hingga thread lain selesai.

---

#### **c. Menggunakan `setPriority()`**

```java
public class Main {
    public static void main(String[] args) {
        Thread thread1 = new Thread(() -> System.out.println("Thread 1 berjalan"));
        Thread thread2 = new Thread(() -> System.out.println("Thread 2 berjalan"));

        thread1.setPriority(Thread.MAX_PRIORITY); // Prioritas maksimum
        thread2.setPriority(Thread.MIN_PRIORITY); // Prioritas minimum

        thread1.start();
        thread2.start();
    }
}
```

**Penjelasan:**

- `setPriority()`: Mengatur prioritas eksekusi thread.

---
#### **Menjalankan Tugas Secara Paralel**

```java
public class Main {
    public static void main(String[] args) {
        Thread t1 = new Thread(() -> {
            for (int i = 1; i <= 5; i++) {
                System.out.println("Tugas 1 - Iterasi: " + i);
                try { Thread.sleep(1000); } catch (InterruptedException e) { e.printStackTrace(); }
            }
        });

        Thread t2 = new Thread(() -> {
            for (int i = 1; i <= 5; i++) {
                System.out.println("Tugas 2 - Iterasi: " + i);
                try { Thread.sleep(1000); } catch (InterruptedException e) { e.printStackTrace(); }
            }
        });

        t1.start();
        t2.start();
    }
}
```

**Penjelasan:**

- Kedua thread dijalankan hampir bersamaan, memungkinkan tugas berjalan secara paralel.

---
### **Executor Framework**

Executor Framework menyediakan cara yang lebih terorganisir untuk mengelola thread.
`ExecutorService` adalah sebuah interface dalam Java yang merupakan bagian dari **Executor Framework**, yang dirancang untuk mengelola dan menjalankan tugas-tugas dalam multithreading dengan cara yang lebih efisien dan fleksibel dibandingkan dengan menggunakan kelas `Thread` secara langsung. Interface ini menyediakan cara yang lebih mudah untuk mengelola thread, termasuk pengaturan eksekusi tugas, pengaturan jumlah thread, serta penanganan shutdown setelah tugas selesai.

##### Fungsi `ExecutorService` dalam Manajemen Thread:

1. **Thread Pooling**: `ExecutorService` menyediakan thread pool yang memungkinkan penggunaan kembali thread untuk tugas-tugas yang berbeda, sehingga lebih efisien dalam penggunaan sumber daya dibandingkan dengan membuat thread baru untuk setiap tugas.
2. **Pengelolaan Tugas Asinkron**: Tugas-tugas dapat dikelola dengan cara yang lebih terstruktur. Anda dapat menyerahkan tugas melalui metode seperti `submit()`, dan mendapatkan hasil melalui objek `Future`.
3. **Kontrol Shutdown**: `ExecutorService` memungkinkan penutupan (shutdown) secara teratur menggunakan metode `shutdown()` atau `shutdownNow()`, yang memastikan tidak ada thread yang tertinggal dan semua tugas selesai sebelum aplikasi berhenti.
4. **Pengaturan Kapasitas Thread**: Dengan menggunakan berbagai jenis pool thread (misalnya, `newFixedThreadPool()`, `newCachedThreadPool()`, dll), kita dapat mengatur kapasitas dan jenis eksekusi thread sesuai kebutuhan.

##### Contoh Penggunaan `ExecutorService`:

```java
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

public class ExecutorServiceExample {
    public static void main(String[] args) {
        // Membuat thread pool dengan 2 thread
        ExecutorService executor = Executors.newFixedThreadPool(2);

        // Tugas pertama
        Runnable task1 = () -> {
            System.out.println("Tugas 1 berjalan");
            try {
                Thread.sleep(1000);  // Simulasi pekerjaan
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
        };

        // Tugas kedua
        Runnable task2 = () -> {
            System.out.println("Tugas 2 berjalan");
            try {
                Thread.sleep(1000);  // Simulasi pekerjaan
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
        };

        // Menyerahkan tugas ke Executor
        executor.submit(task1);
        executor.submit(task2);

        // Shutdown Executor setelah tugas selesai
        executor.shutdown();
    }
}
```

**Penjelasan:**

- **`Executors.newFixedThreadPool(2)`**: Membuat thread pool dengan kapasitas dua thread yang akan menjalankan tugas secara paralel.
- **`executor.submit(task1)`**: Menyerahkan tugas pertama untuk dijalankan oleh thread dalam pool.
- **`executor.shutdown()`**: Menghentikan `ExecutorService` setelah semua tugas selesai.



**Masalah Multithreading**

|**Masalah**|**Penyebab**|**Solusi**|
|---|---|---|
|**Race Condition**|Akses data bersama tanpa sinkronisasi|Gunakan `synchronized`, `Lock`, atau struktur thread-safe seperti `ConcurrentHashMap`.|
|**Deadlock**|Thread saling menunggu kunci|Hindari pengurutan kunci yang saling tergantung, gunakan `tryLock()` dengan waktu tunggu.|
|**Starvation**|Ketergantungan prioritas thread|Gunakan penjadwalan adil, hindari prioritas ekstrem.|
|**Livelock**|Respons mutual tanpa progres|Terapkan algoritma waktu tunggu (_timeout_) atau teknik _back-off_.|

## **3. Sinkronisasi dan Keamanan Thread di Java**

![](https://www.codingeek.com/wp-content/uploads/2014/09/Security-in-Java.png)

Dalam lingkungan **multithread**, beberapa thread sering mengakses sumber daya yang sama (misalnya data atau file). Tanpa pengelolaan yang baik, akses ini dapat menyebabkan **data tidak konsisten** atau perilaku yang tidak diinginkan. **Sinkronisasi** adalah mekanisme untuk mengontrol akses ke sumber daya bersama sehingga mencegah masalah tersebut dan memastikan keamanan thread.

---

### **Keamanan Thread (Thread Safety)**

**Thread safety** memastikan bahwa sebuah objek tetap dalam keadaan konsisten meskipun diakses oleh beberapa thread secara bersamaan. Kode dianggap **thread-safe** jika dapat berfungsi dengan benar saat dijalankan oleh beberapa thread secara paralel.

---

### **Cara Menerapkan Sinkronisasi di Java**

#### 1. **Metode Synchronized**

- **Definisi:** Seluruh metode dijalankan oleh satu thread saja pada satu waktu (per instance objek).
- **Kelebihan:** Mudah digunakan.
- **Kekurangan:** Performa bisa menurun jika metode memiliki operasi yang tidak memerlukan sinkronisasi.

**Contoh:**

```java
public class Counter {
    private int count = 0;

    public synchronized void increment() {
        count++;
    }

    public synchronized int getCount() {
        return count;
    }
}
```

---

#### 2. **Blok Synchronized**

- **Definisi:** Sinkronisasi hanya diterapkan pada bagian tertentu dari metode atau pada objek tertentu.
- **Kelebihan:** Lebih fleksibel dan meningkatkan performa karena waktu penguncian lebih singkat.

**Contoh:**

```java
public class Counter {
    private int count = 0;

    public void increment() {
        synchronized (this) {
            count++;
        }
    }

    public int getCount() {
        synchronized (this) {
            return count;
        }
    }
}
```

---

#### 3. **Lock Objects**

- **Definisi:** Menggunakan kelas `Lock` dari paket `java.util.concurrent.locks` untuk kontrol penguncian yang lebih granular.
- **Kelebihan:** Memberikan fleksibilitas lebih tinggi dibandingkan `synchronized`.

**Contoh:**

```java
import java.util.concurrent.locks.Lock;
import java.util.concurrent.locks.ReentrantLock;

public class Counter {
    private int count = 0;
    private final Lock lock = new ReentrantLock();

    public void increment() {
        lock.lock();
        try {
            count++;
        } finally {
            lock.unlock();
        }
    }

    public int getCount() {
        lock.lock();
        try {
            return count;
        } finally {
            lock.unlock();
        }
    }
}
```

---

#### 4. **Keyword `volatile`**

- **Definisi:** Memastikan bahwa nilai variabel langsung terlihat oleh thread lain tanpa menggunakan sinkronisasi.
- **Kelebihan:** Ringan, tetapi hanya cocok untuk kasus sederhana seperti membaca/menulis nilai tunggal.

**Contoh:**

```java
public class VolatileExample {
    private volatile boolean running = true;

    public void stop() {
        running = false;
    }

    public void run() {
        while (running) {
            // Lakukan sesuatu
        }
    }
}
```

---

#### 5. **Komunikasi Thread: `wait()`, `notify()`, `notifyAll()`**

- **Definisi:** Metode bawaan Java untuk sinkronisasi dan komunikasi antar-thread.
    - **`wait()`**: Menunggu hingga thread lain memanggil `notify()` atau `notifyAll()`.
    - **`notify()`**: Membangunkan satu thread yang sedang menunggu pada objek.
    - **`notifyAll()`**: Membangunkan semua thread yang sedang menunggu pada objek.

**Contoh:**

```java
class SharedResource {
    private boolean available = false;

    public synchronized void produce() {
        while (available) {
            try {
                wait(); // Tunggu hingga sumber daya dikonsumsi
            } catch (InterruptedException e) {}
        }
        available = true;
        System.out.println("Produced");
        notify(); // Bangunkan thread yang menunggu
    }

    public synchronized void consume() {
        while (!available) {
            try {
                wait(); // Tunggu hingga sumber daya tersedia
            } catch (InterruptedException e) {}
        }
        available = false;
        System.out.println("Consumed");
        notify(); // Bangunkan thread yang menunggu
    }
}

public class WaitNotifyExample {
    public static void main(String[] args) {
        SharedResource resource = new SharedResource();

        Thread producer = new Thread(resource::produce);
        Thread consumer = new Thread(resource::consume);

        producer.start();
        consumer.start();
    }
}
```

---

Sinkronisasi memastikan akses aman ke sumber daya bersama dalam aplikasi **multithread**. Pilihan metode sinkronisasi tergantung pada kebutuhan:

- Gunakan **metode atau blok `synchronized`** untuk kasus sederhana.
- Pilih **`Lock`** untuk kontrol lebih granular.
- Gunakan **`volatile`** hanya untuk variabel yang tidak memiliki ketergantungan kompleks.
- Manfaatkan **`wait()`, `notify()`, dan `notifyAll()`** untuk komunikasi antar-thread.
