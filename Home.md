PENJELASAN regmhs.h
 1. 
#ifndef REGISTRASI_H
#define REGISTRASI_H

#include <iostream>
#include <string>
using namespace std;
```
- Header guard untuk mencegah kompilasi berulang file header yang sama
- Mengimpor library input/output dan string handling
- Menggunakan namespace std untuk mempersingkat penulisan kode

#2. Struktur Data `MataKuliah` (Single Linked List)

struct MataKuliah {
    string kode;        // Kode unik mata kuliah
    string nama;        // Nama mata kuliah
    int sks;           // Jumlah SKS (integer)
    int tingkat;       // Tingkat/kelas (integer)
    int jumlahPeminat; // Counter jumlah mahasiswa yang mengambil (integer)
    MataKuliah* next;  // Pointer ke node berikutnya (SLL)
};
```
- Mendefinisikan struktur data untuk mata kuliah sebagai node SLL
- Atribut string untuk identifikasi
- Tiga atribut integer sesuai spesifikasi
- Pointer next untuk membentuk linked list

3. Struktur Data `Relasi` (Single Linked List)

struct Relasi {
    MataKuliah* mataKuliah; // Pointer ke data mata kuliah
    string semester;        // Semester pengambilan
    Relasi* next;          // Pointer ke relasi berikutnya (SLL)
};
```
- Struktur untuk menghubungkan mahasiswa dengan mata kuliah
- Pointer ke parent (mata kuliah)
- Atribut string untuk semester
- Pointer next untuk linked list relasi

4. Struktur Data `Mahasiswa` (Single Linked List)

struct Mahasiswa {
    string nim;          // Nomor induk mahasiswa
    string nama;        // Nama lengkap mahasiswa
    string jurusan;     // Program studi/jurusan
    Relasi* relasiHead; // Pointer ke list relasi (child nodes)
    Mahasiswa* next;    // Pointer ke mahasiswa berikutnya (SLL)
};
```
- Struktur utama untuk data mahasiswa
- Tiga atribut string untuk identifikasi
- Pointer ke head list relasi (child nodes)
- Pointer next untuk linked list mahasiswa

5. Deklarasi Fungsi Inisialisasi

void initMahasiswa(Mahasiswa*& head);
void initMataKuliah(MataKuliah*& head);
```
- Fungsi untuk menginisialisasi list kosong

6. Deklarasi Fungsi Operasi Mahasiswa

void tambahMahasiswa(Mahasiswa*& head, string nim, string nama, string jurusan);
void hapusMahasiswa(Mahasiswa*& head, string nim);
Mahasiswa* cariMahasiswa(Mahasiswa* head, string nim);
void tampilkanSemuaMahasiswa(Mahasiswa* head);
void tampilkanMahasiswaByMataKuliah(Mahasiswa* head, string kodeMataKuliah);
```
-  Operasi CRUD untuk data mahasiswa
-  Insert data mahasiswa (Menu 1)
-  Delete data mahasiswa (Menu 4)
-  Search mahasiswa berdasarkan NIM
-  Show all mahasiswa (Menu 6)
-  Show mahasiswa berdasarkan mata kuliah tertentu (Menu 7)

7. Deklarasi Fungsi Operasi Mata Kuliah

void tambahMataKuliah(MataKuliah*& head, string kode, string nama, int sks, int tingkat);
void hapusMataKuliah(Mahasiswa*& headMahasiswa, MataKuliah*& headMataKuliah, string kode);
MataKuliah* cariMataKuliah(MataKuliah* head, string kode);
void tampilkanSemuaMataKuliah(MataKuliah* head);
```
- Operasi CRUD untuk data mata kuliah
- Insert data mata kuliah (Menu 2)
- Delete data mata kuliah dengan cleanup relasi (Menu 5)
- Search mata kuliah berdasarkan kode
- Show all mata kuliah (Menu 7)

8. **Deklarasi Fungsi Operasi Relasi**

void tambahRelasi(Mahasiswa* headMahasiswa, MataKuliah* headMataKuliah, 
                  string nim, string kodeMataKuliah, string semester);
void tampilkanMataKuliahByMahasiswa(Mahasiswa* head, string nim);
void tampilkanStatistikPeminat(MataKuliah* head);
```
-  Operasi untuk relasi many-to-many
-  Menghubungkan mahasiswa dengan mata kuliah (Menu 3)
-  Show mata kuliah yang diambil mahasiswa tertentu (Menu 8)
-  Show statistik peminat (Menu 9)

### 9. **Penutup Header Guard**

#endif
```
- **Line 57**: Menutup header guard

---

