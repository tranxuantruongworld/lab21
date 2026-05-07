**Giả định tài chính để tính Runway:**

- **Burn rate:** 300 triệu VNĐ/tháng (đội ngũ kỹ thuật, vận hành, API). [cite: 336]
- **Doanh thu kỳ vọng:** 2 tỷ VNĐ/tháng.
- **Thiệt hại:** Quy đổi tổng thiệt hại tài chính (mất doanh thu + chi phí cơ hội) chia cho Burn rate.

---

### Bước 1 & 2: Xác định và Viết rủi ro theo công thức

#### 1. Vendor Risk (Rủi ro nhà cung cấp)

- **If:** Nếu Google Maps API thay đổi chính sách giá đột ngột hoặc vượt hạn mức chi phí dự tính cho việc tính toán khoảng cách điều phối giữa các chi nhánh,
- **Then:** Dẫn đến chi phí vận hành hệ thống tăng vọt vượt quá ngân sách duy trì, buộc phải tạm dừng tính năng điều phối thông minh,
- **Leading to:** Thiệt hại tài chính tương đương **1.5 tháng runway**.

#### 2. Customer-facing AI Risk (Rủi ro AI trực diện khách hàng)

- **If:** Nếu AI Voice Agent nhận diện sai phương ngữ Hà Nội hoặc tiếng lóng F&B dẫn đến đặt sai loại bánh hoặc sai địa chỉ giao hàng, 
- **Then:** Dẫn đến tỷ lệ hoàn đơn/hủy đơn tăng cao, gây mất lòng tin từ chủ chuỗi cửa hàng (đối tượng vốn đã hoài nghi về việc giao quyền cho AI),
- **Leading to:** Mất 20% doanh thu tiềm năng và chi phí bồi thường đơn lỗi, tương đương **2 tháng runway**.

#### 3. Founder Bandwidth Risk (Rủi ro năng lực đội ngũ)

- **If:** Nếu Founder tập trung quá nhiều vào việc tinh chỉnh mô hình Gemini 1.5 Flash (Finetuning) mà bỏ qua việc xây dựng kết nối API với Grab/ShopeeFood,
- **Then:** Dẫn đến việc sản phẩm không có dữ liệu thực tế để chạy MVP, chậm tiến độ ra mắt thị trường 3 tháng,
- **Leading to:** Lãng phí lương nhân sự và chi phí cơ hội, tương đương **3 tháng runway**.

---

### Bước 3 & 4: Chấm điểm và Vẽ ma trận rủi ro (Kill Zone)

| Risk                              | Likelihood (1-5) | Impact (1-5) | Score  |
| :-------------------------------- | :--------------: | :----------: | :----: |
| **R1: Vendor (Maps API cost)**    |        3         |      2       |   6    |
| **R2: Customer AI (Voice error)** |        4         |      4       | **16** |
| **R3: Founder (Dev focus)**       |        2         |      5       |   10   |

#### Ma trận 2x2 (Likelihood x Impact)

```text
Impact (tháng runway)
  ^
5 |          [R3]
4 |                    [R2]  <-- KILL ZONE
3 |
2 |    [R1]
1 |_______________________> Likelihood
    1    2    3    4    5
```

---

### Kết luận: Risk nào ở KILL ZONE?

Rủi ro **R2: Customer-facing AI Risk (Lỗi nhận diện giọng nói/đơn hàng)** nằm trong **KILL ZONE**.

- **Lý do:** Đây là rủi ro có khả năng xảy ra cao (do môi trường bếp ồn ào và phương ngữ phức tạp) và tác động trực tiếp đến niềm tin của khách hàng — yếu tố sống còn của dự án theo PRD Day 17 ("Riskiest Assumption").
- **Priority cho Block 3:** Bạn cần tập trung ngay vào cơ chế **Graceful Handover** (chuyển thủ công khi AI không tự tin) để chặn đứng rủi ro này trước khi nó tiêu diệt runway của startup.
