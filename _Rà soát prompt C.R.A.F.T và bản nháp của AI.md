\# CNTT2\_IT103\_Session01\_Ex06

\#\# Phần 1: Rà soát phát hiện lỗi

\| Đối tượng \| Lỗi phát hiện \|  
\| :--- \| :--- \|  
\| Prompt P1 \| Thiếu Context, Role, Format, Tone; Action chung chung. \|  
\| Prompt P2 \| Format thiếu giới hạn cụ thể tối đa 20 ký tự. \|  
\| Prompt P3 \| Thiếu Role; Context không nêu tiền món 64.000đ. \|  
\| Bản nháp D1 \| Sai số tiền cần mua thêm: ghi 26.000đ, đúng là 36.000đ. \|  
\| Bản nháp D2 \| Dài 43 ký tự, vượt giới hạn cho phép 23 ký tự. \|  
\| Bản nháp D3 \| Đổ lỗi người dùng, dùng mã 503 vô nghĩa, thiếu lối ra. \|

\#\# Phần 2: Nội dung chuẩn hóa

\#\#\# 1\. Chuẩn hóa Prompt P1

1\. Context: Màn hình Giỏ hàng ShopeeFood, khách chuẩn bị đặt nhưng quán vừa đóng cửa.  
2\. Role: Chuyên gia UX Writing cho ứng dụng đặt đồ ăn.  
3\. Action: Viết 1 thông báo quán đóng cửa và gợi ý tìm quán tương tự.  
4\. Format: 1 câu đơn, tối đa 60 ký tự tính cả dấu cách, không mã lỗi.  
5\. Tone: Thân thiện, hỗ trợ, không đổ lỗi người dùng.

\#\#\# 2\. Viết lại 3 bản nháp

1\. D1: Mua thêm 36.000đ tiền món để giảm 15.000đ ship (49 ký tự)  
2\. D2: Đặt đơn 80.000đ (15 ký tự)  
3\. D3: Quán tạm nghỉ rồi, bạn xem thử quán tương tự nhé (50 ký tự)  
