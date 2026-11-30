# SMART ROOM — YoloUNO ESP32-S3 + TinyML + CoreIOT

Đồ án môn Internet of Things — hệ thống phòng thông minh giám sát nhiệt độ, độ ẩm, dự báo bằng TinyML và điều khiển tốc độ quạt. Hệ thống hỗ trợ điều khiển tại thiết bị, giao diện Gateway trên Windows, nền tảng CoreIOT và cập nhật firmware qua Wi-Fi OTA.

> **Phạm vi bàn giao:** T04, T07, T08, T10, T11, T12, T13, T14 (tổng **8,5 điểm element tối đa theo bảng đề**; điểm thực tế do giảng viên đánh giá). **Không triển khai T05, T06, T15.**

## 1. Thành phần phần cứng

| Thành phần              | Vai trò / kết nối                                                                        |
| ----------------------- | ---------------------------------------------------------------------------------------- |
| YoloUNO ESP32-S3        | Vi điều khiển chính, Arduino framework                                                   |
| DHT20                   | Cảm biến nhiệt độ và độ ẩm, I2C, địa chỉ `0x38`                                          |
| LCD 16×2 I2C            | Hiển thị tại thiết bị; địa chỉ được kiểm tra ở phần cứng mẫu là `0x21`                   |
| Module quạt mini OhStem | Điều chỉnh PWM, cắm cổng D4–D3 trên YoloUNO; chân điều khiển firmware là GPIO 6          |
| Cáp USB-C / nguồn USB   | Nạp firmware USB, cấp nguồn; sau khi cấu hình Wi-Fi có thể dùng nguồn USB độc lập để OTA |

I2C trong cấu hình đã thử nghiệm: SDA = GPIO 11, SCL = GPIO 12. Đấu nối phải đúng sơ đồ của board/shield sử dụng thực tế.

## 2. Kiến trúc hệ thống

```mermaid
flowchart TD
  S["DHT20 / LCD / Quạt"] <--> E["YoloUNO ESP32-S3"]
  E <-->|"HTTP LAN: /api/*"| G["Windows Gateway — FastAPI"]
  E <--> W["Web UI trực tiếp trên YoloUNO — T07"]
  G <-->|"MQTT telemetry / RPC"| C["CoreIOT"]
  G <--> L["Gateway UI — T10"]
  C --> D["Dashboard / RuleChain / Notifications"]
```

- **T07 Web Server:** HTTP Server được thực thi **ngay trên YoloUNO** (AP `SmartRoom-YoloUNO` ở `192.168.4.1` hoặc IP STA do router cấp, ví dụ `192.168.1.13`).
- **T08 Local Gateway:** Python/FastAPI chạy trên PC Windows, định kỳ đọc `/api/status` của YoloUNO, chuyển telemetry lên CoreIOT qua MQTT và chuyển RPC từ CoreIOT về HTTP API trên YoloUNO.
- **T10 Gateway UI:** giao diện chạy tại `127.0.0.1:8000`, không phải Web Server nhúng của T07.
- **T11–T13:** Dashboard, RuleChain và Notification Center trên CoreIOT.
- **T14:** PlatformIO nạp chương trình mới qua Wi-Fi bằng giao thức `espota`.

> **Quan trọng:** Bản demo Gateway sử dụng device token MQTT của YoloUNO để CoreIOT điều khiển qua Gateway. Không bật đồng thời MQTT trực tiếp của firmware với Gateway bằng cùng token khi trình diễn, để tránh hai client cùng danh tính và hai nguồn lệnh.

## 3. Cấu trúc dự án

```text
SmartRoom_Final/
├── platformio.ini              # 2 môi trường: esp32s3 (USB), esp32s3_ota (Wi-Fi OTA)
├── src/
│   └── main.cpp                # Firmware YoloUNO: sensor, TinyML, PWM, web, OTA
├── include/
│   └── model_t04.h             # Tham số / mô hình TinyML trên thiết bị
├── gateway/
│   ├── gateway.py              # Local IoT Gateway (FastAPI + MQTT)
│   ├── dashboard.html          # Giao diện Gateway T10
│   ├── requirements.txt        # Python dependencies
│   ├── .env.example            # Cấu hình mẫu
│   └── .env                    # Tạo trên máy người dùng; KHÔNG chia sẻ / commit
└── README.md                   # Thay bằng nội dung tài liệu này nếu cần
```

Các file huấn luyện/đánh giá TinyML (nếu có trong bản nén của nhóm) dùng để giải thích cách tạo `model_t04.h`; không cần chạy lại để demo inference đã nạp trong firmware.

## 4. Cài đặt firmware YoloUNO

### 4.1. Chuẩn bị

1. Cài VS Code và extension **PlatformIO IDE**.
2. Mở thư mục gốc `SmartRoom_Final` (nơi có `platformio.ini`).
3. Cấu hình Wi-Fi, CoreIOT (nếu dùng trực tiếp) và mật khẩu OTA trong `src/main.cpp`. **Không chia sẻ các giá trị bí mật**.
4. Cắm YoloUNO bằng USB-C; kiểm tra cổng COM và nguồn cho quạt.

### 4.2. Build, Upload qua USB

- PlatformIO → **Project Tasks → esp32s3 → Build**.
- PlatformIO → **esp32s3 → Upload and Monitor** (baud `115200`).
- Log mẫu:

```text
=== SMART ROOM: TinyML + CoreIOT + OTA | T14-OTA-PWM-v4 ===
DHT20 initialized
Local WiFi SSID: SmartRoom-YoloUNO
Web Server IP: 192.168.4.1
System ready. TinyML needs 6 full minutes of data.
[OTA] Ready at 192.168.1.13:3232, hostname=smartroom-yolouno
```

IP `192.168.1.13` chỉ là **ví dụ từ lần chạy ngày 30/11/2026**; mỗi lần đổi mạng phải kiểm tra IP mới trong Serial Monitor.

### 4.3. Kiểm tra HTTP API và giao diện nhúng

Trong trình duyệt của máy cùng mạng Wi-Fi:

```text
http://<YOLOUNO_STA_IP>/
http://<YOLOUNO_STA_IP>/api/status
```

Hoặc kết nối Wi-Fi AP `SmartRoom-YoloUNO`, rồi mở `http://192.168.4.1/`.

Ví dụ các trường phản hồi `/api/status`:

```json
{
  "temperature": 31.82,
  "humidity": 59.52,
  "pred_temperature_5m": 31.96,
  "pred_humidity_5m": 60.84,
  "fan": true,
  "fan_speed": 60,
  "mode": "auto",
  "sensor_ok": true,
  "firmware_version": "T14-OTA-PWM-v4"
}
```

Các số trên là **ví dụ lịch sử**, không phải thông số cố định. Hai trường `pred_*` có thể `null` trong \~6 phút đầu sau khi khởi động vì chưa có đủ dữ liệu mẫu.

## 5. TinyML và điều khiển quạt

### T04 — TinyML on-device

Firmware tổng hợp dữ liệu cảm biến thành các cửa sổ thời gian 1 phút. Sau **6 phút đầy đủ** sẽ trả kết quả dự báo **nhiệt độ / độ ẩm sau 5 phút** qua Serial, Web UI, HTTP API và telemetry. Mô hình chạy trên ESP32-S3 bằng các tham số trong `include/model_t04.h`.

Ví dụ Serial:

```text
TinyML +5m: T=32.15 C | H=60.46 %
```

Ảnh dự báo **chứng minh khả năng suy luận**, chưa đủ để khẳng định độ chính xác. Muốn báo cáo sai số phải ghép dự báo tại thời điểm `t` với giá trị thực tại `t+5 phút`, sau đó tính MAE/RMSE.

### AUTO / MANUAL — PWM fan

| Nhiệt độ trong AUTO | PWM mục tiêu |
| ------------------- | -----------: |
| Dưới 28°C           |           0% |
| 28–30°C             |          40% |
| 30–32°C             |          60% |
| 32–35°C             |          80% |
| Từ 35°C             |         100% |

AUTO có vùng ổn định (hysteresis khoảng 0,25°C theo firmware) nhằm hạn chế đổi tốc độ liên tục gần ngưỡng. Trong **MANUAL**, người dùng điều chỉnh PWM qua Web UI, Gateway UI hoặc CoreIOT RPC; mức khác 0 nhưng thấp hơn 40% được nâng lên 40% để hạn chế motor không khởi động.

## 6. Chạy Local IoT Gateway trên Windows — T08 / T10

Mở PowerShell ở thư mục dự án:

```powershell
cd gateway
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
Copy-Item .env.example .env
```

Nếu `.venv` và `.env` đã tồn tại, **không cần tạo lại** hoặc ghi đè.

Chỉnh file `gateway/.env`:

```dotenv
YOLOUNO_BASE_URL=http://192.168.1.13
ENABLE_GATEWAY_COREIOT=true
COREIOT_HOST=app.coreiot.io
COREIOT_PORT=1883
COREIOT_DEVICE_TOKEN=YOUR_PRIVATE_DEVICE_TOKEN
POLL_INTERVAL_SECONDS=5
```

Thay IP bằng IP từ log `[OTA] Ready at ...`. Thay token bằng **Access Token của thiết bị CoreIOT** trên máy bạn, không dán token vào ảnh minh chứng. Nếu chỉ muốn kiểm tra Gateway offline, đặt `ENABLE_GATEWAY_COREIOT=false` để chạy **TEST MODE** (không chuyển tiếp cloud).

Chạy:

```powershell
.\.venv\Scripts\python.exe gateway.py
```

Mở `http://127.0.0.1:8000`. Khi chạy đủ tính năng, UI hiển thị:

```text
YoloUNO: ONLINE
CoreIOT: CONNECTED
```

`127.0.0.1` chỉ truy cập từ chính PC đang chạy Gateway. Để thoát, nhấn `Ctrl+C` trong Terminal.

### API Gateway

| Method | Endpoint         | Mục đích / body                                     |
| ------ | ---------------- | --------------------------------------------------- |
| GET    | `/api/status`    | Trả snapshot, lịch sử sự kiện và trạng thái kết nối |
| POST   | `/api/mode`      | `{"mode":"manual"}` hoặc `{"mode":"auto"}`          |
| POST   | `/api/fan`       | `{"fan":true}` hoặc `{"fan":false}`                 |
| POST   | `/api/fan-speed` | `{"fan_speed":80}` (0–100)                          |

Ví dụ kiểm tra trạng thái bằng PowerShell (khi Gateway đang chạy):

```powershell
Invoke-RestMethod http://127.0.0.1:8000/api/status
```

## 7. CoreIOT — T11 / T12 / T13

### T11 — Dashboard và RPC

Dashboard `smart room` hiển thị:

- Đồng hồ nhiệt độ, độ ẩm.
- Dự đoán TinyML nhiệt độ và độ ẩm +5 phút.
- Time series chart gồm `temperature`, `humidity`, `pred_temperature_5m`, `pred_humidity_5m`.
- Điều khiển quạt ON/OFF, AUTO/MANUAL và slider `fan_speed`.

Luồng RPC (khi sử dụng Gateway Windows): **CoreIOT → MQTT RPC → `gateway.py` → HTTP POST → YoloUNO**. Các method đã triển khai: `setFan`, `setMode`, `setFanSpeed`. Kiểm tra Gateway Events cho dòng `RPC setFanSpeed forwarded to YoloUNO` và quan sát tốc độ quạt thực tế.

### T12 — RuleChain cảnh báo nhiệt độ

RuleChain `SmartRoom_Temperature_RuleChain` xử lý:

1. Đọc `msg.temperature` và kiểm tra là số hợp lệ.
2. Nếu **temperature > 30°C** → tạo/cập nhật Alarm `High Temperature` (severity `Warning`).
3. Nếu **temperature <= 29°C** → đi qua nhánh phục hồi, Clear Alarm.
4. Trong khoảng **(29°C, 30°C]**, giữ trạng thái Alarm trước đó.

Các ngưỡng 30/29°C là hysteresis cho **Alarm**, khác với bảng ngưỡng điều khiển PWM của quạt.

### T13 — Alert Notifications

CoreIOT Notification Center có:

- Rule `SmartRoom_HighTemp_Notification` với Trigger = `Alarm`.
- Template `SmartRoom_HighTemp_Template`.
- Inbox ghi nhận thông báo `High Temperature - Smart Room`, severity `Warning`, nguồn `SmartRoom_YoloUNO` và hướng dẫn kiểm tra thông gió khi vượt 30°C.
- Lịch sử các sự kiện `New alarm` và `Alarm cleared`.

**Phạm vi đã quan sát:** thông báo **trong CoreIOT Notification Inbox**; chưa khẳng định gửi email/SMS/push ngoài nền tảng nếu không có bằng chứng riêng.

## 8. Wi-Fi OTA — T14

`platformio.ini` có hai môi trường:

```ini
[env:esp32s3]
; USB upload

[env:esp32s3_ota]
extends = env:esp32s3
upload_protocol = espota
upload_port = 192.168.1.13
upload_flags =
    --port=3232
    --auth=YOUR_PRIVATE_OTA_PASSWORD
```

`--auth` phải **khớp** `OTA_PASSWORD` trong firmware **đang chạy trên YoloUNO**. Tuyệt đối không lưu mật khẩu thật vào README công khai; nên đổi mật khẩu đã từng chia sẻ khi có dịp nạp firmware mới.

Các bước:

1. Nạp firmware hỗ trợ OTA **lần đầu bằng USB** (`esp32s3`).
2. Đợi Serial thông báo `[OTA] Ready at <IP>:3232`.
3. Đảm bảo PC và YoloUNO cùng LAN, cập nhật `upload_port` đúng IP.
4. Chọn PlatformIO → **esp32s3_ota → Upload**.
5. Kiểm tra log `Uploading: 100%`, `Result attempt 1: 'OK'`, `esp32s3_ota SUCCESS`.
6. Sau khi thiết bị khởi động lại, kiểm tra `http://<IP>/api/status` và `firmware_version`.

Ngày 30/11/2026, nhóm đã chụp kết quả OTA `SUCCESS` khoảng **26,93 giây** và API sau OTA trả về firmware `T14-OTA-PWM-v4`, `sensor_ok=true`. Ảnh này chứng minh update và thiết bị hoạt động sau update; nếu cần chứng minh **thay đổi version**, hãy chụp hai version khác nhau trước/sau một lần OTA riêng.

## 9. Technology Elements&#x20;

| Code     | Yêu cầu                            |    Điểm | Minh chứng chính                                            |
| -------- | ---------------------------------- | ------: | ----------------------------------------------------------- |
| **T04**  | TinyML suy luận trên thiết bị      |     1.0 | Serial `TinyML +5m`, API trả `pred_*`                       |
| **T07**  | On-device Web Server               |     1.0 | Web UI YoloUNO; MANUAL PWM 80%                              |
| **T08**  | Local IoT Gateway                  |     1.0 | Gateway ONLINE/CONNECTED; MQTT publish; RPC forwarded       |
| **T10**  | Gateway Monitoring UI              |     1.0 | Gateway UI, điều khiển PWM và Gateway Events                |
| **T11**  | CoreIOT Dashboard / remote control |     1.0 | Dashboard, timeseries, slider quạt                          |
| **T12**  | CoreIOT RuleChain                  |     1.0 | Sơ đồ RuleChain, điều kiện >30 / <=29, Alarm Active/Cleared |
| **T13**  | Alert Notifications                |     0.5 | Notification Rule và Inbox cảnh báo Smart Room              |
| **T14**  | OTA Firmware Update                |     2.0 | `esp32s3_ota SUCCESS`, `/api/status` sau OTA                |
| **Tổng** | **8 elements**                     | **8.5** | Điểm tối đa theo tiêu chí, không phải điểm chính thức       |

## 10. Xử lý lỗi thường gặp

| Hiện tượng                                | Cách kiểm tra                                                                                                   |
| ----------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| Gateway báo `YoloUNO unavailable`         | Kiểm tra IP STA mới trong Serial, sửa `YOLOUNO_BASE_URL` ở `gateway/.env` rồi restart Gateway                   |
| CoreIOT hiển thị `TEST MODE`              | Kiểm tra `.env` có `ENABLE_GATEWAY_COREIOT=true` và token hợp lệ; restart Gateway                               |
| Gateway không kết nối MQTT                | Kiểm tra Internet, host/port/token; không mở hai MQTT client cùng device token                                  |
| OTA `No response from device` sau auth OK | Kiểm tra PC/YoloUNO cùng LAN, firewall Windows cho cổng callback, IP STA/host IP; dùng USB để khôi phục nếu cần |
| API trả `pred_*: null`                    | Đợi \~6 phút thu thập dữ liệu sau khi khởi động/reboot                                                          |
| Quạt không chạy ở PWM nhỏ                 | Thử 40% trở lên; kiểm tra dây D4–D3, nguồn và chế độ MANUAL                                                     |
| Trình duyệt hiện `Not found`              | Kiểm tra URL phải đúng `/api/status`, không chứa ký tự thừa như `**`                                            |

## 11. Bảo mật và giới hạn

- `gateway/.env` **không được commit**; khi chia sẻ ZIP cần loại bỏ `.env`, credential nhúng trong `main.cpp`, dữ liệu cá nhân và mật khẩu OTA.
- Trang HTTP cục bộ không dùng HTTPS; chỉ chạy trong LAN đáng tin cậy.
- T14 đang xác nhận OTA chạy được, nhưng chưa có hệ thống ký firmware, rollback hoặc cập nhật hàng loạt.
- T04 hiện có minh chứng suy luận; chất lượng dự báo phải được đánh giá riêng bằng dữ liệu thực `t+5 phút` nếu báo cáo độ chính xác.
- Gateway hiện chạy trên máy tính cá nhân và tại `127.0.0.1:8000`, nên PC phải bật để dịch vụ T08/T10 hoạt động.

---

**Phiên bản firmware được ghi nhận:** `T14-OTA-PWM-v4` · **Ngày tổng hợp README:** 30/11/2026.
