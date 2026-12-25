# Repo rules

## Rules

- Hướng phụ thuộc `Desktop → Application → Domain`; không đổi kiến trúc mà không ghi `decisions/`.
- Ảnh gốc không bao giờ bị sửa; nhãn lưu theo pixel trên ảnh master.
- Namespace giữ `NTech.DataStudio.*`.
- View chỉ dùng token và style trong `Themes/`; mỗi màn hình có đủ trạng thái loading, empty, error.
- Đổi UI thì phải chạy app để kiểm.

## Special handling

- Chỉ xuất file định dạng YOLO; không nhúng code Ultralytics (AGPL-3.0).
- Không sửa gì trong robo-station.

## Exceptions

N/A: chưa có ngoại lệ.
