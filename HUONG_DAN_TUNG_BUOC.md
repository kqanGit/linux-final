# HƯỚNG DẪN TỪNG BƯỚC — XÂY DỰNG HỆ THỐNG ĐỒ ÁN LINUX

> Tài liệu này là **bản hướng dẫn thi công chi tiết**, đi kèm:
> - `Do_An_Thuc_Hanh_Linux.md` — đề bài (nguồn yêu cầu gốc, khi mâu thuẫn thì đề bài thắng)
> - `KE_HOACH_DO_AN.md` — kế hoạch, phân công, lịch, kiến thức nền, mã mẫu
>
> Làm **theo đúng thứ tự các bước** (A → N). Mỗi bước ghi rõ: **người làm**, **cần xong trước**, **việc cần làm**, **file tạo ra**, **cách kiểm tra** và **điều kiện "xong"**. Chưa đạt điều kiện "xong" thì chưa chuyển bước sau.
>
> Mã mẫu đã có trong `KE_HOACH_DO_AN.md` Mục 6 thì tài liệu này **tham chiếu** chứ không chép lại; phần nào chưa có mã mẫu thì tài liệu này mô tả **đặc tả đầy đủ** để hiện thực.

---

## Mục lục
- [Phần 0 — Quy ước bắt buộc cho cả nhóm](#phần-0--quy-ước-bắt-buộc-cho-cả-nhóm)
- [A. Repo & khung dự án](#a-repo--khung-dự-án)
- [B. Máy ảo & mạng](#b-máy-ảo--mạng)
- [C. Gia cố bảo mật nền](#c-gia-cố-bảo-mật-nền)
- [D. Cơ sở dữ liệu PostgreSQL](#d-cơ-sở-dữ-liệu-postgresql)
- [E. Ứng dụng Node.js + systemd](#e-ứng-dụng-nodejs--systemd)
- [F. Nginx, 2 virtual host, TLS, fail2ban](#f-nginx-2-virtual-host-tls-fail2ban)
- [G. Nền tảng bộ công cụ opsbox](#g-nền-tảng-bộ-công-cụ-opsbox)
- [H. Sao lưu & khôi phục](#h-sao-lưu--khôi-phục)
- [I. Deploy an toàn có rollback](#i-deploy-an-toàn-có-rollback)
- [J. Health-check & cảnh báo](#j-health-check--cảnh-báo)
- [K. Xoay vòng log & menu](#k-xoay-vòng-log--menu)
- [L. Cài đặt bộ công cụ & lập lịch](#l-cài-đặt-bộ-công-cụ--lập-lịch)
- [M. Lynis, bằng chứng, báo cáo, đóng gói](#m-lynis-bằng-chứng-báo-cáo-đóng-gói)
- [N. Tổng duyệt demo](#n-tổng-duyệt-demo)
- [Phụ lục — Thứ tự phụ thuộc & lịch](#phụ-lục--thứ-tự-phụ-thuộc--lịch)

---

## Phần 0 — Quy ước bắt buộc cho cả nhóm

### 0.1 Tên & giá trị cố định (không tự đổi)
| Thứ | Giá trị |
|---|---|
| OS | Ubuntu 22.04 LTS Server (amd64; Mac chip M dùng arm64) |
| VM1 | hostname `web01`, Host-Only IP `192.168.56.10` |
| VM2 | hostname `backup01`, Host-Only IP `192.168.56.20` |
| Card Host-Only | `enp0s8` (kiểm tra bằng `ip a`, có thể khác) |
| User quản trị | `sysadmin` (cả 2 VM) |
| User nhận backup trên VM2 | `bkrecv` |
| Cổng SSH | `2222` |
| Tên miền nội bộ | `app.lab.local` (app), `status.lab.local` (trang tĩnh) |
| App | Node.js 22 LTS + Express + `pg`, user hệ thống `notesapp`, thư mục `/opt/notes-app`, nghe `127.0.0.1:8000` |
| Unit app | `notes-app.service` |
| Bí mật app | `/etc/notes-app/notes-app.env` (quyền `640 root:notesapp`) |
| CSDL | PostgreSQL 14, DB `notesdb`, role app `notes_user`, nghe `127.0.0.1:5432` |
| Bộ công cụ | cài tại `/opt/opsbox`, cấu hình `/etc/opsbox/opsbox.conf`, log `/var/log/opsbox/opsbox.log`, trạng thái `/var/lib/opsbox/` |
| Thư mục backup | `/srv/backup` (ổ phụ, cả 2 VM); trên VM2 nhận vào `/srv/backup/web01` |
| Khóa rsync | `/root/.ssh/backup_key` trên VM1 |
| Chứng chỉ TLS | `/etc/ssl/certs/lab-selfsigned.crt`, `/etc/ssl/private/lab-selfsigned.key` |

### 0.2 Cấu trúc repo (đích cuối cùng)
```
linux-final/
├── README.md
├── .gitignore
├── app/
│   ├── server.js
│   ├── package.json
│   ├── package-lock.json
│   └── schema.sql
├── configs/
│   ├── vm1/
│   │   ├── etc/netplan/60-hostonly.yaml
│   │   ├── etc/ssh/sshd_config.d/00-hardening.conf
│   │   ├── etc/audit/rules.d/identity.rules
│   │   ├── etc/fail2ban/jail.local
│   │   ├── etc/nginx/sites-available/app.conf
│   │   ├── etc/nginx/sites-available/status.conf
│   │   ├── etc/postgresql/14/main/postgresql.conf   (chỉ những dòng đã sửa + ghi chú, hoặc cả file)
│   │   ├── etc/postgresql/14/main/pg_hba.conf
│   │   ├── etc/systemd/system/notes-app.service
│   │   ├── etc/notes-app/notes-app.env.example
│   │   ├── etc/msmtprc.example
│   │   ├── etc/sysctl.d/99-hardening.conf
│   │   ├── etc/issue, etc/issue.net
│   │   ├── fstab-line.txt
│   │   └── ufw-status.txt
│   └── vm2/
│       ├── etc/netplan/60-hostonly.yaml
│       ├── etc/ssh/sshd_config.d/00-hardening.conf
│       ├── etc/fail2ban/jail.local
│       ├── fstab-line.txt
│       └── ufw-status.txt
├── opsbox/
│   ├── menu.sh
│   ├── install.sh
│   ├── opsbox.conf.example
│   ├── lib/common.sh
│   ├── bin/backup.sh
│   ├── bin/restore.sh
│   ├── bin/deploy.sh
│   ├── bin/healthcheck.sh
│   ├── bin/logrotate.sh
│   └── systemd/
│       ├── opsbox-backup.service, opsbox-backup.timer
│       └── opsbox-health.service, opsbox-health.timer
├── web/status/index.html
├── tests/
│   └── smoke.sh                     # kiểm tra nhanh toàn hệ thống
└── docs/
    ├── screenshots/
    ├── lynis-before.txt, lynis-after.txt
    ├── shellcheck.txt
    └── report/
```

### 0.3 Quy ước viết script Bash (áp dụng cho MỌI file `.sh`)
1. Dòng 1: `#!/usr/bin/env bash`. Dòng 2–4: chú thích tên file, mục đích, tác giả.
2. `set -Eeuo pipefail` ngay sau chú thích.
3. `source` thư viện chung: `source "$SCRIPT_DIR/../lib/common.sh"` (menu dùng `"$SCRIPT_DIR/lib/common.sh"`).
4. `trap 'on_err $LINENO' ERR` và `trap cleanup EXIT` (nếu có file tạm).
5. Có hàm `usage()`; xử lý `-h` và `--help` (in trợ giúp, exit 0).
6. Đọc tham số bằng `getopts`; tham số sai → in usage, exit 2.
7. Mỗi bước quan trọng gọi `log INFO|WARN|ERROR "..."`.
8. Exit code: `0` thành công, `1` lỗi nghiệp vụ, `2` sai tham số.
9. Lệnh kiểm tra có thể trả khác 0 *một cách bình thường* (`systemctl is-active`, `grep -q`) **phải** nằm trong `if ...; then` để không kích hoạt `set -e`.
10. Không hard-code giá trị có trong `opsbox.conf`; gọi `load_conf`.
11. Chạy `shellcheck -x` sạch trước khi commit.

### 0.4 Quy ước Git
- Nhánh chính `main` được bảo vệ (chỉ merge qua Pull Request, cần 1 người duyệt — ưu tiên người **phản biện chéo** trong KE_HOACH Mục 2).
- Mỗi bước làm trên nhánh riêng: `<tên>/<mã-bước>-<mô-tả>`, ví dụ `quan/H2-backup-script`.
- Commit nhỏ, thông điệp dạng `H2: thêm retention cho backup.sh`.
- **Không bao giờ commit:** `*.env` (trừ `.env.example`), `msmtprc` (trừ `.example`), khóa riêng `*.key`, `id_*` (không đuôi `.pub`), `node_modules/`.
- File cấu hình trên VM thay đổi → copy về `configs/` đúng đường dẫn rồi commit (lệnh mẫu: `scp -P 2222 sysadmin@192.168.56.10:/etc/nginx/sites-available/app.conf configs/vm1/etc/nginx/sites-available/`).

### 0.5 Quy ước bằng chứng
Mỗi bước có dòng **📸 Ảnh** → chụp màn hình terminal và lưu `docs/screenshots/<mã-bước>-<mô-tả>.png` (ví dụ `C3-fail2ban-banned.png`). Chú thích ảnh sẽ dùng trong báo cáo.

### 0.6 Hai môi trường
- **VM cá nhân** (mỗi người, trên máy mình): để thử phần của mình trong giai đoạn G1.
- **Hệ thống chung** (VM1 + VM2 trên máy Lâm Nhật Phong): bản thật để demo, dựng ở giai đoạn G2. Mọi thay đổi trên hệ thống chung phải đến từ repo (file trong `configs/`, `app/`, `opsbox/`), không sửa tay rồi quên ghi lại.

---

## A. Repo & khung dự án

### A1. Tạo repo và khung thư mục
- **Người làm:** Lâm Nhật Phong · **Cần trước:** không
- **Việc:**
  1. Tạo repo **private** `linux-final` trên GitHub, mời 4 thành viên với quyền Write.
  2. Tạo đủ cây thư mục ở 0.2 (thư mục rỗng thì đặt file `.gitkeep`).
  3. Tạo `.gitignore`:
     ```
     node_modules/
     *.env
     !*.env.example
     msmtprc
     !msmtprc.example
     *.key
     id_*
     !id_*.pub
     *.tar.gz
     ```
  4. Tạo `README.md` khung với các mục: Hướng đồ án · Sơ đồ VM · Phân công · Cách tái tạo · Cấu trúc repo (điền dần).
  5. Bật branch protection cho `main` (Settings → Branches): require PR + 1 approval.
- **Kiểm tra:** cả nhóm `git clone` được; `git check-ignore -v test.env` in ra luật `*.env`.
- **Xong khi:** mọi người clone được, push nhánh thử được.

### A2. Script kiểm tra nhanh `tests/smoke.sh` (khung)
- **Người làm:** Hồ Quang Sang · **Cần trước:** A1
- **Việc:** tạo script chạy **trên VM1**, in `PASS`/`FAIL` cho từng mục, exit 1 nếu có FAIL. Lúc đầu chỉ có khung; mỗi bước sau **thêm một kiểm tra** của mình vào đây. Danh sách kiểm tra cuối cùng:
  | Mã | Kiểm tra | Lệnh gợi ý |
  |---|---|---|
  | S1 | hostname là `web01` | `[[ $(hostname) == web01 ]]` |
  | S2 | `/srv/backup` đã mount | `findmnt /srv/backup` |
  | S3 | UFW active, mặc định deny incoming | `sudo ufw status verbose \| grep -q 'deny (incoming)'` |
  | S4 | sshd: root bị tắt, cổng 2222 | `sudo sshd -T \| grep -qx 'permitrootlogin no'` và `'port 2222'` |
  | S5 | fail2ban jail sshd chạy | `sudo fail2ban-client status sshd` |
  | S6 | auditd có 2 luật | `sudo auditctl -l \| grep -c identity_` = 2 |
  | S7 | PostgreSQL chỉ nghe 127.0.0.1 | `sudo ss -tlnH 'sport = :5432'` chỉ chứa `127.0.0.1` |
  | S8 | notes-app active + enabled | `systemctl is-active notes-app` và `is-enabled` |
  | S9 | app /health qua Nginx HTTPS | `curl -fsk --resolve app.lab.local:443:127.0.0.1 https://app.lab.local/health` |
  | S10 | vhost status trả 200 | tương tự với `status.lab.local` |
  | S11 | HTTP 80 trả 301 | `curl -s -o /dev/null -w '%{http_code}' -H 'Host: app.lab.local' http://127.0.0.1/` = 301 |
  | S12 | Timer backup + health đang bật | `systemctl is-active opsbox-backup.timer opsbox-health.timer` |
  | S13 | shellcheck sạch | `shellcheck -x /opt/opsbox/menu.sh /opt/opsbox/lib/*.sh /opt/opsbox/bin/*.sh` |
- **Xong khi:** script chạy được, các kiểm tra chưa làm in `SKIP`.

---

## B. Máy ảo & mạng

### B1. Tạo mạng Host-Only và 2 VM
- **Người làm:** Lâm Nhật Phong (hệ thống chung); mọi người tự làm VM cá nhân · **Cần trước:** không
- **Việc:** theo KE_HOACH Mục 6.1 Bước 1–2. Cấu hình: VM1 2 GB RAM/2 CPU/20 GB + ổ phụ 5 GB; VM2 1 GB/1 CPU/15 GB + ổ phụ 10 GB. Adapter 1 NAT, Adapter 2 Host-only (DHCP tắt). Lúc cài: tick *Install OpenSSH server*, user `sysadmin`, hostname `web01`/`backup01`. **Không** chọn cài thêm snap nào.
- Sau khi cài: `sudo apt update && sudo apt -y upgrade && sudo reboot`.
- **Kiểm tra:** `hostnamectl` đúng tên; `id sysadmin` có nhóm `sudo`.
- 📸 `B1-hostnamectl.png`
- **Xong khi:** đăng nhập console được cả 2 VM.

### B2. IP tĩnh Host-Only
- **Người làm:** Lâm Nhật Phong · **Cần trước:** B1
- **Việc:** tạo `/etc/netplan/60-hostonly.yaml` (KE_HOACH 6.1 Bước 3), `chmod 600`, `netplan apply`. Copy file về `configs/vm1|vm2/etc/netplan/`.
- **Kiểm tra:** từ VM1 `ping -c3 192.168.56.20`; từ máy thật `ping 192.168.56.10` và `.20`; `ip route` vẫn có default route qua NAT (`ping -c3 1.1.1.1` OK).
- **Xong khi:** 3 máy ping lẫn nhau và VM ra được Internet.

### B3. Khóa SSH cho cả nhóm
- **Người làm:** Lâm Nhật Phong (gom khóa), mọi người gửi khóa công khai · **Cần trước:** B2
- **Việc:**
  1. Mỗi người tạo khóa `ssh-keygen -t ed25519` trên máy mình và gửi file **`.pub`** (KHÔNG gửi khóa riêng).
  2. Thêm tất cả vào `/home/sysadmin/.ssh/authorized_keys` trên cả 2 VM (`.ssh` quyền 700, file quyền 600, chủ `sysadmin`).
  3. Mọi người tạo `~/.ssh/config` trên máy mình theo KE_HOACH 6.1 Bước 5 (alias `web01`, `backup01`).
- **Kiểm tra:** mỗi thành viên `ssh -p 22 sysadmin@192.168.56.10` vào được **không hỏi mật khẩu** (lúc này vẫn cổng 22).
- **Xong khi:** cả 5 người SSH bằng khóa vào được cả 2 VM.

### B4. Ổ phụ `/srv/backup` qua `/etc/fstab`
- **Người làm:** Lâm Nhật Phong · **Cần trước:** B1
- **Việc:** theo KE_HOACH 6.1 Bước 6 trên **cả 2 VM**. Dòng fstab dùng `UUID=` và tùy chọn `defaults,nofail`. Lưu dòng fstab vào `configs/vmX/fstab-line.txt`.
- **Kiểm tra:** `sudo reboot` → `findmnt /srv/backup` có kết quả; `df -h /srv/backup` đúng dung lượng ổ phụ.
- 📸 `B4-findmnt-after-reboot.png`
- **Xong khi:** mount tồn tại sau reboot trên cả 2 VM. Thêm kiểm tra S1, S2 vào `smoke.sh`.

### B5. Snapshot "base"
- **Người làm:** Lâm Nhật Phong · **Cần trước:** B2–B4
- **Việc:** tắt VM, VirtualBox → Snapshots → Take, tên `B5-base`.
- **Xong khi:** có snapshot trên cả 2 VM.

---

## C. Gia cố bảo mật nền

### C1. UFW
- **Người làm:** Lê Thanh Phong · **Cần trước:** B3
- **Việc:** theo KE_HOACH 6.2 Bước 1. **Thứ tự quan trọng:** mở `2222/tcp` **và** tạm mở `22/tcp` trước khi `ufw enable` (vì SSH chưa đổi cổng). Xóa luật 22 ở bước C2 sau khi đã vào được bằng 2222.
  - VM1 cuối cùng chỉ còn: `2222/tcp`, `80/tcp`, `443/tcp` (mỗi luật có `comment`).
  - VM2 cuối cùng chỉ còn: `2222/tcp from 192.168.56.0/24`.
- **Kiểm tra:** `sudo ufw status verbose` → `Default: deny (incoming), allow (outgoing)`; từ máy thật `nc -zv 192.168.56.10 5432` **bị từ chối/timeout**.
- Lưu output vào `configs/vmX/ufw-status.txt`. Viết sẵn bảng "cổng – dịch vụ – lý do mở – rủi ro – biện pháp giảm rủi ro" cho báo cáo.
- 📸 `C1-ufw-status.png`
- **Xong khi:** đạt kiểm tra; thêm S3 vào `smoke.sh`.

### C2. Gia cố SSH
- **Người làm:** Lâm Nhật Phong · **Cần trước:** B3, C1
- **Việc:** theo KE_HOACH 6.1 Bước 5. File `/etc/ssh/sshd_config.d/00-hardening.conf`. VM1 `AllowUsers sysadmin`; VM2 `AllowUsers sysadmin bkrecv`.
  1. `sudo sshd -t` (không lỗi) → `sudo systemctl restart ssh`.
  2. **Giữ phiên cũ mở**, mở terminal mới thử `ssh web01` (alias đã có `Port 2222`).
  3. Thử `ssh -p 2222 root@192.168.56.10` → phải bị từ chối.
  4. Vào được bằng 2222 rồi mới: `sudo ufw delete allow 22/tcp`.
  5. (Tùy chọn, điểm cộng) Cấu hình `ProxyJump web01` cho `backup01` trong `~/.ssh/config`, chứng minh `ssh backup01` đi qua web01. Nếu làm thì VM1 không được đặt `AllowTcpForwarding no`.
- **Kiểm tra:** `sudo sshd -T | grep -Ei '^(port|permitrootlogin|passwordauthentication|pubkeyauthentication|allowusers|maxauthtries)'`.
- Ghi vào báo cáo: lý do từng dòng + đánh đổi của `PasswordAuthentication yes` (KE_HOACH 6.1).
- 📸 `C2-sshd-T.png`, `C2-root-denied.png`
- **Xong khi:** thêm S4 vào `smoke.sh`; copy file cấu hình vào `configs/`.

### C3. fail2ban bảo vệ SSH
- **Người làm:** Lê Thanh Phong · **Cần trước:** C2
- **Việc:** `/etc/fail2ban/jail.local` theo KE_HOACH 6.2 Bước 6 trên **cả 2 VM** (`port = 2222`, `backend = systemd`, `maxretry = 3`, `findtime = 10m`, `bantime = 10m`). **Không** thêm `192.168.56.0/24` vào `ignoreip` (nếu không sẽ không demo ban được từ VM2).
- **Kiểm tra (quy trình demo):**
  1. Từ VM2: `ssh -p 2222 -o PubkeyAuthentication=no -o PreferredAuthentications=password hacker@192.168.56.10` lặp 4 lần, gõ sai.
  2. VM1: `sudo fail2ban-client status sshd` → `192.168.56.20` trong *Banned IP list*.
  3. VM1: `sudo zgrep 'Ban ' /var/log/fail2ban.log | tail -3`.
  4. Gỡ ban: `sudo fail2ban-client set sshd unbanip 192.168.56.20`.
- 📸 `C3-fail2ban-banned.png`
- **Xong khi:** ban + unban làm được; thêm S5.

### C4. auditd
- **Người làm:** Lâm Nhật Phong · **Cần trước:** B1
- **Việc:** `/etc/audit/rules.d/identity.rules` theo KE_HOACH 6.1 Bước 7 (`/etc/passwd -p wa`, `/etc/shadow -p rwa`). `sudo augenrules --load`. Bật khi boot: `sudo systemctl enable auditd`.
- **Kiểm tra:** `sudo cat /etc/shadow >/dev/null; sudo ausearch -k identity_shadow -i | tail -20` → thấy `type=SYSCALL ... comm="cat" ... auid=sysadmin`. Thử ghi: `sudo useradd testaudit && sudo userdel testaudit` → `sudo ausearch -k identity_passwd -i` có sự kiện.
- Ghi vào báo cáo giải thích các trường: `auid` (user đăng nhập gốc, dù có sudo), `uid`, `comm`, `exe`, `key`.
- 📸 `C4-ausearch-shadow.png`
- **Xong khi:** thêm S6; luật còn sau reboot.

---

## D. Cơ sở dữ liệu PostgreSQL

### D1. Cài và giới hạn localhost
- **Người làm:** Bùi Minh Quân · **Cần trước:** B1
- **Việc:** `sudo apt install -y postgresql`. Sửa `/etc/postgresql/14/main/postgresql.conf`: `listen_addresses = '127.0.0.1'`. `pg_hba.conf`: giữ `local all postgres peer`, `local all all peer`, `host all all 127.0.0.1/32 scram-sha-256`; **xóa/comment** dòng `::1/128` (vì không nghe IPv6) và không có dòng nào cho mạng khác. `sudo systemctl restart postgresql`.
- **Kiểm tra:** `sudo ss -tlnp | grep 5432` → chỉ `127.0.0.1:5432`.
- 📸 `D1-ss-5432.png`
- **Xong khi:** thêm S7; copy 2 file cấu hình (hoặc phần đã sửa) vào `configs/`.

### D2. DB, role, bảng — `app/schema.sql`
- **Người làm:** Bùi Minh Quân · **Cần trước:** D1
- **Việc:** viết `app/schema.sql` theo KE_HOACH 6.4 Bước 2, với các yêu cầu:
  - Mật khẩu **không** nằm trong file commit. Dùng biến psql: trong file viết `CREATE ROLE notes_user LOGIN PASSWORD :'app_password';` và chạy `sudo -u postgres psql -v app_password='MatKhauManh' -f app/schema.sql`.
  - Thêm 3 dòng dữ liệu mẫu (`INSERT INTO notes (content) VALUES ...`) để demo có dữ liệu.
  - Script phải chạy lại được không lỗi trên máy mới (có thể dùng `DROP DATABASE IF EXISTS` ở đầu cho môi trường thử; ghi rõ trong chú thích).
- **Kiểm tra đặc quyền tối thiểu:**
  ```bash
  PGPASSWORD='MatKhauManh' psql -h 127.0.0.1 -U notes_user -d notesdb -c "SELECT count(*) FROM notes;"          # OK
  PGPASSWORD='MatKhauManh' psql -h 127.0.0.1 -U notes_user -d notesdb -c "CREATE TABLE x(id int);"            # permission denied
  PGPASSWORD='MatKhauManh' psql -h 127.0.0.1 -U notes_user -d postgres -c "CREATE DATABASE hack;"             # permission denied
  ```
- 📸 `D2-least-privilege.png`
- **Xong khi:** 3 lệnh trên cho đúng kết quả.

---

## E. Ứng dụng Node.js + systemd

### E1. Cài Node.js 22 LTS
- **Người làm:** Nguyễn Mạnh Hiền · **Cần trước:** B1
- **Việc:** theo KE_HOACH 6.3 Bước 2 (NodeSource, không dùng `apt install nodejs` mặc định).
- **Kiểm tra:** `node -v` → `v22.x`; `which node` → `/usr/bin/node`.

### E2. Viết ứng dụng — `app/server.js`, `app/package.json`
- **Người làm:** Nguyễn Mạnh Hiền · **Cần trước:** E1, D2
- **Đặc tả API:**
  | Method | Đường dẫn | Vào | Ra (thành công) | Lỗi |
  |---|---|---|---|---|
  | GET | `/health` | — | `200 {"status":"ok"}` | `503 {"status":"db_error"}` nếu DB không phản hồi |
  | GET | `/api/notes` | — | `200 [{"id":1,"content":"...","created_at":"..."}]` | `500` |
  | POST | `/api/notes` | JSON `{"content":"..."}` | `201 {"id":N}` | `400` nếu `content` rỗng/thiếu hoặc dài > 1000 ký tự; `500` |
  | GET | `/` | — | `200` trang HTML đơn giản: danh sách ghi chú + form thêm (gọi 2 API trên bằng `fetch`) | — |
- **Yêu cầu kỹ thuật:**
  - Đọc `DATABASE_URL`, `HOST` (mặc định `127.0.0.1`), `PORT` (mặc định `8000`) từ biến môi trường; **thoát với lỗi** nếu thiếu `DATABASE_URL`.
  - Dùng `pg.Pool`, câu SQL tham số hóa (`$1`).
  - `app.set('trust proxy', 'loopback')` để `req.ip` là IP thật của client (từ `X-Forwarded-For`).
  - Ghi log ra stdout/stderr (`console.log`/`console.error`) — **không** ghi file log riêng (journald thu).
  - Mỗi request log 1 dòng: method, path, status, IP, thời gian xử lý (middleware tự viết, không cần thư viện).
  - Bắt tín hiệu `SIGTERM`: đóng server và `pool.end()` rồi thoát 0 (để `systemctl stop/restart` gọn gàng).
  - Trang `/` phục vụ từ `app/public/index.html` qua `express.static`.
  - Mã nền tham khảo: KE_HOACH 6.3 Bước 3.
- **Kiểm tra trên VM cá nhân:**
  ```bash
  cd app && npm install
  DATABASE_URL='postgresql://notes_user:MatKhauManh@127.0.0.1:5432/notesdb' node server.js
  # terminal khác:
  curl -s localhost:8000/health
  curl -s -X POST localhost:8000/api/notes -H 'Content-Type: application/json' -d '{"content":"test"}'
  curl -s -X POST localhost:8000/api/notes -H 'Content-Type: application/json' -d '{}'      # 400
  curl -s localhost:8000/api/notes
  sudo systemctl stop postgresql; curl -si localhost:8000/health | head -1; sudo systemctl start postgresql  # 503
  ```
- **Xong khi:** tất cả lệnh cho đúng kết quả; commit `package-lock.json`.

### E3. Triển khai lên VM + EnvironmentFile + systemd unit
- **Người làm:** Nguyễn Mạnh Hiền · **Cần trước:** E2
- **Việc:**
  1. User `notesapp` + thư mục (KE_HOACH 6.3 Bước 1).
  2. Chép `app/` vào `/opt/notes-app/`, `sudo npm ci --omit=dev`, đặt quyền `root:notesapp`, `o-rwx`.
  3. Tạo `/etc/notes-app/notes-app.env` (KE_HOACH 6.3 Bước 4), quyền `640 root:notesapp`. Commit bản `notes-app.env.example` với mật khẩu giả.
  4. Tạo `/etc/systemd/system/notes-app.service` (KE_HOACH 6.3 Bước 5). `daemon-reload`, `enable --now`.
- **Kiểm tra:**
  ```bash
  systemctl status notes-app                    # active (running), enabled
  ls -l /etc/notes-app/notes-app.env            # -rw-r----- 1 root notesapp
  sudo -u nobody cat /etc/notes-app/notes-app.env   # Permission denied
  sudo ss -tlnp | grep 8000                     # 127.0.0.1:8000 node
  curl -s 127.0.0.1:8000/health
  sudo kill -9 "$(systemctl show -p MainPID --value notes-app)"; sleep 5
  systemctl status notes-app --no-pager | head -5   # PID mới
  journalctl -u notes-app -n 20 --no-pager          # "status=9/KILL" + "Scheduled restart job"
  ```
- 📸 `E3-status.png`, `E3-env-perms.png`, `E3-auto-restart-journal.png`
- **Xong khi:** thêm S8; copy unit + env.example vào `configs/`.

---

## F. Nginx, 2 virtual host, TLS, fail2ban

### F1. Trang trạng thái tĩnh
- **Người làm:** Lê Thanh Phong · **Cần trước:** A1
- **Việc:** tạo `web/status/index.html` trong repo (tên nhóm, tên máy, danh sách dịch vụ, ngày). Chép lên `/var/www/status/`, chủ `root:root`, quyền 644 (file) / 755 (thư mục).

### F2. Chứng chỉ tự ký
- **Người làm:** Lê Thanh Phong · **Cần trước:** B1
- **Việc:** theo KE_HOACH 6.2 Bước 3 (có SAN cho 2 tên miền). Khóa riêng quyền 600, **không commit**.
- **Kiểm tra:** `openssl x509 -in /etc/ssl/certs/lab-selfsigned.crt -noout -ext subjectAltName` hiện cả 2 tên.

### F3. Nginx reverse proxy + 2 vhost + chuyển hướng HTTPS
- **Người làm:** Lê Thanh Phong · **Cần trước:** E3, F1, F2
- **Việc:** tạo `app.conf`, `status.conf` theo KE_HOACH 6.2 Bước 4; bỏ site `default`; tạo symlink trong `sites-enabled`. Bổ sung:
  - Trong `/etc/nginx/nginx.conf` đặt `server_tokens off;` (ẩn phiên bản — cũng là một mục Lynis/bảo mật).
  - Header bảo mật trong cả 2 vhost HTTPS: `add_header X-Content-Type-Options nosniff;`, `add_header X-Frame-Options DENY;`.
  - Thêm một `server` mặc định cho tên lạ: `listen 443 ssl default_server; server_name _; return 444;` (kèm `ssl_certificate`), và `listen 80 default_server; return 444;` — để truy cập bằng IP/tên lạ không lọt vào app.
- **Kiểm tra (từ VM2 hoặc máy thật):**
  ```bash
  curl -sI -H 'Host: app.lab.local' http://192.168.56.10/                       # 301 Location: https://app.lab.local/
  curl -sk --resolve app.lab.local:443:192.168.56.10 https://app.lab.local/health
  curl -sk --resolve app.lab.local:443:192.168.56.10 https://app.lab.local/api/notes
  curl -sk --resolve status.lab.local:443:192.168.56.10 https://status.lab.local/ | head
  curl -sk https://192.168.56.10/ ; echo "exit=$?"                              # bị đóng kết nối (444)
  ```
  Kiểm tra header chuyển tiếp: `journalctl -u notes-app -n 5` → IP trong log là IP của VM2/máy thật, **không** phải 127.0.0.1.
- 📸 `F3-two-vhosts.png`, `F3-redirect-301.png`, `F3-browser-https.png` (mở trình duyệt máy thật sau khi sửa file hosts)
- **Xong khi:** thêm S9, S10, S11; copy file cấu hình vào `configs/`.

### F4. (Điểm cộng) fail2ban cho tầng web
- **Người làm:** Lê Thanh Phong · **Cần trước:** F3, C3
- **Việc (chọn 1):**
  - Thêm Basic Auth cho `status.lab.local` (`htpasswd` từ gói `apache2-utils`) + bật jail có sẵn `nginx-http-auth`; hoặc
  - Jail tự viết `nginx-notes-abuse`: filter bắt các dòng `POST /api/notes` trả `400` trong `/var/log/nginx/app.access.log`, `maxretry = 10`, `findtime = 1m`.
- **Kiểm tra:** gây lỗi liên tục từ VM2 → `sudo fail2ban-client status <jail>` thấy IP bị ban.
- 📸 `F4-web-jail.png`

---

## G. Nền tảng bộ công cụ opsbox

### G1. `opsbox/lib/common.sh`
- **Người làm:** Hồ Quang Sang · **Cần trước:** A1 · **Hạn:** sớm nhất có thể (cả nhóm phụ thuộc)
- **Việc:** viết theo KE_HOACH 6.5 Bước 1, và bổ sung các hàm:
  | Hàm | Hành vi |
  |---|---|
  | `log LEVEL MSG...` | In `YYYY-mm-dd HH:MM:SS [LEVEL] [script] msg` ra stderr và nối vào `$OPSBOX_LOG`; đồng thời gửi vào journald bằng `logger -t opsbox` |
  | `die MSG` | `log ERROR`, exit 1 |
  | `on_err LINENO` | Lưu `$?` ngay dòng đầu; log dòng lỗi + exit code + lệnh lỗi (`$BASH_COMMAND`) |
  | `require_root` | Không phải root → `die` |
  | `require_cmd CMD...` | Lệnh nào không có (`command -v`) → `die "Thiếu lệnh X"` |
  | `load_conf` | Kiểm tra file đọc được rồi `source` |
  | `send_alert SUBJECT BODY` | Gửi qua `msmtp` tới `$ALERT_TO`; thất bại thì chỉ log ERROR, **không** làm script thoát |
  | `confirm "câu hỏi"` | Hỏi, chỉ trả 0 khi người dùng gõ đúng `YES` |
  | `lock_or_die NAME` | Dùng `flock` trên `/var/lock/opsbox-NAME.lock` để 2 bản backup/restore không chạy cùng lúc |
- **Kiểm tra:** một script thử `source` file này, gọi `false` → thấy log ERROR có số dòng; `shellcheck -x` sạch.
- **Xong khi:** merge vào `main` và báo cả nhóm.

### G2. `opsbox/opsbox.conf.example`
- **Người làm:** Hồ Quang Sang (khung) + Bùi Minh Quân (phần backup) · **Cần trước:** G1
- **Việc:** theo KE_HOACH 6.4 Bước 4, bổ sung các khóa:
  ```bash
  # Chung
  ALERT_TO="email-nhan@gmail.com"
  OPSBOX_STATE_DIR="/var/lib/opsbox"
  # Backup
  DB_NAME="notesdb"
  WEB_PATHS=(/var/www/status /opt/notes-app)
  BACKUP_DIR="/srv/backup"
  BACKUP_KEEP_DAYS=7
  BACKUP_MIN_FREE_MB=500
  REMOTE_HOST="192.168.56.20"; REMOTE_USER="bkrecv"; REMOTE_DIR="/srv/backup/web01"
  REMOTE_SSH_PORT=2222; REMOTE_SSH_KEY="/root/.ssh/backup_key"
  # Health-check
  CPU_LOAD_MAX=2.0
  MEM_USED_MAX_PCT=90
  DISK_USED_MAX_PCT=85
  DISK_PATHS=(/ /srv/backup)
  SERVICES=(nginx notes-app postgresql)
  PORTS=(2222 80 443 8000 5432)
  HEALTH_URL="https://app.lab.local/health"
  # Log rotate
  ROTATE_KEEP=5
  # Deploy
  DEPLOY_SNAPSHOT_DIR="/var/backups/opsbox"
  APP_DIR="/opt/notes-app"
  APP_RELEASES_KEEP=3
  ```
- **Xong khi:** mọi script đọc giá trị từ đây, không hard-code.

### G3. msmtp gửi email
- **Người làm:** Hồ Quang Sang · **Cần trước:** B2 (cần Internet qua NAT)
- **Việc:** tạo Gmail nhóm + App Password; `/etc/msmtprc` theo KE_HOACH 6.5 Bước 2, quyền `600 root:root`. Commit `configs/vm1/etc/msmtprc.example` (mật khẩu giả).
- **Kiểm tra:** `printf 'Subject: test\n\nhello\n' | sudo msmtp $ALERT_TO` → email tới hộp thư; `sudo tail /var/log/msmtp.log` có `exitcode=EX_OK`.
- 📸 `G3-email-received.png`
- **Xong khi:** email thử tới được.

---

## H. Sao lưu & khôi phục

### H1. Chuẩn bị VM2 nhận backup
- **Người làm:** Bùi Minh Quân (cùng Lâm Nhật Phong) · **Cần trước:** B4, C2
- **Việc:** theo KE_HOACH 6.4 Bước 3: user `bkrecv`, thư mục `/srv/backup/web01` (chủ `bkrecv`), khóa `/root/.ssh/backup_key` trên VM1, khóa công khai vào `/home/bkrecv/.ssh/authorized_keys` trên VM2. Thêm `known_hosts` cho root VM1 bằng cách SSH thử một lần.
- (Khuyến nghị) Hạn chế khóa này chỉ dùng cho rsync: trong `authorized_keys` đặt trước khóa `from="192.168.56.10",no-pty,no-agent-forwarding,no-port-forwarding,no-X11-forwarding`.
- **Kiểm tra:** `sudo ssh -p 2222 -i /root/.ssh/backup_key -o BatchMode=yes bkrecv@192.168.56.20 'ls -ld /srv/backup/web01'`.
- **Xong khi:** lệnh trên chạy không hỏi mật khẩu.

### H2. `opsbox/bin/backup.sh`
- **Người làm:** Bùi Minh Quân · **Cần trước:** G1, G2, D2, H1
- **Việc:** theo khung KE_HOACH 6.4 Bước 5, bổ sung:
  - Tham số: `-k NGÀY` (retention), `-n` (không rsync), `-o DIR` (thư mục đích khác, mặc định `$BACKUP_DIR`), `-h/--help`.
  - `lock_or_die backup` để không chạy chồng.
  - Kiểm tra bản dump không rỗng (`[[ -s db.dump ]]`) và kiểm tra lại archive (`tar -tzf "$archive" >/dev/null`) trước khi coi là thành công.
  - Đặt quyền archive `600 root:root` (bản sao lưu chứa dữ liệu nhạy cảm).
  - Kết thúc lỗi ở bất kỳ bước nào → trap gửi `send_alert "Backup THẤT BẠI"`; thành công thì chỉ log (không spam email).
  - Cuối script in 1 dòng tóm tắt: tên file, dung lượng, số bản đã xóa, rsync OK/bỏ qua.
- **Kiểm tra:**
  ```bash
  sudo /opt/opsbox/bin/backup.sh --help
  sudo /opt/opsbox/bin/backup.sh
  ls -l /srv/backup/                                       # backup_YYYYmmdd_HHMMSS.tar.gz, quyền -rw-------
  sudo tar -tzf /srv/backup/backup_*.tar.gz | sort -u      # db.dump, web.tar.gz, SHA256SUMS
  ssh backup01 'sudo ls -l /srv/backup/web01/'             # có cùng file
  # Retention
  sudo touch -d '10 days ago' /srv/backup/backup_20261101_020000.tar.gz
  sudo /opt/opsbox/bin/backup.sh | tail; grep Retention /var/log/opsbox/opsbox.log | tail -2
  # Đĩa đầy (mô phỏng): đặt BACKUP_MIN_FREE_MB rất lớn trong conf → script dừng + có email
  ```
- 📸 `H2-backup-run.png`, `H2-vm2-files.png`, `H2-retention.png`, `H2-disk-full-alert.png`
- **Xong khi:** tất cả kiểm tra đạt; `shellcheck` sạch.

### H3. `opsbox/bin/restore.sh`
- **Người làm:** Bùi Minh Quân · **Cần trước:** H2
- **Đặc tả:**
  - Tham số:
    - `-l` liệt kê bản sao lưu (tên, ngày, dung lượng), mới nhất trước, đánh số.
    - `-f FILE` chọn bản cụ thể; không có `-f` → bản mới nhất.
    - `-r` lấy bản từ VM2 về trước (dùng khi bản cục bộ bị mất) bằng `rsync` ngược chiều.
    - `-c db|web|all` khôi phục phần nào (mặc định `all`).
    - `-y` không hỏi xác nhận; `-h/--help`.
  - Các bước:
    1. `require_root`, `load_conf`, `lock_or_die restore`.
    2. Giải nén archive vào `mktemp -d`; `sha256sum -c SHA256SUMS` — sai thì `die` (không đụng dữ liệu đang chạy).
    3. Nếu không `-y` → `confirm` (gõ `YES`).
    4. **Tự tạo một bản backup an toàn** trước khi ghi đè: gọi `backup.sh -n -o /srv/backup/pre-restore` (để nếu restore nhầm còn quay lại được).
    5. `systemctl stop notes-app`.
    6. DB: `sudo -u postgres pg_restore --clean --if-exists --no-owner --role=postgres -d "$DB_NAME" db.dump`. Nếu DB không tồn tại → tạo trước (`createdb -O postgres`). Sau khi khôi phục, cấp lại quyền cho `notes_user` (chạy phần GRANT của `schema.sql`) để chắc chắn quyền đúng.
    7. Web: `tar -xzf web.tar.gz -C /` rồi đặt lại chủ/quyền (`/opt/notes-app` → `root:notesapp`, `o-rwx`; `/var/www/status` → `root:root`).
    8. `systemctl start notes-app`; chờ tối đa 15 giây cho `/health` trả 200 qua `curl`; không được → log ERROR + `send_alert`.
    9. In tóm tắt: bản đã dùng, số dòng bảng `notes` sau khôi phục.
  - `trap cleanup EXIT` luôn xóa thư mục tạm; nếu lỗi giữa chừng sau bước 5 thì vẫn cố `systemctl start notes-app` trong cleanup.
- **Kiểm tra (đúng kịch bản demo — làm ≥ 3 lần):**
  ```bash
  Q="SELECT count(*), md5(string_agg(id||':'||content, ',' ORDER BY id)) FROM notes;"
  sudo -u postgres psql -d notesdb -Atc "$Q"                     # ghi lại kết quả A
  sudo /opt/opsbox/bin/backup.sh
  sudo -u postgres psql -d notesdb -c "DROP TABLE notes CASCADE;"
  sudo rm -f /var/www/status/index.html
  curl -sk --resolve app.lab.local:443:127.0.0.1 https://app.lab.local/api/notes   # lỗi 500
  sudo /opt/opsbox/bin/restore.sh -y
  sudo -u postgres psql -d notesdb -Atc "$Q"                     # PHẢI = A
  curl -sk --resolve status.lab.local:443:127.0.0.1 https://status.lab.local/ | head -3
  # Kịch bản mất bản cục bộ:
  sudo rm /srv/backup/backup_*.tar.gz && sudo /opt/opsbox/bin/restore.sh -r -y
  ```
- 📸 `H3-before-md5.png`, `H3-destroyed.png`, `H3-restore-run.png`, `H3-after-md5.png`
- **Xong khi:** md5 trước/sau trùng khớp cả 2 kịch bản; Phong, Hiền, Sang, Phong Lê **mỗi người tự chạy restore được 1 lần** (giảng viên có thể bảo bất kỳ ai làm).

---

## I. Deploy an toàn có rollback

### I1. `opsbox/bin/deploy.sh`
- **Người làm:** Nguyễn Mạnh Hiền · **Cần trước:** G1, E3, F3
- **Đặc tả:**
  - Tham số: `-t nginx|app` (bắt buộc), `-s SRC` (bắt buộc — thư mục nguồn, ví dụ `<repo>/configs/vm1/etc/nginx/sites-available` cho nginx, `<repo>/app` cho app), `-n` (dry-run: chỉ in sẽ làm gì), `-h/--help`.
  - `lock_or_die deploy`.
  - **Chế độ `nginx`** (khung KE_HOACH 6.3 Bước 6):
    1. Snapshot `/etc/nginx/sites-available` → `$DEPLOY_SNAPSHOT_DIR/nginx_<ts>/`.
    2. `install -m 644 -o root -g root` các file `.conf` mới.
    3. `nginx -t` → lỗi: rollback, `send_alert`, exit 1.
    4. `systemctl reload nginx`.
    5. Xác nhận: `curl` `/health` qua HTTPS (dùng `--resolve`) và status page đều 200 → lỗi: rollback, `send_alert`, exit 1.
    6. Giữ 5 snapshot gần nhất, xóa cũ hơn.
  - **Chế độ `app`:**
    1. Cấu trúc: `/opt/notes-app/releases/<ts>/` + symlink `/opt/notes-app/current` (lần đầu chạy script tự chuyển cấu trúc cũ sang mới; unit systemd trỏ `WorkingDirectory=/opt/notes-app/current`, `ExecStart=/usr/bin/node /opt/notes-app/current/server.js` — cập nhật file unit trong `configs/` và báo Quân sửa `WEB_PATHS` thành `/opt/notes-app/current` nếu cần).
    2. Chép mã vào release mới (bỏ `node_modules`), `npm ci --omit=dev` trong đó, đặt quyền.
    3. Kiểm tra cú pháp: `node --check server.js` → lỗi: xóa release mới, exit 1 (chưa đụng bản đang chạy).
    4. Ghi nhớ đích cũ của `current`; đổi symlink nguyên tử: `ln -sfn releases/<ts> current.new && mv -T current.new current`.
    5. `systemctl restart notes-app`; chờ tối đa 15 giây `/health` = 200 → lỗi: trỏ `current` về bản cũ, restart, `send_alert`, exit 1.
    6. Giữ `$APP_RELEASES_KEEP` release gần nhất.
- **Kiểm tra (đúng kịch bản demo):**
  ```bash
  # Nginx lỗi cú pháp
  cp -r configs/vm1/etc/nginx/sites-available /tmp/bad && sed -i '0,/;/s/;//' /tmp/bad/app.conf
  sudo /opt/opsbox/bin/deploy.sh -t nginx -s /tmp/bad        # "nginx -t thất bại" → "Rollback" → exit 1
  curl -sk --resolve app.lab.local:443:127.0.0.1 https://app.lab.local/health   # vẫn OK
  # Nginx cú pháp đúng nhưng proxy sai cổng (lỗi chỉ bắt được ở bước xác nhận)
  mkdir -p /tmp/bad2 && cp configs/vm1/etc/nginx/sites-available/*.conf /tmp/bad2/
  sed -i 's/127.0.0.1:8000/127.0.0.1:8999/' /tmp/bad2/app.conf
  sudo /opt/opsbox/bin/deploy.sh -t nginx -s /tmp/bad2       # nginx -t OK, nhưng /health lỗi → rollback
  # App lỗi khi chạy
  cp -r app /tmp/badapp && sed -i '1i throw new Error("boom");' /tmp/badapp/server.js
  sudo /opt/opsbox/bin/deploy.sh -t app -s /tmp/badapp       # /health không lên → trỏ current về bản cũ
  ```
- 📸 `I1-nginx-rollback.png`, `I1-app-rollback.png`, `I1-deploy-ok.png`
- **Xong khi:** cả 3 kịch bản lỗi đều tự rollback và site vẫn chạy.

---

## J. Health-check & cảnh báo

### J1. `opsbox/bin/healthcheck.sh`
- **Người làm:** Hồ Quang Sang · **Cần trước:** G1, G2, G3
- **Đặc tả:**
  - Tham số: `-c LOAD` `-m PCT` `-d PCT` (ghi đè ngưỡng), `-q` (chỉ in khi có lỗi — dùng cho timer), `-A` (không gửi email, chỉ in), `-h/--help`.
  - Kiểm tra theo thứ tự, mỗi mục in một dòng `[OK]` / `[FAIL]` kèm giá trị đo và ngưỡng:
    1. **CPU**: load 1 phút từ `/proc/loadavg` > `CPU_LOAD_MAX` (so số thực bằng `awk`).
    2. **RAM**: % đã dùng = `(MemTotal − MemAvailable) / MemTotal` từ `/proc/meminfo` > `MEM_USED_MAX_PCT`.
    3. **Disk**: mỗi đường dẫn trong `DISK_PATHS`, % dùng từ `df -P` > `DISK_USED_MAX_PCT`.
    4. **Dịch vụ**: mỗi phần tử `SERVICES` — `systemctl is-active --quiet`.
    5. **Cổng**: mỗi phần tử `PORTS` — `ss -tlnH "sport = :$p"` có kết quả.
    6. **HTTP đầu-cuối**: `curl -fsk --max-time 5 --resolve app.lab.local:443:127.0.0.1 "$HEALTH_URL"` (kiểm tra cả chuỗi Nginx → app → DB).
  - Gom lỗi vào mảng. Có lỗi → `log WARN`, exit 1; không lỗi → `log INFO "Tất cả OK"`, exit 0.
  - **Chống spam cảnh báo:** trạng thái lưu ở `$OPSBOX_STATE_DIR/health.state` (`OK` hoặc danh sách lỗi). Gửi email khi: chuyển OK→FAIL; danh sách lỗi thay đổi; hoặc vẫn FAIL sau 60 phút kể từ email trước. Gửi 1 email "ĐÃ HỒI PHỤC" khi FAIL→OK.
  - Nội dung email: hostname, thời gian, danh sách lỗi, gợi ý lệnh xem (`systemctl status X`, `journalctl -u X -n 50`).
- **Kiểm tra:**
  ```bash
  sudo /opt/opsbox/bin/healthcheck.sh                 # tất cả [OK], exit 0
  sudo systemctl stop notes-app
  sudo /opt/opsbox/bin/healthcheck.sh; echo $?        # [FAIL] notes-app, cổng 8000, HTTP → exit 1 + email
  sudo /opt/opsbox/bin/healthcheck.sh                 # chạy lại: KHÔNG gửi thêm email (chống spam)
  sudo systemctl start notes-app
  sudo /opt/opsbox/bin/healthcheck.sh                 # email "ĐÃ HỒI PHỤC"
  sudo /opt/opsbox/bin/healthcheck.sh -d 1            # ép vượt ngưỡng disk
  ```
- 📸 `J1-healthcheck-ok.png`, `J1-healthcheck-fail.png`, `J1-alert-email.png`
- **Xong khi:** đủ kịch bản trên.

---

## K. Xoay vòng log & menu

### K1. `opsbox/bin/logrotate.sh`
- **Người làm:** Hồ Quang Sang · **Cần trước:** G1
- **Đặc tả:** tham số `-f FILE` (mặc định `$OPSBOX_LOG`), `-n N` (mặc định `$ROTATE_KEEP`), `-s KB` (chỉ xoay khi file lớn hơn KB; mặc định 0 = luôn xoay), `-h`. Thuật toán ở KE_HOACH 6.5 Bước 4 (copytruncate). File không tồn tại hoặc rỗng → log INFO "không cần xoay", exit 0. Ghi log từng file đã đổi tên/xóa.
- **Kiểm tra:**
  ```bash
  for i in 1 2 3 4 5 6 7; do echo "dòng $i" | sudo tee -a /var/log/opsbox/opsbox.log >/dev/null; sudo /opt/opsbox/bin/logrotate.sh -n 3; done
  ls -l /var/log/opsbox/        # opsbox.log, .1.gz, .2.gz, .3.gz — KHÔNG có .4.gz
  zcat /var/log/opsbox/opsbox.log.1.gz | tail -2
  ```
- 📸 `K1-logrotate.png`

### K2. `opsbox/menu.sh`
- **Người làm:** Hồ Quang Sang · **Cần trước:** H2, H3, I1, J1, K1 (có thể viết trước với các mục gọi script chưa có → in "chưa sẵn sàng")
- **Đặc tả:** menu như KE_HOACH 6.5 Bước 5, thêm:
  - Tự kiểm tra chạy bằng root (gợi ý `sudo` nếu không).
  - Dòng tiêu đề hiển thị: hostname, giờ, trạng thái nhanh 3 dịch vụ (●xanh/●đỏ dùng `tput` nếu terminal hỗ trợ).
  - Mục 5 (Restore): gọi `restore.sh -l`, cho chọn số thứ tự, rồi gọi `restore.sh -f <file>` (vẫn hỏi `YES`).
  - Mục 1/2 (Deploy): hỏi đường dẫn nguồn, có mặc định.
  - Nhập sai (rỗng, chữ, ngoài phạm vi) → "Lựa chọn không hợp lệ", hiện lại menu.
  - Lỗi của script con → in "Thao tác thất bại (exit N), xem log", **không thoát menu**. Sau mỗi thao tác: "Nhấn Enter để tiếp tục".
  - `Ctrl+C` trong menu → thoát gọn (trap `INT`).
- **Kiểm tra:** thử từng mục; nhập `abc`, `99`, Enter rỗng; cho một script con lỗi (ví dụ restore file không tồn tại) → menu vẫn sống.
- 📸 `K2-menu.png`, `K2-invalid-input.png`

---

## L. Cài đặt bộ công cụ & lập lịch

### L1. `opsbox/install.sh`
- **Người làm:** Hồ Quang Sang · **Cần trước:** G1
- **Đặc tả:** chạy từ repo (`sudo ./opsbox/install.sh`), idempotent (chạy nhiều lần không hỏng):
  1. Chép `menu.sh`, `lib/`, `bin/` → `/opt/opsbox/` (chủ root, `755` cho script, `644` cho lib).
  2. Nếu chưa có `/etc/opsbox/opsbox.conf` → chép từ `.example` (quyền `640`), in nhắc sửa; có rồi thì **không ghi đè**.
  3. Tạo `/var/log/opsbox`, `/var/lib/opsbox`, `/var/backups/opsbox` (quyền 750).
  4. Chép unit trong `opsbox/systemd/` → `/etc/systemd/system/`, `daemon-reload`, `enable --now` 2 timer.
  5. Tạo symlink `/usr/local/sbin/opsbox` → `/opt/opsbox/menu.sh` (gõ `sudo opsbox` là vào menu).
- **Kiểm tra:** chạy 2 lần liên tiếp không lỗi; `sudo opsbox` mở menu.

### L2. systemd timers
- **Người làm:** Bùi Minh Quân (backup) + Hồ Quang Sang (health) · **Cần trước:** H2, J1
- **Việc:**
  - `opsbox-backup.service/.timer` theo KE_HOACH 6.4 Bước 6 (`OnCalendar=*-*-* 02:00:00`, `Persistent=true`).
  - `opsbox-health.service` (`Type=oneshot`, `ExecStart=/opt/opsbox/bin/healthcheck.sh -q`) + `.timer` (`OnBootSec=2min`, `OnUnitActiveSec=5min`).
  - Trong `opsbox-health.service` thêm `SuccessExitStatus=1` để exit code 1 (có lỗi, đã gửi email) không làm unit bị đánh dấu "failed".
  - (Tùy chọn) timer xoay log hằng tuần: `opsbox-logrotate.timer`, `OnCalendar=weekly`.
- **Kiểm tra:** `systemctl list-timers 'opsbox-*'` thấy giờ chạy kế tiếp; `sudo systemctl start opsbox-backup.service && journalctl -u opsbox-backup -n 20`.
- 📸 `L2-list-timers.png`
- **Xong khi:** thêm S12; ghi lịch vào báo cáo.

### L3. shellcheck toàn bộ
- **Người làm:** Hồ Quang Sang (kiểm tra mọi người) · **Cần trước:** H–L
- **Việc:** `shellcheck -x opsbox/menu.sh opsbox/install.sh opsbox/lib/*.sh opsbox/bin/*.sh tests/*.sh 2>&1 | tee docs/shellcheck.txt`. Mỗi `# shellcheck disable=` phải có chú thích lý do. (Tùy chọn) GitHub Action chạy shellcheck mỗi khi có PR.
- **Xong khi:** output rỗng, exit 0; thêm S13; `tests/smoke.sh` chạy **toàn bộ PASS** trên hệ thống chung.

---

## M. Lynis, bằng chứng, báo cáo, đóng gói

### M1. Lynis
- **Người làm:** Lâm Nhật Phong · **Cần trước:** C–L xong trên hệ thống chung
- **Việc:** theo KE_HOACH 6.1 Bước 8. Lưu `docs/lynis-before.txt`, sửa **≥ 3 mục** (ghi mã test, ví dụ `SSH-7408`, `BANN-7126`, `KRNL-6000`, `PKGS-7370`), chạy lại → `docs/lynis-after.txt`. Sau khi sửa, chạy lại `tests/smoke.sh` để chắc không làm hỏng gì (đặc biệt SSH và ProxyJump).
- Bảng cho báo cáo: *Mã test · Gợi ý của Lynis · Đã sửa gì (file nào) · Vì sao*. Điểm Hardening index trước → sau.
- 📸 `M1-lynis-before.png`, `M1-lynis-after.png`

### M2. Gom bằng chứng
- **Người làm:** mỗi người phần mình; Lâm Nhật Phong kiểm danh sách · **Cần trước:** các bước tương ứng
- **Việc:** đối chiếu danh sách 📸 trong tài liệu này với `docs/screenshots/`. Thiếu ảnh nào → chụp lại trên **hệ thống chung** (không dùng ảnh VM cá nhân cho bản cuối).

### M3. README.md
- **Người làm:** Lâm Nhật Phong · **Cần trước:** L3
- **Nội dung bắt buộc (đề Mục 1.3):** hướng đồ án (hệ thống hợp nhất 3 thành phần) · sơ đồ VM + IP + cổng · bảng phân công 5 người · **cách tái tạo** từng bước (B → L, lệnh cụ thể, thứ tự chép file `configs/`, chạy `schema.sql`, `npm ci`, `install.sh`) · cấu trúc repo.
- **Kiểm tra:** một thành viên khác đọc README và dựng lại trên VM cá nhân sạch trong ≤ 2 giờ (làm vào G3 nếu kịp — đây là bằng chứng mạnh nhất cho phần "tái tạo").

### M4. Báo cáo PDF
- **Người làm:** mỗi người viết phần mình; Lâm Nhật Phong ghép · **Cần trước:** M1, M2
- **Việc:** theo KE_HOACH Mục 7.1. Mỗi phần: *làm gì → cấu hình then chốt (trích ngắn + trỏ file trong `configs/`) → bằng chứng (ảnh có chú thích) → giải thích vì sao*. 6–12 trang không kể phụ lục. Có mục **"Vì sao không dùng Let's Encrypt"** (Lê Thanh Phong), **đánh đổi SSH** (Lâm Nhật Phong), **quy trình khôi phục chính xác** (Bùi Minh Quân), **bảng script: mục đích/tham số/xử lý lỗi/cảnh báo** (Hồ Quang Sang + Nguyễn Mạnh Hiền).
- Xuất PDF vào `docs/report/BaoCao.pdf`.

### M5. Đóng gói
- **Người làm:** Lâm Nhật Phong · **Cần trước:** M3, M4
- **Việc:** theo KE_HOACH Mục 7.3 (thêm `web/` và `tests/` vào lệnh `tar`). Giải nén thử ra thư mục trống, kiểm tra: có PDF, có đủ script (shebang + chú thích còn nguyên), có đủ file cấu hình thật, có README, **không** có mật khẩu/khóa riêng (`grep -RIn -i 'password\|BEGIN .*PRIVATE' <thư mục giải nén>` chỉ ra file `.example`/ghi chú).
- **Xong khi:** file `23120321_23120322_23120253_23120337_22120309.tar.gz` sẵn sàng nộp.

---

## N. Tổng duyệt demo

### N1. Chuẩn bị trước buổi demo
- **Người làm:** cả nhóm · **Cần trước:** L3
- [ ] `tests/smoke.sh` toàn PASS.
- [ ] Có ≥ 5 ghi chú trong DB; có ≥ 2 bản backup cũ; 1 file backup "cũ 10 ngày" sẵn để demo retention.
- [ ] Gỡ mọi ban fail2ban (`sudo fail2ban-client unban --all`).
- [ ] Health state reset (`sudo rm -f /var/lib/opsbox/health.state`).
- [ ] Thư mục `/tmp/bad` (cấu hình nginx lỗi) chuẩn bị sẵn.
- [ ] Điện thoại/trình duyệt mở sẵn Gmail nhận cảnh báo.
- [ ] File hosts trên máy demo đã có 2 tên miền.
- [ ] **Snapshot `N1-demo-ready`** cả 2 VM.
- [ ] Một file `docs/demo-commands.md` liệt kê lệnh theo đúng thứ tự KE_HOACH Mục 8 để copy nhanh.

### N2. Tổng duyệt (17/12 và 18/12)
- Chạy toàn bộ kịch bản KE_HOACH Mục 8, bấm giờ (≤ 15 phút). Sau mỗi lần: khôi phục snapshot `N1-demo-ready`.
- Ghi lại bước nào chậm/hỏng → sửa → tổng duyệt lại.
- Sau demo thử: hỏi chéo nhau 10 câu (KE_HOACH Mục 9), mỗi người phải trả lời được ít nhất 2 câu **ngoài** phần mình.

---

## Phụ lục — Thứ tự phụ thuộc & lịch

```
A1 ─┬─ A2
    ├─ G1 ─ G2 ─────────────┬─ H2 ─ H3 ─┐
B1 ─┼─ B2 ─ B3 ─ C1 ─ C2 ─ C3            │
    │        └─ H1 ────────┘             │
    ├─ B4 ─ B5                           ├─ K2 ─ L1/L2 ─ L3 ─ M1 ─ M2/M3 ─ M4 ─ M5 ─ N1 ─ N2
    ├─ C4                                │
    ├─ D1 ─ D2 ─ E2 ─ E3 ─ F3 ─ I1 ──────┤
    ├─ E1 ───────┘   F1,F2 ┘  └─ F4      │
    └─ G3 ─ J1 ──────────────────────────┤
       K1 ───────────────────────────────┘
```

| Mã bước | Người làm | Hạn (theo lịch KE_HOACH Mục 3) |
|---|---|---|
| A1 | Lâm Nhật Phong | đã quá hạn 29/11 → làm ngay |
| A2, G1, G2 (khung) | Hồ Quang Sang | 03/12 |
| B1–B5 (VM cá nhân: mọi người) | Lâm Nhật Phong | 04/12 |
| C1, F1, F2 | Lê Thanh Phong | 05/12 |
| D1, D2 | Bùi Minh Quân | 04/12 |
| E1, E2 | Nguyễn Mạnh Hiền | 05/12 |
| G3, K1 | Hồ Quang Sang | 06/12 |
| C2, C4 (hệ thống chung) | Lâm Nhật Phong | 08/12 |
| C3 | Lê Thanh Phong | 08/12 |
| E3 (hệ thống chung) | Nguyễn Mạnh Hiền | 09/12 |
| F3 | Lê Thanh Phong | 10/12 |
| H1, H2 | Bùi Minh Quân | 11/12 |
| J1 | Hồ Quang Sang | 11/12 |
| I1 | Nguyễn Mạnh Hiền | 12/12 |
| H3 | Bùi Minh Quân | 12/12 |
| K2, L1, L2, L3 | Hồ Quang Sang (+ Quân L2) | 13/12 |
| F4 (tùy chọn) | Lê Thanh Phong | 14/12 |
| M1, M2 | Lâm Nhật Phong (+ mọi người) | 15/12 |
| M3 | Lâm Nhật Phong | 16/12 |
| M4 | mọi người → Lâm Nhật Phong ghép | 17/12 |
| N1, N2 | cả nhóm | 17–18/12 |
| M5 | Lâm Nhật Phong | 19/12 |

> Hạn nộp giả định **20/12/2026**. Nếu hạn thật khác, dời tất cả mốc theo cùng khoảng cách.
