# Capstone · Bản nháp DPIA · Nhóm …

> 35 phút trong lớp, hoàn thiện trước Ngày 7. Chọn **một** tính năng thật của CaseCo trong catalog của nhóm (không phải FaceCheck,
> SafeScore). Gợi ý: chia sẻ lịch sử chuyến với đối tác bảo hiểm; ghi âm cuộc gọi tổng đài; gợi ý điểm đến; tệp đối tượng quảng cáo.
> Dùng đúng sáu bước của Lab 6. Thay mọi "…" rồi chạy `python3 -m labkit --capstone`.

## 1 · Mô tả

- Tính năng: Tệp đối tượng quảng cáo · Bên kiểm soát: … · Bên xử lý, bên thứ ba: …

## 2 · Luồng dữ liệu

| Từ | Tới | Trường | Việt Nam hay nước ngoài | Bên nhận |
|---|---|---|---|---|
| … | … | … | … | … |

## 3 · Mục đích và cơ sở pháp lý

| Mục đích | Cơ sở (Điều 9 hay Điều 19) | Trường cần |
|---|---|---|
| Phân nhóm khách hàng theo nhu cầu và mức độ sử dụng dịch vụ để xác định đối tượng quảng cáo | `DONG_Y` (Luật 91/2025, Điều 9) | khach_id; lich_su_chuyen; vi_tri → tạo phan_khuc |
| Gửi thông tin khuyến mãi, ưu đãi và chương trình tiếp thị đến khách hàng | `DONG_Y` (Luật 91/2025, Điều 9) | khach_id; so_dien_thoai; phan_khuc; trang_thai_dong_y_quang_cao* |
| Đo lường hiệu quả chiến dịch quảng cáo qua lượt tiếp cận, lượt nhấp và lượt sử dụng ưu đãi | `DONG_Y` (Luật 91/2025, Điều 9) | khach_id; ma_chien_dich*; luot_nhap*; luot_su_dung_uu_dai* |

> Ghi chú: tên trường lấy theo `du-lieu/he-thong.csv` (hệ thống `kho_phan_tich`, `cong_cu_sms`, `danh_sach_quang_cao`). Trường có dấu * chưa có trong danh sách hệ thống, cần đối chiếu catalog Ngày 3 của nhóm. `lich_su_chuyen` chỉ được dùng cho quảng cáo khi có đồng ý riêng và đã thông báo rõ mục đích này.

## 4 · Cần thiết

- Trường thu thập mà không mục đích nào cần: …
- Cách ít xâm phạm hơn đã cân nhắc: …

## 5 · Rủi ro cho người có dữ liệu

| Rủi ro | Khả năng (1–3) | Mức hại (1–3) | Biện pháp | Owner | Điểm sau |
|---|---|---|---|---|---|
| … | … | … | … | … | … |

## 6 · Kết luận

- Kết luận (chấp nhận, chấp nhận có điều kiện, dừng): …
- Soát chéo: owner trong DPIA trùng owner trong RACI, catalog, phân loại? …
- Người ký: …
