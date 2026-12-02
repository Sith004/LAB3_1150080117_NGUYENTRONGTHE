# LAB 3 - MÃ HÓA KHÓA CÔNG KHAI (`LAB3_MaHoaKhoaCongKhai`)

Project Java Maven (Apache NetBeans + Java Swing + Microsoft SQL Server) thực hiện đầy đủ các bài thực hành theo tài liệu `LAB3_HuongDan.pdf`:

- **Bài 3.1:** Mật mã RSA Console (`RSACipher`, `RSADemo`) — OAEP SHA-256 (2048 / 3072 bit)
- **Bài 3.2:** Mật mã RSA giao diện Swing (`frm_RSA`)
- **Bài 3.3:** Mật mã đường cong Elliptic ECC kiểu ECIES (`ECCCipher`, `frm_ECC`) — `secp256r1` + ECDH + HKDF-SHA256 + AES-256-GCM
- **Bài 3.4:** Hệ mã lai RSA + AES-GCM (`RSA_AES_Cipher`, `frm_RSA_AES`) — mã hóa văn bản dài và phát hiện chỉnh sửa bản mã
- **Bài 3.5 (Nâng cao):** Chữ ký số ECDSA (`ECCSignature`, `frm_ECC_Signature`) — `SHA256withECDSA` (`VALID` / `INVALID`)
- **SQL Server:** Lưu và tra cứu nhật ký thao tác trong bảng `dbo.History` (`DbConfig`, `HistoryDao`, `frm_KetNoiSQL`, `frm_LichSu`)
- **Menu chính:** `week_03.frm_Menu` (`exec.mainClass`)

---

## 1. Yêu cầu môi trường

- **JDK:** JDK 17 (đã kiểm tra hoạt động với Eclipse Adoptium OpenJDK 17.0.12).
- **IDE:** Apache NetBeans (hỗ trợ mở trực tiếp cả tab `Source` và `Design` cho toàn bộ 7 JFrame Form).
- **Build Tool:** Apache Maven 3.9+ (có sẵn bản tích hợp trong NetBeans).
- **CSDL:** Microsoft SQL Server (instance đang chạy cổng TCP `14333`, bật TCP/IP và Mixed Authentication Mode) + SQL Server Management Studio (SSMS).
- **Thư viện:** `com.microsoft.sqlserver:mssql-jdbc:12.8.1.jre11` (khai báo trong `pom.xml`, tự tải khi Build).

---

## 2. Cấu trúc project

```text
LAB3_MaHoaKhoaCongKhai/
├── pom.xml
├── README.md
├── 03_SQL_SERVER/
│   ├── 01_Tao_CSDL.sql
│   ├── 02_Tao_TaiKhoan_LAB.sql
│   └── 03_KiemTra_LichSu.sql
└── src/main/java/week_03/
    ├── CryptoSupport.java
    ├── FileTextIO.java
    ├── DbConfig.java
    ├── HistoryDao.java
    ├── RSACipher.java
    ├── RSADemo.java
    ├── ECCCipher.java
    ├── RSA_AES_Cipher.java
    ├── ECCSignature.java
    ├── frm_KetNoiSQL.java       (+ frm_KetNoiSQL.form)
    ├── frm_LichSu.java          (+ frm_LichSu.form)
    ├── frm_RSA.java             (+ frm_RSA.form)
    ├── frm_ECC.java             (+ frm_ECC.form)
    ├── frm_RSA_AES.java         (+ frm_RSA_AES.form)
    ├── frm_ECC_Signature.java   (+ frm_ECC_Signature.form)
    └── frm_Menu.java            (+ frm_Menu.form)
```

---

## 3. Hướng dẫn mở project và kiểm tra JDK trong NetBeans

1. Mở **Apache NetBeans** → **File** → **Open Project...** (`Ctrl + Shift + O`).
2. Chọn thư mục `LAB3_MaHoaKhoaCongKhai` → bấm **Open Project**.
3. Kiểm tra JDK 17:
   - Nhấp phải tên project `LAB3_MaHoaKhoaCongKhai` → **Properties** → **Build** → **Compile**.
   - Đảm bảo **Java Platform** là **JDK 17**.
   - Kiểm tra **Sources** → **Source/Binary Format** là `17` và **Encoding** là `UTF-8`.

---

## 4. Hướng dẫn thiết lập và khởi động SQL Server

1. Đảm bảo dịch vụ SQL Server đang ở trạng thái **Running**, giao thức **TCP/IP = Enabled** trên cổng cố định `14333` (IPAll), và bật chế độ **SQL Server and Windows Authentication mode** (Mixed Mode).
   - *Lưu ý trên máy thực hành:* Nếu `MSSQLSERVER` đang giữ cổng `14333` cho các bài LAB trước thì giữ nguyên, không đổi cấu hình cổng để tránh ảnh hưởng `LAB1_MaHoaCoDien` và `LAB2_MaHoaHienDai`.
2. Mở **SSMS**, kết nối bằng **Windows Authentication**.
3. Chạy lần lượt 2 script trong thư mục `03_SQL_SERVER/`:
   - Mở `01_Tao_CSDL.sql` → bấm **Execute (F5)** để tạo CSDL `LAB3_MaHoaKhoaCongKhai` và bảng `dbo.History`.
   - Mở `02_Tao_TaiKhoan_LAB.sql` → bấm **Execute (F5)** để tạo login/user `lab3_user` chỉ có quyền `SELECT, INSERT` trên `dbo.History`.
4. Kiểm tra kết nối thử trong SSMS bằng `127.0.0.1,14333`, **SQL Server Authentication**, login `lab3_user` (mật khẩu lab quy định trong `02_Tao_TaiKhoan_LAB.sql`), tích **Trust server certificate**.

---

## 5. Build và chạy chương trình

### 5.1. Clean and Build
- Trong NetBeans: nhấp phải project → **Clean and Build** (`Shift + F11`).
- Hoặc bằng dòng lệnh Maven:
  ```cmd
  mvn clean package
  ```
- Kết quả mong đợi: `BUILD SUCCESS`.

### 5.2. Chạy chương trình chính (F6)
- Nhấn **`F6`** (hoặc nhấp phải project → **Run**) để mở `week_03.frm_Menu`.
- Các form con sử dụng `DISPOSE_ON_CLOSE` nên khi đóng form con sẽ không tắt menu chính; riêng `frm_Menu` sử dụng `EXIT_ON_CLOSE`.

### 5.3. Chạy Bài 3.1 RSA Console (`Shift + F6`)
1. Trong cửa sổ Projects, mở `Source Packages` → `week_03` → nhấp phải `RSADemo.java` → **Run File** (`Shift + F6`).
2. Nhấp chuột vào cửa sổ **Output** của NetBeans.
3. Nhập `2048` → Enter → nhập `HELLO RSA` → Enter.
4. Chạy lại với `3072` → Enter → nhập `HELLO RSA` → Enter để so sánh thời gian và độ dài bản mã (344 vs 512 ký tự Base64).

---

## 6. Hướng dẫn sử dụng từng chức năng từ `frm_Menu`

1. **Kết nối SQL Server:** Nhập `127.0.0.1`, port `14333`, database `LAB3_MaHoaKhoaCongKhai`, user `lab3_user`, nhập mật khẩu lab trong ô Password → bấm **Test Connection** → hiện `"Kết nối thành công: ..."` (mật khẩu chỉ lưu trong RAM của `DbConfig`, không lưu ra tệp hay mã nguồn).
2. **3.2 RSA (Swing):** Chọn `2048` hoặc `3072` → **Generate Keys** → nhập `HELLO RSA` vào Plaintext → **Encrypt** → xóa Plaintext → **Decrypt**.
3. **3.3 ECC:** **Generate Keys** → **Save Keys** (tùy chọn lưu `ecc_keys.txt`) → nhập `HELLO ECC` → **Encrypt** → **Decrypt**. Thử bấm **Generate Keys** lần nữa rồi **Decrypt** bản mã cũ để xem lỗi `AEADBadTagException: Tag mismatch`.
4. **3.4 RSA + AES:** **Generate Keys** → dán văn bản dài trên 1 000 ký tự → **Encrypt** → xóa Plaintext → **Decrypt** (khôi phục nguyên văn). Bấm **Sửa 1 ký tự bản mã** → **Decrypt** để xem AES-GCM phát hiện chỉnh sửa.
5. **3.5 Chữ ký ECDSA:** **Generate Keys** → nhập `THONG DIEP A` → **Sign** → **Verify** (hiện `VALID` màu xanh). Sửa thành `THONG DIEP B` → **Verify** (`INVALID` màu đỏ). Đổi khóa mới → **Verify** (`INVALID`).
6. **Xem lịch sử:** Bấm **Xem lịch sử** trên `frm_Menu` (hoặc trên `frm_KetNoiSQL`) để xem 50 dòng mới nhất trong `dbo.History`; bấm **Tải lại** để cập nhật. Có thể chạy `03_SQL_SERVER/03_KiemTra_LichSu.sql` trong SSMS để đối chiếu.

---

## 7. Chỉnh sửa giao diện trong tab Design (NetBeans GUI Builder)

- Toàn bộ 7 form đều có cặp tệp `.java` và `.form` đồng bộ trong `src/main/java/week_03/`.
- Nhấp đúp bất kỳ `frm_*.java` nào trong NetBeans → chuyển qua lại giữa tab **Source** và **Design**.
- Có thể kéo thả thêm Swing Component từ **Palette**, đổi tên biến (**Change Variable Name...**), chỉnh **Properties**, hoặc nhấp đúp nút để tạo/sửa `...ActionPerformed`. Không sửa tay vùng mã xám (`// <editor-fold ... GEN-BEGIN:initComponents>`).

---

## 8. Xử lý các lỗi thường gặp

| Hiện tượng / Lỗi | Nguyên nhân | Cách khắc phục |
|---|---|---|
| `No suitable driver found for jdbc:sqlserver` | Thiếu thư viện `mssql-jdbc` | Kiểm tra `pom.xml`, chạy lại **Clean and Build** (`Shift + F11`) |
| `The TCP/IP connection ... port 14333 has failed` | TCP/IP chưa bật hoặc sai cổng | Bật TCP/IP, đặt `IPAll -> TCP Port = 14333`, khởi động lại dịch vụ SQL Server |
| `Login failed for user 'lab3_user'` | Sai mật khẩu hoặc chưa bật Mixed Mode | Kiểm tra lại mật khẩu từ `02_Tao_TaiKhoan_LAB.sql`, bật Mixed Mode + Restart SQL Server |
| `The INSERT/SELECT permission was denied` | Chưa cấp quyền cho `lab3_user` | Chạy lại `02_Tao_TaiKhoan_LAB.sql` trong SSMS |
| `Bản rõ ... vượt giới hạn 190 byte` | RSA trực tiếp bị giới hạn độ dài theo kích thước khóa | Chuyển sang bài **3.4 RSA + AES** cho văn bản dài |
| `AEADBadTagException: Tag mismatch` | Giải mã bằng khóa sai hoặc bản mã bị sửa | Nạp lại đúng tệp khóa đã dùng khi mã hóa (`Load Keys`) |
| Chữ tiếng Việt hiển thị lỗi (`Ã¡...`) | Tệp không dùng UTF-8 | Giữ nguyên `<project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>` trong `pom.xml` |
| Không gõ được vào cửa sổ Output (`RSADemo`) | Chưa focus vào vùng nhập của Output | Nhấp chuột vào dòng cuối trong cửa sổ Output rồi gõ |
