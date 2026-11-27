# CNTT2_IT103_Session01_Ex06

## Phần 1: Rà soát phát hiện lỗi

| Đối tượng | Thành phần thiếu hoặc lỗi gặp phải |
| :--- | :--- |
| Prompt P1 | Thiếu hoàn toàn Context, Role, Format và Tone; Action quá chung chung nên AI viết sai ngữ cảnh. |
| Prompt P2 | Format quá mơ hồ khi chỉ ghi ngắn gọn, thiếu con số giới hạn cụ thể tối đa 20 ký tự cho nút CTA. |
| Prompt P3 | Thiếu Role chuyên môn; Context chưa tách bạch rõ điều kiện tiền món 64.000đ khiến AI trừ nhầm tổng đơn 80.000đ. |
| Bản nháp D1 | Sai lệch toán học: lấy mốc 100.000đ trừ nhầm tổng đơn 80.000đ và tự ý trừ thêm 10.000đ thành 26.000đ, đúng phải là 36.000đ. |
| Bản nháp D2 | Tràn khung thiết kế: chuỗi dài 43 ký tự, vượt quá giới hạn cho phép 23 ký tự. |
| Bản nháp D3 | Vi phạm Heuristic: đổ lỗi người dùng đặt muộn, đưa mã lỗi kỹ thuật 503 vô nghĩa và không có lối ra gợi ý bước tiếp theo. |

## Phần 2: Nội dung chuẩn hóa

### 1. Chuẩn hóa Prompt P1 theo khung C.R.A.F.T

1. Context: Khách hàng đang ở màn hình Giỏ hàng trên ứng dụng ShopeeFood, chuẩn bị đặt món nhưng quán ăn vừa đóng cửa.
2. Role: Chuyên gia UX Writing có kinh nghiệm tối ưu trải nghiệm người dùng cho ứng dụng giao đồ ăn.
3. Action: Viết 1 thông báo lỗi giải thích tình trạng quán đóng cửa một cách nhẹ nhàng và gợi ý khách hàng tìm quán tương tự.
4. Format: Một câu đơn ngắn gọn, độ dài tối đa 60 ký tự tính cả dấu cách và dấu câu, không kèm mã lỗi kỹ thuật.
5. Tone: Thân thiện, đồng cảm, hỗ trợ và tuyệt đối không đổ lỗi cho người dùng.

### 2. Viết lại 3 bản nháp nội dung

1. D1 Nhắc ưu đãi: Mua thêm 36.000đ tiền món để giảm 15.000đ ship (49 ký tự)
2. D2 Nút CTA: Đặt đơn 80.000đ (15 ký tự)
3. D3 Báo quán đóng cửa: Quán tạm nghỉ rồi, bạn xem thử các quán tương tự nhé (54 ký tự)
