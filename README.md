graph TD
    A[🟢 START Proses Pengambilan Tools] --> B{Karyawan/Operator};

    subgraph Karyawan/Operator
        B --> C[Menentukan Tool yang Dibutuhkan dan Spesifikasinya];
        C --> D[Mengisi Formulir Pengambilan Tools (Issue Slip)];
    end

    D --> E{Petugas Gudang/Stok};

    subgraph Petugas Gudang/Stok
        E --> F[Menerima & Memverifikasi Formulir];
        F --> G{Apakah Formulir Lengkap/Disetujui?};
        G -- TIDAK --> D2[Mengembalikan Formulir untuk Koreksi];
        D2 --> D;
        G -- YA --> H[Mencatat Transaksi KELUAR (OUT) di Stok Utama];
        H --> I[Mengambil Tool yang Diminta];
        I --> J[Memeriksa Kondisi Tool (Sebelum Diserahkan)];
        J --> K[Menyerahkan Tool dan Meminta Tanda Tangan Serah Terima];
    end

    K --> L{Karyawan/Operator (Menggunakan Tool)};
    L --> M[Melaksanakan Pekerjaan];
    M --> N{Apakah Pekerjaan Selesai / Tool Tidak Dibutuhkan Lagi?};

    N -- YA --> O{Karyawan/Operator (Pengembalian)};
    N -- TIDAK --> M;

    subgraph Karyawan/Operator (Pengembalian)
        O --> P[Membersihkan Tool dan Mengisi Bagian Pengembalian pada Formulir];
    end

    P --> Q{Petugas Gudang/Stok (Penerimaan)};

    subgraph Petugas Gudang/Stok (Penerimaan)
        Q --> R[Menerima Tool dan Memeriksa Kondisi (Rusak/Baik)];
        R --> S{Apakah Tool Rusak/Ada Kerusakan?};
        S -- YA --> T[Mencatat Kerusakan, Perlu Perbaikan/Scrap];
        S -- TIDAK --> U[Tool Dinyatakan Baik];
        U --> V[Mencatat Transaksi MASUK (IN) di Stok Utama];
        T --> V;
        V --> W[Menyimpan Tool di Lokasi Penyimpanan];
        W --> X[Menandatangani Bagian Penerimaan/Pengembalian];
    end

    X --> Y[🟢 FINISH];# form
