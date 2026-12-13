# Using-LabVIEW-to-monitor-greenhouse-equipment
Sử dụng labview để giám sát thiết bị nhà kính
# 🌱 Smart Greenhouse Monitoring & Control System (ESP32 & LabVIEW v3)

Hệ thống giám sát thông số môi trường và điều khiển tự động nhà kính nông nghiệp tích hợp vi điều khiển **ESP32** và giao diện SCADA/HMI trên **NI LabVIEW** (phiên bản hoàn thiện `nhakinhLabview3.vi`).

---

## 👥 Sinh viên thực hiện

| STT | Họ và tên | GitHub |
|:-:|---|---|
| 1 | Lại Đỗ Minh Quân | [@MinhQuan1411](https://github.com/MinhQuan1411) |
| 2 | Nguyễn Vũ Thanh | [@JustStarbon112](https://github.com/JustStarbon112) |
| 3 | Hồ Ấn Triệu | [@HoAnTrieu](https://github.com/HoAnTrieu) |
| 4 | Nguyễn Thị Thủy Tiên | [@ohgum998-max](https://github.com/ohgum998-max) |

## 📌 1. Tổng quan dự án (Overview)

Dự án giải quyết bài toán theo dõi vi khí hậu nhà kính theo thời gian thực và điều khiển thiết bị chấp hành linh hoạt theo hai chế độ (**Tự động / Thủ công**). Dữ liệu từ các cảm biến môi trường được thu thập tại tầng nhúng (ESP32), truyền về máy tính qua giao tiếp nối tiếp (UART/VISA) để hiển thị trực quan, cảnh báo ngưỡng và lưu trữ dữ liệu trên LabVIEW.

### Tính năng chính (Phiên bản `nhakinhLabview3.vi`)
- **Giám sát đa thông số thời gian thực:** Nhiệt độ, độ ẩm không khí (DHT11), độ ẩm đất, nồng độ khí gas và cảnh báo cháy.
- **Điều khiển thiết bị chấp hành:** Điều khiển tốc độ quạt thông gió bằng xung PWM và hệ thống tưới/cảnh báo dựa trên ngưỡng cài đặt.
- **Hai chế độ vận hành:** Chuyển đổi mượt mà giữa chế độ tự động theo ngưỡng cảm biến (`Auto`) và điều khiển trực tiếp từ giao diện HMI (`Manual`).
- **Nâng cấp ở phiên bản v3 (`nhakinhLabview3.vi`):** `[Điền điểm cải tiến chính so với v1/v2, ví dụ: bổ sung biểu đồ lịch sử, ghi log dữ liệu Excel/TDMS, hoặc tối ưu thuật toán chống nhiễu/cảnh báo]`.

---

## 🏗️ 2. Kiến trúc hệ thống (System Architecture)

```mermaid
flowchart LR
    subgraph SENSORS["🔎 Cảm biến đầu vào"]
        DHT["🌡️ DHT11 · GPIO4<br/>nhiệt độ & độ ẩm"]
        SOIL["🌱 Độ ẩm đất · GPIO34 (ADC)"]
        GAS["🌫️ Khí gas · GPIO19"]
        FIRE["🔥 Cảm biến lửa · GPIO18"]
    end
    subgraph MCU["🎛️ Tầng điều khiển nhúng"]
        ESP["ESP32<br/>thu thập dữ liệu · logic cảnh báo · xuất PWM"]
    end
    subgraph HMI["💻 Tầng giám sát & SCADA (PC)"]
        LV["🧩 NI LabVIEW<br/>nhakinhLabview3.vi"]
    end
    subgraph ACT["⚙️ Cơ cấu chấp hành"]
        FAN["🌀 Quạt PWM · L298N (ENB GPIO5)"]
        FAN12["🌀 Quạt 12 V · GPIO23<br/>bật khi cháy / gas / ẩm > 50 %"]
        BZ["🔊 Còi cảnh báo · GPIO25"]
    end
    DHT & SOIL & GAS & FIRE --> ESP
    ESP -->|"UART / NI-VISA 115200<br/>T · H · G · F · S · P · Q mỗi 200 ms"| LV
    LV -->|"FAN:pwm"| ESP
    ESP --> FAN & FAN12 & BZ

    classDef input fill:#E3F2FD,stroke:#1E88E5,stroke-width:2px,color:#0D47A1
    classDef ctrl fill:#E8F5E9,stroke:#43A047,stroke-width:2px,color:#1B5E20
    classDef comm fill:#FFF8E1,stroke:#F9A825,stroke-width:2px,color:#E65100
    classDef proc fill:#EDE7F6,stroke:#5E35B1,stroke-width:2px,color:#311B92
    classDef store fill:#E0F7FA,stroke:#00ACC1,stroke-width:2px,color:#006064
    classDef out fill:#FFEBEE,stroke:#E53935,stroke-width:2px,color:#B71C1C
    class DHT,SOIL,GAS,FIRE input
    class ESP ctrl
    class LV proc
    class FAN,FAN12,BZ out
    style SENSORS fill:#F8FAFC,stroke:#94A3B8,stroke-width:1px,stroke-dasharray:5 3,color:#334155
    style MCU fill:#F8FAFC,stroke:#94A3B8,stroke-width:1px,stroke-dasharray:5 3,color:#334155
    style HMI fill:#F8FAFC,stroke:#94A3B8,stroke-width:1px,stroke-dasharray:5 3,color:#334155
    style ACT fill:#F8FAFC,stroke:#94A3B8,stroke-width:1px,stroke-dasharray:5 3,color:#334155
```

<sub>🟦 Đầu vào / cảm biến · 🟩 Vi điều khiển / bộ điều khiển · 🟨 Truyền thông · 🟪 Xử lý / AI · 🩵 Lưu trữ / Cloud · 🟥 Đầu ra / cơ cấu chấp hành</sub>

## ⚠️ Nhược điểm

- Toàn bộ mã nguồn (3 bản VI + firmware ESP32) nằm trong `NhaKinh_Labview.zip`, không xem/diff trực tiếp được trên GitHub.
- README còn chỗ giữ chỗ *[Điền điểm cải tiến chính…]* chưa hoàn thiện.
- Cảm biến lửa/gas đọc dạng số (0/1), chưa đo nồng độ; DHT11 sai số lớn (±2 °C, ±5 %RH).
- Đọc DHT lỗi thì gửi `0.00` — LabVIEW không phân biệt được *lỗi cảm biến* với giá trị thật.
- Video thuyết minh 70 MB nằm trong file zip làm repo nặng.

## 🔐 Lỗ hổng còn tồn tại & hướng khắc phục (dành cho người tải về sử dụng)

> Đánh giá tĩnh mã nguồn ngày 13/12/2026. Dự án phục vụ **học tập**, chưa được kiểm thử bảo mật để dùng trong môi trường thật. Nếu tải về sử dụng, hãy đọc bảng dưới và khắc phục các mục 🔴 trước khi triển khai.

| # | Lỗ hổng | Vị trí | Mức | Rủi ro | Cách khắc phục |
|:-:|---|---|:-:|---|---|
| 1 | Không có timeout lệnh | `CodeNew.ino.ino` (`motorPWM` giữ giá trị cuối) | 🟠 Trung bình | Rút cáp/treo LabVIEW thì quạt PWM chạy mãi ở mức cuối | Nếu quá 2–3 s không nhận lệnh thì đưa `motorPWM` về 0 (hoặc chế độ Auto) |
| 2 | Cảnh báo cháy/gas phụ thuộc cảm biến số giá rẻ | `FIRE` GPIO18, `GAS` GPIO19 | 🟠 Trung bình | Báo sai/báo trễ; không phải hệ thống PCCC | Dùng thiết bị báo cháy đạt chuẩn cho nhà kính thật |
| 3 | Điện 12 V cho quạt/bơm gần nước tưới | phần cứng | 🟠 Trung bình | Chập điện, rò điện khi tưới | Dùng hộp kín IP65, cầu chì, tách nguồn 12 V và ESP32 |
| 4 | Lệnh `FAN:<pwm>` qua UART không xác thực | `CodeNew.ino.ino` (`applyCommand`) | 🟡 Thấp | Chương trình nào mở được cổng COM cũng chỉnh được tốc độ quạt (firmware đã giới hạn 0–255 và chống tràn bộ đệm) | Chỉ chạy trên máy tin cậy; thêm checksum vào khung lệnh |

### ✅ Checklist trước khi chạy

- [ ] Giải nén `NhaKinh_Labview.zip`, nạp `CodeNew.ino` (baud 115200) và chọn đúng cổng VISA trong LabVIEW.
- [ ] Thêm timeout lệnh quạt trước khi dùng với thiết bị thật.
