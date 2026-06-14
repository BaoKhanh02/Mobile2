# Java Tutorial Offline App

## Giới thiệu

Java Tutorial Offline App là một ứng dụng Android được xây dựng bằng Java trong Android Studio. Ứng dụng hoạt động như một cuốn cẩm nang học Java offline, đọc dữ liệu từ file JSON lưu trong thư mục `assets` và hiển thị nội dung thông qua `RecyclerView`.

## Chức năng chính

* Đọc dữ liệu JSON từ thư mục `assets`.
* Hiển thị danh sách bài học Java bằng `RecyclerView`.
* Hoạt động hoàn toàn offline, không cần kết nối Internet.
* Giao diện đơn giản, dễ sử dụng.

## Cấu trúc dữ liệu

### File JSON

Đường dẫn:

```
app/src/main/assets/java_tutorial.json
```

Ví dụ dữ liệu:

```json
[
  {
    "title": "1. Biến và Kiểu dữ liệu",
    "content": "Biến là vùng nhớ dùng để lưu trữ dữ liệu. Trong Java có các kiểu dữ liệu cơ bản như int, double, boolean, char..."
  },
  {
    "title": "2. Cấu trúc điều kiện",
    "content": "Sử dụng câu lệnh if-else hoặc switch-case để điều hướng luồng chương trình dựa trên điều kiện logic."
  },
  {
    "title": "3. Vòng lặp (Loops)",
    "content": "Vòng lặp for, while, và do-while giúp lặp lại một khối lệnh nhiều lần một cách tự động."
  }
]
```
<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/beb71284-d719-454f-8a1b-d82d0993c70a" />

## Cấu trúc dự án

```
app
│
├── assets
│   └── java_tutorial.json
│
├── java
│   ├── MainActivity.java
│   ├── Lesson.java
│   └── LessonAdapter.java
│
└── res
    └── layout
        ├── activity_main.xml
        └── item_lesson.xml
```

<img width="562" height="688" alt="image" src="https://github.com/user-attachments/assets/667324f0-76c6-4c53-85a8-3478debe9d57" />

## Thành phần chính

### Lesson.java

Model class đại diện cho một bài học.

Thuộc tính:

* `title`: Tiêu đề bài học.
* `content`: Nội dung bài học.

<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/a637c31d-1481-4f3f-9525-c0fb73b0dec9" />

### LessonAdapter.java

Adapter dùng để liên kết dữ liệu với `RecyclerView`.

Chức năng:

* Tạo ViewHolder.
* Hiển thị tiêu đề và nội dung bài học.
* Quản lý danh sách dữ liệu.

<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/91950c1b-e80d-48ec-b658-bbc13a264688" />

### MainActivity.java

Màn hình chính của ứng dụng.

Chức năng:

* Khởi tạo `RecyclerView`.
* Đọc dữ liệu JSON từ thư mục `assets`.
* Chuyển đổi dữ liệu JSON thành danh sách đối tượng `Lesson`.
* Hiển thị dữ liệu thông qua `LessonAdapter`.

<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/f93e6be1-af40-4c26-a00f-1741e39ac6d8" />

## Giao diện

### item_lesson.xml

Hiển thị thông tin của một bài học:

* Tiêu đề bài học.
* Nội dung mô tả.
* Khoảng cách và định dạng văn bản dễ đọc.

<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/fcb73605-7f60-4eab-b3a6-38466d44c593" />

## Công nghệ sử dụng

* Java
* Android Studio
* RecyclerView
* JSON Parsing
* Android Assets Folder

## Cách chạy ứng dụng

### Bước 1: Clone hoặc tải source code

```bash
git clone <repository-url>
```

### Bước 2: Mở bằng Android Studio

* Chọn **Open Project**.
* Mở thư mục dự án.

### Bước 3: Đồng bộ Gradle

Android Studio sẽ tự động tải các thư viện cần thiết.

### Bước 4: Chạy ứng dụng

* Kết nối thiết bị Android hoặc mở Android Emulator.
* Nhấn nút **Run**.

## Kết quả mong đợi

Ứng dụng sẽ hiển thị danh sách các bài học Java:

1. Biến và Kiểu dữ liệu
2. Cấu trúc điều kiện
3. Vòng lặp (Loops)

Mỗi bài học sẽ hiển thị tiêu đề và nội dung tương ứng được đọc từ file JSON.

<img width="365" height="813" alt="image" src="https://github.com/user-attachments/assets/6d267add-ef98-4c5e-9d37-f87432f205a6" />

## Ưu điểm

* Không cần cơ sở dữ liệu.
* Không cần Internet.
* Dễ dàng cập nhật nội dung bằng cách chỉnh sửa file JSON.
* Mã nguồn đơn giản, phù hợp cho người mới học Android.

## Hướng phát triển

* Thêm chức năng tìm kiếm bài học.
* Thêm danh mục bài học.
* Hỗ trợ nhiều ngôn ngữ.
* Đánh dấu bài học yêu thích.
* Hiển thị chi tiết bài học trên màn hình riêng.
