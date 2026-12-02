# KẾ HOẠCH THỰC HIỆN ĐỒ ÁN LINUX — NHÓM 5 NGƯỜI

> Tài liệu này đi kèm đề bài `Do_An_Thuc_Hanh_Linux.md`. Đọc theo thứ tự: **Mục 0 → 1 → 2 → 3**, sau đó mỗi bạn nhảy tới phần hướng dẫn của mình ở **Mục 4**.
>
> 🛠️ **Hướng dẫn thi công chi tiết từng bước (đặc tả, file, cách kiểm tra):** xem `HUONG_DAN_TUNG_BUOC.md`.
>
> ⚠️ **Hạn nộp:** đề bài không ghi ngày cụ thể. Kế hoạch này **giả định demo/nộp vào Chủ nhật 20/12/2026**. Nếu hạn thật khác, chỉ cần dời toàn bộ mốc ngày ở Mục 3 theo cùng khoảng cách.

---

## Mục lục
0. [Tóm tắt 1 phút](#0-tóm-tắt-1-phút)
1. [Quyết định kỹ thuật chung (chốt luôn, không bàn lại)](#1-quyết-định-kỹ-thuật-chung)
2. [Phân công 5 thành viên](#2-phân-công-5-thành-viên)
3. [Lịch trình & deadline](#3-lịch-trình--deadline)
4. [Chuẩn bị (công cụ, môi trường, tài khoản)](#4-chuẩn-bị)
5. [Kiến thức Linux cơ bản — giải thích dễ hiểu](#5-kiến-thức-linux-cơ-bản)
6. [Hướng dẫn từng bước theo từng phần](#6-hướng-dẫn-từng-bước)
7. [Báo cáo, README & file nộp](#7-báo-cáo-readme--file-nộp)
8. [Kịch bản demo 15 phút](#8-kịch-bản-demo-15-phút)
9. [Ôn vấn đáp](#9-ôn-vấn-đáp)
10. [Bảng kiểm cuối cùng](#10-bảng-kiểm-cuối-cùng)

---

## 0. Tóm tắt 1 phút

Đồ án là **một hệ thống duy nhất** chạy trên **2 máy ảo Ubuntu**:

```
Trình duyệt/curl ──HTTPS──> Nginx (VM1) ──> App Node.js (systemd) ──> PostgreSQL (chỉ localhost)
                                │
                        Bộ công cụ Bash (menu): deploy · backup · restore · health-check · xoay log · cảnh báo email
                                │ rsync qua SSH
                                ▼
                         VM2 — nhận bản sao lưu
```

Điểm số: **30% chạy được khi demo**, 20% bảo mật, 20% sao lưu/khôi phục, 15% tự động hóa, 15% báo cáo + vấn đáp. → **Ưu tiên số 1 là demo chạy mượt**, nên ta làm xong hệ thống sớm và tập demo nhiều lần.

Hai "bẫy" mất điểm lớn nhất:
- **Backup không restore được khi demo = 0 điểm phần Sao lưu.**
- **Không giải thích được phần mình làm = trừ điểm cá nhân**, dù hệ thống chạy tốt. → Mỗi người phải *hiểu*, không chỉ copy lệnh.

---

## 1. Quyết định kỹ thuật chung

Chốt sẵn để cả nhóm dùng chung, tránh mỗi người một kiểu:

| Hạng mục | Lựa chọn | Lý do |
|---|---|---|
| Trình ảo hóa | **Oracle VirtualBox 7.x** | Miễn phí, chạy Windows/Linux/Mac Intel. (Mac chip M1/M2/M3: dùng **VMware Fusion** + Ubuntu 22.04 **ARM64**.) |
| Hệ điều hành | **Ubuntu 22.04 LTS Server** (không GUI) | Tài liệu nhiều nhất, có UFW đơn giản |
| Web server | **Nginx** | Cấu hình reverse proxy ngắn gọn |
| Ứng dụng | **Node.js 22 LTS + Express** (thư viện `pg` nối PostgreSQL) — app "Ghi chú" (notes) | Nhỏ, dễ hiểu, đủ 1 endpoint đọc + 1 endpoint ghi; đề cho phép Node.js/Express |
| CSDL | **PostgreSQL 14** (bản mặc định của Ubuntu 22.04) | `pg_dump`/`pg_restore` mạnh, phân quyền rõ |
| Tường lửa | **UFW** | |
| Lịch chạy | **systemd timer** (backup 02:00 hằng ngày, health-check mỗi 5 phút) | Có log trong journald, dễ demo |
| Cảnh báo | **msmtp** gửi qua **Gmail** (App Password) | Đề yêu cầu `mail`/`msmtp` |
| Quản lý mã | **GitHub repo private** của nhóm | Lưu script + file cấu hình, nộp bài dễ |

### Sơ đồ mạng & tên máy

| | VM1 — máy dịch vụ | VM2 — máy sao lưu |
|---|---|---|
| Hostname | `web01` | `backup01` |
| RAM / CPU / Disk | 2 GB / 2 CPU / 20 GB + **1 ổ phụ 5 GB** | 1 GB / 1 CPU / 15 GB + **1 ổ phụ 10 GB** |
| Card mạng 1 | NAT (ra Internet để cài gói, gửi mail) | NAT |
| Card mạng 2 | Host-Only `192.168.56.10` | Host-Only `192.168.56.20` |
| User quản trị | `sysadmin` (có sudo) | `sysadmin` (có sudo) + `bkrecv` (nhận rsync) |
| Cổng SSH | **2222** | **2222** |
| Ổ phụ mount tại | `/srv/backup` (bản sao lưu cục bộ) | `/srv/backup` (bản sao lưu nhận từ VM1) |

Tên miền nội bộ (thêm vào file `hosts` của máy thật, xem Mục 6.2):
- `app.lab.local` → site ứng dụng
- `status.lab.local` → trang trạng thái tĩnh (virtual host thứ 2)

### Cấu trúc repo GitHub

```
linux-final/
├── README.md                      # hướng đồ án, sơ đồ VM, phân công, cách tái tạo
├── app/                           # mã ứng dụng Node.js/Express
│   ├── server.js
│   ├── package.json + package-lock.json
│   └── schema.sql
├── configs/                       # file cấu hình THẬT, đặt theo đúng đường dẫn trên máy
│   ├── vm1/etc/ssh/sshd_config.d/00-hardening.conf
│   ├── vm1/etc/nginx/sites-available/{app.conf,status.conf}
│   ├── vm1/etc/fail2ban/jail.local
│   ├── vm1/etc/audit/rules.d/identity.rules
│   ├── vm1/etc/postgresql/14/main/{postgresql.conf,pg_hba.conf}
│   ├── vm1/etc/systemd/system/{notes-app.service,opsbox-*.service,opsbox-*.timer}
│   ├── vm1/etc/notes-app/notes-app.env.example   # KHÔNG commit mật khẩu thật
│   ├── vm1/ufw-rules.txt                         # output `sudo ufw status verbose`
│   └── vm2/...
├── opsbox/                        # bộ công cụ Bash
│   ├── menu.sh                    # điểm vào
│   ├── lib/common.sh              # hàm dùng chung: log, die, trap, send_alert
│   ├── bin/{deploy.sh,backup.sh,restore.sh,healthcheck.sh,logrotate.sh}
│   └── opsbox.conf.example
├── docs/
│   ├── report/                    # báo cáo (nguồn + PDF)
│   ├── screenshots/               # ảnh bằng chứng, đặt tên theo mục: 2.2-fail2ban-ban.png
│   ├── lynis-before.txt, lynis-after.txt
│   └── shellcheck.txt
└── .gitignore                     # chặn *.env, msmtprc, *.key, node_modules/
```

> 🔐 **Không bao giờ commit mật khẩu** (mật khẩu DB, Gmail App Password, khóa riêng TLS/SSH). Commit bản `.example` với giá trị giả.

---

## 2. Phân công 5 thành viên

Theo 5 vai gợi ý trong đề (Mục 1.2). Mỗi người **chủ trì** một phần và **phản biện chéo** một phần khác (để ai cũng hiểu tổng thể khi bị hỏi bất kỳ).

| # | Thành viên | MSSV | Vai trò chính | Việc cụ thể | Phản biện chéo |
|---|---|---|---|---|---|
| 1 | **Lâm Nhật Phong** | 23120321 | **Hạ tầng & mạng** + **Trưởng nhóm / tổng hợp báo cáo** | Tạo 2 VM, mạng Host-Only, hostname, user sudo, ổ phụ + `/etc/fstab`, gia cố SSH (khóa, cổng 2222, `AllowUsers`, ProxyJump nếu có), `auditd`, **Lynis** (trước/sau + sửa ≥3 mục), xuất OVA chia sẻ cho nhóm, `README.md`, ghép báo cáo PDF, đóng gói `.tar.gz` | Phần 4 (backup) |
| 2 | **Lê Thanh Phong** | 23120322 | **Reverse proxy & bảo mật web** | UFW (chặn vào mặc định, mở đúng cổng, giải thích từng cổng), Nginx reverse proxy + header, **2 virtual host**, **TLS tự ký** + chuyển 80→443 + lập luận "vì sao không dùng Let's Encrypt", **fail2ban** cho SSH (+ jail web nếu kịp) | Phần 3 (app) |
| 3 | **Nguyễn Mạnh Hiền** | 23120253 | **Ứng dụng & systemd** | App Node.js/Express (GET + POST, `/health`), unit `notes-app.service` (`Restart=on-failure`, `EnvironmentFile`, journald), user hệ thống riêng, quyền file bí mật, script **`deploy.sh`** (test → reload → xác nhận → rollback) | Phần 5 (tự động hóa) |
| 4 | **Bùi Minh Quân** | 23120337 | **CSDL & sao lưu** | PostgreSQL chỉ nghe `127.0.0.1`, DB + role đặc quyền tối thiểu, script **`backup.sh`** (dump + web, nén, timestamp, retention, kiểm tra đĩa, rsync sang VM2), **`restore.sh`** (kiểm checksum, khôi phục, chứng minh toàn vẹn), systemd timer backup, user `bkrecv` trên VM2 | Phần 2 (web/bảo mật) |
| 5 | **Hồ Quang Sang** | 22120309 | **Bộ công cụ tự động hóa & cảnh báo** | `lib/common.sh` (log, trap, alert) — **làm trước để mọi người dùng**, `menu.sh`, **`healthcheck.sh`** (CPU/RAM/disk/cổng/dịch vụ + cảnh báo), **`logrotate.sh`** (giữ N bản), cấu hình **msmtp**, timer health-check, chạy **shellcheck** toàn bộ, file mẫu script chuẩn | Phần 1 (hạ tầng) |

**Việc của tất cả mọi người:**
- Tự cài **1 VM Ubuntu riêng trên máy mình** để học và thử phần của mình trước khi đưa lên hệ thống chung.
- Viết **phần báo cáo của mình** (1.5–2 trang) + **chụp ảnh bằng chứng** có chú thích.
- Tập **đoạn demo của mình** và trả lời được câu hỏi về phần mình + phần phản biện chéo.

**Ước lượng khối lượng (cân bằng):** mỗi người khoảng 15–20 giờ. Phong (23120321) phần kỹ thuật nhẹ hơn ở cuối nên kiêm tổng hợp báo cáo; Sang làm thư viện chung nên phải xong sớm nhất; Quân có phần nặng điểm nhất (20%) nên được hỗ trợ bởi Sang (dùng chung `common.sh`) và Phong (VM2 + ổ phụ).

> Ghi chú: trong danh sách nhóm có ngày "Nov 14, 2026" bên cạnh tên Lâm Nhật Phong; kế hoạch này không dùng ngày đó (có thể là ngày đăng ký nhóm).

---

## 3. Lịch trình & deadline

Giả định hạn nộp + demo: **Chủ nhật 20/12/2026**. Họp nhóm ngắn (15 phút, online) vào **tối Chủ nhật hằng tuần** để báo tiến độ.

| Giai đoạn | Thời gian | Mục tiêu | Deadline cụ thể |
|---|---|---|---|
| **G0 — Chuẩn bị** | 26/11 → 29/11 | Ai cũng có VM Ubuntu chạy được, SSH vào được từ máy thật, đã đọc Mục 5 | **CN 29/11**: Phong tạo repo GitHub + mời cả nhóm; mọi người push 1 ảnh "đã SSH được vào VM" vào `docs/screenshots/setup/` |
| **G1 — Làm phần riêng** | 30/11 → 06/12 | Mỗi người xong phần của mình trên VM cá nhân | **T3 01/12**: Sang push `common.sh` + mẫu script. Phong push file OVA/hướng dẫn VM chuẩn. **T5 03/12**: Hiền có app chạy được với PostgreSQL. **CN 06/12**: mọi người push file cấu hình + script phần mình |
| **G2 — Ghép hệ thống** | 07/12 → 13/12 | Dựng hệ thống chung trên **máy của Phong** (2 VM), mọi người đưa phần mình lên | **T3 08/12**: VM1+VM2 chung sẵn sàng, SSH/UFW xong. **T5 10/12**: Nginx+TLS+app+DB chạy đầu-cuối. **CN 13/12**: backup/restore, health-check, menu chạy trên hệ thống chung; shellcheck sạch |
| **G3 — Bằng chứng & báo cáo** | 14/12 → 17/12 | Chụp ảnh, chạy Lynis lần cuối, viết báo cáo | **T3 15/12**: mỗi người nộp phần báo cáo cho Phong. **T5 17/12**: bản PDF hoàn chỉnh v1; **tổng duyệt demo lần 1** |
| **G4 — Đóng băng & tập** | 18/12 → 20/12 | Không thêm tính năng, chỉ sửa lỗi; tập demo + vấn đáp | **T6 18/12**: tổng duyệt demo lần 2 (bấm giờ ≤15 phút), **snapshot VM**. **T7 19/12**: đóng gói `.tar.gz`, kiểm tra lại. **CN 20/12**: nộp + demo |

**Quy tắc:** trễ deadline nội bộ thì báo trong nhóm **trước** ít nhất 1 ngày để người khác hỗ trợ.

---

## 4. Chuẩn bị

### 4.1 Phần mềm trên máy thật (mọi người)
- [ ] **VirtualBox 7.x** (+ Extension Pack nếu muốn) — https://www.virtualbox.org
- [ ] **File ISO Ubuntu 22.04 LTS Server** — https://releases.ubuntu.com/22.04/ (file `ubuntu-22.04.x-live-server-amd64.iso`)
- [ ] **Terminal có SSH**: Windows 10/11 đã có sẵn `ssh` trong PowerShell/Windows Terminal; Mac/Linux có sẵn.
- [ ] **Git** + tài khoản **GitHub**.
- [ ] **VS Code** + extension *Remote - SSH* (sửa file trên VM thoải mái) và *ShellCheck*.
- [ ] Máy thật nên có **≥ 8 GB RAM**, trống **≥ 40 GB** ổ cứng (máy của Phong chạy hệ thống chung).

### 4.2 Tài khoản cần có
- [ ] GitHub (mỗi người) — được mời vào repo private của nhóm.
- [ ] **1 tài khoản Gmail dùng chung để gửi cảnh báo** (Sang tạo): bật xác minh 2 bước → tạo **App Password** (Google Account → Security → App passwords). Mật khẩu này chỉ lưu trong `/etc/msmtprc` trên VM, **không** đưa lên GitHub.

### 4.3 Gói cài trên VM (sẽ cài dần ở Mục 6)
```bash
sudo apt update && sudo apt -y upgrade
# VM1
sudo apt install -y nginx postgresql ufw fail2ban auditd lynis \
                    rsync msmtp msmtp-mta shellcheck curl git
# VM2
sudo apt install -y ufw fail2ban rsync
```
Node.js **không** cài bằng `apt install nodejs` (bản của Ubuntu 22.04 quá cũ) — xem Mục 6.3 Bước 2.

---

## 5. Kiến thức Linux cơ bản

Đọc phần này trước khi làm. Mỗi mục: *nó là gì* → *lệnh hay dùng*.

### 5.1 Cấu trúc thư mục
| Thư mục | Chứa gì |
|---|---|
| `/etc` | File **cấu hình** (nginx, ssh, postgresql...) — phần lớn đồ án là sửa file ở đây |
| `/var/log` | **Log** của hệ thống và dịch vụ |
| `/var/www` | Nội dung web tĩnh |
| `/opt` | Phần mềm tự cài (app của ta đặt ở `/opt/notes-app`) |
| `/srv` | Dữ liệu dịch vụ (ta để bản sao lưu ở `/srv/backup`) |
| `/home/<user>` | Thư mục riêng của người dùng |

### 5.2 Người dùng, `sudo`, quyền file
- `root` là siêu quản trị, làm gì cũng được → nguy hiểm. Ta dùng user thường có quyền **`sudo`** (mượn quyền root cho từng lệnh, có ghi log).
- Mỗi file có **chủ sở hữu (user)**, **nhóm (group)** và quyền **r(đọc)=4, w(ghi)=2, x(chạy)=1** cho 3 đối tượng: chủ – nhóm – người khác.
  - `640` = chủ đọc+ghi, nhóm chỉ đọc, người khác không gì cả → dùng cho file chứa mật khẩu.
  - `755` = chủ toàn quyền, người khác đọc+chạy → dùng cho script, thư mục.
```bash
ls -l file              # xem quyền
sudo chown root:notesapp file   # đổi chủ:nhóm
sudo chmod 640 file     # đổi quyền
id                      # xem mình thuộc nhóm nào
```

### 5.3 Cài gói (apt)
```bash
sudo apt update             # cập nhật danh sách gói
sudo apt install <gói>      # cài
apt list --installed | grep nginx
```

### 5.4 Dịch vụ & systemd
**systemd** là "người quản lý" mọi dịch vụ chạy nền. Mỗi dịch vụ mô tả bằng một file **unit** (`.service`). **Timer** (`.timer`) là lịch hẹn giờ chạy một service (thay cho cron).
```bash
systemctl status nginx          # đang chạy không? (active/inactive), có tự bật khi boot không? (enabled)
sudo systemctl start|stop|restart|reload nginx
sudo systemctl enable --now nginx   # bật khi boot + chạy ngay
sudo systemctl daemon-reload    # sau khi sửa/tạo file unit
journalctl -u nginx -n 50 -f    # xem log của dịch vụ (journald), -f = theo dõi trực tiếp
systemctl list-timers           # xem các timer
```
- `restart` = tắt rồi bật (gián đoạn ngắn). `reload` = đọc lại cấu hình không tắt (Nginx hỗ trợ).

### 5.5 Mạng, cổng, `ss`
- **Cổng (port)** là "cửa" của một dịch vụ: SSH 22 (ta đổi thành 2222), HTTP 80, HTTPS 443, PostgreSQL 5432, app 8000.
- Dịch vụ **nghe (listen)** trên một địa chỉ: `127.0.0.1` = chỉ máy đó gọi được; `0.0.0.0` = mọi nơi gọi được.
```bash
ip a                     # xem IP
ss -tlnp                 # các cổng TCP đang nghe + tiến trình nào (cần sudo để thấy tên)
curl -v http://127.0.0.1:8000/health
```

### 5.6 Tường lửa (UFW)
Bộ lọc gói tin. Chính sách đúng: **chặn hết chiều vào, chỉ mở cái cần**. Mỗi cổng mở là một "cửa" cho kẻ tấn công nên phải giải thích được lý do.
```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 2222/tcp
sudo ufw enable
sudo ufw status verbose numbered
```

### 5.7 SSH & khóa
- SSH = đăng nhập từ xa có mã hóa. **Xác thực bằng khóa**: máy bạn giữ **khóa riêng** (bí mật), server giữ **khóa công khai** trong `~/.ssh/authorized_keys`. An toàn hơn mật khẩu vì không đoán được.
- Cấu hình server ở `/etc/ssh/sshd_config` (và thư mục `sshd_config.d/`).
- **ProxyJump**: đi "nhảy" qua một máy trung gian (bastion) để vào máy trong.

### 5.8 Web server & reverse proxy
- **Nginx** nhận request từ trình duyệt. **Reverse proxy** = Nginx chuyển tiếp request vào app chạy ở `127.0.0.1:8000` rồi trả kết quả lại. App không bao giờ lộ ra ngoài.
- **Virtual host** (`server { ... }` trong Nginx) = nhiều website trên cùng 1 IP, phân biệt bằng **header `Host`** (tên miền) mà trình duyệt gửi.
- **Header chuyển tiếp** (`X-Forwarded-For`, `X-Real-IP`, `X-Forwarded-Proto`) giúp app biết IP thật của người dùng và họ dùng HTTP hay HTTPS.

### 5.9 TLS/HTTPS
- HTTPS = HTTP + mã hóa TLS, cần **chứng chỉ** (cert) + **khóa riêng** (key).
- Chứng chỉ **tự ký** = tự mình ký, trình duyệt sẽ cảnh báo "không tin cậy" — bình thường trong lab.
- **Vì sao không dùng Let's Encrypt?** (phải viết vào báo cáo để có điểm): Let's Encrypt chỉ cấp cho **tên miền công khai**, và nó kiểm tra bằng cách **truy cập server của bạn từ Internet** (ACME challenge, cổng 80/443). VM của ta ở mạng Host-Only, tên `*.lab.local` không công khai, không ai ngoài Internet tới được → xác thực chắc chắn thất bại.

### 5.10 PostgreSQL cơ bản
```bash
sudo -u postgres psql            # vào psql bằng tài khoản quản trị DB
\l   \du   \c notesdb   \dt   \q  # liệt kê DB, role, chuyển DB, liệt kê bảng, thoát
```
- **Role** = tài khoản DB. Nguyên tắc **đặc quyền tối thiểu**: app chỉ được SELECT/INSERT/UPDATE/DELETE trên bảng của nó, không được tạo/xóa DB.
- `pg_dump` = xuất DB ra file; `pg_restore` = nạp lại.

### 5.11 Bash scripting — những thứ bắt buộc
```bash
#!/usr/bin/env bash          # shebang: chạy bằng bash
set -Eeuo pipefail           # "chế độ nghiêm ngặt"
```
| Cờ | Ý nghĩa | Tại sao cần |
|---|---|---|
| `-e` | Lệnh nào lỗi (exit code ≠ 0) → script dừng ngay | Không chạy tiếp khi dump DB đã hỏng |
| `-u` | Dùng biến chưa đặt → báo lỗi | `rm -rf "$DIR/"` với DIR rỗng sẽ không thành `rm -rf /` |
| `-o pipefail` | Trong `a \| b`, nếu `a` lỗi thì cả chuỗi lỗi | `pg_dump \| gzip` không âm thầm tạo file rỗng |
| `-E` | Cho `trap ERR` có hiệu lực cả trong hàm | Bắt lỗi trong function |

- **`trap`**: "khi xảy ra sự kiện X thì chạy lệnh Y". `trap 'on_err $LINENO' ERR` = khi có lỗi, ghi log dòng bị lỗi. `trap cleanup EXIT` = luôn dọn file tạm khi thoát.
- **`getopts`**: đọc tham số dạng `-k 7 -n`.
- **`shellcheck script.sh`**: "kiểm tra chính tả" cho Bash, bắt lỗi như quên dấu `"..."` quanh biến.
- **Exit code**: `0` = thành công, khác 0 = lỗi. Xem bằng `echo $?`.

### 5.12 Lập lịch: cron vs systemd timer
- cron: `crontab -e` → dòng `0 2 * * * /path/backup.sh` (2h sáng mỗi ngày).
- systemd timer: `OnCalendar=*-*-* 02:00:00` — log nằm trong `journalctl`, `Persistent=true` chạy bù nếu máy tắt đúng giờ đó. **Ta dùng timer.**

### 5.13 Nén, sao lưu, đồng bộ
```bash
tar -czf ten.tar.gz thu_muc/        # nén (c=create z=gzip f=file)
tar -tzf ten.tar.gz                 # xem bên trong
tar -xzf ten.tar.gz -C /dich        # giải nén
sha256sum file > SHA256SUMS ; sha256sum -c SHA256SUMS   # kiểm toàn vẹn
rsync -az nguon/ user@host:/dich/   # đồng bộ qua SSH, chỉ gửi phần thay đổi
```
- **Quy tắc 3-2-1**: 3 bản dữ liệu, trên 2 loại lưu trữ, 1 bản ở nơi khác. Ta có: dữ liệu gốc + bản ở `/srv/backup` (ổ phụ VM1) + bản ở VM2.

### 5.14 Ổ đĩa & `/etc/fstab`
- `lsblk` xem ổ đĩa; `mkfs.ext4` định dạng; `mount` gắn vào thư mục.
- `/etc/fstab` = danh sách ổ tự gắn khi khởi động. Dùng **UUID** (lấy bằng `blkid`) thay vì `/dev/sdb1` vì tên có thể đổi.

### 5.15 Công cụ bảo mật
- **fail2ban**: đọc log, thấy 1 IP đăng nhập sai nhiều lần → thêm luật tường lửa chặn IP đó một thời gian.
- **auditd**: "camera giám sát" của kernel — ghi lại ai đọc/sửa file nhạy cảm (`/etc/shadow` chứa hash mật khẩu).
- **Lynis**: công cụ chấm điểm bảo mật, cho "Hardening index" và danh sách gợi ý sửa.

### 5.16 Node.js & npm cơ bản
- **Node.js** chạy JavaScript phía server. **Express** là thư viện làm web/API gọn nhẹ; **`pg`** là thư viện kết nối PostgreSQL.
- **npm** quản lý thư viện: `package.json` liệt kê thư viện cần; `package-lock.json` khóa đúng phiên bản; thư mục `node_modules/` chứa thư viện đã tải (**không commit lên Git**, thêm vào `.gitignore`).
```bash
npm install            # cài theo package.json, tạo/cập nhật package-lock.json
npm ci --omit=dev      # cài CHÍNH XÁC theo package-lock.json, bỏ thư viện dev -> dùng khi triển khai
node server.js         # chạy thử bằng tay (Ctrl+C để dừng)
```
- Node chạy **một tiến trình**; nếu tiến trình chết thì app sập → vì vậy cần **systemd `Restart=on-failure`** để tự bật lại.
- `process.env.DATABASE_URL` = đọc biến môi trường do systemd nạp từ `EnvironmentFile`.

---

## 6. Hướng dẫn từng bước

> Quy ước: `VM1$` = chạy trên VM1, `VM2$` = trên VM2, `HOST$` = trên máy thật. Mọi lệnh chạy bằng user `sysadmin` (dùng `sudo` khi cần), **không đăng nhập root**.
> Sau mỗi bước quan trọng: **chụp ảnh màn hình** và **copy file cấu hình** vào repo `configs/`.

### 6.1 — Hạ tầng & mạng · *Lâm Nhật Phong*

**Bước 1. Tạo mạng Host-Only trong VirtualBox**
File → Tools → Network Manager → tab *Host-only Networks* → Create. Đảm bảo IP là `192.168.56.1/24`, **tắt DHCP** (ta đặt IP tĩnh).

**Bước 2. Tạo VM1 & VM2** theo bảng ở Mục 1. Adapter 1 = NAT, Adapter 2 = Host-only Adapter. Thêm 1 ổ ảo phụ (Settings → Storage → Add hard disk).
Khi cài Ubuntu Server: chọn tick **Install OpenSSH server**, tạo user `sysadmin`, đặt tên máy `web01` / `backup01`.

**Bước 3. IP tĩnh cho card Host-Only** (tên card thường là `enp0s8`, kiểm tra bằng `ip a`)
```yaml
# VM1$ sudo nano /etc/netplan/60-hostonly.yaml   (VM2 dùng 192.168.56.20)
network:
  version: 2
  ethernets:
    enp0s8:
      dhcp4: no
      addresses: [192.168.56.10/24]
```
```bash
sudo chmod 600 /etc/netplan/60-hostonly.yaml
sudo netplan apply && ip a show enp0s8
sudo hostnamectl set-hostname web01      # nếu chưa đặt lúc cài
ping -c 3 192.168.56.20                  # VM1 ping được VM2
```

**Bước 4. Khóa SSH từ máy thật**
```bash
HOST$ ssh-keygen -t ed25519 -C "nhom-linux"
HOST$ ssh-copy-id sysadmin@192.168.56.10        # Windows không có ssh-copy-id: copy nội dung
                                                # ~/.ssh/id_ed25519.pub vào ~/.ssh/authorized_keys trên VM
HOST$ ssh sysadmin@192.168.56.10                # vào được không cần mật khẩu = OK
```
Mỗi thành viên thêm khóa công khai của mình vào `authorized_keys` của `sysadmin` trên hệ thống chung.

**Bước 5. Gia cố SSH** — Ubuntu 22.04 đọc các file trong `sshd_config.d/` theo thứ tự tên, **giá trị xuất hiện trước thắng**, nên đặt tên `00-...` để thắng file `50-cloud-init.conf` có sẵn.
```bash
# VM1$ sudo nano /etc/ssh/sshd_config.d/00-hardening.conf
Port 2222
PermitRootLogin no
PubkeyAuthentication yes
PasswordAuthentication yes     # để demo fail2ban; báo cáo phải nêu đánh đổi (xem dưới)
AllowUsers sysadmin            # VM2: AllowUsers sysadmin bkrecv
MaxAuthTries 3
LoginGraceTime 30
X11Forwarding no
```
```bash
sudo ufw allow 2222/tcp          # MỞ CỔNG MỚI TRƯỚC khi restart, kẻo tự khóa mình ngoài!
sudo sshd -t                     # kiểm tra cú pháp, không in gì = OK
sudo systemctl restart ssh
HOST$ ssh -p 2222 sysadmin@192.168.56.10     # mở cửa sổ MỚI để thử, giữ cửa sổ cũ phòng hờ
sudo sshd -T | grep -Ei 'port|permitroot|password|allowusers'   # xem cấu hình thực tế
```
*Đánh đổi để ghi báo cáo:* để `PasswordAuthentication yes` giúp demo dò mật khẩu → fail2ban ban, nhưng là rủi ro brute-force; môi trường thật nên đặt `no` (chỉ dùng khóa). Đổi cổng 2222 chỉ giảm "rác" từ bot quét tự động, **không** phải lớp bảo vệ chính.

Tiện cho cả nhóm, tạo `~/.ssh/config` trên máy thật:
```
Host web01
  HostName 192.168.56.10
  User sysadmin
  Port 2222
Host backup01
  HostName 192.168.56.20
  User sysadmin
  Port 2222
  # (tùy chọn) đi qua web01 làm bastion:
  # ProxyJump web01
```

**Bước 6. Ổ phụ + `/etc/fstab`** (làm trên cả 2 VM)
```bash
lsblk                                   # thấy ổ mới, ví dụ sdb
sudo parted /dev/sdb --script mklabel gpt mkpart primary ext4 0% 100%
sudo mkfs.ext4 /dev/sdb1
sudo mkdir -p /srv/backup
sudo blkid /dev/sdb1                    # copy UUID
echo 'UUID=<uuid-vừa-copy> /srv/backup ext4 defaults,nofail 0 2' | sudo tee -a /etc/fstab
sudo mount -a && findmnt /srv/backup    # có kết quả = OK
sudo reboot                             # sau reboot chạy lại findmnt để chứng minh
```

**Bước 7. auditd theo dõi `/etc/passwd` và `/etc/shadow`**
```bash
# sudo nano /etc/audit/rules.d/identity.rules
-w /etc/passwd -p wa  -k identity_passwd
-w /etc/shadow -p rwa -k identity_shadow
```
(`/etc/passwd` bị đọc liên tục mỗi lần đăng nhập/chạy `ls -l` nên chỉ theo dõi **ghi/đổi thuộc tính** (`wa`) để log không bị ngập; `/etc/shadow` theo dõi cả **đọc** (`r`) vì bình thường gần như không ai đọc nó.)
```bash
sudo augenrules --load
sudo auditctl -l                                    # thấy 2 luật
sudo cat /etc/shadow > /dev/null                    # tạo sự kiện thử
sudo ausearch -k identity_shadow -i | tail -20      # ai, lúc nào, lệnh gì
sudo aureport -f -i | tail                          # báo cáo theo file
```

**Bước 8. Lynis** (chạy *sau khi* các phần khác đã gần xong, khoảng 14/12)
```bash
sudo lynis audit system | tee ~/lynis-before.txt
grep -E 'Hardening index' ~/lynis-before.txt
sudo grep -E '^suggestion' /var/log/lynis-report.dat | head -30
```
Chọn ≥3 gợi ý dễ sửa, ví dụ:
- `BANN-7126/7130`: thêm cảnh báo pháp lý vào `/etc/issue` và `/etc/issue.net`.
- `SSH-7408`: thêm `AllowTcpForwarding no`, `ClientAliveCountMax 2`, `MaxSessions 2` (nhớ để ProxyJump hoạt động thì máy bastion phải cho forwarding — ghi chú lại).
- `PKGS-7370`/`ACCT-9622`/`ACCT-9626`: cài `debsums`, `acct`, `sysstat`.
- `KRNL-6000`: đặt các tham số `sysctl` khuyến nghị trong `/etc/sysctl.d/99-hardening.conf` rồi `sudo sysctl --system`.

Chạy lại → `lynis-after.txt`, ghi **điểm trước/sau** + 3 mục đã sửa (mã test, sửa gì, vì sao) vào báo cáo.

**Bước 9. Chia sẻ & snapshot**: sau khi VM1/VM2 chung đã có SSH + UFW (08/12), **snapshot** "base-ready". Trước demo snapshot "demo-ready".

---

### 6.2 — Reverse proxy, TLS, tường lửa, fail2ban · *Lê Thanh Phong*

**Bước 1. UFW**
```bash
# VM1
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 2222/tcp comment 'SSH quản trị'
sudo ufw allow 80/tcp   comment 'HTTP - chỉ để chuyển hướng sang HTTPS'
sudo ufw allow 443/tcp  comment 'HTTPS - web/app'
sudo ufw enable
sudo ufw status verbose numbered | tee ~/ufw-vm1.txt

# VM2: chỉ cho SSH từ mạng Host-Only (VM1 rsync + quản trị từ máy thật)
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow from 192.168.56.0/24 to any port 2222 proto tcp comment 'SSH/rsync nội bộ'
sudo ufw enable
```
**Không** mở 5432 (DB) và 8000 (app) — chúng chỉ nghe localhost. Bảng giải thích từng cổng đưa vào báo cáo.

**Bước 2. Trang trạng thái tĩnh (vhost 2)**
```bash
sudo mkdir -p /var/www/status
echo '<h1>web01 status page</h1><p>Nhóm Linux - HCMUS</p>' | sudo tee /var/www/status/index.html
```

**Bước 3. Chứng chỉ tự ký** (một chứng chỉ dùng cho cả 2 tên nhờ SAN)
```bash
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /etc/ssl/private/lab-selfsigned.key \
  -out /etc/ssl/certs/lab-selfsigned.crt \
  -subj "/C=VN/ST=HCMC/O=HCMUS-Lab/CN=app.lab.local" \
  -addext "subjectAltName=DNS:app.lab.local,DNS:status.lab.local"
sudo chmod 600 /etc/ssl/private/lab-selfsigned.key
openssl x509 -in /etc/ssl/certs/lab-selfsigned.crt -noout -subject -ext subjectAltName -dates
```

**Bước 4. Cấu hình Nginx**
```nginx
# /etc/nginx/sites-available/app.conf
server {                                   # HTTP -> HTTPS cho cả 2 tên
    listen 80;
    server_name app.lab.local status.lab.local;
    return 301 https://$host$request_uri;
}
server {
    listen 443 ssl;
    server_name app.lab.local;
    ssl_certificate     /etc/ssl/certs/lab-selfsigned.crt;
    ssl_certificate_key /etc/ssl/private/lab-selfsigned.key;
    ssl_protocols TLSv1.2 TLSv1.3;
    access_log /var/log/nginx/app.access.log;

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```
```nginx
# /etc/nginx/sites-available/status.conf
server {
    listen 443 ssl;
    server_name status.lab.local;
    ssl_certificate     /etc/ssl/certs/lab-selfsigned.crt;
    ssl_certificate_key /etc/ssl/private/lab-selfsigned.key;
    root /var/www/status;
    index index.html;
}
```
```bash
sudo rm /etc/nginx/sites-enabled/default
sudo ln -s /etc/nginx/sites-available/app.conf    /etc/nginx/sites-enabled/
sudo ln -s /etc/nginx/sites-available/status.conf /etc/nginx/sites-enabled/
sudo nginx -t && sudo systemctl reload nginx
```

**Bước 5. Kiểm tra (đúng như demo yêu cầu)**
```bash
# Từ VM2 hoặc máy thật:
curl -I  http://192.168.56.10/ -H "Host: app.lab.local"           # thấy 301 -> https
curl -k --resolve app.lab.local:443:192.168.56.10    https://app.lab.local/health
curl -k --resolve status.lab.local:443:192.168.56.10 https://status.lab.local/
```
Để mở bằng trình duyệt, thêm vào file hosts của máy thật (Windows: `C:\Windows\System32\drivers\etc\hosts`, mở Notepad bằng quyền Admin; Mac/Linux: `/etc/hosts`):
```
192.168.56.10  app.lab.local status.lab.local
```
(Trước khi app của Hiền chạy, `app.lab.local` sẽ báo **502 Bad Gateway** — bình thường.)

**Bước 6. fail2ban cho SSH**
```ini
# /etc/fail2ban/jail.local
[DEFAULT]
bantime  = 10m
findtime = 10m
maxretry = 3
ignoreip = 127.0.0.1/8 ::1

[sshd]
enabled = true
port    = 2222
backend = systemd
```
```bash
sudo systemctl enable --now fail2ban && sudo systemctl restart fail2ban
sudo fail2ban-client status sshd
# Mô phỏng tấn công TỪ VM2 (đừng từ máy thật, kẻo tự khóa mình):
VM2$ for i in 1 2 3 4; do ssh -p 2222 -o PubkeyAuthentication=no hacker@192.168.56.10; done   # gõ mật khẩu sai
VM1$ sudo fail2ban-client status sshd          # thấy 192.168.56.20 trong "Banned IP list"
VM1$ sudo fail2ban-client set sshd unbanip 192.168.56.20   # gỡ ban sau demo (cần để rsync chạy!)
```
*(Tùy chọn, điểm cộng)* jail `nginx-http-auth` nếu thêm Basic Auth cho trang status, hoặc jail tự viết cho endpoint đăng nhập của app.

---

### 6.3 — Ứng dụng & systemd & deploy · *Nguyễn Mạnh Hiền*

**Bước 1. User hệ thống + thư mục**
```bash
sudo useradd --system --no-create-home --shell /usr/sbin/nologin notesapp
sudo mkdir -p /opt/notes-app /etc/notes-app
```

**Bước 2. Cài Node.js LTS** — bản `nodejs` trong kho Ubuntu 22.04 là v12 (quá cũ), nên cài **Node.js 22 LTS** từ NodeSource:
```bash
curl -fsSL https://deb.nodesource.com/setup_22.x -o /tmp/nodesource_setup.sh
less /tmp/nodesource_setup.sh            # đọc qua trước khi chạy script tải từ mạng
sudo bash /tmp/nodesource_setup.sh
sudo apt install -y nodejs
node -v && npm -v                        # v22.x
```

**Bước 3. Mã ứng dụng** (`app/server.js` + `app/package.json` trong repo → chép vào `/opt/notes-app/`)
```json
{
  "name": "notes-app",
  "version": "1.0.0",
  "private": true,
  "main": "server.js",
  "scripts": { "start": "node server.js" },
  "dependencies": {
    "express": "^4.21.0",
    "pg": "^8.13.0"
  }
}
```
```javascript
// server.js — app Ghi chú: Express + PostgreSQL
'use strict';
const express = require('express');
const { Pool } = require('pg');

// Đọc từ EnvironmentFile, KHÔNG hard-code
const pool = new Pool({ connectionString: process.env.DATABASE_URL });
const HOST = process.env.HOST || '127.0.0.1';   // chỉ nghe localhost, Nginx proxy vào
const PORT = Number(process.env.PORT || 8000);

const app = express();
app.set('trust proxy', 'loopback');   // tin header X-Forwarded-* từ Nginx (127.0.0.1)
app.use(express.json());

app.get('/health', async (req, res) => {
  try {
    await pool.query('SELECT 1');
    res.json({ status: 'ok' });
  } catch (err) {
    console.error('health check failed:', err.message);   // stderr -> journald
    res.status(503).json({ status: 'db_error' });
  }
});

// endpoint ĐỌC
app.get('/api/notes', async (req, res, next) => {
  try {
    const { rows } = await pool.query(
      'SELECT id, content, created_at FROM notes ORDER BY id');
    res.json(rows);
  } catch (err) { next(err); }
});

// endpoint GHI
app.post('/api/notes', async (req, res, next) => {
  const content = String((req.body && req.body.content) || '').trim();
  if (!content) return res.status(400).json({ error: 'content is required' });
  try {
    const { rows } = await pool.query(
      'INSERT INTO notes (content) VALUES ($1) RETURNING id', [content]);   // $1 = chống SQL injection
    console.log(`note created id=${rows[0].id} from ${req.ip}`);           // stdout -> journald
    res.status(201).json({ id: rows[0].id });
  } catch (err) { next(err); }
});

// Xử lý lỗi chung
app.use((err, req, res, next) => {
  console.error(err);
  res.status(500).json({ error: 'internal error' });
});

app.listen(PORT, HOST, () => console.log(`notes-app listening on ${HOST}:${PORT}`));
```
```bash
cd /opt/notes-app
sudo npm install                       # lần đầu: tạo package-lock.json -> commit file này lên repo
# các lần sau / khi deploy: sudo npm ci --omit=dev   (cài đúng phiên bản trong package-lock.json)
sudo chown -R root:notesapp /opt/notes-app && sudo chmod -R o-rwx /opt/notes-app
```
App chạy bằng user `notesapp` nhưng thư mục thuộc `root` → app **đọc** được code nhưng **không sửa** được chính nó (nếu bị chiếm quyền cũng không ghi đè mã nguồn).

**Bước 4. File bí mật (EnvironmentFile)** — mật khẩu do Quân tạo ở 6.4
```bash
# /etc/notes-app/notes-app.env
DATABASE_URL=postgresql://notes_user:<MAT_KHAU>@127.0.0.1:5432/notesdb
HOST=127.0.0.1
PORT=8000
NODE_ENV=production
```
```bash
sudo chown root:notesapp /etc/notes-app/notes-app.env
sudo chmod 640 /etc/notes-app/notes-app.env
ls -l /etc/notes-app/notes-app.env     # -rw-r----- root notesapp  -> chụp ảnh cho báo cáo
```

**Bước 5. Unit systemd** `/etc/systemd/system/notes-app.service`
```ini
[Unit]
Description=Notes app (Node.js/Express)
After=network.target postgresql.service
Wants=postgresql.service

[Service]
User=notesapp
Group=notesapp
WorkingDirectory=/opt/notes-app
EnvironmentFile=/etc/notes-app/notes-app.env
ExecStart=/usr/bin/node /opt/notes-app/server.js
Restart=on-failure
RestartSec=3
StandardOutput=journal
StandardError=journal
NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=full

[Install]
WantedBy=multi-user.target
```
```bash
sudo systemctl daemon-reload
sudo systemctl enable --now notes-app
systemctl status notes-app                 # active (running) + enabled
curl -s http://127.0.0.1:8000/health
curl -sk --resolve app.lab.local:443:127.0.0.1 -X POST https://app.lab.local/api/notes \
     -H 'Content-Type: application/json' -d '{"content":"xin chao"}'
curl -sk --resolve app.lab.local:443:127.0.0.1 https://app.lab.local/api/notes
```
**Demo tự khởi động lại:**
```bash
sudo kill -9 "$(systemctl show -p MainPID --value notes-app)"
sleep 4; systemctl status notes-app        # PID mới, vẫn active
journalctl -u notes-app -n 20 --no-pager   # thấy "Main process exited... status=9/KILL" và "Scheduled restart"
```

**Bước 6. `deploy.sh`** (trong `opsbox/bin/`) — 2 chế độ: `-t nginx` (cấu hình web) và `-t app` (mã app). Logic bắt buộc: **chụp bản hiện tại → chép bản mới, đặt quyền → test → reload/restart → xác nhận → nếu lỗi thì rollback**. Khung tham khảo cho phần Nginx:
```bash
#!/usr/bin/env bash
# deploy.sh (rút gọn) — triển khai cấu hình Nginx an toàn: test -> reload -> xác nhận -> rollback
set -Eeuo pipefail
SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
# shellcheck source=../lib/common.sh
source "$SCRIPT_DIR/../lib/common.sh"
trap 'on_err $LINENO' ERR

SRC_DIR="${1:?Cần thư mục cấu hình mới, ví dụ ./configs/vm1/etc/nginx/sites-available}"
DEST=/etc/nginx/sites-available
SNAP="/var/backups/opsbox/nginx_$(date +%Y%m%d_%H%M%S)"

require_root
rollback() {
  log WARN "Rollback về $SNAP"
  rsync -a --delete "$SNAP"/ "$DEST"/
  nginx -t && systemctl reload nginx
  send_alert "Deploy thất bại, đã rollback" "Xem $OPSBOX_LOG"
}

mkdir -p "$SNAP"
rsync -a "$DEST"/ "$SNAP"/                                  # 1) chụp trạng thái tốt hiện tại
install -o root -g root -m 644 "$SRC_DIR"/*.conf "$DEST"/   # 2) chép file mới, đúng quyền

if ! nginx -t; then                                         # 3) test cú pháp
  log ERROR "nginx -t thất bại"; rollback; exit 1
fi
systemctl reload nginx                                      # 4) reload
if ! curl -fsk --resolve app.lab.local:443:127.0.0.1 https://app.lab.local/health >/dev/null; then
  log ERROR "Xác nhận sau reload thất bại"; rollback; exit 1   # 5) xác nhận
fi
log INFO "Deploy thành công"
```
Bản hoàn chỉnh cần thêm: `getopts` (`-t nginx|app`, `-s nguồn`), `--help`, và chế độ `app` (chép code vào `/opt/notes-app/releases/<timestamp>`, chạy `npm ci --omit=dev` trong thư mục đó, đổi symlink `current`, `systemctl restart notes-app`, gọi `/health`, lỗi thì trỏ symlink về bản cũ). *(Nếu dùng symlink thì sửa `WorkingDirectory` thành `/opt/notes-app/current` và `ExecStart=/usr/bin/node /opt/notes-app/current/server.js`.)*

**Demo lỗi cố ý:** tạo bản `app.conf` thiếu dấu `;` → chạy deploy → `nginx -t` báo lỗi → tự rollback → site vẫn chạy.

---

### 6.4 — PostgreSQL, sao lưu & khôi phục · *Bùi Minh Quân*

**Bước 1. Chỉ nghe localhost**
```bash
# /etc/postgresql/14/main/postgresql.conf
listen_addresses = '127.0.0.1'
```
`/etc/postgresql/14/main/pg_hba.conf` giữ dòng `local` + `host ... 127.0.0.1/32 scram-sha-256`, **không** thêm dòng cho mạng ngoài.
```bash
sudo systemctl restart postgresql
sudo ss -tlnp | grep 5432        # PHẢI thấy 127.0.0.1:5432, không có 0.0.0.0 -> chụp ảnh
```

**Bước 2. DB + role đặc quyền tối thiểu** (`app/schema.sql`)
```sql
CREATE ROLE notes_user LOGIN PASSWORD 'doi_mat_khau_manh';
CREATE DATABASE notesdb OWNER postgres;
\c notesdb
REVOKE ALL ON SCHEMA public FROM PUBLIC;
GRANT CONNECT ON DATABASE notesdb TO notes_user;
GRANT USAGE ON SCHEMA public TO notes_user;
CREATE TABLE notes (
  id         SERIAL PRIMARY KEY,
  content    TEXT NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
GRANT SELECT, INSERT, UPDATE, DELETE ON notes TO notes_user;
GRANT USAGE, SELECT ON SEQUENCE notes_id_seq TO notes_user;
```
```bash
sudo -u postgres psql -f schema.sql
# Chứng minh đặc quyền tối thiểu: notes_user KHÔNG tạo được bảng
psql "postgresql://notes_user:...@127.0.0.1/notesdb" -c "CREATE TABLE x(id int);"   # -> permission denied
```

**Bước 3. Chuẩn bị VM2 nhận bản sao lưu**
> Lưu ý: Ubuntu có sẵn user hệ thống tên `backup`. Để tránh nhầm, dùng tên **`bkrecv`** (nhớ sửa `AllowUsers sysadmin bkrecv` trên VM2).
```bash
VM2$ sudo adduser --disabled-password --gecos "" bkrecv
VM2$ sudo mkdir -p /srv/backup/web01 && sudo chown bkrecv:bkrecv /srv/backup/web01
VM1$ sudo ssh-keygen -t ed25519 -N "" -f /root/.ssh/backup_key        # khóa riêng cho root của VM1 (backup chạy bằng root)
# chép /root/.ssh/backup_key.pub của VM1 vào /home/bkrecv/.ssh/authorized_keys của VM2 (quyền 700/.ssh, 600/file)
VM1$ sudo ssh -p 2222 -i /root/.ssh/backup_key bkrecv@192.168.56.20 'echo OK'
```

**Bước 4. File cấu hình chung** `/etc/opsbox/opsbox.conf` (Sang tạo khung, Quân điền phần backup)
```bash
# Bash syntax — được source bởi các script
DB_NAME="notesdb"
WEB_PATHS=(/var/www/status /opt/notes-app)
BACKUP_DIR="/srv/backup"
BACKUP_KEEP_DAYS=7
BACKUP_MIN_FREE_MB=500
REMOTE_HOST="192.168.56.20"
REMOTE_USER="bkrecv"
REMOTE_DIR="/srv/backup/web01"
REMOTE_SSH_PORT=2222
REMOTE_SSH_KEY="/root/.ssh/backup_key"
ALERT_TO="email-nhan-canh-bao@gmail.com"
# Health-check
CPU_LOAD_MAX=2.0
MEM_USED_MAX_PCT=90
DISK_USED_MAX_PCT=85
SERVICES=(nginx notes-app postgresql)
PORTS=(2222 80 443 8000 5432)
```

**Bước 5. `backup.sh`** — khung tham khảo đầy đủ:
```bash
#!/usr/bin/env bash
# backup.sh — sao lưu CSDL + nội dung web, nén, gắn timestamp, retention, rsync sang VM2
set -Eeuo pipefail

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
# shellcheck source=../lib/common.sh
source "$SCRIPT_DIR/../lib/common.sh"

TMP_DIR=""
cleanup() { if [[ -n "$TMP_DIR" ]]; then rm -rf "$TMP_DIR"; fi; }
trap 'on_err $LINENO' ERR
trap cleanup EXIT

usage() {
  cat <<USAGE
Cách dùng: $(basename "$0") [-k NGÀY] [-n] [-h|--help]
  -k NGÀY   Giữ bản sao lưu trong NGÀY ngày (mặc định theo opsbox.conf)
  -n        Không rsync sang VM2 (chỉ sao lưu cục bộ)
  -h        Hiện trợ giúp
USAGE
}

[[ "${1:-}" == "--help" ]] && { usage; exit 0; }

load_conf
KEEP_DAYS="${BACKUP_KEEP_DAYS:-7}"
DO_RSYNC=1
while getopts ":k:nh" opt; do
  case "$opt" in
    k) KEEP_DAYS="$OPTARG" ;;
    n) DO_RSYNC=0 ;;
    h) usage; exit 0 ;;
    :) die "Tùy chọn -$OPTARG cần giá trị" ;;
    *) usage; exit 2 ;;
  esac
done
[[ "$KEEP_DAYS" =~ ^[0-9]+$ ]] || die "-k phải là số nguyên"

require_root

# 1) Kiểm tra dung lượng trống trước khi sao lưu (câu hỏi "đĩa đầy lúc 2h sáng")
free_mb=$(df -Pm "$BACKUP_DIR" | awk 'NR==2 {print $4}')
if (( free_mb < BACKUP_MIN_FREE_MB )); then
  send_alert "Backup bị hủy" "Chỉ còn ${free_mb}MB trống ở $BACKUP_DIR"
  die "Không đủ dung lượng (${free_mb}MB)"
fi

ts="$(date +%Y%m%d_%H%M%S)"
TMP_DIR="$(mktemp -d)"
chmod 755 "$TMP_DIR"
log INFO "Bắt đầu backup $ts"

# 2) Dump CSDL (định dạng custom -Fc để dùng pg_restore)
sudo -u postgres pg_dump -Fc "$DB_NAME" > "$TMP_DIR/db.dump"

# 3) Nén nội dung web + mã ứng dụng (kèm node_modules để restore chạy được ngay)
tar -czf "$TMP_DIR/web.tar.gz" "${WEB_PATHS[@]}"

# 4) Checksum để kiểm chứng toàn vẹn khi restore
(cd "$TMP_DIR" && sha256sum db.dump web.tar.gz > SHA256SUMS)

# 5) Gói lại thành một file có timestamp
archive="$BACKUP_DIR/backup_${ts}.tar.gz"
tar -czf "$archive" -C "$TMP_DIR" db.dump web.tar.gz SHA256SUMS
log INFO "Đã tạo $archive ($(du -h "$archive" | cut -f1))"

# 6) Retention: xóa bản cũ hơn KEEP_DAYS ngày
find "$BACKUP_DIR" -maxdepth 1 -name 'backup_*.tar.gz' -mtime +"$KEEP_DAYS" -print -delete \
  | while read -r old; do log INFO "Retention đã xóa $old"; done

# 7) Đẩy sang VM2 (--delete: VM2 cũng áp dụng cùng chính sách lưu giữ)
if (( DO_RSYNC )); then
  rsync -az --delete -e "ssh -p $REMOTE_SSH_PORT -i $REMOTE_SSH_KEY -o BatchMode=yes" \
    "$BACKUP_DIR"/ "$REMOTE_USER@$REMOTE_HOST:$REMOTE_DIR"/
  log INFO "Đã rsync sang $REMOTE_HOST:$REMOTE_DIR"
fi
log INFO "Backup hoàn tất"
```
*(Lưu ý: `/srv/backup` có thư mục `lost+found` do mkfs tạo; nếu rsync báo lỗi quyền, thêm `--exclude lost+found`.)*

**Bước 6. Lịch chạy bằng systemd timer**
```ini
# /etc/systemd/system/opsbox-backup.service
[Unit]
Description=opsbox daily backup
[Service]
Type=oneshot
ExecStart=/opt/opsbox/bin/backup.sh
```
```ini
# /etc/systemd/system/opsbox-backup.timer
[Unit]
Description=Run opsbox backup daily at 02:00
[Timer]
OnCalendar=*-*-* 02:00:00
Persistent=true
[Install]
WantedBy=timers.target
```
```bash
sudo systemctl daemon-reload && sudo systemctl enable --now opsbox-backup.timer
systemctl list-timers | grep opsbox
sudo systemctl start opsbox-backup.service && journalctl -u opsbox-backup -n 30   # chạy thử ngay
```

**Bước 7. `restore.sh`** — yêu cầu:
1. `-l` liệt kê các bản có trong `/srv/backup`; `-f <file>` chọn bản (mặc định: mới nhất); `-r` lấy bản từ VM2 nếu bản cục bộ mất.
2. Giải nén vào thư mục tạm → `sha256sum -c SHA256SUMS` (sai là dừng).
3. **Hỏi xác nhận** (`read -rp "Gõ YES để tiếp tục: "`), có `-y` để bỏ qua khi chạy tự động.
4. `systemctl stop notes-app` → `sudo -u postgres pg_restore --clean --if-exists -d "$DB_NAME" db.dump` → giải nén `web.tar.gz` về `/` → `systemctl start notes-app` → gọi `/health`.
5. Ghi log từng bước; trap ERR báo lỗi + gửi cảnh báo.

**Bước 8. Tập khôi phục (làm ít nhất 3 lần trước demo)**
```bash
# Trước: ghi "dấu vân tay" dữ liệu
sudo -u postgres psql -d notesdb -Atc "SELECT count(*), md5(string_agg(id||content, ',' ORDER BY id)) FROM notes;"
sudo /opt/opsbox/bin/backup.sh
# Phá dữ liệu
sudo -u postgres psql -d notesdb -c "DROP TABLE notes CASCADE;"
sudo rm /var/www/status/index.html
# Khôi phục
sudo /opt/opsbox/bin/restore.sh -y
# Sau: chạy lại câu SELECT trên -> count và md5 PHẢI giống hệt trước
```
**Demo retention:** `sudo touch -d '10 days ago' /srv/backup/backup_20261201_020000.tar.gz` → chạy backup → log thấy "Retention đã xóa ...".

---

### 6.5 — Bộ công cụ, health-check, cảnh báo · *Hồ Quang Sang*

**Bước 1 (xong trước 01/12). `lib/common.sh`** — mọi script khác `source` file này:
```bash
#!/usr/bin/env bash
# lib/common.sh — hàm dùng chung cho mọi script trong opsbox
# Được "source" bởi các script khác, không chạy trực tiếp.

OPSBOX_CONF="${OPSBOX_CONF:-/etc/opsbox/opsbox.conf}"
OPSBOX_LOG="${OPSBOX_LOG:-/var/log/opsbox/opsbox.log}"

log() {  # log LEVEL "thông điệp"
  local level="$1"; shift
  local line
  line="$(date '+%F %T') [$level] [$(basename "$0")] $*"
  echo "$line" >&2
  mkdir -p "$(dirname "$OPSBOX_LOG")"
  echo "$line" >> "$OPSBOX_LOG"
}

die() { log ERROR "$*"; exit 1; }

on_err() {  # dùng: trap 'on_err $LINENO' ERR
  local rc=$?
  log ERROR "Lệnh lỗi ở dòng $1 (exit code $rc)"
}

require_root() {
  [[ $EUID -eq 0 ]] || die "Cần chạy bằng sudo"
}

load_conf() {
  [[ -r "$OPSBOX_CONF" ]] || die "Không đọc được $OPSBOX_CONF"
  # shellcheck source=/dev/null
  source "$OPSBOX_CONF"
}

send_alert() {  # send_alert "tiêu đề" "nội dung"
  local subject="$1" body="$2"
  if printf 'Subject: [opsbox][%s] %s\n\n%s\n' "$(hostname)" "$subject" "$body" \
       | msmtp "${ALERT_TO:?ALERT_TO chưa đặt}"; then
    log INFO "Đã gửi cảnh báo: $subject"
  else
    log ERROR "Gửi cảnh báo thất bại: $subject"
  fi
}
```
Cài đặt bộ công cụ lên VM1: `sudo mkdir -p /opt/opsbox && sudo cp -r opsbox/* /opt/opsbox/ && sudo chmod 755 /opt/opsbox/*.sh /opt/opsbox/bin/*.sh`.

**Bước 2. msmtp (cảnh báo email)**
```ini
# /etc/msmtprc   (quyền 600, chủ root)  — KHÔNG commit, chỉ commit bản .example
defaults
auth           on
tls            on
tls_trust_file /etc/ssl/certs/ca-certificates.crt
logfile        /var/log/msmtp.log

account        gmail
host           smtp.gmail.com
port           587
from           nhomlinux.alert@gmail.com
user           nhomlinux.alert@gmail.com
password       <APP_PASSWORD_16_KY_TU>

account default : gmail
```
```bash
sudo chmod 600 /etc/msmtprc
printf 'Subject: test opsbox\n\nXin chao tu web01\n' | sudo msmtp email-nhan@gmail.com
sudo tail /var/log/msmtp.log
```
(Nếu khi cài `msmtp` hỏi bật AppArmor → chọn **No** cho đơn giản, hoặc nếu bật thì giữ file log ở `/var/log/msmtp.log`.)

**Bước 3. `healthcheck.sh`** — yêu cầu:
- Đọc ngưỡng từ `opsbox.conf`; cho phép ghi đè bằng tham số (`-c CPU -m MEM% -d DISK%`), có `--help`.
- Kiểm tra:
  - CPU: `read -r load1 _ < /proc/loadavg` so với `CPU_LOAD_MAX` (so số thực bằng `awk`).
  - RAM: `free | awk '/Mem:/ {printf "%d", $3*100/$2}'`.
  - Disk: `df -P / /srv/backup | awk 'NR>1 {print $5}'` (bỏ `%`).
  - Dịch vụ: `systemctl is-active --quiet "$svc"` cho từng phần tử `SERVICES`.
  - Cổng: `ss -tlnH "sport = :$p" | grep -q .` cho từng phần tử `PORTS`.
- Gom các lỗi vào một mảng; nếu có lỗi → `log WARN` + `send_alert` **một email gộp**; exit code 1. Không lỗi → `log INFO "OK"`, exit 0.
- **Chống spam:** lưu trạng thái vào `/var/lib/opsbox/health.state`; chỉ gửi mail khi trạng thái chuyển OK→LỖI (và gửi 1 mail "đã hồi phục" khi LỖI→OK).
- Chú ý với `set -e`: lệnh kiểm tra trả về khác 0 là *bình thường* ở đây → luôn đặt trong `if ...; then` để không làm script thoát.
- Timer chạy mỗi 5 phút: `OnCalendar=*:0/5`.

**Demo:** `sudo systemctl stop notes-app` → `sudo /opt/opsbox/bin/healthcheck.sh` → in lỗi + email tới hộp thư (mở điện thoại/trình duyệt cho giảng viên xem) → `start` lại. (Lưu ý `Restart=on-failure` *không* bật lại khi `stop` thủ công — đúng ý đồ demo.)

**Bước 4. `logrotate.sh`** — `-f <file log> -n <số thế hệ>`:
1. Xóa `file.N.gz` (thế hệ cũ nhất vượt N).
2. Dời `file.(i).gz` → `file.(i+1).gz` từ i = N-1 về 1.
3. `cp file file.1 && : > file` (copytruncate, để dịch vụ đang ghi không mất file) → `gzip file.1`.
4. Ghi log đã xoay/xóa gì. Demo với `/var/log/opsbox/opsbox.log`, N=3, chạy 5 lần → chỉ còn `.1.gz .2.gz .3.gz`.

**Bước 5. `menu.sh`** (điểm vào)
```text
===== OPSBOX — web01 =====
1) Deploy cấu hình Nginx
2) Deploy ứng dụng
3) Backup ngay
4) Liệt kê bản sao lưu
5) Restore
6) Health-check
7) Xoay vòng log
8) Xem 20 dòng log gần nhất
0) Thoát
Chọn:
```
Dùng `while true; do ... read -rp "Chọn: " choice; case "$choice" in ...) ;; *) echo "Lựa chọn không hợp lệ" ;; esac; done`. Nhập sai (chữ, số ngoài 0–8, rỗng) phải báo lỗi và hiện lại menu, **không** thoát script. Lỗi của một công cụ con không được làm sập menu: gọi `if ! "$BIN/backup.sh"; then echo "Backup lỗi, xem log"; fi`.

**Bước 6. shellcheck cho cả nhóm** (mỗi tối trong G2)
```bash
shellcheck -x opsbox/menu.sh opsbox/lib/*.sh opsbox/bin/*.sh | tee docs/shellcheck.txt
echo "exit code: $?"    # 0 và file rỗng = sạch
```
Nếu buộc phải bỏ qua cảnh báo, ghi `# shellcheck disable=SCxxxx` **kèm lý do** ngay dòng trên và liệt kê trong báo cáo.

**Mẫu bắt buộc cho mọi script** (gửi cả nhóm): shebang → chú thích mục đích → `set -Eeuo pipefail` → `source common.sh` → `trap ... ERR` + `trap ... EXIT` → `usage()` + xử lý `--help` → `getopts` → ghi `log` ở mỗi bước.

---

## 7. Báo cáo, README & file nộp

### 7.1 Báo cáo PDF (6–12 trang) — Phong tổng hợp
| Phần | Người viết | Nội dung chính |
|---|---|---|
| 1. Tổng quan hệ thống | Phong | Hướng đồ án, sơ đồ 2 VM + mạng, luồng request, **bảng phân công** |
| 2. Các bước xây dựng | Mỗi người 1 đoạn | Quyết định cấu hình then chốt, trỏ tới file trong `configs/` |
| 3. Bảo mật | Phong Lê (UFW, fail2ban, TLS + lập luận Let's Encrypt) + Phong Lâm (SSH, auditd, Lynis) | Bảng cổng + lý do; đánh đổi SSH; điểm Lynis trước/sau + 3 mục |
| 4. Ứng dụng & CSDL | Hiền + Quân | Endpoint, unit systemd, quyền EnvironmentFile, `ss` localhost, role tối thiểu |
| 5. Sao lưu & khôi phục | Quân | Sao lưu gì, lịch, retention, quy trình restore + bằng chứng (md5 trước/sau) |
| 6. Tự động hóa | Sang (+ Hiền phần deploy) | Từng script: mục đích, tham số, xử lý lỗi, cảnh báo; output shellcheck |
| Phụ lục | Phong | Ảnh chụp, link repo |

**Mọi khẳng định đều phải có ảnh chụp có chú thích hoặc file cấu hình thật.** Đặt tên ảnh theo mục, ví dụ `3-fail2ban-banned.png`.

### 7.2 README.md (Phong)
Hướng đồ án · sơ đồ VM (bảng ở Mục 1) · bảng phân công (Mục 2) · **cách tái tạo**: thứ tự cài đặt 6.1 → 6.5, lệnh chép file cấu hình, lệnh tạo DB, lệnh bật dịch vụ/timer.

### 7.3 Đóng gói (19/12)
```bash
# Tên file: MSSV các thành viên nối bằng dấu _
tar -czf 23120321_23120322_23120253_23120337_22120309.tar.gz \
    --exclude='.git' --exclude='node_modules' --exclude='*.env' --exclude='msmtprc' --exclude='*.key' \
    README.md app configs opsbox docs
tar -tzf 23120321_23120322_23120253_23120337_22120309.tar.gz | less   # kiểm tra lại nội dung
```
Phải có: báo cáo PDF, toàn bộ script (giữ shebang + chú thích), file cấu hình thật (nginx, systemd, postgresql, ufw, fail2ban, auditd, sshd), README.md.

---

## 8. Kịch bản demo 15 phút

Trước demo: khởi động từ snapshot "demo-ready", mở sẵn 3 cửa sổ terminal (VM1, VM2, máy thật) + hộp thư Gmail. Gỡ ban fail2ban cũ.

| Phút | Nội dung | Người trình bày | Lệnh chính |
|---|---|---|---|
| 0–2 | Giới thiệu sơ đồ, `hostnamectl`, `ufw status`, `systemctl status nginx notes-app postgresql`, `findmnt /srv/backup` | **Lâm Nhật Phong** | |
| 2–4 | 2 vhost + HTTPS + 80→443 | **Lê Thanh Phong** | `curl -I http://...`, `curl -k --resolve ...` cho 2 tên |
| 4–6 | App đầu-cuối (POST + GET), `ss` DB chỉ 127.0.0.1, kill app → systemd tự bật, `journalctl` | **Nguyễn Mạnh Hiền** | |
| 6–8 | fail2ban ban VM2; auditd bắt `cat /etc/shadow` | **Lê Thanh Phong** + **Lâm Nhật Phong** | `fail2ban-client status sshd`, `ausearch -k identity_shadow -i` |
| 8–11 | Menu → Backup (file timestamp, rsync VM2, retention xóa bản cũ) → phá DB → Restore → md5 khớp | **Bùi Minh Quân** | |
| 11–13 | Menu → Deploy cấu hình lỗi → rollback; Health-check: stop dịch vụ → email cảnh báo | **Nguyễn Mạnh Hiền** + **Hồ Quang Sang** | |
| 13–15 | `shellcheck` sạch trực tiếp; xoay log; tổng kết | **Hồ Quang Sang** | |

**Tập ít nhất 2 lần (17/12 và 18/12)**, bấm giờ. Nếu một bước hỏng → khôi phục snapshot, tiếp tục bước kế, không cố sửa tại chỗ.

---

## 9. Ôn vấn đáp

Mỗi người chuẩn bị trả lời **câu của phần mình + phần phản biện chéo**. Ôn chung tối 18/12: lần lượt hỏi chéo nhau.

| Câu hỏi | Ai trả lời chính | Gợi ý ý chính |
|---|---|---|
| Vì sao mở đúng các cổng đó? Kẻ tấn công lợi gì từ mỗi cổng? | Lê Thanh Phong | 2222: chiếm quyền máy nếu đoán được khóa/mật khẩu → đã có khóa, fail2ban, AllowUsers. 80: chỉ redirect. 443: tấn công lỗ hổng web/app → app sau proxy, user không đặc quyền. 5432/8000 không mở vì chỉ nghe localhost |
| Request đi qua hệ thống thế nào? | Hiền | Trình duyệt → DNS/hosts → TCP 443 → UFW cho qua → Nginx bắt tay TLS, chọn vhost theo SNI/Host → `proxy_pass` 127.0.0.1:8000 kèm header → Node.js/Express → thư viện `pg` (connection pool) → PostgreSQL 127.0.0.1:5432 → JSON quay ngược lại |
| SSH được gia cố thế nào, mỗi thiết lập chặn gì? | Lâm Nhật Phong | PermitRootLogin no: không đoán được tài khoản root; khóa: không brute-force được; AllowUsers: user khác (kể cả bị tạo lén) không vào được; MaxAuthTries: giới hạn thử; cổng 2222: giảm bot quét |
| Backup 2h sáng mà đĩa đầy thì sao? | Quân | Script kiểm tra `df` trước, dưới ngưỡng → gửi mail + thoát lỗi; nếu đầy giữa chừng thì `set -e` + `pipefail` dừng ngay, trap ERR ghi log + cảnh báo, không tạo bản hỏng mà tưởng là tốt; health-check cũng cảnh báo disk > 85% |
| Khôi phục DB ngay bây giờ | Quân (ai cũng phải làm được!) | `sudo /opt/opsbox/menu.sh` → 4 → 5 |
| `set -euo pipefail` thay đổi gì, cứu nhóm ở đâu? | Sang | Xem bảng Mục 5.11; ví dụ thật: `pg_dump` lỗi quyền → script dừng, không gửi file rỗng sang VM2 |
| Vì sao không dùng Let's Encrypt? | Lê Thanh Phong | Mục 5.9 |
| EnvironmentFile quyền gì, vì sao? | Hiền | 640 root:notesapp — chỉ root sửa, chỉ app đọc |
| Khác nhau `restart` vs `reload`; `Restart=on-failure` khi nào không bật lại? | Hiền | Dừng thủ công bằng `systemctl stop` hoặc thoát mã 0 |
| auditd khác log thường ở đâu? | Lâm Nhật Phong | Ghi ở cấp kernel, bắt cả truy cập trực tiếp vào file, có uid/lệnh/thời gian |
| Rollback deploy hoạt động thế nào? | Hiền | Chụp bản cũ → `nginx -t` → reload → curl xác nhận → lỗi thì chép lại bản cũ |
| Retention hiện thực ra sao? | Quân | `find -mtime +7 -delete` trong script; `rsync --delete` để VM2 đồng bộ |

---

## 10. Bảng kiểm cuối cùng

Người phụ trách đánh dấu khi đã **làm + có bằng chứng (ảnh/file) + đã tập demo**.

| ✓ | Yêu cầu (đề Mục 11) | Phụ trách |
|---|---|---|
| [ ] | Ubuntu 22.04 sạch, hostname `web01`/`backup01` | Lâm Nhật Phong |
| [ ] | Dùng user `sysadmin` có sudo, không dùng root | Lâm Nhật Phong |
| [ ] | Ổ phụ `/srv/backup` mount qua `/etc/fstab`, còn sau reboot | Lâm Nhật Phong |
| [ ] | 2 VM, sơ đồ kết nối trong báo cáo | Lâm Nhật Phong |
| [ ] | UFW chặn vào mặc định, chỉ mở cổng cần, có giải thích | Lê Thanh Phong |
| [ ] | SSH: tắt root, khóa, cổng 2222 + AllowUsers | Lâm Nhật Phong |
| [ ] | fail2ban SSH, ban trực tiếp | Lê Thanh Phong |
| [ ] | auditd theo dõi passwd + shadow, đọc được dấu vết | Lâm Nhật Phong |
| [ ] | Lynis: điểm + 3 mục đã sửa | Lâm Nhật Phong |
| [ ] | Backup tự động: nén, timestamp, retention | Bùi Minh Quân |
| [ ] | Lịch backup bằng systemd timer, ghi trong báo cáo | Bùi Minh Quân |
| [ ] | Restore trực tiếp, chứng minh toàn vẹn (md5) | Bùi Minh Quân |
| [ ] | Health-check trạng thái thật + log/cảnh báo | Hồ Quang Sang |
| [ ] | Mọi script `set -Eeuo pipefail` + trap ERR/EXIT | Hồ Quang Sang (kiểm tra cả nhóm) |
| [ ] | shellcheck sạch toàn bộ | Hồ Quang Sang |
| [ ] | Cảnh báo email msmtp khi lỗi mô phỏng | Hồ Quang Sang |
| [ ] | Nginx reverse proxy + header | Lê Thanh Phong |
| [ ] | ≥2 virtual host | Lê Thanh Phong |
| [ ] | App có endpoint đọc + ghi | Nguyễn Mạnh Hiền |
| [ ] | PostgreSQL role tối thiểu, chỉ nghe localhost (`ss`) | Bùi Minh Quân |
| [ ] | App systemd: `Restart=on-failure`, `EnvironmentFile`, journald | Nguyễn Mạnh Hiền |
| [ ] | Bí mật trong EnvironmentFile quyền 640 | Nguyễn Mạnh Hiền |
| [ ] | Kill app → systemd tự bật (journalctl) | Nguyễn Mạnh Hiền |
| [ ] | Menu CLI, xử lý nhập sai | Hồ Quang Sang |
| [ ] | Deploy test → reload → xác nhận → rollback | Nguyễn Mạnh Hiền |
| [ ] | Backup dump DB + web, rsync sang VM2 | Bùi Minh Quân |
| [ ] | Restore từ bản do bộ công cụ tạo | Bùi Minh Quân |
| [ ] | Health-check CPU/disk/RAM/cổng/dịch vụ có ngưỡng | Hồ Quang Sang |
| [ ] | Xoay vòng log giữ N bản | Hồ Quang Sang |
| [ ] | Mỗi công cụ: getopts, `--help`, log rõ | Mỗi tác giả script |
| [ ] | TLS tự ký, 80→443, mở 443, lập luận Let's Encrypt | Lê Thanh Phong |
| [ ] | Báo cáo PDF + README + file `.tar.gz` đúng tên | Lâm Nhật Phong |
| [ ] | Snapshot "demo-ready", đã tập demo 2 lần | Cả nhóm |

---

### Mẹo chung
- **Snapshot VM trước mỗi thay đổi lớn** (SSH, UFW, fstab) — làm hỏng thì quay lại trong 10 giây.
- Sửa cấu hình xong luôn **test cú pháp** trước khi restart: `sshd -t`, `nginx -t`, `bash -n script.sh`.
- Dùng AI/tài liệu để học thoải mái, nhưng **tự gõ lại và hiểu từng dòng** — vấn đáp sẽ hỏi.
- Ghi chép lệnh đã chạy vào một file nhật ký trong repo (`docs/notes-<tên>.md`) → viết báo cáo nhanh hơn nhiều.
