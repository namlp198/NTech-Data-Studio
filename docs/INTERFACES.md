# Interfaces

## External interfaces

| Đối tác | Chiều | Mục đích |
| --- | --- | --- |
| Thư mục ảnh của người dùng | vào | import (ảnh gốc không bị sửa) |
| Bộ dataset xuất | ra | train bằng NTech-Trainer hoặc công cụ khác |

## Protocols

N/A: chạy offline, không giao tiếp mạng.

## Ports and addresses

N/A: không mở cổng.

## Data formats

Project: thư mục và SQLite; profile model: YAML trong `profiles/`; xuất YOLO26 (detect, segment, OBB, classify), COCO, zip. Mô hình dữ liệu: [architecture/DATA_MODEL.md](architecture/DATA_MODEL.md), định dạng: thư mục [formats/](formats).
