# booking-hotel# Net3_Group_11

## Môn học

Kiểm chứng phần mềm
## Đề tài

## Thành viên

- Ngô Phúc Gia Huy (Trưởng nhóm)
- Đoàn Trọng Nghĩa
- Trần Phương Thiên Bảo
- Nguyễn Minh Huy

# Phân công nhiệm vụ

| Thành viên                         | Nhiệm vụ                                                                     |
| ---------------------------------- | ---------------------------------------------------------------------------- |
| **Ngô Phúc Gia Huy **              |          |
| **Đoàn Trọng Nghĩa**                     |                   |
| **Trần Phương Thiên Bảo**                |                     |
| **Nguyễn Minh Huy**               |           |
## Công nghệ sử dụng

- Git & GitHub
- Visual Studio Code

## Cấu trúc dự án

```text
Net3_Group_11
│
├── client/
│   ├── client.py
│   ├── file_sender.py
│   ├── utils.py
│   └── client/
│       └── core/
│           ├── file_item.py
│           ├── file_manager.py
│           ├── test_file_manager.py
│           └── upload_queue.py
│
├── UploadEngine/
│   ├── main.py
│   └── upload/
│       ├── progress.py
│       ├── upload_worker.py
│       └── uploader.py
│
├── project/
│   ├── main.py
│   └── ui/
│       ├── drop_area.py
│       ├── file_table.py
│       └── main_window.py
│
├── server/
│   ├── server.py
│   ├── file_receiver.py
│   └── utils.py
│
├── docs/
│   └── protocol.md
│
├── test_files/
├── uploads/
├── README.md
├── requirements.txt
└── .gitignore
```

## Tiến độ dự án

- [x] Khởi tạo Repository
- [x] Xây dựng cấu trúc dự án
- [x] Phát triển File Manager & Upload Queue
- [x] Phát triển Server & File Receiver
- [x] Phát triển File Sender
- [x] Phát triển GUI & Drag/Drop cơ bản
- [x] Phát triển Upload Engine cơ bản
- [x] Tích hợp hoàn bộ hệ thống
- [x] Kiểm thử từng module
- [x] Kiểm thử toàn hệ thống
- [x] Xử lý lỗi tích hợp
- [ ] Hoàn thiện báo cáo

---

## Trạng thái kiểm thử

| Module                      | Trạng thái         | Ghi chú                                      |
|-----------------------------|--------------------|----------------------------------------------|
| File Manager & Upload Queue | PASS               | Queue, FIFO, giới hạn upload                 |
| Server & File Receiver      | PASS               | Health Check, upload, file trùng             |
| GUI & Drag/Drop             | PASS               | GUI, Drag/Drop, Upload                       |
| Upload Engine               | PASS               | Upload file và nhiều file                    |
| Integration toàn hệ thống   | PASS               | Còn Overall Progress và Speed                |

---

## Tài liệu

| Tài liệu            | Mô tả                                  |
| ------------------- | -------------------------------------- |
| `docs/test_plan.md` | Kế hoạch và kết quả kiểm thử           |
| `docs/protocol.md`  | Đặc tả giao tiếp giữa Client và Server |
| `requirements.txt`  | Danh sách thư viện của dự án           |
| `README.md`         | Tổng quan và tiến độ dự án             |

---
4
