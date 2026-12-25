# Architecture

## Context

App WPF cho một người dùng, chạy offline. Dữ liệu xuất ra được [NTech-Trainer](https://github.com/namlp198/NTech-Trainer) dùng để train; hai repo chỉ trao đổi qua file. Chi tiết: [architecture/ARCHITECTURE.md](architecture/ARCHITECTURE.md).

## Modules

| Module | Trách nhiệm | Phụ thuộc |
| --- | --- | --- |
| Domain | hình học, nhãn, version; không thư viện ngoài | không |
| Application | use case, abstraction | Domain |
| Imaging | đọc ảnh, biến đổi, tăng cường | Application |
| Storage | SQLite, thư mục project, YAML profile | Application |
| Exporters | YOLO26, COCO | Application |
| Desktop | WPF, ViewModel, composition root | tất cả |

## Folder structure

`src/`, `tests/`, `profiles/`, `scripts/`, `installer/`, `docs/`, `decisions/`, `tasks/`, `handoff/`.

## Internal communication

Gọi trực tiếp trong một tiến trình; Imaging, Storage, Exporters hiện thực abstraction của Application và được nối ở `Bootstrap/AppComposition.cs`.
