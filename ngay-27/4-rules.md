# Trạm 4 · Luật xử lý

Cách làm: [docs/06](../docs/06-tram-4-luat.md). Khuôn: **NẾU** chỉ số vượt mức · **TRONG / TRÊN** bao lâu hoặc bao nhiêu khách · **VÀ** mẫu đủ lớn (khi số dễ nhiễu) · **THÌ** hành động bắt đầu bằng động từ · **KHÔNG THÌ** điều bị cấm.

- Chọn 5 chỉ số quan trọng nhất, ưu tiên chỉ số báo sớm; mỗi chỉ số một luật. Ghi `id` ở tiêu đề luật.
- Ngưỡng trong NẾU lấy từ `3-thresholds.md`.
- Luật ngừng (vế THÌ bảo bạn dừng một việc đang làm): thêm `⏹` cuối tiêu đề. **Ít nhất 2 luật ⏹.**
- Vế THÌ không dùng: xem xét, cân nhắc, đánh giá lại, theo dõi thêm.
- Vế KHÔNG THÌ: phản xạ đầu tiên của bạn khi đèn này đỏ, viết thành điều cấm.
- Dòng `VÀ` tuỳ chọn: không cần thì xoá dòng đó.

## Luật 1 · L2 ⏹
- NẾU: L2 (Thời gian tới giá trị đầu tiên) > 21 ngày
- TRONG: 2 khách hàng triển khai liên tiếp
- VÀ: khách đã ký hợp đồng và hoàn tất thanh toán tạm ứng
- THÌ: Dừng nhận thêm khách chạy thử mới trong 2 tuần, dồn toàn bộ kỹ sư và CS hoàn tất bàn giao cho các khách đang bị kẹt quá 21 ngày và chuẩn hoá gói tài liệu duyệt an toàn trước khi bán tiếp.
- KHÔNG THÌ: Không tiếp tục cho đội sales ký thêm khách mới hay mở rộng phễu bán hàng để lấy số lượng hợp đồng bù vào phần triển khai bị nghẽn.

## Luật 2 · L1 ⏹
- NẾU: L1 (Kích hoạt ghế tuần 2) < 50%
- TRONG: 2 đợt khách mới liên tiếp
- VÀ: mỗi đợt có tổng số ghế bàn giao ≥ 30 ghế
- THÌ: Dừng cấp thêm ghế mới cho khách chưa dùng quá 40%, yêu cầu CS gọi trực tiếp trưởng nhóm của từng khách dưới 50% vào sáng thứ Hai để chạy lại 1 buổi họp giao ban mẫu trên công cụ.
- KHÔNG THÌ: Không giảm giá gói 120.000đ/ghế hay tặng thêm ghế miễn phí để giữ khách ở lại trên giấy.

## Luật 3 · L3
- NẾU: L3 (Chi phí AI mỗi ghế đang dùng) > 40.000đ/tháng
- TRONG: 2 tuần liên tiếp
- VÀ: có ít nhất 50 ghế đang hoạt động thật
- THÌ: Giới hạn độ dài file ghi âm xử lý mặc định hoặc chuyển tác vụ tóm tắt sang mô hình nhẹ hơn cho các cuộc họp nội bộ ngắn, đồng thời rà lại 10% ghế dùng nặng nhất.
- KHÔNG THÌ: Không tự ý tăng giá bán giữa kỳ hợp đồng năm của khách đã ký hay cắt giảm tính năng cốt lõi trong biên bản họp.

## Luật 4 · O1 ⏹
- NẾU: O1 (Giờ triển khai mỗi khách) > 32 giờ/khách
- TRONG: 2 khách hàng bàn giao gần nhất
- THÌ: Đóng băng việc tùy biến quy trình riêng cho từng doanh nghiệp, bắt buộc dùng chung bộ mẫu biên bản và checklist an toàn thông tin có sẵn.
- KHÔNG THÌ: Không tuyển thêm người triển khai thủ công để chạy theo yêu cầu tùy biến của từng khách nhỏ lẻ.

## Luật 5 · G3
- NẾU: G3 (Thời gian hoàn vốn CAC + triển khai) > 15 tháng
- TRONG: 1 kỳ báo cáo tháng đầy đủ
- VÀ: số khách hàng tính mẫu ≥ 2 doanh nghiệp ký thật
- THÌ: Cắt toàn bộ chi phí chạy thử miễn phí kéo dài quá 14 ngày, chuyển sang thu phí triển khai trước 12 triệu khi ký và tập trung bán gói từ 40 ghế trở lên.
- KHÔNG THÌ: Không tăng chi hoa hồng sales hay chạy quảng cáo B2B đắt đỏ khi thời gian hoàn vốn vẫn vượt quá runway còn lại.

## Guardrail

- Khi đẩy L1 (kích hoạt ghế tuần 2) và rút ngắn L2 (TTFV) bằng cách tăng hỗ trợ trực tiếp, O1 (giờ kỹ sư triển khai) không được vượt 32 giờ/khách và L3 (chi phí AI mỗi ghế) không được vượt 40.000đ/tháng; vượt một trong hai mức thì cải thiện kích hoạt không tính là đạt.
