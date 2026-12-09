# Using-LabVIEW-to-monitor-greenhouse-equipment
Sử dụng labview để giám sát thiết bị nhà kính
# 🌱 Smart Greenhouse Monitoring & Control System (ESP32 & LabVIEW v3)

Hệ thống giám sát thông số môi trường và điều khiển tự động nhà kính nông nghiệp tích hợp vi điều khiển **ESP32** và giao diện SCADA/HMI trên **NI LabVIEW** (phiên bản hoàn thiện `nhakinhLabview3.vi`).

---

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
    subgraph SENSORS["Cảm biến đầu vào"]
        DHT["DHT11<br/>(Nhiệt độ & Độ ẩm)"]
        SOIL["Cảm biến độ ẩm đất"]
        GAS["Cảm biến khí Gas"]
        FIRE["Cảm biến lửa (Fire)"]
    end

    subgraph MCU["Tầng điều khiển nhúng"]
        ESP["ESP32<br/>Thu thập dữ liệu & xuất PWM"]
    end

    subgraph HMI["Tầng giám sát & SCADA (PC)"]
        LV["NI LabVIEW<br/>(nhakinhLabview3.vi)"]
    end

    subgraph ACT["Cơ cấu chấp hành"]
        FAN["Quạt thông gió (PWM)"]
        PUMP["Bơm tưới / Còi cảnh báo"]
    end

    DHT & SOIL & GAS & FIRE --> ESP
    ESP <-->|"UART / NI-VISA<br/>([Baudrate: 9600/115200])"| LV
    ESP --> FAN & PUMP
