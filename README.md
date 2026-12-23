<div align="center">

<img width="100%" src="./banner.svg" alt="Nguyễn Ngọc Tú (TUIOT)" />

<br/>

<img src="https://skillicons.dev/icons?i=arduino,cpp,python,html,css,js,matlab,vercel" />

</div>

## ⚡ Về mình

```yaml
Họ tên: Nguyễn Ngọc Tú
Biệt danh: TUIOT
Vai trò: IoT & Embedded Developer
Chuyên ngành: IOT và Trí tuệ nhân tạo ứng dụng
Địa điểm: Thành phố Hồ Chí Minh
Thế mạnh: [Hệ thống nhúng, IoT, Điều khiển tự động, Thị giác máy tính, Ô tô]
```

## 🧠 Kỹ năng

| Lĩnh vực | Công nghệ |
|---|---|
| Vi điều khiển | STM32F407, ESP32, Arduino |
| Truyền thông | MQTT, CAN bus, UART, RFID |
| Điều khiển | PID, Giải thuật di truyền, MATLAB/Simulink |
| AI | YOLO Pose, Python |
| Web | HTML, CSS, JavaScript, SQL, Vercel |

## 🏆 Dự án tiêu biểu

### 🥇 [Lò nhiệt GA-PID](https://github.com/nguyenngoctu30/lo_nhiet)
Giải thuật di truyền tự tìm Kp, Ki, Kd, đánh giá bằng MATLAB rồi nạp xuống STM32. Giám sát thời gian thực qua web.

```mermaid
flowchart LR
  GA[Python GA] <--> M[MATLAB]
  GA -- USB-UART --> S[STM32F407 PID]
  S <--> E[ESP32]
  E <-- MQTT --> W[Web Dashboard]
```

### 🥈 [Theo dõi bánh răng & băng tải](https://github.com/nguyenngoctu30/dem_banh_rang)
Ứng dụng Python có API theo dõi bánh răng, kết hợp ESP32 điều khiển băng tải và tốc độ PWM qua MQTT.

### 🥉 [Cảnh báo té ngã](https://github.com/nguyenngoctu30/canh_bao_te_nga)
Nhận diện tư thế người bằng YOLO Pose, có giao diện web. [Xem demo](https://canh-bao-te-nga.vercel.app)

<details>
<summary><b>📂 Xem thêm dự án</b></summary>
<br/>

| Dự án | Điểm nổi bật |
|---|---|
| [Điểm danh RFID](https://github.com/nguyenngoctu30/diem_danh_asanh) | Thẻ RFID, màn hình TFT, web và cơ sở dữ liệu |
| [Đọc ECU Santa Fe](https://github.com/nguyenngoctu30/hyndai_santafe_2010_tcid) | Giải mã dữ liệu CAN bus, hiển thị 4 LCD |

</details>

## 📊 Hoạt động

<div align="center">

<img width="90%" src="https://github-readme-activity-graph.vercel.app/graph?username=nguyenngoctu30&theme=tokyo-night&hide_border=true" />

<img src="https://streak-stats.demolab.com?user=nguyenngoctu30&theme=tokyonight&hide_border=true" />

</div>
