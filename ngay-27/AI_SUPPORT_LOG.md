# Nhật ký hỗ trợ AI

Ghi việc nào AI làm, việc nào bạn làm, và bạn kiểm lại thế nào. Ghi cả gợi ý của AI mà bạn **từ chối** và vì sao. Không trừ điểm vì dùng AI nhiều; chỉ trừ khi khai thiếu, hoặc không kiểm lại. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/07-tram-5-cong-va-dashboard.md#ai-log).

| Việc | AI hay bạn? | Kiểm lại thế nào |
|---|---|---|
| Chốt mô hình B2B & bộ chỉ số Trạm 1–2 | AI phản biện định nghĩa, tôi chốt 8 chỉ số | AI gợi ý thêm chỉ số hài lòng CSAT sau họp; tôi **từ chối** vì không viết được cột `predicts` rõ ràng trong tháng đầu và giữ đúng trần 8 chỉ số. |
| Tính 4 ngưỡng TỰ TÍNH (`L3, O1, G2, G3`) ở Trạm 3 | Tôi tự tính từ Khối 1, AI kiểm lại phép chia | Tự bấm máy tính lại toàn bộ: `47.000.000 ÷ (40 × 90.000) ≈ 13,1 tháng`, và phát hiện nếu không trừ chi phí AI `30.000đ/ghế` thì tính nhầm hoàn vốn chỉ còn 9,8 tháng. |
| Red-team 5 luật xử lý ở Trạm 4 | AI soi lỗ hổng, tôi viết lại bằng lời riêng | AI đề xuất phạt giảm giá hoặc "xem xét lại hợp đồng"; tôi sửa lại thành hành động sáng thứ Hai (dừng nhận pilot mới, đóng băng tùy biến) và chặn phản xạ giảm giá ở vế `KHÔNG THÌ`. |
| Tô màu dashboard & đối chiếu Khối 2 (Trạm 5) | Tôi đối chiếu Khối 2, AI kiểm tính nhất quán với `3-thresholds.md` | Giữ trung thực `6` chỉ số chưa có số ở Khối 2 là `XÁM` (không bịa hoá đơn API hay giờ kỹ sư), đồng thời chạy `scripts/kiem_nop_bai.py` để kiểm tra thứ tự commit và định dạng. |
