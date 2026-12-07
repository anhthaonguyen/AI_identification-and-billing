# 🛒 AI Product Identification and Automated Billing System
*(Giải Pháp Nhận Diện Sản Phẩm Thông Minh và Tính Tiền Tự Động)*

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1z0PNxumxhJH0yQXnLoK3VeUL1uLlPLcX)
[![Watch Demo on YouTube](https://img.shields.io/badge/YouTube-Demo%20%26%20Presentation-red?logo=youtube)](http://www.youtube.com/watch?v=VphxSK6Uo00)
![YOLOv11](https://img.shields.io/badge/Model-YOLOv11n-blue)
![Roboflow](https://img.shields.io/badge/Dataset-Roboflow-purple)
![Python](https://img.shields.io/badge/Python-3.10+-green)

## 📌 Tổng quan dự án (Project Overview)

**Giải pháp Nhận Diện Sản Phẩm Thông Minh và Tính Tiền Tự Động** là hệ thống ứng dụng Trí tuệ nhân tạo (AI) và Thị giác máy tính (Computer Vision) nhằm tự động hóa quy trình thanh toán tại các cửa hàng bán lẻ và siêu thị mà **không cần quét mã vạch thủ công**.

Khi khách hàng đặt sản phẩm vào khu vực thanh toán, hệ thống sử dụng camera và mô hình nhận diện đối tượng **YOLOv11** để xác định chính xác từng mặt hàng theo thời gian thực, tự động đối chiếu đơn giá từ nhãn sản phẩm, tính toán tổng giá trị hóa đơn và hiển thị chi tiết lên màn hình. Giải pháp giúp rút ngắn thời gian chờ đợi tại quầy, giảm 10–15% chi phí vận hành và nâng cao trải nghiệm mua sắm hiện đại.

---

## 🔗 Liên kết tài nguyên (Resources & Demo)

* 📓 **Source Code & Training Notebook (Google Colab):** [Mở trực tiếp trên Google Colab](https://colab.research.google.com/drive/1z0PNxumxhJH0yQXnLoK3VeUL1uLlPLcX)
* 🎥 **Video Thuyết trình & Demo thực tế (YouTube):** [Xem báo cáo & Demo Webcam tại đây](http://www.youtube.com/watch?v=VphxSK6Uo00)

---

## 🛠️ Công nghệ sử dụng (Tech Stack)

| Thành phần | Công cụ / Công nghệ | Vai trò trong hệ thống |
| :--- | :--- | :--- |
| **Deep Learning Model** | **YOLOv11 (YOLOv11n)** | Kiến trúc mạng tích chập thế hệ mới (tích hợp khối `C3k2`, `SPPF`, `C2PSA`) tối ưu cho nhận diện vật thể thời gian thực trên thiết bị cấu hình vừa phải. |
| **Data Management & Augmentation** | **Roboflow** | Quản lý tập dữ liệu, gán nhãn hộp giới hạn (Bounding Box), chuẩn hóa kích thước ảnh (`640x640`) và tăng cường dữ liệu (Data Augmentation). |
| **Training Environment** | **Google Colab (GPU)** | Môi trường huấn luyện mô hình đám mây với PyTorch và Ultralytics. |
| **Billing & Inference Pipeline** | **Python, OpenCV** | Xử lý luồng ảnh/video/webcam, bóc tách nhãn & đơn giá sản phẩm, tự động tính tổng hóa đơn. |
---
![YOLO Architecture](assets/yolo.png)
![YOLOv11 Benchmark](assets/yolo11.png)
## 📊 Quy trình xây dựng & Dữ liệu (Dataset & Pipeline)

1. **Thu thập dữ liệu (Data Collection):**
   * Thu thập **513 hình ảnh gốc** thuộc **29 danh mục sản phẩm** tiêu dùng phổ biến từ cửa hàng bán lẻ/siêu thị thực tế và nguồn trực tuyến.
   * Đa dạng hóa góc chụp, điều kiện ánh sáng và bố cục sản phẩm.
![Data Collection](assets/Thu%20thập%20dữ%20liệu.png)
2. **Tiền xử lý & Tăng cường dữ liệu (Roboflow):**
   * Gán nhãn 29 lớp sản phẩm kèm thông tin định giá.
   * Resize toàn bộ ảnh về kích thước chuẩn **`640 x 640` pixels**.
   * Áp dụng các kỹ thuật **Data Augmentation** (lật ảnh, xoay, cắt, điều chỉnh độ sáng và độ tương phản), mở rộng quy mô bộ dữ liệu từ **513 lên 988 hình ảnh**.
   * Phân chia tập dữ liệu theo tỷ lệ chuẩn: **70% Train – 20% Validation – 10% Test**.
![Data Preprocessing](assets/Xử%20lý%20dữ%20liệu.png)
3. **Huấn luyện mô hình (Model Training):**
   * Huấn luyện mô hình **YOLOv11n (Nano)** trong **40 epochs** trên Google Colab GPU.
   * Kết quả:
![Training Metrics and Loss](assets/Đánh%20giá.png)
4. **Xây dựng luồng tính tiền tự động (Automated Billing Logic):**
   * Tải trọng số mô hình đã huấn luyện (`best.pt`) và chạy suy luận trên ảnh tĩnh, video hoặc luồng **Webcam trực tiếp**.
   * Trích xuất tên sản phẩm và đơn giá từ các nhãn được nhận diện, đếm số lượng từng mặt hàng và cộng dồn tổng giá trị đơn hàng hiển thị trực quan lên khung hình.
5.  **Xây dựng luồng tính tiền & Tích hợp Webcam (Deployment & Automated Billing)**
   * Cơ chế định giá tự động: Nạp trọng số best.pt và chạy suy luận qua OpenCV. Hệ thống tự động duyệt qua từng Bounding Box, tách chuỗi nhãn theo dấu gạch ngang (label.split("-", 1)) để lấy tên sản phẩm và trích xuất giá trị số trước hậu tố "VND".
   * Hai chế độ xuất hóa đơn:
     Hiển thị trực quan trên khung hình (Visual Overlay): Vẽ khung nhận diện, hiển thị đơn giá từng món và tổng hóa đơn (Total: 33000.0 VND) trực tiếp trên ảnh/video.
     Xuất bảng hóa đơn chi tiết qua Webcam (Real-time Tabular Receipt): Gom nhóm các sản phẩm cùng loại, thống kê số lượng (quantity), đơn giá (price), thành tiền (total_price) và in bảng hóa đơn tổng hợp bằng thư viện tabulate (ví dụ: 3 Hada Labo + 2 Mì Lẩu Nấm = Total: 224,000 VND).

---

## 📈 Kết quả đánh giá mô hình (Model Evaluation)

* **Độ hội tụ & Khả năng tổng quát hóa:** Các đường hàm mất mát (`train/box_loss`, `cls_loss`, `dfl_loss` và `val/loss`) đều giảm đều và tiệm cận sát nhau, chứng tỏ mô hình học ổn định và **không gặp hiện tượng quá khớp (Overfitting)**.
* **Chỉ số độ chính xác:**
  * **Precision & Recall:** Hội tụ ổn định trong khoảng **`0.85 – 0.90`**, cho thấy khả năng phát hiện đúng sản phẩm cao và hạn chế tối đa bỏ sót vật thể.
  * **mAP@50 & mAP@50-95:** Đạt ngưỡng cao từ **`0.85 – 0.90`**, khẳng định độ chính xác cả về phân loại nhãn lẫn định vị khung bao quanh sản phẩm.
* **Kiểm thử thực tế:** Mô hình nhận diện tốt trên cả tập Test, ảnh ngoài tập dữ liệu và video/webcam trực tiếp. Một vài sản phẩm có bao bì tương đồng (như các dòng nước giải khát cùng thương hiệu) có tỷ lệ nhầm lẫn nhẹ (`~0.67` trên Confusion Matrix) và sẽ được cải thiện bằng cách bổ sung thêm mẫu dữ liệu góc nghiêng.

---
