PENJELASAN `regmhs.h`

1. Header Guard dan Inklusi Library
```cpp
#ifndef REGISTRASI_H
#define REGISTRASI_H

#include <iostream>
#include <string>
using namespace std;
```
- Lines 1-3: Header guard untuk mencegah kompilasi berulang file header yang sama
- Lines 5-6: Mengimpor library input/output dan string handling
- Line 7: Menggunakan namespace std untuk mempersingkat penulisan kode

 2. Struktur Data `MataKuliah` (Single Linked List)
```cpp
struct MataKuliah {
    string kode;        // Kode unik mata kuliah
    string nama;        // Nama mata kuliah
    int sks;           // Jumlah SKS (integer)
    int tingkat;       // Tingkat/kelas (integer)
    int jumlahPeminat; // Counter jumlah mahasiswa yang mengambil (integer)
    MataKuliah* next;  // Pointer ke node berikutnya (SLL)
};
```
- Lines 9-16: Mendefinisikan struktur data untuk mata kuliah sebagai node SLL
- Lines 10-11: Atribut string untuk identifikasi
- Lines 12-14: Tiga atribut integer sesuai spesifikasi
- Line 15: Pointer next untuk membentuk linked list

### 3. Struktur Data `Relasi` (Single Linked List)
```cpp
struct Relasi {
    MataKuliah* mataKuliah; // Pointer ke data mata kuliah
    string semester;        // Semester pengambilan
    Relasi* next;          // Pointer ke relasi berikutnya (SLL)
};
```
- Lines 19-23: Struktur untuk menghubungkan mahasiswa dengan mata kuliah
- Line 20: Pointer ke parent (mata kuliah)
- Line 21: Atribut string untuk semester
- Line 22: Pointer next untuk linked list relasi

### 4. truktur Data `Mahasiswa` (Single Linked List)
```cpp
struct Mahasiswa {
    string nim;          // Nomor induk mahasiswa
    string nama;        // Nama lengkap mahasiswa
    string jurusan;     // Program studi/jurusan
    Relasi* relasiHead; // Pointer ke list relasi (child nodes)
    Mahasiswa* next;    // Pointer ke mahasiswa berikutnya (SLL)
};
```
- Lines 26-32: Struktur utama untuk data mahasiswa
- Lines 27-29: Tiga atribut string untuk identifikasi
- Line 30: Pointer ke head list relasi (child nodes)
- Line 31: Pointer next untuk linked list mahasiswa

### 5. Deklarasi Fungsi Inisialisasi
```cpp
void initMahasiswa(Mahasiswa*& head);
void initMataKuliah(MataKuliah*& head);
```
- Lines 35-36: Fungsi untuk menginisialisasi list kosong

### 6. Deklarasi Fungsi Operasi Mahasiswa
```cpp
void tambahMahasiswa(Mahasiswa*& head, string nim, string nama, string jurusan);
void hapusMahasiswa(Mahasiswa*& head, string nim);
Mahasiswa* cariMahasiswa(Mahasiswa* head, string nim);
void tampilkanSemuaMahasiswa(Mahasiswa* head);
void tampilkanMahasiswaByMataKuliah(Mahasiswa* head, string kodeMataKuliah);
```
- Lines 39-43: Operasi CRUD untuk data mahasiswa
- Line 39: Insert data mahasiswa (Menu 1)
- Line 40: Delete data mahasiswa (Menu 4)
- Line 41: Search mahasiswa berdasarkan NIM
- Line 42: Show all mahasiswa (Menu 6)
- Line 43: Show mahasiswa berdasarkan mata kuliah tertentu (Menu 7)

### 7. Deklarasi Fungsi Operasi Mata Kuliah
```cpp
void tambahMataKuliah(MataKuliah*& head, string kode, string nama, int sks, int tingkat);
void hapusMataKuliah(Mahasiswa*& headMahasiswa, MataKuliah*& headMataKuliah, string kode);
MataKuliah* cariMataKuliah(MataKuliah* head, string kode);
void tampilkanSemuaMataKuliah(MataKuliah* head);
```
- Lines 46-49: Operasi CRUD untuk data mata kuliah
- Line 46: Insert data mata kuliah (Menu 2)
- Line 47: Delete data mata kuliah dengan cleanup relasi (Menu 5)
- Line 48: Search mata kuliah berdasarkan kode
- Line 49: Show all mata kuliah (Menu 7)

### 8. Deklarasi Fungsi Operasi Relasi
```cpp
void tambahRelasi(Mahasiswa* headMahasiswa, MataKuliah* headMataKuliah, 
                  string nim, string kodeMataKuliah, string semester);
void tampilkanMataKuliahByMahasiswa(Mahasiswa* head, string nim);
void tampilkanStatistikPeminat(MataKuliah* head);
```
- Lines 52-55: Operasi untuk relasi many-to-many
- Lines 52-53: Menghubungkan mahasiswa dengan mata kuliah (Menu 3)
- Line 54: Show mata kuliah yang diambil mahasiswa tertentu (Menu 8)
- Line 55: Show statistik peminat (Menu 9)

### 9. Penutup Header Guard
```cpp
#endif
```
- Line 57: Menutup header guard

---
