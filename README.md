<div align="center">

# 🏛️ NHÀ TRỌ BÌNH AN
### Giải Pháp Quản Trị Lưu Trú, Vận Hành Phòng Trọ & Tự Động Hóa Tài Chính

[![.NET 10.0](https://img.shields.io/badge/.NET%2010.0-WPF%20Desktop-512BD4?style=flat-square&logo=dotnet)](https://dotnet.microsoft.com/)
[![Architecture](https://img.shields.io/badge/Pattern-MVVM%20Toolkit%208.4-059669?style=flat-square)](https://learn.microsoft.com/en-us/dotnet/communitytoolkit/mvvm/)
[![ORM](https://img.shields.io/badge/EF%20Core%2010-Code%20First-D97706?style=flat-square)](https://learn.microsoft.com/en-us/ef/core/)
[![Database](https://img.shields.io/badge/SQLite-Embedded%20DB-DC2626?style=flat-square&logo=sqlite)](https://www.sqlite.org/)
[![UI/UX](https://img.shields.io/badge/UI%20Animation-CubicEase%20%26%20Status%20Badges-2563EB?style=flat-square)](#)

<p align="center">
  <b><a href="#diem-nhan">Điểm nhấn</a></b> •
  <b><a href="#luong-nghiep-vu">Luồng nghiệp vụ</a></b> •
  <b><a href="#phan-he-chuc-nang">Phân hệ chức năng</a></b> •
  <b><a href="#cong-thuc-tinh">Công thức tính</a></b> •
  <b><a href="#cau-truc-du-an">Cấu trúc dự án</a></b> •
  <b><a href="#khoi-chay-nhanh">Khởi chạy nhanh</a></b>
</p>

</div>

---

<a id="diem-nhan"></a>
## 🌟 1. Tổng Quan & Điểm Nhấn Công Nghệ

**Nhà Trọ Bình An** là phần mềm Desktop chuyên dụng giúp chủ nhà trọ số hóa toàn diện quy trình quản lý từ khâu đón khách, ký hợp đồng, chốt chỉ số điện nước đến phát hành hóa đơn, kiểm soát sự cố và thống kê lợi nhuận. Hệ thống chú trọng vào trải nghiệm thao tác thực tế, giao diện hiện đại đồng bộ và kiểm soát chặt chẽ tính toàn vẹn dữ liệu:

> 🎨 **Giao diện Trực quan, Hệ thống Badge Đồng bộ & Hiệu ứng Mượt mà (Interactive UI/UX)**  
> Chuẩn hóa hệ thống thẻ phòng, chấm màu (`Ellipse`) và nhãn trạng thái (`Badge`) đồng nhất xuyên suốt từ Sơ đồ phòng đến các bảng quản lý `DataGrid`. Tích hợp hiệu ứng chuyển động đàn hồi (`ScaleTransform`, `CubicEase`, `BackEase`), đổ bóng (`DropShadowEffect`), thanh Header động hiển thị mô tả ngữ cảnh từng phân hệ và cơ chế chặn nạp trùng tab đang mở.

> ⚡ **Bộ máy Tính tiền Chuẩn xác, Cảnh báo Tức thì & Xuất PDF Sắc nét**  
> Tự động kế thừa chỉ số điện nước kỳ trước, phát hiện và bôi đỏ cảnh báo lỗi chỉ số theo thời gian thực ngay trên lưới nhập liệu. Tính tiền phòng theo số ngày ở thực tế (pro-rata), tự động khóa thao tác thu/xóa khi hóa đơn đã phát sinh thanh toán, tính công nợ thực không trùng lặp khi trả phòng và xuất phiếu báo tiền trọ qua `FlowDocumentReader`.

> 🧵 **Dashboard Đa luồng (`async/await`), Cảnh báo Chủ động & Biểu đồ Co giãn**  
> Xử lý tổng hợp tài chính bất đồng bộ trên luồng nền (`Task.Run`) có cơ chế chống tải trùng lặp. Nâng cấp biểu đồ hiệu suất dạng **ProgressBar co giãn linh hoạt (0–100%)** kết hợp 2 bảng cảnh báo hành động ngay tại trang chủ: **Hợp đồng sắp hết hạn** và **Sự cố chờ xử lý**.

> 🛡️ **Cơ sở dữ liệu Độc lập (Zero-Config SQLite) & Sao lưu Nóng**  
> Tự động khởi tạo cấu trúc bảng và dữ liệu mẫu ngay lần chạy đầu tiên. Hỗ trợ xuất báo cáo doanh thu ra **Excel (`.csv` chuẩn UTF-8 BOM)** và sao lưu toàn bộ file CSDL `.db` trực tiếp ngay trên phần mềm.

---

<a id="luong-nghiep-vu"></a>
## 🔄 2. Luồng Vận Hành Khép Kín

```text
┌───────────────────┐     ┌───────────────────┐     ┌───────────────────┐
│  1. SƠ ĐỒ PHÒNG   │ ──► │  2. HỢP ĐỒNG THUÊ │ ──► │ 3. CHỐT ĐIỆN NƯỚC │
│  Chọn phòng trống │     │ Ký mới & Thu cọc  │     │ Kế thừa & Validate│
└───────────────────┘     └───────────────────┘     └─────────┬─────────┘
                                                              │
┌───────────────────┐     ┌───────────────────┐               ▼
│ 6. DASHBOARD & DB │ ◄── │ 5. THU TIỀN & PDF │ ◄── ┌───────────────────┐
│ Cảnh báo & Backup │     │ Khóa nút / In PDF │     │ 4. LẬP HÓA ĐƠN    │
└───────────────────┘     └───────────────────┘     │ Tính tiền tự động │
                                                    └───────────────────┘
```

---

<a id="phan-he-chuc-nang"></a>
## 🧩 3. Chi Tiết Các Phân Hệ Chức Năng

### Ⅰ. Hệ Thống, Không Gian & Lưu Trú (Shell, Space & Tenancy)

- **🔐 Đăng nhập & Khung điều hướng thông minh (`LoginWindow`, `MainWindow`):**
  - Tự động đặt con trỏ (`Focus`) vào ô Tài khoản khi mở ứng dụng; khi sai thông tin sẽ tự động xóa trống và đưa con trỏ về ô Mật khẩu kèm thông báo rõ ràng.
  - Thanh Header tự động cập nhật **Tiêu đề**, **Mô tả hướng dẫn ngữ cảnh** cho từng phân hệ và **Ngày hiện tại**, đồng thời chặn tải lại ViewModel nếu người dùng bấm trùng mục đang chọn.
- **🗺️ Sơ đồ phòng trực quan (Core UI):**
  - Hiển thị lưới thẻ phòng với 4 mã màu đồng bộ cả chấm tròn (`Ellipse`) lẫn nhãn Badge: 🟢 **Phòng trống**, 🔵 **Đang thuê**, 🟠 **Sắp hết hạn** (còn $\le 15$ ngày) và 🔴 **Đang bảo trì**.
  - **Tự động đồng bộ 100% với Hợp đồng thực tế:** Tự đưa phòng về trạng thái *Trống* nếu không còn hợp đồng hiệu lực (trừ phòng đang bảo trì) và tự cập nhật *Đang thuê / Sắp hết hạn*.
  - Bộ lọc đa chiều theo Tầng, Trạng thái, Từ khóa tìm kiếm kèm bộ đếm theo thời gian thực và **Panel Thao tác nhanh** (*Cho thuê nhanh 1 năm, Gia hạn +6 tháng, Quyết toán trả phòng, Bảo trì / Mở lại phòng*).
- **🚪 Quản lý Danh mục Phòng & Khách thuê:**
  - **Phòng:** Hiển thị trực tiếp **tên khách đang ở** kèm Badge trạng thái trên `DataGrid`; hỗ trợ tìm kiếm, lọc theo trạng thái phòng và chọn trạng thái chuẩn hóa qua Dropdown.
  - **Khách thuê:** Hiển thị trực tiếp **phòng đang thuê** (`Đang ở Pxxx` / `Chưa thuê`) bằng Badge màu; hỗ trợ lọc theo tình trạng lưu trú (*Tất cả / Đang thuê phòng / Chưa thuê - Đã trả*), bộ đếm số lượng hiển thị thực tế và kiểm tra định dạng đầu vào (`Regex`) cùng ràng buộc toàn vẹn trước khi xóa.
- **📄 Quản lý Vòng đời Hợp đồng:**
  - Tự động đồng bộ trạng thái phòng khi tải màn hình, ưu tiên sắp xếp **Hợp đồng đang hiệu lực lên đầu**, chỉ hiển thị các phòng thực sự trống (không có hợp đồng hiệu lực) khi lập mới.
  - **Sinh mã hợp đồng tự động không trùng lặp** ngay cả khi từng xóa bản ghi cũ; tự điền giá thuê/tiền cọc theo phòng chọn và tự làm sạch khi bỏ chọn.
  - **Thanh lý & Quyết toán hoàn cọc chính xác:** Tính tổng nợ hóa đơn thực tế (không cộng trùng khoản nợ cũ giữa các kỳ) để đối trừ tiền cọc và giải phóng phòng.

### Ⅱ. Tài Chính, Công Nợ & In Ấn (Billing & Invoicing Engine)

- **⚡ Chốt Chỉ số Điện Nước & Dịch vụ phụ:**
  - Tự động lấy **Chỉ số mới** kỳ trước làm **Chỉ số cũ** kỳ hiện tại (hỗ trợ dải năm đến `2028`), kèm thanh tìm kiếm nhanh theo phòng ngay trong kỳ chốt.
  - **Cảnh báo lỗi tức thì (Real-time Validation):** Khi nhập số âm hoặc $\text{Chỉ số mới} < \text{Chỉ số cũ}$, ô tiêu thụ ngay lập tức đổi nền đỏ kèm nhãn `⚠️ Lỗi số!`; đồng thời cảnh báo mức tiêu thụ bất thường ($> 500\text{ kWh}$ điện hoặc $> 50\text{ m}^3$ nước).
  - Thiết lập linh hoạt đơn giá Điện, Nước và 3 hình thức tính phí dịch vụ (*Wifi, Rác, Gửi xe*): theo phòng, theo đầu người hoặc theo số lượng xe.
- **🧾 Phát hành Hóa đơn, Thu nợ & Xuất PDF:**
  - **Lập hóa đơn hàng loạt:** Quét toàn bộ hợp đồng đang hiệu lực để tổng hợp *Tiền phòng + Tiền điện + Tiền nước + Phí dịch vụ + Nợ cũ kỳ trước*.
  - **Tìm kiếm, Lọc nợ & Bảo vệ thao tác:** Hỗ trợ lọc theo trạng thái nợ, tìm kiếm theo từ khóa, hiển thị bộ đếm hóa đơn thực tế; **tự động khóa nút Thu tiền** và hiện trạng thái *Đã thanh toán đủ* khi hoàn tất, đồng thời chỉ cho phép xóa hóa đơn chưa phát sinh giao dịch đóng tiền.
  - **Quản lý thu tiền & Xuất PDF:** Ghi nhận thu đủ hoặc đóng một phần kèm lịch sử giao dịch (`ThanhToans`); dựng bản in chuẩn chỉnh bằng `FlowDocument` và xuất trực tiếp ra file **PDF**.

### Ⅲ. Kỹ Thuật, Thống Kê & Quản Trị (Maintenance & Analytics)

- **🛠️ Quản lý Sự cố & Bảo trì:**
  - Sắp xếp tự động **ưu tiên các sự cố chưa hoàn thành lên đầu**, bổ sung ô tìm kiếm nhanh, thống kê số sự cố đang xử lý / đã hoàn thành và tổng chi phí sửa chữa.
  - Tự động đồng bộ trạng thái checkbox *Chuyển phòng sang bảo trì* theo trạng thái thực tế của phòng, khóa nút *Hoàn tất* khi sự cố đã xong và tự khôi phục trạng thái phòng khi hoàn tất sửa chữa.
- **📊 Dashboard Đa luồng, Cảnh báo Hành động, Xuất Excel & Sao lưu CSDL:**
  - Tổng hợp bất đồng bộ (`async/await`) các chỉ số: Quy mô phòng, Doanh thu dự kiến, Thực thu, Công nợ tồn đọng, Chi phí bảo trì và Lợi nhuận ròng (có chống tải chồng chéo).
  - **Biểu đồ ProgressBar co giãn linh hoạt (0–100%)** hiển thị tỷ lệ lấp đầy phòng, tỷ lệ thực thu và tỷ lệ công nợ.
  - **Bảng cảnh báo trực tiếp trên Dashboard:** Liệt kê danh sách **Hợp đồng sắp hết hạn** (kèm SĐT khách và số ngày còn lại) và **Sự cố đang chờ xử lý** để chủ trọ hành động ngay.
  - Xuất bảng kê doanh thu ra file **Excel (`.csv` UTF-8 BOM)** hiển thị chuẩn tiếng Việt và sao lưu nóng file **`QuanLyNhaTro.db`** ra máy tính.

---

<a id="cong-thuc-tinh"></a>
## 🧮 4. Công Thức & Quy Tắc Tính Toán

Hệ thống áp dụng 4 công thức chuẩn hóa tự động hoàn toàn trong tầng `ViewModel`:

1. **Tiền phòng tháng đầu tiên (Áp dụng khi khách dọn vào sau ngày 05 của tháng):**
   $$\text{Tiền phòng} = \text{Round}\left(\frac{\text{Giá thuê chốt}}{30} \times (30 - \text{Ngày vào} + 1)\right)$$

2. **Chi phí dịch vụ phụ hàng tháng:**
   $$\text{Tiền dịch vụ} = \sum \text{DV theo phòng} + (\text{DV đầu người} \times \text{Số người}) + (\text{DV gửi xe} \times \text{Số xe})$$

3. **Tổng cộng Hóa đơn phải thu:**
   $$\text{Tổng phải thu} = \text{Tiền phòng} + (\Delta \text{Điện} \times \text{Giá điện}) + (\Delta \text{Nước} \times \text{Giá nước}) + \text{Tiền dịch vụ} + \text{Nợ cũ}$$

4. **Quyết toán công nợ thực & tiền hoàn cọc khi trả phòng (tránh cộng trùng nợ cũ qua nhiều kỳ):**
   $$\text{Tổng nợ thực tế} = \max\left(0,\; \sum \big[(\text{Tổng cộng} - \text{Nợ cũ}) - \text{Số tiền đã đóng}\big]\right)$$
   $$\text{Tiền hoàn cọc} = \text{Tiền đặt cọc} - \text{Tổng nợ thực tế}$$

---

<a id="cau-truc-du-an"></a>
## 🏗️ 5. Kiến Trúc Mã Nguồn & Cấu Trúc Dự Án

### Bảng Công Nghệ Áp Dụng

| Thành phần | Công nghệ / Thư viện triển khai |
| :--- | :--- |
| **Nền tảng phát triển** | **.NET 10.0** (`net10.0-windows` - WPF Desktop) |
| **Kiến trúc & Dependency Injection** | **MVVM** (`CommunityToolkit.Mvvm 8.4.2`), `Microsoft.Extensions.DependencyInjection 10.0.13` |
| **Cơ sở dữ liệu & ORM** | **SQLite** & **Entity Framework Core 10** (`Microsoft.EntityFrameworkCore.Sqlite 10.0.13`, `Code-First`) |
| **Kỹ thuật Giao diện & Đồ họa** | `DataTemplate`, `ControlTemplate`, `DataTrigger`, `ScaleTransform`, `CubicEase`, `BackEase`, `DropShadowEffect`, Dynamic Status Badges & Responsive ProgressBars |
| **Xử lý Bất đồng bộ** | Đa luồng với `async / await`, `Task.Run`, `Dispatcher.Invoke` |
| **Tài liệu & Báo cáo** | `FlowDocumentReader` & `PrintDialog` (Xuất PDF), `UTF8Encoding` CSV (Xuất Excel) |
| **Bảo mật** | Băm mật khẩu một chiều chuẩn **SHA-256** (`PasswordHelper`) |

### Cây Thư Mục Dự Án

```text
QuanLyNhaTro/
├── README.md                             # Tài liệu tổng quan dự án
└── src/
    ├── DoAn.slnx                         # Solution quản lý dự án (.NET 10)
    └── DoAn/                             # Project WPF chính
        ├── Configurations/               # Cấu hình hệ thống mở rộng
        ├── Converters/                   # Bộ chuyển đổi dữ liệu hiển thị XAML (ValueConverters)
        ├── Data/
        │   ├── AppDbContext.cs           # Kết nối EF Core SQLite & Khởi tạo cấu trúc bảng
        │   └── DbSeeder.cs               # Tự động nạp dữ liệu mẫu Nhà Trọ Bình An
        ├── Helpers/
        │   └── PasswordHelper.cs         # Thuật toán mã hóa băm mật khẩu chuẩn SHA-256
        ├── Models/
        │   └── Entities.cs               # Định nghĩa các thực thể CSDL (Phong, HopDong, HoaDon...)
        ├── Repositories/                 # Tầng giao tiếp truy xuất dữ liệu
        ├── Services/
        │   └── AuthService.cs            # Quản lý xác thực và phiên đăng nhập người dùng
        ├── ViewModels/                   # Tầng xử lý logic nghiệp vụ chuẩn MVVM (9 ViewModels)
        │   ├── MainViewModel.cs          # Điều hướng trung tâm, Header ngữ cảnh & chặn nạp trùng tab
        │   ├── DashboardViewModel.cs     # Thống kê đa luồng, cảnh báo HĐ/Sự cố, xuất Excel & backup DB
        │   ├── SoDoPhongViewModel.cs     # Sơ đồ phòng, đồng bộ trạng thái HĐ, màu Badge & trả phòng chuẩn nợ
        │   ├── PhongViewModel.cs         # Quản lý phòng, hiển thị khách đang ở, lọc trạng thái & Badge màu
        │   ├── KhachThueViewModel.cs     # Hồ sơ khách thuê, Badge phòng đang ở, bộ lọc & validate dữ liệu
        │   ├── HopDongViewModel.cs       # Hợp đồng, ưu tiên HĐ hiệu lực, sinh mã chống trùng & hoàn cọc
        │   ├── DienNuocViewModel.cs      # Chốt điện nước kế thừa, cảnh báo lỗi số tức thì & tìm kiếm kỳ
        │   ├── HoaDonViewModel.cs        # Hóa đơn hàng loạt, tìm kiếm, khóa nút đã thu & xuất bản in PDF
        │   └── SuCoViewModel.cs          # Quản lý sự cố, ưu tiên việc chưa xong & đồng bộ trạng thái bảo trì
        ├── Views/                        # Tầng giao diện người dùng XAML & Hiệu ứng chuyển động
        │   ├── LoginWindow.xaml          # Màn hình đăng nhập tối ưu UX Focus & thông báo lỗi
        │   ├── DashboardView.xaml        # Bảng điều khiển tổng quan, ProgressBar co giãn & bảng cảnh báo
        │   ├── SoDoPhongView.xaml        # Lưới thẻ phòng đổi màu tự động, chấm màu & hiệu ứng nổi 3D
        │   ├── PhongView.xaml            # Danh mục phòng kèm cột khách thuê & Badge trạng thái
        │   ├── KhachThueView.xaml        # Danh mục khách thuê kèm bộ lọc & trạng thái phòng đang ở
        │   ├── HopDongView.xaml          # Quản lý vòng đời hợp đồng thuê phòng
        │   ├── DienNuocView.xaml         # Chốt điện nước có highlight lỗi nhập liệu & cấu hình giá dịch vụ
        │   ├── HoaDonView.xaml           # Phát hành hóa đơn, tìm kiếm, lọc công nợ & ghi nhận thanh toán
        │   ├── PreviewHoaDonWindow.xaml  # Cửa sổ xem trước phiếu báo tiền trọ & xuất file PDF
        │   └── SuCoView.xaml             # Tiếp nhận, tìm kiếm & cập nhật tiến độ xử lý sự cố
        ├── App.xaml / App.xaml.cs        # Khai báo DI Container & Global Animation Styles
        └── MainWindow.xaml               # Khung điều hướng chính (Sidebar + Header ngữ cảnh + ContentControl)
```

---

<a id="khoi-chay-nhanh"></a>
## 🚀 6. Hướng Dẫn Khởi Chạy Nhanh & Đăng Nhập

### 1. Cài đặt và Khởi chạy
- **Yêu cầu:** Windows 10/11, **Visual Studio 2022 / 2026** (workload *.NET Desktop Development*), **.NET 10.0 SDK**.
- **Thao tác trên Terminal:**
  ```bash
  git clone [https://github.com/quyphandinh25-glitch/QuanLyNhaTro.git](https://github.com/quyphandinh25-glitch/QuanLyNhaTro.git)
  cd QuanLyNhaTro
  start src/DoAn.slnx
  ```
- Trong Visual Studio, nhấn **`Ctrl + Shift + B`** để biên dịch, sau đó nhấn **`F5`** để chạy ngay lập tức (File CSDL `QuanLyNhaTro.db` sẽ tự động được sinh ra trong thư mục `bin/Debug/...`).

### 2. Thông tin Đăng nhập Mặc định
Hệ thống khởi tạo sẵn tài khoản Quản trị viên với toàn quyền sử dụng:
- **Tài khoản:** `admin`
- **Mật khẩu:** `123456` *(hoặc `admin123`)*

---

<div align="center">
  <i>Dự án được phát triển và hoàn thiện 100% các giai đoạn theo chuẩn kiến trúc MVVM trên nền tảng .NET WPF.</i>
</div>