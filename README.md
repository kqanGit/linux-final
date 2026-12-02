# Đồ án cuối kỳ — Hệ điều hành Linux & Ứng dụng

Hệ thống hợp nhất trên 2 VM Ubuntu 22.04: Nginx (reverse proxy, 2 virtual host, HTTPS tự ký) → ứng dụng Node.js/Express chạy bằng systemd → PostgreSQL (chỉ localhost), cùng bộ công cụ Bash `opsbox` (deploy, backup/restore, health-check, xoay log, cảnh báo email). VM2 nhận bản sao lưu qua rsync.

## Tài liệu
- Đề bài: [Do_An_Thuc_Hanh_Linux.md](Do_An_Thuc_Hanh_Linux.md)
- Kế hoạch, phân công, kiến thức nền: [KE_HOACH_DO_AN.md](KE_HOACH_DO_AN.md)
- Hướng dẫn thi công từng bước: [HUONG_DAN_TUNG_BUOC.md](HUONG_DAN_TUNG_BUOC.md)

## Sơ đồ VM
| | VM1 `web01` | VM2 `backup01` |
|---|---|---|
| Host-Only IP | 192.168.56.10 | 192.168.56.20 |
| Vai trò | Nginx, app, PostgreSQL, opsbox | Nhận bản sao lưu |
| Cổng mở | 2222, 80, 443 | 2222 (chỉ từ 192.168.56.0/24) |

## Phân công
| MSSV | Họ tên | Vai trò |
|---|---|---|
| 23120321 | Lâm Nhật Phong | Hạ tầng & mạng, trưởng nhóm, báo cáo |
| 23120322 | Lê Thanh Phong | Reverse proxy & bảo mật web |
| 23120253 | Nguyễn Mạnh Hiền | Ứng dụng & systemd, deploy |
| 23120337 | Bùi Minh Quân | CSDL & sao lưu |
| 22120309 | Hồ Quang Sang | Bộ công cụ tự động hóa & cảnh báo |

## Cách tái tạo hệ thống
_(Điền dần theo các bước B → L trong HUONG_DAN_TUNG_BUOC.md.)_
