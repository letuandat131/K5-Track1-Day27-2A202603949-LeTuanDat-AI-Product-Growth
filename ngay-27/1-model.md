# Trạm 1 · Chốt mô hình và lấy bộ chỉ số

Cách làm: [docs/03](../docs/03-tram-1-mo-hinh.md). Trả lời theo **thực tế hôm nay**, không theo kế hoạch năm sau. Giữ nguyên chữ trước dấu `:` để script đọc được.

## Ba câu hỏi

- Ai trả tiền: Doanh nghiệp khách hàng ký hợp đồng năm theo số ghế (120.000đ/ghế/tháng, trung bình 40 ghế).
- Ai dùng: Nhân viên của doanh nghiệp được cấp ghế (tham gia họp và tạo biên bản AI), khác với người ký duyệt hợp đồng (quản lý/trưởng phòng).
- Chạm người dùng cuối: Không có trung gian — Harbor Docs bán trực tiếp cho doanh nghiệp và nhân viên đăng nhập sử dụng trực tiếp trên ứng dụng Harbor Docs.

## Câu chốt loại

- Loại: B2B
- Câu chốt: Chúng tôi là B2B vì tiền đến từ hợp đồng năm của doanh nghiệp khách hàng, người dùng thật là nhân viên trong doanh nghiệp đó sử dụng trực tiếp trên phần mềm Harbor Docs mà không qua đối tác trung gian.

## Bộ chỉ số của mô hình: đo được hay chưa

Chép **mọi** chỉ số trong slide "Bộ chỉ số B2C / B2B / B2B2C" của deck Day 27 (trên LMS), đúng bộ của loại bạn vừa chốt. Thêm dòng nếu cần. Cột "Trạng thái" chỉ dùng một trong ba cụm:

- `Đo được hôm nay`: cột 3 ghi số nằm ở đâu (bảng nào, báo cáo nào, Khối 1 hay Khối 2);
- `Chưa đo được, làm được trong 2 tuần`: cột 3 ghi cần gì;
- `Chưa biết cách đo`: cột 3 ghi vì sao. Ô này ghi thật, không giấu.

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| Tỷ lệ kích hoạt ghế tuần 2 (`Seat Activation`) | Đo được hôm nay | Bảng sự kiện tạo biên bản họp thật của từng ghế trong app (đối chiếu ngày bàn giao tài khoản ở CRM). |
| Thời gian tới giá trị đầu tiên (`TTFV`) | Đo được hôm nay | CRM (ngày ký hợp đồng) ghép với log tạo biên bản thật đạt ≥ 50% ghế trong app. |
| Chi phí AI trên mỗi ghế đang dùng | Đo được hôm nay | Hoá đơn nhà cung cấp API AI (chuyển giọng nói + LLM) chia cho số ghế có phát sinh biên bản thật trong kỳ. |
| Giờ kỹ sư triển khai mỗi khách | Đo được hôm nay | Bảng chấm công / ticket triển khai của đội kỹ sư; mốc tham chiếu ở Khối 1 (24 giờ / khách). |
| Tỷ lệ giữ ghế hoạt động theo tháng | Chưa đo được, làm được trong 2 tuần | Cần gắn cờ lọc bỏ tài khoản mở xem lại biên bản cũ để chỉ đếm ghế tạo ≥ 4 biên bản thật/30 ngày. |
| Tỷ lệ giữ chân doanh thu thuần (`NRR`) | Chưa biết cách đo | Hợp đồng ký theo chu kỳ 12 tháng nên trong tháng đầu chưa có đợt gia hạn thật để đo chính xác. |
| Biên lợi nhuận gộp (`Gross Margin`) | Đo được hôm nay | Bảng doanh thu định kỳ tháng trừ tổng hoá đơn API AI; định mức tham chiếu tại Khối 1. |
| Thời gian hoàn vốn CAC + triển khai | Đo được hôm nay | Khối 1 (`CAC 35tr + triển khai 12tr = 47tr`) chia cho lãi gộp thực tế mỗi khách mỗi tháng. |
