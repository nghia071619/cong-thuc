# Tổng hợp Công thức Tính toán (Kiến trúc Máy tính & Hệ điều hành)

Tài liệu tổng hợp các công thức trọng tâm qua 6 chương, được định dạng chuẩn Markdown và LaTeX để dễ dàng lưu trữ trên Git.

---

## Chương 1: Tổng quan Kiến trúc Máy tính

### 1. Giá trị số dạng đa thức
* **Hệ thập phân:**
  $$a_n a_{n-1}\dots a_0, a_{-1}\dots a_{-m} = \sum_{i=-m}^{n} a_i \times 10^i$$
* **Hệ nhị phân:**
  $$(a_n a_{n-1}\dots a_0, a_{-1}\dots a_{-m})_{(2)} = \sum_{i=-m}^{n} a_i \times 2^i$$

### 2. Số lượng giá trị biểu diễn
* **$n$ chữ số thập phân:** biểu diễn được $10^n$ giá trị (từ $0$ đến $10^n - 1$).
* **$n$ bit nhị phân:** biểu diễn được $2^n$ giá trị (từ $0$ đến $2^n - 1$).

### 3. Phạm vi biểu diễn số nguyên với $n$ bit
* **Số không dấu:** từ $0$ đến $2^n - 1$.
* **Số có dấu – dấu và giá trị tuyệt đối (sign-magnitude):** từ $-(2^{n-1} - 1)$ đến $+(2^{n-1} - 1)$.
* **Số có dấu – mã bù 2 (2's complement):** từ $-2^{n-1}$ đến $+(2^{n-1} - 1)$.

### 4. Quy đổi đơn vị & hệ cơ số
* $1\text{ chữ số Hexa} = 1\text{ nibble} = 4\text{ bit}$
* $1\text{ byte} = 8\text{ bit} = 2\text{ nibble} = 2\text{ chữ số Hexa}$ ($00_{16}$ – $\text{FF}_{16}$, biểu diễn $256$ giá trị).
* **Đổi thập phân sang nhị phân:**
  * Phần nguyên: chia dần cho $2$ lấy số dư (đọc từ dưới lên).
  * Phần thập phân: nhân dần với $2$ lấy phần nguyên (đọc từ trên xuống).

---

## Chương 2: Hệ thống nhớ và Bộ nhớ Cache

* **Thời gian truy cập trung bình của hệ thống nhớ có cache:**
  $$T_{\text{access}} = \text{hit cost} + \text{miss cost} = \text{hit cost} + \text{miss rate} \times \text{miss penalty} = t_{\text{cache}} + (1 - H) \times t_{\text{memory}}$$
  *Trong đó:*
  * $H$: hệ số hit (hit rate).
  * $(1 - H)$: tỷ lệ miss (miss rate).
  * $t_{\text{cache}}$: thời gian truy cập cache.
  * $t_{\text{memory}}$: thời gian truy cập bộ nhớ chính.
* **Miss penalty khi đọc:** Bằng tổng thời gian truy cập cache và bộ nhớ chính.

---

## Chương 3: Tổng quan Hệ điều hành

> Chương này trình bày khái niệm, vai trò, cơ chế ngắt/DMA, đa chương trình và cấu trúc nhân; **không có công thức tính toán** trong tài liệu nguồn.

---

## Chương 4: Quản lý tiến trình

* **Dự đoán độ dài chu kỳ CPU tiếp theo (trung bình hàm mũ):**
  $$\tau_{n+1} = \alpha \cdot t_n + (1 - \alpha)\tau_n$$
  *Trong đó:* $t_n$ là độ dài chu kỳ CPU thực tế thứ $n$, $\tau_n$ là giá trị dự đoán trước đó.
* **Thời gian chờ trung bình:**
  $$\text{Thời gian chờ TB} = \frac{\sum \text{Thời gian chờ của từng tiến trình}}{\text{Số tiến trình}}$$
* **Chỉ số đũa trong bài toán Triết gia ăn cơm ($5$ triết gia):**
  * Triết gia $i$ dùng đũa trái `i` và đũa phải `(i + 1) % 5`.

---

## Chương 5: Quản lý bộ nhớ

### 1. Ánh xạ dùng thanh ghi cơ sở và giới hạn (phân chương / phân đoạn)
* **Điều kiện hợp lệ:** $\text{địa chỉ logic} < \text{giới hạn}$ (nếu $\ge$ sẽ bẫy lỗi truy cập bộ nhớ).
* **Địa chỉ vật lý:**
  $$\text{địa chỉ vật lý} = \text{cơ sở} + \text{địa chỉ logic}$$
  *(Với phân đoạn là $\text{cơ sở}_s + o$).*

### 2. Phân trang (Paging)
* Địa chỉ logic $(m + n)$ bit gồm số trang $p$ ($m$ bit cao) và độ dịch $o$ ($n$ bit thấp), với kích thước trang $s = 2^n$ và không gian logic $= 2^{m+n}$.
* **Tách $p, o$ ở hệ thập phân:**
  * $p = \text{địa chỉ logic} \operatorname{div} s$
  * $o = \text{địa chỉ logic} \operatorname{mod} s$
- **Địa chỉ vật lý:** địa chỉ vật lý = cơ sở + địa chỉ logic *(với phân đoạn là* $\text{cơ sở}_s + o$*).*

- **Tách $p, o$ ở hệ thập phân:**
  - $p = \text{địa chỉ logic} \text{ div } s$
  - $o = \text{địa chỉ logic} \text{ mod } s$

- **Địa chỉ vật lý (khi trang $p$ ánh xạ sang khung $f$):** địa chỉ vật lý $= f \times s + o$ *(hoặc ghép bit* $f$ *với* $o$*).*
* **Kích thước bảng trang (hệ $32\text{ bit}$, trang $4\text{ KB}$, mỗi ô $4\text{ B}$):**
  * $2^{20}\text{ ô} \times 4\text{ B} = 4\text{ MB}$ mỗi tiến trình.
  * Mỗi bảng 1 mức gồm $1024\text{ ô} \times 4\text{ B} = 4\text{ KB}$.

### 3. Thời gian truy cập hiệu dụng (EAT)
* **Có TLB:**
  $$\text{EAT} = h(t_{\text{TLB}} + t_m) + (1 - h)(t_{\text{TLB}} + 2t_m)$$
  *Trong đó:* $h$ là tỷ lệ trúng TLB, $t_{\text{TLB}}$ là thời gian tra TLB, $t_m$ là thời gian truy cập bộ nhớ.
* **Khi có lỗi trang:**
  $$\text{EAT} = (1 - p) \times t_m + p \times t_{\text{lỗi trang}}$$
  *Ví dụ:* $\text{EAT} = (1 - p) \times 200\text{ ns} + p \times 8\text{ ms} = 200 + 7\,999\,800 \times p\text{ (ns)}$ (với $p$ là xác suất lỗi trang).

---

## Chương 6: Hệ thống file

### 1. Tổ chức lưu trữ & Cấp phát
* **Khối logic (Cluster):** $1\text{ cluster} = 2^n\text{ sector}$ liền nhau.
* **Cấp phát liên tiếp:** Khối thứ $i$ của file nằm tại khối $s + i$ trên đĩa ($s$ là khối bắt đầu).

### 2. Tính vị trí các vùng và sector trên đĩa FAT
* **Số sector bảng FAT:**
  $$\text{Số sector bảng FAT} = \text{số FAT} \times \text{số sector mỗi FAT}$$
* **Số sector thư mục gốc (FAT12/16):**
  $$\text{Số sector thư mục gốc} = \frac{\text{số khoản mục gốc} \times 32}{\text{byte mỗi sector}}$$
* **Sector đầu vùng dữ liệu (ứng với cluster $2$):**
  $$s_{\text{vùng\_dữ\_liệu}} = \text{số sector dự phòng} + \text{số sector bảng FAT} + \text{số sector thư mục gốc}$$
* **Sector bắt đầu của cluster $c$ ($c \ge 2$):**
  $$s = s_{\text{vùng\_dữ\_liệu}} + (c - 2) \times \text{số sector mỗi cluster}$$

### 3. Mã hóa ngày giờ trong khoản mục FAT ($16\text{ bit}$)
* **Ngày:** lưu $(\text{năm} - 1980)$ ($7\text{ bit}$), tháng ($4\text{ bit}$), ngày ($5\text{ bit}$).
* **Giờ:** lưu giờ ($5\text{ bit}$), phút ($6\text{ bit}$), $(\text{giây} / 2)$ ($5\text{ bit}$).

### 4. Truy cập đĩa cứng (HDD) & Điều độ đĩa
* **Thời gian truy cập:**
  $$\text{Thời gian truy cập} = \text{định vị (seek)} + \text{trễ quay} + \text{truyền dữ liệu}$$
* **Trễ quay trung bình:** bằng $\frac{1}{2}$ chu kỳ quay.
  *Ví dụ:* $7200\text{ vòng/phút} \Rightarrow 1\text{ vòng} = \frac{60}{7200}\text{ s} = 8{,}33\text{ ms} \Rightarrow \text{trễ quay TB} = 4{,}17\text{ ms}$.
* **Tổng quãng đường đầu từ di chuyển (FCFS, SSTF, SCAN, C-SCAN, C-LOOK):** cộng tổng số cylinder đầu từ đi qua giữa các bước yêu cầu (và chạm mép đĩa với SCAN/C-SCAN).
