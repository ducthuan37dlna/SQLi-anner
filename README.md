# SQLi_Scanner

![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![HTTP GET/POST](https://img.shields.io/badge/HTTP-GET%20%2F%20POST-2563EB)
![Lab Scope RFC 1918](https://img.shields.io/badge/Scope-RFC%201918-16A34A)
![Offline Tests](https://img.shields.io/badge/Tests-Python%20%2B%20Node-22C55E)

Công cụ viết bằng Python dùng để đo baseline, sàng lọc dấu hiệu SQL Injection và xem báo cáo trực quan trên các ứng dụng web trong môi trường lab (phòng lab SQLite tích hợp sẵn, OWASP Juice Shop, DVWA, Metasploitable 2). Hỗ trợ đầy đủ cả **dòng lệnh (`main.py`)**, **giao diện web cục bộ chạy hoàn toàn ngoại tuyến (`web_ui.py`)**, **nhập request HTTP (`.http`)**, **quét hàng loạt (Batch)** và **so sánh báo cáo (Diff)**.

> [!CAUTION]
> Chỉ sử dụng cho mục đích học tập và kiểm thử trên hệ thống lab bạn có quyền truy cập hợp pháp. Công cụ chỉ gửi HTTP `GET`/`POST` tuần tự trong ngân sách request cố định, không trích xuất dữ liệu CSDL và không tự vượt xác thực.

![Giao diện báo cáo trực quan của SQLi_Scanner](assets/report-overview.png)

---

## Mục lục

1. [Cài đặt môi trường](#1-cài-đặt-môi-trường)
2. [Hướng dẫn mở Lab (Lab cục bộ, Juice Shop, DVWA)](#2-hướng-dẫn-mở-lab)
3. [Hướng dẫn mở và sử dụng Web UI](#3-hướng-dẫn-mở-và-sử-dụng-web-ui)
4. [Hướng dẫn sử dụng CLI (`main.py`)](#4-hướng-dẫn-sử-dụng-cli-mainpy)
5. [Kiến trúc & cơ chế phát hiện](#5-kiến-trúc--cơ-chế-phát-hiện)
6. [Cấu hình phạm vi và cơ chế an toàn](#6-cấu-hình-phạm-vi-và-cơ-chế-an-toàn)
7. [Cấu trúc thư mục](#7-cấu-trúc-thư-mục)
8. [Chạy bộ kiểm thử tự động](#8-chạy-bộ-kiểm-thử-tự-động)

---

## 1. Cài đặt môi trường

Yêu cầu **Python 3.10+** (khuyến nghị kèm **Node.js 18+** nếu muốn chạy thêm bộ kiểm thử giao diện `.cjs`). Dự án chỉ dùng một thư viện Python bên ngoài là `requests`; Web UI và phòng lab cục bộ chạy bằng thư viện chuẩn Python (`http.server`, `sqlite3`) và HTML/CSS/JS/SVG thuần, không cần Internet hay CDN.

```bash
git clone https://github.com/ducthuan37dlna/SQLi-anner.git
cd SQLi-anner

python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Kiểm tra nhanh môi trường sau khi cài:

```bash
python3 main.py --help
python3 web_ui.py --help
```

---

## 2. Hướng dẫn mở Lab

### 2.1. Phòng lab SQLite cục bộ tích hợp sẵn (`lab/lab_server.py`)

Dự án tích hợp sẵn máy chủ lab SQLite trong bộ nhớ (không cần máy ảo, Docker hay Internet), lắng nghe tại `http://127.0.0.1:8080`.

**Bước 1 — Cho phép quét `127.0.0.1` trong `config.py`**:

Mặc định `config.py` chặn loopback (`ALLOW_LOOPBACK = False`) để tránh quét nhầm dịch vụ cục bộ. Khi thực hành với lab trên `127.0.0.1`, mở `config.py` và đặt:

```python
ALLOW_LOOPBACK = True
```

*(Nhớ đổi lại `False` nếu không cần quét loopback nữa.)*

**Bước 2 — Khởi chạy máy chủ lab (mở một terminal riêng)**:

```bash
source .venv/bin/activate
python3 -m lab.lab_server
```

Máy chủ mặc định chạy tại `http://127.0.0.1:8080`. Truy cập `http://127.0.0.1:8080/` để xem danh sách 12 endpoint thử nghiệm:

| Endpoint | Mục đích kiểm thử |
| --- | --- |
| `GET /lab/query?id=1` | SQLi cơ bản qua tham số query |
| `GET /lab/safe?id=1` | Endpoint đối chứng an toàn (parameterized query) |
| `GET /lab/juiceshop?q=apple` | Mô phỏng ngữ cảnh lồng hai ngoặc `paren2` kiểu Juice Shop |
| `GET /lab/header` | Chèn qua HTTP header (`header:X-Forwarded-For` hoặc header tùy chỉnh) |
| `GET/POST /lab/form` | Form POST kèm CSRF token ẩn (`user_token`) |
| `GET/POST /lab/csrf-rotate` | Form POST xoay vòng CSRF token dùng một lần (`--csrf-rotate`) |
| `POST /lab/json/nested` | JSON lồng nhau dùng JSON Pointer (`jsonptr:/...`) |
| `POST /lab/json/array` | JSON root array (`jsonptr:/0/id`) |
| `POST /lab/multipart` | Multipart form-data kèm trường văn bản và tệp đính kèm |
| `GET /lab/cookie` | Chèn qua cặp `pref_id` trong header `Cookie` (`cookie:pref_id`) |
| `GET /lab/users/<id>/profile` | Chèn qua phân đoạn đường dẫn URL (`path:2`) |
| `GET /lab/timing?id=1` | Mù thời gian dùng hàm `SLEEP` SQLite (chặn trần 1,2s cho nhóm `timing`) |

Các tệp request mẫu đi kèm nằm trong `lab/requests/`:
- `lab/requests/nested_json.http`
- `lab/requests/root_array.http`
- `lab/requests/multipart_upload.http`
- `lab/requests/batch_demo.json`

### 2.2. Mở lab OWASP Juice Shop bằng Docker

OWASP Juice Shop dùng Node.js + SQLite và mặc định lắng nghe cổng `3000`. Nên ánh xạ sang cổng `8080` để khớp `ALLOWED_PORTS = (80, 443, 8080)` trong `config.py`:

```bash
docker run -d --name sqli-juice-shop -p 8080:3000 bkimminich/juice-shop
```

Nếu bạn giữ nguyên cổng `3000` (`-p 127.0.0.1:3000:3000`), hãy bổ sung `3000` vào `ALLOWED_PORTS` và đặt `ALLOW_LOOPBACK = True` trong `config.py`.

Quét thử endpoint tìm kiếm sản phẩm của Juice Shop bằng CLI:

```bash
python3 main.py \
  --url "http://127.0.0.1:8080/rest/products/search?q=apple" \
  --params q \
  --dbms sqlite \
  --context paren2 \
  --max-requests 300 \
  --verbose
```

Dừng hoặc xóa container sau khi thực hành:

```bash
docker stop sqli-juice-shop && docker rm sqli-juice-shop
```

### 2.3. Chuẩn bị lab DVWA / Metasploitable 2 (có đăng nhập)

Với các máy lab trong mạng nội bộ RFC 1918 (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`) yêu cầu cookie phiên như DVWA, lưu cookie vào tệp riêng để tránh lộ trong lịch sử shell:

```bash
printf 'PHPSESSID=<session_id>; security=low' > cookie.txt
chmod 600 cookie.txt
```

*(Tệp `cookie.txt` đã được khai báo trong `.gitignore` để tránh đưa nhầm lên Git.)*

---

## 3. Hướng dẫn mở và sử dụng Web UI

### 3.1. Khởi chạy máy chủ Web UI

Mở terminal mới (giữ nguyên terminal đang chạy lab nếu dùng lab cục bộ):

```bash
source .venv/bin/activate
python3 web_ui.py
```

Mặc định máy chủ mở tại `http://127.0.0.1:8765`, tự mở trình duyệt và đọc/lưu báo cáo trong thư mục `results/`.

Các tùy chọn dòng lệnh của `web_ui.py`:

```bash
python3 web_ui.py --host 127.0.0.1 --port 8765 --output-dir ./results --no-open --verbose
```

| Tùy chọn | Mặc định | Ý nghĩa |
| --- | --- | --- |
| `--host` | `127.0.0.1` | Địa chỉ lắng nghe (khuyến nghị giữ loopback cục bộ) |
| `--port` | `8765` | Cổng HTTP của Web UI |
| `--output-dir` | `results/` | Thư mục lưu và đọc lịch sử báo cáo JSON/CSV |
| `--no-open` | `False` | Không tự động mở trình duyệt khi khởi động |
| `--verbose` | `False` | In log debug ra `stderr` |

### 3.2. Màn hình Báo cáo trực quan (`http://127.0.0.1:8765/?view=report`)

- **Lịch sử & bộ lọc**: Tự động nạp báo cáo mới nhất trong `results/`, hỗ trợ tìm nhanh theo tên tệp/URL và lọc theo trạng thái (`likely`, `potential`, `not_detected`, `inconclusive`, `not_tested`).
- **Mở JSON cục bộ**: Bấm nút **Mở JSON** để xem bất kỳ tệp báo cáo `.json` nào trên máy (giới hạn 5 MiB, tự che header nhạy cảm khi hiển thị).
- **So sánh 2 báo cáo (Diff)**: Mở khung **So sánh 2 báo cáo (Diff)**, chọn báo cáo gốc (`base`) và báo cáo đích (`target`) để xem ngay bảng tham số thay đổi (`regressed`, `resolved`, `unchanged`, `added`, `removed`) và chênh lệch `baseline.median_time`.
- **Biểu đồ & bảng quan sát**:
  - 2 biểu đồ SVG tương tác (độ dài phản hồi so với dải ±3% baseline, và độ trễ so với ngưỡng timing); bấm vào cột để nhảy thẳng xuống dòng quan sát tương ứng, có nút **Phóng to** và **Tải SVG**.
  - Bảng quan sát chi tiết hỗ trợ lọc theo kỹ thuật (`error`, `probe`, `custom`, `boolean`, `union`, `timing`), mở rộng từng dòng để xem `response_excerpt`, đối chiếu Request/Response đã che bí mật và phần mô tả CWE-89 + khuyến nghị khắc phục.
  - Hỗ trợ tải tệp gốc `.json`/`.csv` và nút **In báo cáo**.

![Bảng quan sát chi tiết và bằng chứng](assets/evidence-inspector.png)

### 3.3. Màn hình Chạy quét mới (`http://127.0.0.1:8765/?view=scan`)

1. **Quét đơn — Nguồn thủ công**:
   - Dán URL lab vào ô nhập (giao diện tự tách các tham số query thành hộp chọn allowlist).
   - Chọn phương thức (`GET`/`POST`), vị trí chèn (`query`, `form`, `json`, `jsonptr`, `multipart`, `header`, `cookie`, `path`), kiểu body (`form`/`json`/`multipart`), hồ sơ DBMS, ngữ cảnh payload (`auto`, `single_quote`, `paren2`, `like`, `order_by`, `in_clause`...).
   - Có thể bật **Chỉ chạy thử baseline (Dry-run)**, nhập tên trường CSRF, bật **Xoay vòng CSRF cho mỗi POST**, nạp cookie (chọn tệp từ máy, dùng `cookie.txt` sẵn có hoặc dán vào ô ẩn) và thêm payload tùy chỉnh.
2. **Quét đơn — Nhập request HTTP (`.http`)**:
   - Đổi nguồn sang **Nhập request HTTP**, chọn tệp `.http` (tối đa 32 KiB), chọn scheme (`http`/`https`) nếu request dùng origin-form.
   - Bấm **Xem trước** (phân tích ngoại tuyến qua `/api/request/preview`, không gửi mạng), kiểm tra cấu trúc đã lọc bí mật rồi tự chọn điểm chèn trong allowlist trước khi bấm chạy.
3. **Quét hàng loạt (Batch)**:
   - Ở panel **Quét hàng loạt (Batch)**, nhập danh sách mục tiêu (mỗi dòng `URL|params` hoặc JSON), đặt tổng ngân sách và ngân sách từng mục tiêu, bấm chạy để theo dõi tiến độ từng mục tiêu, hủy giữa chừng hoặc mở trực tiếp từng báo cáo con.

![Giao diện khởi chạy phiên quét mới](assets/scan-runner.png)

---

## 4. Hướng dẫn sử dụng CLI (`main.py`)

### 4.1. Luồng 2 bước chuẩn (Dry-run trước, quét đầy đủ sau)

**Bước 1 — Đo baseline bằng `--dry-run`** (kiểm tra kết nối, phạm vi IP/cổng, cookie và độ ổn định trang):

```bash
python3 main.py \
  --url "http://127.0.0.1:8080/lab/query?id=1" \
  --params id \
  --dry-run --verbose
```

**Bước 2 — Chạy quét đầy đủ** (bỏ `--dry-run`):

```bash
python3 main.py \
  --url "http://127.0.0.1:8080/lab/query?id=1" \
  --params id \
  --verbose
```

Báo cáo tự động lưu thành cặp `results/scan_<timestamp>.json` và `results/scan_<timestamp>.csv`.

### 4.2. Các kịch bản CLI thường dùng

**1. Quét form POST kèm CSRF token và xoay vòng CSRF (`--csrf-rotate`)**:

```bash
python3 main.py \
  --url "http://127.0.0.1:8080/lab/csrf-rotate" \
  --method POST \
  --content-type form \
  --data "id=1&Submit=Submit" \
  --params form:id \
  --csrf-field user_token \
  --csrf-rotate \
  --max-requests 300
```

**2. Quét JSON lồng nhau và JSON root array bằng JSON Pointer (`jsonptr`)**:

```bash
# JSON lồng nhau
python3 main.py \
  --url "http://127.0.0.1:8080/lab/json/nested" \
  --method POST \
  --json-data '{"users":[{"id":1}],"enabled":true}' \
  --params 'jsonptr:/users/0/id'

# JSON root là mảng
python3 main.py \
  --url "http://127.0.0.1:8080/lab/json/array" \
  --method POST \
  --json-data '[{"id":1}]' \
  --params 'jsonptr:/0/id'
```

**3. Quét Multipart, Header, Cookie và Path segment**:

```bash
# Multipart
python3 main.py --url "http://127.0.0.1:8080/lab/multipart" \
  --method POST --content-type multipart --data "id=1&note=demo" --params multipart:id

# Header
python3 main.py --url "http://127.0.0.1:8080/lab/header" \
  --header "X-Forwarded-For: 127.0.0.1" --params header:X-Forwarded-For

# Cookie
python3 main.py --url "http://127.0.0.1:8080/lab/cookie" \
  --header "Cookie: pref_id=1; theme=dark" --params cookie:pref_id

# Path segment (chỉ số bắt đầu từ 0: /lab/users/1/profile -> path:2 là "1")
python3 main.py --url "http://127.0.0.1:8080/lab/users/1/profile" \
  --params path:2
```

**4. Nhập request HTTP từ tệp `.http` (xem trước ngoại tuyến rồi mới quét)**:

```bash
# Bước 1: Xem trước cấu trúc (không gửi mạng)
python3 main.py \
  --request-file ./lab/requests/nested_json.http \
  --request-scheme http \
  --preview-request

# Bước 2: Chạy quét điểm chèn đã chọn
python3 main.py \
  --request-file ./lab/requests/nested_json.http \
  --request-scheme http \
  --params 'jsonptr:/users/0/id'
```

**5. Dùng payload tùy chỉnh (`--payload-file`)**:

```bash
python3 main.py \
  --url "http://127.0.0.1:8080/lab/query?id=1" \
  --params id \
  --payload-file ./payloads.json
```

*(Tệp JSON dạng `["1'", "1' OR '1'='1"]` hoặc `{"payloads": [...]}`; tối đa 50 payload, mỗi payload tối đa 200 ký tự.)*

**6. Quét hàng loạt (`--batch-file`)**:

```bash
python3 main.py \
  --batch-file ./lab/requests/batch_demo.json \
  --batch-max-requests 600
```

**7. So sánh 2 báo cáo JSON hoàn toàn ngoại tuyến (`--diff`)**:

```bash
python3 main.py --diff results/scan_before.json results/scan_after.json
```

### 4.3. Toàn bộ tùy chọn dòng lệnh của `main.py`

<details>
<summary>Mở bảng đầy đủ 27 tùy chọn CLI và mã thoát</summary>

| Tùy chọn | Mặc định | Ghi chú |
| --- | --- | --- |
| `--url` | *(bắt buộc nếu không có `--request-file`)* | URL mục tiêu (kèm query string nếu chèn ở `query`) |
| `--params` | *(bắt buộc khi quét)* | Allowlist điểm chèn, cách nhau bởi dấu phẩy (`id`, `form:id`, `jsonptr:/a/0`, `header:X-Test`, `cookie:pref_id`, `path:2`) |
| `--method` | `GET` | Phương thức HTTP (`GET`, `POST`) |
| `--location` | `query` | Vị trí chèn mặc định cho tên trần (`query`, `form`, `json`, `jsonptr`, `multipart`, `header`, `cookie`, `path`) |
| `--content-type` | `form` (hoặc `json` khi có `--json-data`) | Kiểu body POST (`form`, `json`, `multipart`) |
| `--data` | — | Body POST dạng form (`id=1&Submit=Submit`) hoặc JSON |
| `--json-data` | — | Body POST JSON object/array (hỗ trợ lồng nhau) |
| `--header` | — | Header bổ sung dạng `NAME: VALUE` (lặp lại được nhiều lần) |
| `--csrf-field` | — | Tên hidden input chứa CSRF token cần tự đọc trước khi quét |
| `--csrf-rotate` | `False` | Tự lấy CSRF token mới trước mỗi request POST |
| `--request-file` | — | Nhập 1 request HTTP/1.x từ tệp (tối đa 32 KiB) |
| `--request-scheme` | — | Scheme `http`/`https` bắt buộc khi request dùng origin-form |
| `--include-request-credentials` | `False` | Xác nhận giữ Cookie/Authorization/API-key trong request nhập (`Proxy-Authorization` luôn bị loại) |
| `--preview-request` | `False` | Xem cấu trúc request đã lọc ngoại tuyến, không gửi mạng |
| `--dbms` | `auto` | Hồ sơ DBMS (`auto`, `mysql`, `postgresql`, `mssql`, `sqlite`, `oracle`) |
| `--context` | `auto` | Ngữ cảnh payload (`auto`, `single_quote`, `double_quote`, `numeric`, `paren`, `paren2`, `like`, `order_by`, `in_clause`) |
| `--payload-file` | — | Tệp JSON chứa payload tùy chỉnh (tối đa 50 payload, 200 ký tự/payload) |
| `--cookie-file` | — | Tệp cookie phiên (`chmod 600`) hoặc `-` để đọc từ `stdin` |
| `--batch-file` | — | Tệp JSON manifest hoặc danh sách `URL\|params` cho quét hàng loạt |
| `--batch-max-requests` | `2000` | Trần tổng request cho cả phiên batch |
| `--diff` | — | So sánh ngoại tuyến 2 báo cáo JSON (`--diff BASE TARGET`) |
| `--delay` | `0.3` | Độ trễ giữa các request (giây; không áp dụng cho `timing`) |
| `--timeout` | `10.0` | Timeout mỗi request (giây) |
| `--max-requests` | `300` | Ngân sách request tối đa cho một phiên quét |
| `--output-dir` | `results/` | Thư mục xuất báo cáo JSON/CSV |
| `--dry-run` | `False` | Chỉ đo baseline rồi dừng |
| `--verbose` | `False` | In log `DEBUG` ra `stderr` (song song ghi `logs/scanner.log`) |

**Mã thoát**:
- `0`: Hoàn tất (kể cả khi chạm trần ngân sách và đã xuất phần kết quả thu được).
- `2`: Sai tham số đầu vào hoặc URL nằm ngoài phạm vi lab cho phép.
- `3`: Đo baseline thất bại (lỗi mạng, hết ngân sách hoặc bị chuyển hướng về trang đăng nhập).

</details>

---

## 5. Kiến trúc & cơ chế phát hiện

```mermaid
flowchart LR
    Entry["CLI (main.py) / Web UI (web_ui.py)"] --> Intake["Intake & HTTP Import (offline)"]
    Intake --> Scope["Scope Guard (RFC 1918 / CIDR / Port)"]
    Scope --> Tpl["RequestTemplate (GET/POST, JSON/Multipart, CSRF)"]
    Tpl --> Req["Sequential Budgeted Requester"]
    Req --> Base["Multi-sample Baseline"]
    Base -->|dry-run| Stop["Trả kết quả baseline"]
    Base -->|full| Checks["error -> probe -> custom -> boolean -> union -> timing"]
    Checks --> Detect["Normalizer & 5-State Detector + WAF signal"]
    Detect --> Out["JSON / CSV / Batch / Diff (results/)"]
    Out -.-> Entry
```

### 6 nhóm kiểm tra tuần tự

| Nhóm | Điều kiện chạy | Cách hoạt động |
| --- | --- | --- |
| `error` | Luôn chạy | Gửi payload gây lỗi cú pháp theo DBMS/ngữ cảnh; chuẩn hóa bỏ payload phản chiếu rồi so regex 5 DBMS (`mysql`, `postgresql`, `mssql`, `sqlite`, `oracle`), bỏ qua lỗi đã có ở baseline |
| `probe` | Luôn chạy | Gửi probe thăm dò xác thực / nhiều câu lệnh; chỉ ghi nhận khi phát sinh lỗi SQL mới hoặc lệch baseline |
| `custom` | Khi có payload tùy chỉnh | Gửi tối đa 50 payload người dùng nhập trong cùng ngân sách, chấm qua lỗi SQL mới |
| `boolean` | `is_stable=True` | Gửi cặp Đúng/Sai qua 2 vòng theo ngữ cảnh; đối chiếu độ tương đồng nội dung, mã HTTP và độ dài văn bản hiển thị (`text_content`) riêng từng `case_id` |
| `union` | `is_stable=True` | Dò `1..MAX_UNION_COLUMNS` cột bằng canary tĩnh `ztrongz_canary_9f2a` (hỗ trợ `'`, số, `'))` kiểu Juice Shop và `FROM dual` cho Oracle) |
| `timing` | `is_stable=True` | Gửi cặp probe ngủ (`SLEEP(1)`, `SLEEP(3)` theo DBMS), 3 lần mỗi mức (`retry=False`, `delay=0`), so với `median + 5 * max(MAD, 0.001) + 0.75s` và độ chênh vi sai; chỉ kết luận giám sát tối đa `potential` |

### Phân loại 5 trạng thái

- **`not_tested`**: Chưa thu được quan sát nào cho điểm chèn.
- **`inconclusive`**: Baseline không ổn định và không xuất hiện lỗi SQL mới.
- **`not_detected`**: Baseline ổn định, không có tín hiệu bất thường.
- **`potential`**: Có tín hiệu đơn lẻ/chưa đủ nhất quán hoặc chỉ có cảnh báo độ trễ `timing`.
- **`likely`**: Baseline ổn định và có tín hiệu mạnh (lỗi SQL mới cùng DBMS ở `>= 2` ca, hoặc 1 ca Boolean nhất quán 100% qua `>= 2` vòng, hoặc canary `UNION` khớp gọn `<= 3` mức cột). Luôn đi kèm ghi chú `manual verification required`.

---

## 6. Cấu hình phạm vi và cơ chế an toàn

Toàn bộ giới hạn nằm trong [`config.py`](config.py) và áp dụng thống nhất cho cả CLI lẫn Web UI:

- **Rào chắn phạm vi**: Chỉ cho phép dải IP nội bộ RFC 1918 (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`), cổng `80, 443, 8080`, tắt proxy môi trường (`trust_env=False`), phân giải DNS để đối chiếu CIDR và chặn redirect ra ngoài phạm vi (hỗ trợ `Location` tương đối).
- **Bảo vệ dữ liệu nhạy cảm**: Tự động che `Cookie`, `Set-Cookie`, `Authorization`, `X-Api-Key` và giá trị bí mật đã biết thành `***REDACTED***` trong log, báo cáo JSON/CSV và preview; vô hiệu hóa CSV Formula Injection; không lưu toàn bộ HTML gốc mà chỉ lưu `body_hash` (SHA-256) và `response_excerpt` ngắn.
- **Bảo vệ Web UI**: Mặc định chỉ bind `127.0.0.1`, giới hạn JSON body `64 KiB`, cấm khóa JSON trùng và số `NaN`/`Infinity`, chặn Path Traversal ngoài `results/`, gắn các header `Content-Security-Policy`, `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`.

---

## 7. Cấu trúc thư mục

```text
SQLi_Scanner/
├── main.py              # Điểm vào CLI
├── web_ui.py            # Điểm vào Web UI cục bộ
├── config.py            # Phạm vi lab, ngân sách, ngưỡng phát hiện, regex DBMS/WAF
├── requirements.txt     # Thư viện phụ thuộc (requests)
├── core/                # scope, parser, target, body, http_import, intake, payloads, redaction, requester, baseline, batch, models
├── checks/              # cases + 6 module kiểm tra (error, probe, custom, boolean, union, timing)
├── analyzer/            # normalizer (lọc nhiễu động) + detector (phân loại 5 trạng thái, trích evidence, WAF)
├── reports/             # report (xuất JSON/CSV, redaction, chống CSV injection) + diff (so sánh ngoại tuyến)
├── lab/                 # Máy chủ lab SQLite cục bộ 12 endpoint + 4 request fixture mẫu
├── web/                 # server.py, service.py và frontend thuần trong web/static/
├── tests/               # Bộ kiểm thử hồi quy Python (unittest) & JS (Node) kèm runner chặn mạng ngoài
├── assets/              # Ảnh minh họa giao diện cho README
├── results/             # Nơi lưu báo cáo JSON/CSV
└── logs/                # Nhật ký thực thi (scanner.log)
```

---

## 8. Chạy bộ kiểm thử tự động

Chạy toàn bộ bộ kiểm thử Python ngoại tuyến (tự chặn kết nối ngoài loopback và DNS ngoài localhost) và bộ kiểm thử giao diện JavaScript:

```bash
python3 -B -m tests.run_offline
node --test tests/*.test.cjs
```
