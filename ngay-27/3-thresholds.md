# Trạm 3 · Ngưỡng

Cách làm: [docs/05](../docs/05-tram-3-nguong.md). **Commit và push file này TRƯỚC khi mở Khối 2** ([docs/08](../docs/08-khoi-2-so-thang-dau.md)). Coach mở lịch sử commit để kiểm.

Mỗi chỉ số trong `2-metrics.csv` một dòng, cùng `id`. Cột "Nguồn" mở đầu bằng một trong ba nhãn:

- `NGÀNH: <tên benchmark trong deck Day 27> · kiểm tra <dd/mm/yyyy>`. Không có số ngành cho chỉ số đó thì đừng bịa: chuyển sang TỰ ĐO.
- `TỰ TÍNH: xem phép tính <id>`: phép tính ghi ở mục dưới. **Ít nhất 2 ngưỡng TỰ TÍNH.**
- `TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ <dd/mm/yyyy>, dự kiến có mốc ngày <dd/mm/yyyy>`. Khi đó ô Xanh / Vàng / Đỏ ghi `chưa có mốc`. Đây là câu trả lời hợp lệ.

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| L1 | Kích hoạt ghế tuần 2 | ≥ 70% | 50%–69% | < 50% | NGÀNH: Bộ chỉ số B2B (ICONIQ / deck Day 27) · kiểm tra 14/12/2026 | Dưới 50% ghế tạo biên bản thật trong 2 tuần đầu đồng nghĩa khách không hình thành thói quen dùng, báo trước nguy cơ không gia hạn năm sau. |
| L2 | Thời gian tới giá trị đầu tiên (TTFV) | ≤ 14 ngày | 15–21 ngày | > 21 ngày | NGÀNH: Bộ chỉ số B2B (ICONIQ / deck Day 27) · kiểm tra 14/12/2026 | Nếu quá 21 ngày vẫn chưa đạt 50% ghế dùng thật thì khách sẽ mất kiên nhẫn ngay sau khi bàn giao và đội triển khai bị kẹt giờ. |
| L3 | Chi phí AI mỗi ghế đang dùng | ≤ 30.000đ | 30.001–40.000đ | > 40.000đ | TỰ TÍNH: xem phép tính L3 | Mốc 30.000đ là định mức Khối 1 để giữ biên 75%; vượt 40.000đ kéo lãi gộp xuống dưới mức bù được CAC + triển khai trong 15 tháng. |
| O1 | Giờ triển khai mỗi khách | ≤ 24 giờ | 24,1–32 giờ | > 32 giờ | TỰ TÍNH: xem phép tính O1 | Định mức Khối 1 là 24 giờ (12 triệu); vượt 32 giờ làm đội kỹ sư nghẽn và đẩy tổng vốn hoàn lên trên 51 triệu/khách. |
| O2 | Tỷ lệ ghế hoạt động tháng | ≥ 75% | 60%–74% | < 60% | NGÀNH: Bộ chỉ số B2B (deck Day 27) · kiểm tra 14/12/2026 | Khi dưới 60% ghế tạo đủ 4 biên bản/tháng, giá trị thực tế doanh nghiệp nhận được thấp hơn chi phí gói 40 ghế nên sẽ cắt ghế khi gia hạn. |
| G1 | Tỷ lệ giữ chân doanh thu thuần (NRR) | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 14/12/2026, dự kiến có mốc ngày 14/06/2027 | Hợp đồng năm cần ít nhất chu kỳ gia hạn đầu tiên mới đo được NRR thực tế của Harbor Docs thay vì đoán. |
| G2 | Biên lợi nhuận gộp tháng | ≥ 75% | 67%–74,9% | < 67% | TỰ TÍNH: xem phép tính G2 | Biên gộp 75% khớp định mức Khối 1; tụt dưới 67% (chi phí AI > 40.000đ/ghế) làm lãi gộp mỗi khách không còn đủ đệm hoàn vốn. |
| G3 | Thời gian hoàn vốn CAC + triển khai | ≤ 12 tháng | 12,1–15 tháng | > 15 tháng | TỰ TÍNH: xem phép tính G3 | Khối 1 đặt mục tiêu hoàn vốn ≤ 12 tháng, hiện tại ở 40 ghế đã là 13,1 tháng nên vượt 15 tháng là mất an toàn dòng tiền với runway 9 tháng. |

## Phép tính TỰ TÍNH

Mỗi ngưỡng TỰ TÍNH một mục `### <id>`. Suy ngược từ Khối 1 của bài bạn chọn (bài D: file Day 24), ghi từng bước có số, có phép toán, có dấu `=` hoặc `≈`. Tự bấm máy tính lại mọi phép tính AI đưa ra.

### L3

- Giá bán mỗi ghế = `120.000đ/tháng`; chi phí AI định mức Khối 1 = `30.000đ/ghế/tháng` → lãi gộp định mức mỗi ghế = `120.000 − 30.000 = 90.000đ/ghế/tháng`.
- Nếu giữ thời gian hoàn vốn ở mức tối đa chấp nhận `15 tháng` cho `40 ghế` (tổng vốn `CAC 35.000.000 + triển khai 12.000.000 = 47.000.000đ`), lãi gộp mỗi khách tối thiểu phải đạt = `47.000.000 ÷ 15 ≈ 3.133.333đ/tháng`.
- Lãi gộp tối thiểu mỗi ghế = `3.133.333 ÷ 40 ≈ 78.333đ/ghế/tháng`.
- Chi phí AI tối đa mỗi ghế = `120.000 − 78.333 = 41.667đ/ghế` (làm tròn an toàn ngưỡng Đỏ ở `> 40.000đ/ghế`).

### O1

- Định mức Khối 1: công triển khai `12.000.000đ` ứng với `24 giờ kỹ sư` → đơn giá mỗi giờ kỹ sư = `12.000.000 ÷ 24 = 500.000đ/giờ`.
- Nếu giờ triển khai vượt lên `32 giờ/khách`, chi phí triển khai thực tế = `32 × 500.000 = 16.000.000đ`.
- Khi đó tổng vốn cần hoàn vốn = `35.000.000 + 16.000.000 = 51.000.000đ`.
- Với lãi gộp định mức `3.600.000đ/tháng` (`40 ghế × 90.000đ`), thời gian hoàn vốn tăng lên = `51.000.000 ÷ 3.600.000 ≈ 14,2 tháng` (tiến sát ngưỡng Đỏ `15 tháng`), nên lấy `> 32 giờ` làm ngưỡng Đỏ.

### G2

- Định mức Khối 1: `(120.000 − 30.000) ÷ 120.000 = 75,0%` (mức Xanh `≥ 75%`).
- Tại ngưỡng Đỏ chi phí AI `40.000đ/ghế` (từ phép tính `L3`), biên lợi nhuận gộp = `(120.000 − 40.000) ÷ 120.000 = 80.000 ÷ 120.000 ≈ 66,7%` (làm tròn `< 67%` là ngưỡng Đỏ).

### G3

- Tổng vốn đầu tư mỗi khách (Khối 1) = `35.000.000 (CAC) + 12.000.000 (triển khai) = 47.000.000đ`.
- Lãi gộp mỗi khách mỗi tháng ở định mức 40 ghế = `40 × (120.000 − 30.000) = 3.600.000đ/tháng`.
- Thời gian hoàn vốn định mức hiện tại = `47.000.000 ÷ 3.600.000 ≈ 13,1 tháng` (nằm trong vùng Vàng `12,1–15 tháng` so với mục tiêu công ty `≤ 12 tháng` ở Khối 1).
