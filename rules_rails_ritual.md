Rủi ro lớn nhất được chọn: **Mô hình AI bị trễ hoặc nghẽn mạng trong giờ cao điểm (Latency/Timeout > 10s)**, dẫn đến tê liệt hệ thống nhận đơn và gây mất doanh thu ngay lập tức[cite: 332].

---

# QUẢN TRỊ RỦI RO STARTUP AI: ĐIỀU PHỐI VẬN HÀNH F&B

### R1 — RULES (Quy tắc)

- **Cấm cụ thể:** Tuyệt đối không được để AI xử lý đơn hàng đơn lẻ vượt quá 10 giây mà không có phản hồi cho khách hàng/hệ thống[cite: 332].
- **Giải pháp thay thế (Allowed alternative):** Kích hoạt ngay lập tức hệ thống logic dựa trên quy tắc (Rule-based) để xử lý các đơn hàng tiêu chuẩn mà không cần qua LLM[cite: 337, 338]. Chi phí vận hành Rule-based là 0 VNĐ[cite: 339].
- **Hậu quả vi phạm:** Nếu kỹ sư trực ca không cấu hình hệ thống dự phòng tự động dẫn đến đình trệ quá 30 phút trong giờ cao điểm: Founder sẽ cảnh cáo trực tiếp và xem xét lại năng lực kỹ thuật (Let go nếu tái diễn).
- **Cơ chế cập nhật:** Mọi thay đổi về ngưỡng trễ (Latency threshold) và logic fallback phải được cập nhật tại: `notion.so/fnb-ai/latency-policy-v1`.

### R2 — RAILS (Công cụ chặn tự động)

- **Tool 1: Sentry Performance Monitoring.** Thiết lập cảnh báo tự động (Alert) ngay khi P99 Latency vượt ngưỡng 5s để đội kỹ thuật can thiệp trước khi đạt ngưỡng 10s.
  - _Chi phí:_ ~$29/tháng (Gói Developer).
- **Tool 2: Upstash (Redis) Rate Limiting & Queue.** Sử dụng hàng đợi để điều tiết tải trọng và tự động chuyển hướng đơn hàng sang "Fallback Pathway" (Graceful Handover) khi hệ thống chính có dấu hiệu nghẽn[cite: 199, 203].
  - _Chi phí:_ ~$0.2/100,000 requests (Ước tính ~$50/tháng cho quy mô Pilot).

### R3 — RITUAL (Nghi thức hàng tuần)

- **Nghi thức:** "Load Test & Fallback Drill" vào sáng thứ Hai hàng tuần. Đội ngũ kỹ thuật giả lập tình trạng nghẽn mạng 100% để kiểm tra xem hệ thống dự phòng Rule-based có tự kích hoạt và xử lý đơn thành công hay không[cite: 337].
- **Câu hỏi Founder sẽ hỏi:** _"Tuần qua có bao nhiêu % đơn hàng phải chuyển sang chế độ dự phòng, và lý do kỹ thuật cốt lõi khiến AI bị chậm là gì?"_
