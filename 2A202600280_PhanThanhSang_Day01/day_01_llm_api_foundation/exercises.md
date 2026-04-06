# Ngày 1 — Bài Tập & Phản Ánh
## Nền Tảng LLM API | Phiếu Thực Hành

**Thời lượng:** 1:30 giờ  
**Cấu trúc:** Lập trình cốt lõi (60 phút) → Bài tập mở rộng (30 phút)

---

## Phần 1 — Lập Trình Cốt Lõi (0:00–1:00)

Chạy các ví dụ trong Google Colab tại: https://colab.research.google.com/drive/172zCiXpLr1FEXMRCAbmZoqTrKiSkUERm?usp=sharing

Triển khai tất cả TODO trong `template.py`. Chạy `pytest tests/` để kiểm tra tiến độ.

**Điểm kiểm tra:** Sau khi hoàn thành 4 nhiệm vụ, chạy:
```bash
python template.py
```
Bạn sẽ thấy output so sánh phản hồi của GPT-4o và GPT-4o-mini.

---

## Phần 2 — Bài Tập Mở Rộng (1:00–1:30)

### Bài tập 2.1 — Độ Nhạy Của Temperature
Gọi `call_openai` với các giá trị temperature 0.0, 0.5, 1.0 và 1.5 sử dụng prompt **"Hãy kể cho tôi một sự thật thú vị về Việt Nam."**

**Bạn nhận thấy quy luật gì qua bốn phản hồi?** (2–3 câu)
> Khi temperature thấp (0.0) phản hồi thường rất chính xác, ít sáng tạo và lặp lại cấu trúc gần giống nhau. Khi temperature tăng lên (0.5, 1.0, 1.5) câu trả lời càng đa dạng, có nhiều chi tiết sáng tạo hơn nhưng cũng có thể mở rộng xa khỏi trọng tâm hoặc kém nhất quán.

**Bạn sẽ đặt temperature bao nhiêu cho chatbot hỗ trợ khách hàng, và tại sao?**
> Tôi sẽ chọn temperature thấp, khoảng 0.2–0.5, để đảm bảo câu trả lời rõ ràng, nhất quán và ít gây nhiễu. Chatbot hỗ trợ khách hàng cần ưu tiên độ tin cậy hơn là sự sáng tạo.

---

### Bài tập 2.2 — Đánh Đổi Chi Phí
Xem xét kịch bản: 10.000 người dùng hoạt động mỗi ngày, mỗi người thực hiện 3 lần gọi API, mỗi lần trung bình ~350 token.

**Ước tính xem GPT-4o đắt hơn GPT-4o-mini bao nhiêu lần cho workload này:**
> Với giá $0.010/1K token cho GPT-4o và $0.0006/1K token cho GPT-4o-mini, tỷ lệ là khoảng 16.7 lần. Do đó GPT-4o đắt hơn GPT-4o-mini khoảng 16–17 lần cho cùng workload đầu ra.

**Mô tả một trường hợp mà chi phí cao hơn của GPT-4o là xứng đáng, và một trường hợp GPT-4o-mini là lựa chọn tốt hơn:**
> GPT-4o xứng đáng khi cần xử lý yêu cầu phức tạp, phân tích ngôn ngữ sâu, hay tạo nội dung chất lượng cao và chính xác cho báo cáo, bài viết chuyên sâu hoặc hỗ trợ tư vấn chuyên môn. GPT-4o-mini phù hợp cho các tác vụ khối lượng lớn, câu hỏi thường gặp, trả lời nhanh và dịch vụ trợ giúp cơ bản, nơi chi phí thấp và tốc độ quan trọng hơn độ tinh vi cao nhất.

---

### Bài tập 2.3 — Trải Nghiệm Người Dùng với Streaming
**Streaming quan trọng nhất trong trường hợp nào, và khi nào thì non-streaming lại phù hợp hơn?** (1 đoạn văn)
> Streaming quan trọng nhất khi người dùng tương tác trực tiếp với chatbot và cần phản hồi ngay lập tức, vì nó giảm cảm giác chờ đợi và cho thấy tiến trình trả lời theo thời gian thực. Non-streaming phù hợp hơn với các lệnh một lần hoặc khi chất lượng đầu ra cuối cùng là quan trọng hơn tốc độ hiển thị, chẳng hạn khi tạo báo cáo hoặc trả về một câu trả lời ngắn cố định.


## Danh Sách Kiểm Tra Nộp Bài
- [ ] Tất cả tests pass: `pytest tests/ -v`
- [ ] `call_openai` đã triển khai và kiểm thử
- [ ] `call_openai_mini` đã triển khai và kiểm thử
- [ ] `compare_models` đã triển khai và kiểm thử
- [ ] `streaming_chatbot` đã triển khai và kiểm thử
- [ ] `retry_with_backoff` đã triển khai và kiểm thử
- [ ] `batch_compare` đã triển khai và kiểm thử
- [ ] `format_comparison_table` đã triển khai và kiểm thử
- [ ] `exercises.md` đã điền đầy đủ
- [ ] Sao chép bài làm vào folder `solution` và đặt tên theo quy định 
