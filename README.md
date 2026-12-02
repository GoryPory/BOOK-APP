# 📚 Book App - Sistem Point of Sale (POS) & Inventaris Toko Buku

Book App adalah aplikasi desktop berbasis **Java Swing** yang dirancang khusus untuk memecahkan masalah pencatatan manual pada UMKM toko buku. Aplikasi ini mengintegrasikan manajemen stok barang dengan sistem kasir, sehingga setiap transaksi secara otomatis akan memperbarui jumlah stok fisik dan tercatat dalam laporan keuangan.

---

## ✨ Fitur Utama & Alur Kerja (Workflow)

### Fungsionalitas
- 🔐 **Autentikasi (Login):** Pembatasan akses ke dalam sistem khusus untuk Kasir atau Admin.
- 📦 **Manajemen Inventaris (CRUD):** Tambah, ubah, hapus, dan cari data buku berdasarkan judul atau penulis.
- 🛒 **Sistem Kasir:** Antarmuka transaksi kasir dengan perhitungan total belanja, uang tunai, dan kembalian otomatis.
- 📊 **Laporan Transaksi:** Riwayat lengkap penjualan beserta detail buku yang terjual.

### Alur Sistem
1. **Masuk:** Buka aplikasi ➔ Form Login ➔ Verifikasi Database ➔ Masuk ke Dashboard Utama.
2. **Kelola Stok:** Menu *Kelola Buku* ➔ Tampil tabel buku ➔ Klik Tambah/Edit/Hapus ➔ Simpan ➔ Tabel dan database diperbarui.
3. **Kasir/Transaksi:** Menu *Kasir* ➔ Cari buku & masukkan ke keranjang ➔ Subtotal dihitung otomatis ➔ Input uang tunai bayar ➔ Klik *Proses* ➔ Stok database berkurang, transaksi tersimpan, popup kembalian muncul.

---

## 🏗️ Arsitektur Class (Pola MVC)

Aplikasi ini menggunakan pola arsitektur **Model-View-Controller (MVC)** untuk memisahkan data, antarmuka, dan logika bisnis.

*   **`model` (Entitas Data):**
    *   `Buku.java` (id, judul, penulis, harga, stok, tahun_terbit)
    *   `Transaksi.java` (id_transaksi, datetime, total_belanja, tunai, id_user)
    *   `DetailTransaksi.java` (id_detail, id_transaksi, id_buku, jumlah, subtotal)
    *   `LogInventori.java` (id_log, id_buku, id_user, datetime, desc, type)
    *   `users` (id, username, password, role)
*   **`config` (Koneksi Database):**
    *   `DatabaseConnection.java` (Membuka koneksi JDBC ke MySQL)
*   **`controller` (Logika Bisnis):**
    *   `BukuController.java` (Metode CRUD dan pengurang stok)
    *   `TransaksiController.java` (Pembuatan ID transaksi otomatis dan simpan ke DB)
    *   `UserController.java` (Verifikasi login)
*   **`view` (Antarmuka GUI Swing):**
    *   `LoginFrame.java`, `MainFrame.java`, `BukuPanel.java`, `KasirPanel.java`, `LaporanPanel.java`

---

## 🗄️ Rancangan Database

Database bernama `db_bookapp` dengan 5 tabel utama:

### 1. Tabel `users` (Akses Login)
| Kolom | Tipe Data | Keterangan |
| :--- | :--- | :--- |
| `id_user` | INT | Primary Key, Auto Increment |
| `username` | VARCHAR(50) | Nama pengguna (`NOT NULL`) |
| `password` | VARCHAR(255) | Kata sandi (`NOT NULL`) |
| `role` | VARCHAR(20) | "Admin" atau "Kasir" (`NOT NULL`) |

### 2. Tabel `buku` (Master Barang)
| Kolom | Tipe Data | Keterangan |
| :--- | :--- | :--- |
| `id_buku` | INT | Primary Key, Auto Increment |
| `judul` | VARCHAR(150) | Judul buku (`NOT NULL`) |
| `penulis` | VARCHAR(100) | Nama penulis (`NOT NULL`) |
| `harga` | DECIMAL(10,2) | Harga jual (`NOT NULL`) |
| `stok` | INT | Sisa stok fisik (`NOT NULL`, `DEFAULT 0`) |
| `tahun_terbit` | INT(4) | Tahun terbit buku (`NOT NULL`) |

### 3. Tabel `transaksi` (Header Pembelian)
| Kolom | Tipe Data | Keterangan |
| :--- | :--- | :--- |
| `id_transaksi` | INT | Primary Key, Auto Increment |
| `datetime` | TIMESTAMP | Waktu transaksi (`DEFAULT CURRENT_TIMESTAMP`) |
| `total_belanja` | DECIMAL(10,2) | Total harga semua item (`NOT NULL`) |
| `tunai` | DECIMAL(10,2) | Uang pembayaran pelanggan (`NOT NULL`) |
| `id_user` | INT | Foreign Key ➔ `users.id_user` (`NOT NULL`, `ON DELETE RESTRICT`) |

### 4. Tabel `detail_transaksi` (Item Keranjang)
| Kolom | Tipe Data | Keterangan |
| :--- | :--- | :--- |
| `id_detail` | INT | Primary Key, Auto Increment |
| `id_transaksi` | INT | Foreign Key ➔ `transaksi.id_transaksi` (`NOT NULL`, `ON DELETE CASCADE`) |
| `id_buku` | INT | Foreign Key ➔ `buku.id_buku` (`NOT NULL`, `ON DELETE RESTRICT`) |
| `jumlah` | INT | Kuantitas buku dibeli (`NOT NULL`, `DEFAULT 1`) |
| `subtotal` | DECIMAL(10,2) | `jumlah` * `harga` saat transaksi (`NOT NULL`) |

### 5. Tabel `log_inventori` (Log Inventori)
| Kolom | Tipe Data | Keterangan |
| :--- | :--- | :--- |
| `id_log` | INT | Primary Key, Auto Increment |
| `id_user` | INT | Foreign Key ➔ `users.id_user` (`NULL`, `ON DELETE SET NULL`) |
| `username` | VARCHAR(50) | Nama pengguna yang melakukan aksi (`NOT NULL`) |
| `id_buku` | INT | Foreign Key ➔ `buku.id_buku` (`NULL`, `ON DELETE SET NULL`) |
| `datetime` | TIMESTAMP | Kapan aksi dilakukan (`DEFAULT CURRENT_TIMESTAMP`) |
| `desc` | TEXT | Deskripsi aksi (`NOT NULL`) |
| `type` | ENUM('CREATE', 'UPDATE', 'DELETE', 'TRANSAKSI') | Tipe aksi (`NOT NULL`) 


## 📊 Diagram
### Diagram Penggunaan
![Use Case Diagram](readme/use_case.png)

### Flowmap
```mermaid
flowchart TD
    subgraph Pelanggan [Pelanggan]
        P1[\"Pelanggan Masuk Toko"/]
        P2[\"Pelanggan Cari/Beli Buku"/]
        P3[/"Buku"/]
        P4[\"Memberikan duit"/]
        
        P5[\"Gagal Beli Buku"/]
        P6[\"Nangis"/]
        P7([End])
        
        P8[/"Buku dan kembalian <br> (jika ada)"/]
        P9[\"Senang"/]
        P10([End])
    end

    subgraph Kasir [Kasir]
        K1[Login]
        K2[/"Buku"/]
        K3[/"Inputkan data buku"/]
        K4[\"Beri tahu harga dan nagih duit"/]
        K5{"Duit cukup?"}
        
        K6[\"Beri tahu gak cukup"/]
        
        K7[\"Terima duit"/]
        K8["Menyelesaikan pembayaran <br> auto update stock <br> trans log auto updates"]
        K9[/"Buku dan kembalian <br> (jika ada)"/]
        
        K10[Cek log]
    end

    subgraph Admin [Admin]
        A1([Start])
        A2[Login]
        A3[/"CRUD Inventory <br> Inventory log auto updates"/]
        
        A4[Cek log]
        A5([End])
    end

    %% Hubungan Start -> Admin -> Kasir -> Pelanggan
    A1 --> A2
    A2 --> A3
    A3 --> K1
    K1 --> P1
    
    %% Siklus cari buku
    P1 --> P2
    P2 --> P3
    P3 --> K2
    
    %% Siklus transaksi kasir
    K2 --> K3
    K3 --> K4
    K4 --> P4
    P4 --> K5
    
    %% Percabangan: Tidak Cukup
    K5 -- Tidak --> K6
    K6 --> P5
    P5 --> P6
    P6 --> P7
    
    %% Percabangan: Cukup (Lanjut)
    K5 --> K7
    K7 --> K8
    K8 --> K9
    
    %% Distribusi kembalian dan penyelesaian
    K9 --> P8
    P8 --> P9
    P9 --> P10
    
    %% Sinkronisasi Log
    K9 --> K10
    K10 --> A4
    A4 --> A5
```
### Flowmap (2)
![Flowmap](readme/flowmap.png)
### Skema Tabel
```mermaid
erDiagram
    users {
        int id_user PK
        varchar username
        varchar password
        varchar role
    }

    buku {
        int id_buku PK
        varchar judul
        varchar penulis
        decimal harga
        int stok
        int tahun_terbit
    }

    transaksi {
        int id_transaksi PK
        timestamp datetime
        decimal total_belanja
        decimal tunai
        int id_user FK
    }

    detail_transaksi {
        int id_detail PK
        int id_transaksi FK
        int id_buku FK
        int jumlah
        decimal subtotal
    }

    log_inventori {
        int id_log PK
        int id_user FK
        varchar username
        int id_buku FK
        timestamp datetime
        text desc
        enum type
    }

    users ||--o{ transaksi : "melayani"
    users |o--o{ log_inventori : "melakukan aksi"
    buku ||--o{ detail_transaksi : "termasuk dalam"
    transaksi ||--|{ detail_transaksi : "memiliki"
    buku |o--o{ log_inventori : "dicatat pada"
```
### Package Diagram
```mermaid
   flowchart LR
    subgraph root ["&lt;&lt;package&gt;&gt; bookapp.bookapp"]
        main["<b>BOOKAPP</b><br/>Main Entry Point"]

        subgraph presentation ["Presentation Layer (Java Swing)"]
            direction TB
            frame["<b>&lt;&lt;package&gt;&gt; frame</b><br/>LoginFrame<br/>MainFrame<br/>MainFrameAdmin"]
            panel["<b>&lt;&lt;package&gt;&gt; panel</b><br/>BukuPanel, KasirPanel<br/>LaporanPanel, LogPanel<br/>LogoutPanel"]
        end

        subgraph logic ["Logic & State Layer"]
            direction TB
            repo["<b>&lt;&lt;package&gt;&gt; repo</b><br/>AuthRepo (Singleton)<br/>CartRepo (Singleton)"]
            model["<b>&lt;&lt;package&gt;&gt; model</b><br/>BaseModel&lt;T, ID&gt; (Interface)<br/>BukuModel, UsersModel<br/>TransaksiModel, DetailTransaksiModel<br/>LogModel"]
        end

        subgraph data ["Data & Infrastructure Layer"]
            direction TB
            entity["<b>&lt;&lt;package&gt;&gt; entity</b><br/>Buku, Users, CartItem<br/>Transaksi, DetailTransaksi<br/>Log (enum typeAksi)"]
            config["<b>&lt;&lt;package&gt;&gt; config</b><br/>DatabaseConnection"]
            resources["<b>&lt;&lt;package&gt;&gt; resources</b><br/>db_bookapp.sql"]
        end
    end

    %% Dependencies
    main -.->|launches| frame
    frame -.->|embeds tabs| panel
    panel -.->|logout redirect| frame

    frame -.->|auth & role| repo
    panel -.->|session & cart| repo
    panel -.->|CRUD & queries| model
    panel -.->|displays| entity

    repo -.->|login query| model
    model -.->|active user for log| repo

    repo -.->|holds state| entity
    model -.->|maps rows| entity
    model -.->|JDBC| config
    config -.->|schema| resources
```


### Class Diagram
1. Entity Package
```mermaid
classDiagram
    direction LR

    namespace entity {
        class Buku {
            -int idBuku
            -String judul
            -String namaPenulis
            -double harga
            -int stock
            -int tahunTerbit
            +Buku()
            +Buku(int, String, String, double, int, int)
            +getters()
            +setters()
        }

        class Users {
            -int idUser
            -String username
            -String password
            -String role
            +Users()
            +Users(int, String, String, String)
            +getters()
            +setters()
        }

        class Transaksi {
            -int idTransaksi
            -int idUser
            -double totalBelanja
            -double uangPembayaran
            -LocalDateTime datetime
            +Transaksi()
            +Transaksi(int, int, double, double, LocalDateTime)
            +getters()
            +setters()
        }

        class DetailTransaksi {
            -int idDetail
            -int idTransaksi
            -int idBuku
            -int jumlah
            -double subTotal
            +DetailTransaksi()
            +DetailTransaksi(int, int, int, int, double)
            +getters()
            +setters()
        }

        class typeAksi {
            <<enumeration>>
            CREATE
            UPDATE
            DELETE
            TRANSAKSI
        }

        class Log {
            -int idLog
            -int idUser
            -int idBuku
            -String username
            -LocalDateTime datetime
            -String desc
            -typeAksi type
            +Log()
            +Log(int, int, String, int, LocalDateTime, String, typeAksi)
            +getters()
            +setters()
        }

        class CartItem {
            -Buku buku
            -int jmlh
            +CartItem(Buku buku, int jmlh)
            +subTotal() Double
            +getters()
            +setters()
        }
    }

    %% External Packages Consuming Entity
    class ModelPackage {
        <<external: model>>
        BukuModel, UsersModel,
        TransaksiModel, DetailTransaksiModel,
        LogModel
    }

    class RepoPackage {
        <<external: repo>>
        AuthRepo, CartRepo
    }

    class PanelPackage {
        <<external: panel>>
        BukuPanel, KasirPanel,
        LaporanPanel, LogPanel
    }

    %% Internal Relationships
    Log *-- typeAksi : uses enum
    CartItem o-- Buku : wraps

    %% Incoming Arrows from Outside Packages
    ModelPackage ..> Buku : maps & persists
    ModelPackage ..> Users : maps & persists
    ModelPackage ..> Transaksi : maps & persists
    ModelPackage ..> DetailTransaksi : maps & persists
    ModelPackage ..> Log : maps & persists

    RepoPackage o-- Users : active session
    RepoPackage *-- CartItem : manages list
    PanelPackage ..> Buku : binds table/form
    PanelPackage ..> Transaksi : binds report
    PanelPackage ..> Log : binds audit table
```
2. Model & Config Package
```mermaid
classDiagram
    direction LR

    namespace model {
        class BaseModel~T, ID~ {
            <<interface>>
            +create(T item) void
            +readAll() List~T~
            +search(String keyword) List~T~
            +update(T item) void
            +delete(ID id) void
        }

        class BukuModel {
            -LogModel logModel
            +create(Buku item) void
            +readAll() List~Buku~
            +findById(int idBuku) Buku
            +search(String keyword) List~Buku~
            +update(Buku item) void
            +kurangiStok(int idBuku, int jumlah) boolean
            +delete(Integer id) void
        }

        class TransaksiModel {
            +create(Transaksi item) void
            +readAll() List~Transaksi~
            +findByDateRange(LocalDate dari, LocalDate sampai) List~Transaksi~
        }

        class DetailTransaksiModel {
            +create(DetailTransaksi item) void
            +searchByTransaksi(int idTransaksi) List~DetailTransaksi~
        }

        class LogModel {
            +create(Log item) void
            +findByFilter(typeAksi type, LocalDate dari, LocalDate sampai) List~Log~
        }

        class UsersModel {
            +login(String username, String password) Users
            +readAll() List~Users~
        }
    }

    %% External Dependencies (Outside the Package)
    class DatabaseConnection {
        <<external: config>>
    }
    class AuthRepo {
        <<external: repo>>
    }
    class EntityObjects {
        <<external: entity>>
        Buku, Users, Transaksi,
        DetailTransaksi, Log
    }

    %% Polymorphism inside package
    BaseModel <|.. BukuModel : implements
    BaseModel <|.. TransaksiModel : implements
    BaseModel <|.. DetailTransaksiModel : implements
    BaseModel <|.. LogModel : implements
    BaseModel <|.. UsersModel : implements
    BukuModel --> LogModel : logs CRUD

    %% Arrows going OUTSIDE the package
    BukuModel ..> DatabaseConnection : JDBC
    TransaksiModel ..> DatabaseConnection : JDBC
    DetailTransaksiModel ..> DatabaseConnection : JDBC
    LogModel ..> DatabaseConnection : JDBC
    UsersModel ..> DatabaseConnection : JDBC
    BukuModel ..> AuthRepo : getCurrentUser()
    BukuModel ..> EntityObjects : maps
    TransaksiModel ..> EntityObjects : maps
    LogModel ..> EntityObjects : maps
```

3. Repo Package
```mermaid
classDiagram
    direction LR

    %% External Callers (Incoming)
    class GuiPackage {
        <<external: frame & panel>>
        LoginFrame, BukuPanel,
        KasirPanel, LogoutPanel
    }

    class BukuModel {
        <<external: model>>
    }

    namespace repo {
        class AuthRepo {
            <<Singleton>>
            -AuthRepo instance$
            -UsersModel usersModel
            -Users currentUser
            -AuthRepo()
            +getInstance()$ AuthRepo
            +login(String username, String password) boolean
            +logout() void
            +isLoggedIn() boolean
            +getCurrentUser() Users
            +isAdmin() boolean
            +isKasir() boolean
        }

        class CartRepo {
            <<Singleton>>
            -CartRepo instance$
            -ArrayList~CartItem~ cart
            +CartRepo()
            +CartRepo(ArrayList~CartItem~ cart)
            +getInstance()$ CartRepo
            +getCart() ArrayList~CartItem~
            +setCart(ArrayList~CartItem~ cart) void
            +getQuantityByBookId(int idBuku) int
            +addItem(Buku buku, int jumlah) void
            +removeItemAt(int index) void
            +clear() void
            +total() Double
        }
    }

    %% External Dependencies (Outgoing)
    class UsersModel {
        <<external: model>>
    }

    class EntityPackage {
        <<external: entity>>
        Users, CartItem, Buku
    }

    %% Incoming Arrows from Outside
    GuiPackage ..> AuthRepo : login / role / logout
    GuiPackage ..> CartRepo : add / read / clear
    BukuModel ..> AuthRepo : getCurrentUser() for log

    %% Outgoing Arrows to Outside
    AuthRepo --> UsersModel : queries credentials
    AuthRepo o-- EntityPackage : holds currentUser
    CartRepo *-- EntityPackage : manages CartItem list
```
5. GUI Package
```mermaid
classDiagram
    direction LR

    %% External Swing Superclasses
    class JFrame {
        <<external: javax.swing>>
    }

    class JPanel {
        <<external: javax.swing>>
    }

    namespace frame {
        class LoginFrame {
            -JTextField UsernameField
            -JPasswordField PasswordField
            -JButton loginBtn
            -loginBtnActionPerformed() void
        }

        class MainFrame {
            -JTabbedPane jTabbedPane1
            -BukuPanel bukuPanel1
            -KasirPanel kasirPanel2
            -LaporanPanel laporanPanel
            -LogoutPanel logoutPanel1
            -setupTabListener() void
        }

        class MainFrameAdmin {
            -JTabbedPane jTabbedPane1
            -BukuPanel bukuPanel1
            -LaporanPanel laporanPanel2
            -LogPanel logPanel1
            -LogoutPanel logoutPanel1
            -setupTabListener() void
        }
    }

    namespace panel {
        class BukuPanel {
            -BukuModel bukuModel
            -CartRepo cartRepo
            -Buku selectedBuku
            +setAdminMode(boolean admin) void
            +refreshTable() void
        }

        class KasirPanel {
            -TransaksiModel transaksiModel
            -DetailTransaksiModel detailTransaksiModel
            -BukuModel bukuModel
            -LogModel logModel
            -CartRepo cartRepo
            +refreshCart() void
            +resetCart() void
        }

        class LaporanPanel {
            -TransaksiModel transaksiModel
            +refresh() void
        }

        class LogPanel {
            -LogModel logModel
            -BukuModel bukuModel
            +refreshData() void
        }

        class LogoutPanel {
            -JButton returnBtn
            -JButton yesBtn
        }
    }

    %% External Outgoing Packages
    class RepoPackage {
        <<external: repo>>
        AuthRepo, CartRepo
    }

    class ModelPackage {
        <<external: model>>
        BukuModel, TransaksiModel,
        DetailTransaksiModel, LogModel
    }

    class EntityPackage {
        <<external: entity>>
        Buku, Transaksi, DetailTransaksi, Log
    }

    %% Inheritance (Swing)
    JFrame <|-- LoginFrame : extends
    JFrame <|-- MainFrame : extends
    JFrame <|-- MainFrameAdmin : extends
    JPanel <|-- BukuPanel : extends
    JPanel <|-- KasirPanel : extends
    JPanel <|-- LaporanPanel : extends
    JPanel <|-- LogPanel : extends
    JPanel <|-- LogoutPanel : extends

    %% Composition (Frame embeds Panels)
    MainFrame *-- BukuPanel : contains
    MainFrame *-- KasirPanel : contains
    MainFrame *-- LaporanPanel : contains
    MainFrame *-- LogoutPanel : contains
    MainFrameAdmin *-- BukuPanel : contains
    MainFrameAdmin *-- LaporanPanel : contains
    MainFrameAdmin *-- LogPanel : contains
    MainFrameAdmin *-- LogoutPanel : contains

    %% Cross-Frame Navigation
    LoginFrame ..> MainFrame : opens Kasir
    LoginFrame ..> MainFrameAdmin : opens Admin
    LogoutPanel ..> LoginFrame : returns

    %% Arrows Going OUTSIDE to Repo, Model & Entity
    LoginFrame ..> RepoPackage : AuthRepo.login()
    BukuPanel ..> RepoPackage : AuthRepo & CartRepo
    KasirPanel ..> RepoPackage : AuthRepo & CartRepo
    LogoutPanel ..> RepoPackage : logout() & clear()
    BukuPanel --> ModelPackage : CRUD BukuModel
    KasirPanel --> ModelPackage : saves Transaksi & Log
    LaporanPanel --> ModelPackage : reads Transaksi & Detail
    LogPanel --> ModelPackage : filters Log & Buku
    BukuPanel ..> EntityPackage : displays Buku
    KasirPanel ..> EntityPackage : creates Transaksi
```

## 🛠️ Teknologi & Prasyarat Sistem

*   **Bahasa:** Java (JDK 8 / 11 / 17+)
*   **GUI:** Java Swing & AWT
*   **Database:** MySQL (XAMPP / Laragon)
*   **Driver:** MySQL Connector/J (JDBC)

---

## 🚀 Cara Instalasi & Menjalankan

1. **Clone Repository:**
   ```bash
   git clone [https://github.com/username-anda/book-app.git](https://github.com/username-anda/book-app.git)
