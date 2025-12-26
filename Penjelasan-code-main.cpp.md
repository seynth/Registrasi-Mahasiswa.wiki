PENJELASAN `main.cpp`

1. Inklusi Header dan Deklarasi Fungsi Menu
```cpp
#include "regmhs.h"

void menu() {
    cout << "\n=== Sistem Registrasi Mahasiswa ===\n";
    cout << "1. Tambah data mahasiswa\n";           // Menu 1: Insert parent mahasiswa
    cout << "2. Tambah data mata kuliah\n";         // Menu 2: Insert parent mata kuliah
    cout << "3. Tambah relasi (mahasiswa mengambil mata kuliah)\n"; // Menu 3: Connect parent-child
    cout << "4. Hapus data mahasiswa\n";            // Menu 4: Delete parent mahasiswa
    cout << "5. Hapus data mata kuliah\n";          // Menu 5: Delete parent mata kuliah
    cout << "6. Tampilkan semua mahasiswa\n";       // Menu 6: Show all parent mahasiswa
    cout << "7. Tampilkan semua mata kuliah\n";     // Menu 7: Show all parent mata kuliah
    cout << "8. Tampilkan mahasiswa berdasarkan mata kuliah\n"; // Menu 8: Show parent by child
    cout << "9. Tampilkan mata kuliah berdasarkan mahasiswa\n"; // Menu 9: Show child by parent
    cout << "10. Tampilkan statistik peminat\n";    // Menu 10: Statistik
    cout << "11. Keluar\n";                         // Menu 11: Exit
    cout << "Pilih menu (1-11): ";
}
```
- Line 1: Mengimpor semua deklarasi dari header file
- Lines 3-18**: Menampilkan menu dengan 11 pilihan yang sesuai dengan spesifikasi fungsionalitas

2. Fungsi `main()` - Program Utama
```cpp
int main() {
    Mahasiswa* headMahasiswa = nullptr;     // Inisialisasi list mahasiswa (SLL)
    MataKuliah* headMataKuliah = nullptr;   // Inisialisasi list mata kuliah (SLL)
    
    initMahasiswa(headMahasiswa);           // Set list mahasiswa kosong
    initMataKuliah(headMataKuliah);         // Set list mata kuliah kosong
```
- Lines 21-25: Deklarasi dan inisialisasi struktur data utama

3. Data Dummy untuk Testing
```cpp
    // dummy data
    tambahMahasiswa(headMahasiswa, "20251", "Setyo", "Informatika");       // Parent 1
    tambahMahasiswa(headMahasiswa, "20252", "Nugroho", "Sistem Informasi"); // Parent 2
    tambahMahasiswa(headMahasiswa, "20253", "Afiya", "Teknik Komputer");   // Parent 3
    tambahMahasiswa(headMahasiswa, "20254", "Nadifa", "RPL");              // Parent 4
    
    tambahMataKuliah(headMataKuliah, "mk1", "Algoritma Pemrograman", 3, 1); // Child 1
    tambahMataKuliah(headMataKuliah, "mk2", "Struktur Data", 3, 2);        // Child 2
    tambahMataKuliah(headMataKuliah, "mk3", "Basis Data", 3, 2);           // Child 3
    tambahMataKuliah(headMataKuliah, "mk4", "Jaringan Komputer", 3, 3);    // Child 4
    
    tambahRelasi(headMahasiswa, headMataKuliah, "20251", "mk1", "2023/2024 Ganjil"); // Relasi 1
    tambahRelasi(headMahasiswa, headMataKuliah, "20251", "mk2", "2023/2024 Genap");  // Relasi 2
    tambahRelasi(headMahasiswa, headMataKuliah, "20252", "mk3", "2024/2025 Ganjil"); // Relasi 3
    tambahRelasi(headMahasiswa, headMataKuliah, "20252", "mk4", "2023/2024 Genap");  // Relasi 4
    tambahRelasi(headMahasiswa, headMataKuliah, "20253", "mk5", "2024/2025 Ganjil"); // Relasi invalid
```
- Lines 28-42: Membuat data awal untuk testing sistem
- Line 42: Sengaja membuat relasi invalid (mk5 tidak ada) untuk menunjukkan validasi error handling

4. Deklarasi Variabel Input
```cpp
    int pilihan;
    string nim, nama, jurusan, kode, semester;
    int sks, tingkat;
```
- Lines 45-47: Variabel untuk menyimpan input pengguna

5. Loop Menu Utama (do-while)
```cpp
    do {
        menu();                 // Tampilkan menu
        cin >> pilihan;         // Baca pilihan
        cin.ignore();           // Clear newline dari buffer
        
        switch(pilihan) {       // Proses pilihan
            // Kasus 1-11 akan dijelaskan di bawah
        }
        
    } while (pilihan != 11);    // Ulangi sampai pilihan 11 (keluar)
```

6. Menu 1: Tambah Data Mahasiswa (Insert Parent)
```cpp
            case 1:
                cout << "\n++++ Tambah data mahasiswa ++++\n";
                cout << "NIM: "; getline(cin, nim);
                cout << "Nama: "; getline(cin, nama);
                cout << "Jurusan: "; getline(cin, jurusan);
                tambahMahasiswa(headMahasiswa, nim, nama, jurusan);
                break;
```
- Lines 54-61: Mengambil input dan memanggil fungsi insert parent mahasiswa
- Spesifikasi (a): Penambahan data mahasiswa 

7. Menu 2: Tambah Data Mata Kuliah (Insert Parent)
```cpp
            case 2:
                cout << "\n++++ Tambah data mata kuliah ++++\n";
                cout << "Kode: "; getline(cin, kode);
                cout << "Nama: "; getline(cin, nama);
                cout << "SKS: "; cin >> sks;
                cout << "Tingkat (1-4): "; cin >> tingkat;
                cin.ignore();
                tambahMataKuliah(headMataKuliah, kode, nama, sks, tingkat);
                break;
```
- Lines 64-73: Mengambil input dan memanggil fungsi insert parent mata kuliah
- Spesifikasi (b): Penambahan data matakuliah 

8. Menu 3: Tambah Relasi (Connect Parent-Child)
```cpp
            case 3:
                cout << "\n++++ Tambah relasi ++++\n";
                cout << "NIM Mahasiswa: "; getline(cin, nim);
                cout << "Kode Mata Kuliah: "; getline(cin, kode);
                cout << "Semester: "; getline(cin, semester);
                tambahRelasi(headMahasiswa, headMataKuliah, nim, kode, semester);
                break;
```
- Lines 76-83: Menghubungkan mahasiswa (parent) dengan mata kuliah (child)
- Spesifikasi (c): Penentuan relasi 

9. Menu 4: Hapus Data Mahasiswa (Delete Parent)
```cpp
            case 4:
                cout << "\n--- Hapus data mahasiswa ---\n";
                cout << "NIM mahasiswa yang akan dihapus: "; getline(cin, nim);
                hapusMahasiswa(headMahasiswa, nim);
                break;
```
- Lines 86-90: Menghapus parent mahasiswa beserta semua relasinya
- Spesifikasi (e): Menghapus data mahasiswa 

10. Menu 5: Hapus Data Mata Kuliah (Delete Parent)
```cpp
            case 5:
                cout << "\n--- Hapus data mata kuliah ---\n";
                cout << "Kode mata kuliah yang akan dihapus: "; getline(cin, kode);
                hapusMataKuliah(headMahasiswa, headMataKuliah, kode);
                break;
```
- Lines 93-97: Menghapus parent mata kuliah beserta semua relasinya di semua mahasiswa
- Spesifikasi (d)**: Menghapus data matakuliah 

11. Menu 6: Tampilkan Semua Mahasiswa
```cpp
            case 6:
                tampilkanSemuaMahasiswa(headMahasiswa);
                break;
```
- Lines 100-102: Menampilkan semua parent mahasiswa dengan jumlah child (mata kuliah)
- Spesifikasi (f): Tampilkan semua mahasiswa dengan matakuliahnya 

12. Menu 7: Tampilkan Semua Mata Kuliah
```cpp
            case 7:
                tampilkanSemuaMataKuliah(headMataKuliah);
                break;
```
- Lines 105-107: Menampilkan semua parent mata kuliah
- Show all parent: Fungsi 2 dari 12 fungsionalitas 

13. Menu 8: Tampilkan Mahasiswa Berdasarkan Mata Kuliah
```cpp
            case 8:
                cout << "\n--- Cari mahasiswa berdasarkan mata kuliah ---\n";
                cout << "Kode mata kuliah: "; getline(cin, kode);
                tampilkanMahasiswaByMataKuliah(headMahasiswa, kode);
                break;
```
- Lines 110-114: Menampilkan parent (mahasiswa) berdasarkan child tertentu (mata kuliah)
- Spesifikasi (g): Tampilkan mahasiswa yang mengambil matakuliah tertentu 
### 14. Menu 9: Tampilkan Mata Kuliah Berdasarkan Mahasiswa
```cpp
            case 9:
                cout << "\n--- Cari mata kuliah berdasarkan mahasiswa ---\n";
                cout << "NIM Mahasiswa: "; getline(cin, nim);
                tampilkanMataKuliahByMahasiswa(headMahasiswa, nim);
                break;
```
- Lines 117-121: Menampilkan child (mata kuliah) berdasarkan parent tertentu (mahasiswa)
- Spesifikasi (h)**: Tampilkan matakuliah yang diambil mahasiswa tertentu 

### 15. Menu 10: Tampilkan Statistik Peminat
```cpp
            case 10:
                tampilkanStatistikPeminat(headMataKuliah);
                break;
```
- Lines 124-126**: Menampilkan statistik jumlah peminat terbanyak dan tersedikit
- Spesifikasi (i)**: Statistik peminat 

### 16. Menu 11: Keluar
```cpp
            case 11:
                cout << "\nTerima kasih telah menggunakan sistem kami :)\n";
                break;
                
            default:
                cout << "\nPilihan tidak valid, silakan pilih 1-11!!\n";
        }
    } while (pilihan != 11);
    
    return 0;
}
```
- Lines 129-139**: Keluar dari program dan menampilkan pesan penutup
- Main program lengkap**: Fungsi 12 dari 12 fungsionalitas 

---
