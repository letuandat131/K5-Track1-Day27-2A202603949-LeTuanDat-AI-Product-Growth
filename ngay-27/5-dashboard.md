# Trạm 5 · Operating Dashboard

Cách làm: [docs/07](../docs/07-tram-5-cong-va-dashboard.md). **Chỉ tô màu sau khi đã commit `3-thresholds.md`**, bằng số tháng đầu ở [Khối 2](../docs/08-khoi-2-so-thang-dau.md) (bài D: số giả định, ghi rõ là giả định). Tô theo đúng ngưỡng đã commit, không sửa ngưỡng cho đèn xanh.

Màu viết HOA: `XANH`, `VÀNG`, `ĐỎ`, hoặc `XÁM` khi chưa tính được từ Khối 2 (chỉ số XÁM phải có trong mục "Chưa đo được"). Giữ nguyên chữ trước dấu `:` và tiêu đề cột để script đọc được. Cả trang phải vừa một trang.

- Sản phẩm: Harbor Docs
- Loại: B2B
- Cập nhật: 14/12/2026
- ĐÈN BẬT TRƯỚC: L1 · Kích hoạt ghế tuần 2 · hiện 44,2% (TB P1–P6) · ĐỎ

## Chỉ số

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | L1 | Kích hoạt ghế tuần 2 | 44,2% (`(71+64+55+38+22+15) ÷ 6`) | ≥ 70% / 50%–69% / < 50% | NGÀNH: Bộ chỉ số B2B · 14/12/2026 | G1 | ĐỎ |
| BÁO SỚM | L2 | Thời gian tới giá trị đầu tiên (TTFV) | 41 ngày (trung vị P1–P5: 18, 25, 41, 52, 67; P6 chưa xong 46 ngày) | ≤ 14 ngày / 15–21 ngày / > 21 ngày | NGÀNH: Bộ chỉ số B2B · 14/12/2026 | L1 | ĐỎ |
| BÁO SỚM | L3 | Chi phí AI mỗi ghế đang dùng | Chưa có ở Khối 2 | ≤ 30.000đ / 30.001–40.000đ / > 40.000đ | TỰ TÍNH: xem L3 | G2 | XÁM |
| VẬN HÀNH | O1 | Giờ triển khai mỗi khách | Chưa có ở Khối 2 | ≤ 24 giờ / 24,1–32 giờ / > 32 giờ | TỰ TÍNH: xem O1 | G3 | XÁM |
| VẬN HÀNH | O2 | Tỷ lệ ghế hoạt động tháng | Chưa có đủ 30 ngày ở Khối 2 | ≥ 75% / 60%–74% / < 60% | NGÀNH: Bộ chỉ số B2B · 14/12/2026 | G1 | XÁM |
| KẾT QUẢ | G1 | Tỷ lệ giữ chân doanh thu thuần (NRR) | Chưa có ở Khối 2 | chưa có mốc | TỰ ĐO: từ 14/12/2026 | — | XÁM |
| KẾT QUẢ | G2 | Biên lợi nhuận gộp tháng | Chưa có ở Khối 2 | ≥ 75% / 67%–74,9% / < 67% | TỰ TÍNH: xem G2 | — | XÁM |
| KẾT QUẢ | G3 | Thời gian hoàn vốn CAC + triển khai | Chưa có chi phí AI thực tế (Khối 2 mới có 2 khách K1 120 ghế, K2 40 ghế) | ≤ 12 tháng / 12,1–15 tháng / > 15 tháng | TỰ TÍNH: xem G3 | — | XÁM |

## 5 luật (⏹ = luật ngừng)

1. NẾU L2 > 21 ngày TRONG 2 khách triển khai liên tiếp VÀ đã thanh toán tạm ứng THÌ dừng nhận khách chạy thử mới 2 tuần, dồn đội gỡ kẹt triển khai & chuẩn hoá duyệt an toàn, KHÔNG THÌ tiếp tục cho sales ký mới lấy số lượng. ⏹
2. NẾU L1 < 50% TRONG 2 đợt khách mới liên tiếp VÀ mỗi đợt ≥ 30 ghế THÌ dừng cấp thêm ghế mới cho khách dùng dưới 40% và gọi CS chạy lại họp mẫu sáng thứ Hai, KHÔNG THÌ giảm giá gói hay tặng ghế miễn phí. ⏹
3. NẾU L3 > 40.000đ/tháng TRONG 2 tuần liên tiếp VÀ có ≥ 50 ghế hoạt động THÌ giới hạn độ dài ghi âm hoặc dùng mô hình nhẹ hơn cho họp ngắn, KHÔNG THÌ tăng giá giữa kỳ hợp đồng năm.
4. NẾU O1 > 32 giờ/khách TRONG 2 khách bàn giao gần nhất THÌ đóng băng tùy biến quy trình riêng, bắt buộc dùng bộ mẫu chuẩn, KHÔNG THÌ tuyển thêm người triển khai thủ công cho khách lẻ. ⏹
5. NẾU G3 > 15 tháng TRONG 1 kỳ báo cáo tháng VÀ mẫu ≥ 2 khách ký thật THÌ cắt chạy thử miễn phí quá 14 ngày và thu phí triển khai trước 12 triệu khi ký, KHÔNG THÌ tăng hoa hồng sales hay chạy thêm quảng cáo B2B.

- GUARDRAIL: Khi đẩy L1 và rút ngắn L2 bằng hỗ trợ trực tiếp, O1 không được vượt 32 giờ/khách và L3 không được vượt 40.000đ/ghế/tháng; vượt một trong hai mức thì cải thiện kích hoạt không tính là đạt.
- LUẬT CHẠY ĐẦU TIÊN: Luật 1 (L2 ⏹) và Luật 2 (L1 ⏹), vì trong Khối 2 có 4 khách liên tiếp (P3–P6) mất 41, 52, 67 và >46 ngày (đều vượt ngưỡng đỏ > 21 ngày) và 3 khách gần nhất (P4–P6) chỉ đạt 38%, 22%, 15% ghế dùng (đều dưới ngưỡng đỏ < 50%).

## Cổng 90 ngày

Mỗi cổng đúng **một** chỉ số gác cổng, một ngưỡng có số, bằng chứng phải tồn tại (một file, một báo cáo, một log), và quyết định nếu trượt: FIX, PIVOT hay KILL. Ngày 30 là cổng **học**, không đặt mục tiêu doanh thu. FIX chỉ được dùng một lần cho cùng một vấn đề.

| Cổng | Chỉ số | Ngưỡng | Bằng chứng | Nếu trượt |
|---|---|---|---|---|
| Ngày 30 | L2 (Thời gian tới giá trị đầu tiên) | ≤ 21 ngày trên 3 khách pilot mới gần nhất | Nhật ký triển khai CRM + bảng ghi ngày ký đến ngày có biên bản họp giao ban đầu tiên | FIX (1 lần): chuẩn hoá bộ hồ sơ duyệt an toàn thông tin (giảm tỷ lệ rớt 2/7 ở phòng mua hàng) và quy trình setup 14 ngày; nếu FIX lần 2 vẫn trượt thì PIVOT. |
| Ngày 60 | L1 (Kích hoạt ghế tuần 2) | ≥ 55% ghế cấp mới tạo ≥ 1 biên bản thật trong 14 ngày | Bảng log sự kiện sử dụng ghế hằng tuần trong hệ thống Harbor Docs | PIVOT: thu hẹp từ bán đại trà 40 ghế/công ty sang gói pilot tập trung 10–15 ghế cho đúng 1 phòng ban họp giao ban hằng tuần. |
| Ngày 90 | G3 (Thời gian hoàn vốn CAC + triển khai) | ≤ 12 tháng trên bình quân các hợp đồng năm đã ký | Báo cáo tài chính tổng hợp + hoá đơn API AI + phụ lục hợp đồng đã ký trong quý | KILL: dừng chi phí bán hàng/chạy thử mới để bảo toàn tiền mặt khi runway chỉ còn 9 tháng từ đầu bài. |

- KILL CRITERIA: Nếu đến ngày 14/03/2027 (mốc Ngày 90) tỷ lệ kích hoạt ghế L1 vẫn dưới 45% HOẶC thời gian hoàn vốn G3 vượt 15 tháng khi runway còn dưới 6 tháng thì dừng toàn bộ hoạt động bán mới và thu gọn về duy trì tệp khách đã ký.

## Chưa đo được

| Chỉ số | Cần gì để đo | Khi nào có số |
|---|---|---|
| L3 · Chi phí AI mỗi ghế đang dùng | Xuất hoá đơn API AI tháng đầu chia cho số ghế có tạo ≥ 1 biên bản thật | 21/12/2026 |
| O1 · Giờ triển khai mỗi khách | Gắn thẻ tracking giờ kỹ sư triển khai theo từng khách trên hệ thống ticket (tách riêng pre-sales) | 21/12/2026 |
| O2 · Tỷ lệ ghế hoạt động tháng | Thu đủ log 30 ngày dùng thật của 2 khách hợp đồng năm K1 (120 ghế) và K2 (40 ghế) | 13/01/2027 |
| G1 · Tỷ lệ giữ chân doanh thu thuần (NRR) | Chờ đến kỳ gia hạn đầu tiên của hợp đồng năm hoặc đo tạm biến động ghế sau 6 tháng | 14/06/2027 |
| G2 · Biên lợi nhuận gộp tháng | Ghép doanh thu thực thu tháng đầu của K1–K2 với hoá đơn chi phí AI thực tế (L3) | 13/01/2027 |
| G3 · Thời gian hoàn vốn CAC + triển khai | Tính từ lãi gộp thực tế mỗi khách (sau khi có G2 và giờ triển khai O1 thực tế) | 13/01/2027 |
