# LAP-TRINH-MOBILE_HOANG-DINH-DIEP
# Ứng dụng giải phương trình bậc nhất ax + b = 0

Bài tập môn **Lập trình Mobile**. Ứng dụng Android được xây dựng bằng **MIT App Inventor**, cho phép nhập hai hệ số `a`, `b` và hiển thị nghiệm của phương trình bậc nhất `ax + b = 0`.

## Mục lục

1. [Thông tin tác giả](#1-thông-tin-tác-giả)
2. [Hiểu biết về MIT App Inventor](#2-hiểu-biết-về-mit-app-inventor)
3. [Mô tả bài toán](#3-mô-tả-bài-toán)
4. [Thiết kế ứng dụng](#4-thiết-kế-ứng-dụng)
5. [Lập trình khối lệnh (Blocks)](#5-lập-trình-khối-lệnh-blocks)
6. [Build file APK và mã QR](#6-build-file-apk-và-mã-qr)
7. [Cài đặt và chạy ứng dụng](#7-cài-đặt-và-chạy-ứng-dụng)
8. [Kiểm thử và đánh giá kết quả](#8-kiểm-thử-và-đánh-giá-kết-quả)
9. [Cấu trúc thư mục](#9-cấu-trúc-thư-mục)
10. [Mở lại dự án](#10-mở-lại-dự-án)

---

## 1. Thông tin tác giả

| | |
|---|---|
| **Họ và tên** | Hoàng Đình Điệp  |
| **MSSV** | K235480106016 |
| **Lớp** | K59 KTP |
| **Môn học** | Lập trình mobile|

---

## 2. Hiểu biết về MIT App Inventor

### MIT App Inventor là gì?
Là môi trường lập trình ứng dụng Android bằng cách **kéo thả**, chạy trực tiếp trên trình duyệt tại [appinventor.mit.edu](https://appinventor.mit.edu). Ban đầu do Google phát triển, sau đó được MIT tiếp quản và duy trì.

### Hai khu vực làm việc chính
- **Designer:** thiết kế giao diện bằng cách kéo các thành phần (Button, Label, TextBox...) vào màn hình.
- **Blocks:** lập trình logic bằng các khối lệnh ghép vào nhau như xếp LEGO, không cần gõ code.

### Ưu điểm
- Dễ học, phù hợp người mới bắt đầu.
- Không cần cài môi trường lập trình phức tạp.
- Có thể test trực tiếp trên điện thoại hoặc máy ảo.
- Làm ra ứng dụng chạy thật trong thời gian ngắn.

### Nhược điểm
- Chức năng hạn chế hơn so với Android Studio.
- Khó phát triển ứng dụng lớn và phức tạp.
- Giao diện tùy biến không linh hoạt bằng lập trình thuần.


---

## 3. Mô tả bài toán

Giải phương trình bậc nhất một ẩn: **ax + b = 0**

- **Input:** hai số `a` và `b`.
- **Output:** nghiệm của phương trình.

| Điều kiện | Kết luận |
|-----------|----------|
| `a ≠ 0` | Phương trình có nghiệm duy nhất `x = -b / a` |
| `a = 0` và `b ≠ 0` | Vô nghiệm |
| `a = 0` và `b = 0` | Vô số nghiệm |

---

## 4. Thiết kế ứng dụng

Ứng dụng gồm **3 màn hình**.

### 4.1. Màn hình 1: Screen1 (Thông báo bài toán)

| Thành phần | Tên | Nội dung / Thuộc tính |
|------------|-----|-----------------------|
| Label | `lblTieuDe` | "Giải phương trình bậc nhất ax + b = 0" |
| Button | `btnVaoGiai` | "Vào giải toán" |
| Button | `btnTacGia` | "Xem info tác giả" |

<img width="1920" height="1023" alt="image" src="https://github.com/user-attachments/assets/cd5d5873-0c8a-404a-9b04-b53bbc4c24b9" />


### 4.2. Màn hình 2: ManHinhTacGia (Thông tin tác giả)

| Thành phần | Tên | Nội dung / Thuộc tính |
|------------|-----|-----------------------|
| Label | `lblHoTen` | "Họ tên: Hoàng Đình Điệp" |
| Label | `lblMSSV` | "MSSV: K235480106016" |
| Label | `lblLop` | "Lớp: K59 KTP" |
| Label | `lblTruong` | "Trường: ĐH KTCN ái Nguyên" |
| Button | `btnQuayLai` | "Quay lại" |

<img width="1920" height="1025" alt="image" src="https://github.com/user-attachments/assets/473c6666-028a-49d4-9fd1-17544da16d98" />


### 4.3. Màn hình 3: ManHinhGiai (Nhập input, giải, hiển thị output)

| Thành phần | Tên | Nội dung / Thuộc tính |
|------------|-----|-----------------------|
| TextBox | `txtA` | Hint: "Nhập a", bật `NumbersOnly` |
| TextBox | `txtB` | Hint: "Nhập b", bật `NumbersOnly` |
| Button | `btnGiai` | "Giải" |
| Label | `lblKetQua` | Hiển thị kết quả (output) |
| Button | `btnQuayLai` | "Quay lại" |

<img width="1920" height="1028" alt="image" src="https://github.com/user-attachments/assets/c095b3d2-f41e-4576-aea9-f4a108cd1d6c" />


---

## 5. Lập trình khối lệnh (Blocks)

### 5.1. Screen1

```
when btnVaoGiai.Click
do  open another screen  screenName: "ManHinhGiai"

when btnTacGia.Click
do  open another screen  screenName: "ManHinhTacGia"
```

<img width="1920" height="1026" alt="image" src="https://github.com/user-attachments/assets/94b8fc95-d80f-41d4-84a7-96144d747554" />

### 5.2. ManHinhTacGia

```
when btnQuayLai.Click
do  close screen
```

<img width="1920" height="1026" alt="image" src="https://github.com/user-attachments/assets/6fa65d39-786b-479a-802e-1f74547a401f" />

### 5.3. ManHinhGiai

```
when btnGiai.Click
do  if  txtA.Text is empty  or  txtB.Text is empty
    then call Notifier.ShowAlert  notice: "Vui lòng nhập đủ a và b"
    else
        if  txtA.Text = 0
        then
            if  txtB.Text = 0
            then set lblKetQua.Text to "Vô số nghiệm"
            else set lblKetQua.Text to "Vô nghiệm"
        else
            set lblKetQua.Text to  join( "x = ",  (0 - txtB.Text) / txtA.Text )

when btnQuayLai.Click
do  close screen
```

> Lưu ý: cần thêm component **Notifier** (mục User Interface) vào ManHinhGiai để dùng `ShowAlert`.

### Giải thích thuật toán
1. Kiểm tra người dùng đã nhập đủ `a` và `b` chưa.
2. Nếu `a = 0`: xét tiếp `b`. Nếu `b = 0` thì vô số nghiệm, ngược lại vô nghiệm.
3. Nếu `a ≠ 0`: tính nghiệm `x = -b / a` và hiển thị ra `lblKetQua`.

<img width="1920" height="1018" alt="image" src="https://github.com/user-attachments/assets/e008c2d8-8f38-4a22-9a3a-930ae843328e" />


---

## 6. Build file APK và mã QR

1. Trong App Inventor, chọn menu **Build**.
2. Chọn **Android App (.apk)** để tải file cài đặt về máy.
3. Hoặc chọn **Android App (.apk) → QR code** để tạo mã QR.

**File APK** là file cài đặt ứng dụng Android. Có thể copy vào điện thoại hoặc máy ảo để cài, hoặc gửi cho người khác dùng.

**Mã QR** chứa đường dẫn tải file APK. Dùng điện thoại quét để tải và cài nhanh hơn việc copy file. Mã QR chỉ có hiệu lực trong thời gian ngắn.

<img width="1920" height="1023" alt="image" src="https://github.com/user-attachments/assets/a53cfb3e-67e3-49e5-a103-aaeeb849f623" />


---

## 7. Cài đặt và chạy ứng dụng

### 7.1. Chạy thử trên máy ảo (Appetize.io)

Vì không có điện thoại Android thật, ứng dụng được chạy thử trên máy ảo online Appetize.io:

1. Build file APK trong App Inventor: **Build → Android App (.apk)**.
2. Vào [appetize.io](https://appetize.io), đăng nhập và chọn **Upload App**, tải file `GiaiPhuongTrinh.apk` lên.
3. Bấm **Start**, chọn thiết bị **Pixel 7, Android 13** rồi chạy ứng dụng.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/56c7f62b-323b-4e88-9175-d53853d36699" />

---

## 8. Kiểm thử và đánh giá kết quả

### Ảnh chụp ứng dụng khi chạy

| Màn hình chính | Thông tin tác giả | Màn hình giải |
|:--:|:--:|:--:|
|<img width="1920" height="1025" alt="image" src="https://github.com/user-attachments/assets/9d74b4b7-35c8-4926-9967-9d985792b02d" />| <img width="1920" height="1023" alt="image" src="https://github.com/user-attachments/assets/2d7dbd69-e441-4c9a-bb57-43ee2f4e0691" />| <img width="1920" height="1026" alt="image" src="https://github.com/user-attachments/assets/91b38a35-e0b4-4694-a02f-fcef5934428f" />

### Các trường hợp kiểm thử

| STT | a | b | Kết quả mong đợi | Kết quả thực tế |
|-----|---|---|------------------|-----------------|
| 1 | 2 | 4 | x = -2 | <điền sau khi test> |
| 2 | 0 | 5 | Vô nghiệm | <điền sau khi test> |
| 3 | 0 | 0 | Vô số nghiệm | <điền sau khi test> |
| 4 | 3 | 0 | x = 0 | <điền sau khi test> |
| 5 | (trống) | (trống) | Thông báo nhập đủ dữ liệu | <điền sau khi test> |

<img width="1920" height="1026" alt="image" src="https://github.com/user-attachments/assets/5cb4ef03-2f9b-40a3-949a-0184a50b9af2" />
x = -2


<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/d3ced1f9-351a-4d07-b26a-38a32d056641" />
Vô nghiệm  


<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/cd659311-9ebc-4a56-b76d-c4a0bf35d9bb" />
Vô số nghiệm 


<img width="1920" height="1021" alt="image" src="https://github.com/user-attachments/assets/c8a1f327-43a6-445f-b055-0a6a67b4e61b" />
x = 0


### Đánh giá
- **Giao diện:** <nhận xét của bạn, ví dụ: đơn giản, dễ dùng>
- **Độ chính xác:** <các trường hợp test đúng/sai>
- **Hạn chế:** chỉ giải được phương trình bậc nhất, giao diện còn cơ bản.
- **Hướng phát triển:** bổ sung giải phương trình bậc hai, thêm lịch sử các lần giải, làm đẹp giao diện.

---

## 9. Cấu trúc thư mục

```
.
├── README.md
├── GiaiPhuongTrinh.aia      # File dự án App Inventor
└── GiaiPhuongTrinh.apk      # File cài đặt Android
```
## 10. Mở lại dự án

1. Vào [ai2.appinventor.mit.edu](https://ai2.appinventor.mit.edu).
2. Chọn **Projects** → **Import project (.aia) from my computer**.
3. Chọn file `.aia` trong repository này.

---

## Công nghệ sử dụng

- MIT App Inventor
- Android
- Git / GitHub
