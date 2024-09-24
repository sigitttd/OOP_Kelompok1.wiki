# Dasar-Dasar Python dan Konversi ke Java

## 1. Intro Java [MITA]
menjelaskan perbedaan dasar mengenai java dan pyhton, seperti peruntukan dsj
## 2. Variabel dan Tipe Data [MITA]
menjelaskan konsep variabel dan tipe data pada java serta berikan contohnya
## 3. Print [SIGIT]
## 4. Pengkondisian [FARHAN]
### A. *Branching*
### B. *Looping*
## 5. Fungsi [SIGIT]
## 6. Kelas dan Objek [THASYA]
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
## 7. Import Modul/Library [THASYA]