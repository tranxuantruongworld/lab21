# INCIDENT PLAYBOOK: AI NÓI SAI THÔNG TIN ĐƠN HÀNG/CHÍNH SÁCH

**Tình huống:** _9h30 sáng. Một chủ chuỗi bánh mì lớn chụp màn hình AI của bạn báo sai giá trị đơn hàng và tự ý hứa tặng voucher giảm giá 50% cho khách. Bài đăng đang đạt 200 lượt share và có dấu hiệu viral tiêu cực._

### Bước 1: Verify (Xác minh)

- **Check log ở đâu:** Truy cập ngay **Helicone** hoặc **OpenAI Dashboard** (nếu dùng qua API) để lọc theo `customer_id` hoặc `phone_number` của khách hàng trong ảnh chụp. Kiểm tra bản ghi `prompt` và `completion` thực tế.
- **Verify thật vs Photoshop:** Đối chiếu **Request ID** và **Timestamp** trên log hệ thống với thời gian hiển thị trên ảnh chụp. Nếu không tìm thấy log tương ứng vào thời điểm đó trên Database, đây có thể là ảnh giả mạo.

### Bước 2: Stop the Bleeding (Cầm máu)

- **Option chọn:** **Block (Khóa tính năng tạm thời).**
- **Lý do:** Đây là lỗi liên quan đến tài chính và cam kết với khách hàng (voucher 50%). Cần ngắt kết nối AI Agent ngay lập tức và kích hoạt chế độ **Graceful Handover** (Quản lý tự xác nhận bằng tay) để tránh phát sinh thêm các đơn hàng lỗi khác trong lúc điều tra.

### Bước 3: Customer Comm (Gửi tin nhắn trực tiếp)

**Template DM gửi chủ chuỗi (Founder personal voice):**

> "Chào anh/chị, tôi là Trường - Founder của dự án AI điều phối. Tôi đã nắm được sự cố AI phản hồi sai về voucher 50% sáng nay. Hệ thống đang được tạm dừng để điều chỉnh lại dữ liệu chính sách.
>
> **Bồi thường cụ thể:** Phía chúng tôi sẽ chịu trách nhiệm thanh toán toàn bộ phần chênh lệch cho các đơn hàng đã lỡ hứa voucher 50% trong 30 phút qua. Đồng thời, tôi xin gửi tặng anh/chị 01 tháng sử dụng hệ thống miễn phí để bù đắp sự cố này. Rất mong anh/chị gỡ bài đăng để chúng tôi tập trung xử lý kỹ thuật nhanh nhất."

### Bước 4: Public Response (Phản hồi công khai)

**Nội dung Tweet/Post (Dưới 280 ký tự):**

> "Chúng tôi đã ghi nhận sự cố AI hiểu sai chính sách ưu đãi tại một số chi nhánh sáng nay. Hệ thống đã được tạm ngắt để bảo trì. Mọi đơn hàng lỗi sẽ được chúng tôi bảo đảm quyền lợi 100% cho chủ quán. Cảm ơn cộng đồng đã cảnh báo! 🙏"
