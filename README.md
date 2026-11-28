# ESP32-Smart-AI-Bot-Khangniny
Robot trợ lý ảo AI sử dụng ESP32-S3, giao tiếp giọng nói tiếng Việt và thiết kế khung đồng thủ công.
<img width="959" height="500" alt="image" src="https://github.com/user-attachments/assets/d473194b-1fdb-469d-bbe5-f369049608aa" />
## 🔗 Nguồn tham khảo & Nền tảng
* **Firmware & Hướng dẫn nạp ESP32:** [AIBOX Plus](https://ai-box-plus.com/nap-firmware-esp32)
# 🤖 Dự Án Robot Trợ Lý Ảo AI XiaoZhi (Phiên Bản Khung Đồng)

Dự án phát triển robot tự hành giao tiếp giọng nói AI thời gian thực, chế tác thủ công với khung đồng nghệ thuật. Đồ án ứng dụng Kỹ thuật Điều khiển & Tự động hóa.

## 🌟 Tính năng nổi bật
* **Trợ lý ảo:** Nghe và hiểu giọng nói tiếng Việt mượt mà (Tích hợp API AI Cloud).
* **Thị giác động:** Biểu cảm khuôn mặt hoạt hình chạy trên màn hình SPI ST7789 IPS 1.54 inch.
* **Tự hành:** Điều khiển động cơ DC giảm tốc N20 qua mạch L298N mini.
* **Thiết kế cơ khí:** Khung gầm (Chassis) được chế tác 100% thủ công từ thanh đồng 2mm, tối ưu tản nhiệt và mang phong cách Steampunk/Cyberpunk.

## 🛠️ Phần cứng (Hardware)
* **Vi điều khiển:** ESP32-S3 DevKitC (N16R8) - Chạy FreeRTOS đa luồng.
* **Âm thanh:** Micro I2S INMP441 + Bộ khuếch đại MAX98357A.
* **Hiển thị:** Màn hình LCD TFT 1.54" SPI.
* **Động lực:** 2 x Động cơ N20 (5V, 60RPM) + Pin Li-ion 14250.

## 📸 Hình ảnh thực tế


## 💡 Quá trình thực hiện & Thách thức
* **Khó khăn 1:** Hàn thanh đồng 2mm tỏa nhiệt rất nhanh. **Giải pháp:** Sử dụng mỏ hàn Hakko 936 tăng nhiệt độ lên 380°C và mỡ hàn chuyên dụng để ngấu thiếc.
* **Khó khăn 2:** Sụt áp khi động cơ N20 khởi động gây reset ESP32. **Giải pháp:** Bố trí 2 pin Li-ion xả cao và tụ lọc nguồn để gánh dòng tức thời.
