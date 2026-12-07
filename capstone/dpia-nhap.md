# Capstone · Bản nháp DPIA · Nhóm Aladdin và 36 tên cướp

> 35 phút trong lớp, hoàn thiện trước Ngày 7. Chọn **một** tính năng thật của CaseCo trong catalog của nhóm (không phải FaceCheck,
> SafeScore). Gợi ý: chia sẻ lịch sử chuyến với đối tác bảo hiểm; ghi âm cuộc gọi tổng đài; gợi ý điểm đến; tệp đối tượng quảng cáo.
> Dùng đúng sáu bước của Lab 6. Thay mọi "…" rồi chạy `python3 -m labkit --capstone`.

## 1 · Mô tả

- Tính năng: Tệp đối tượng quảng cáo · Bên kiểm soát: CaseCo · Bên xử lý, bên thứ ba: nhà mạng vận hành `cong_cu_sms` theo hợp đồng (bên xử lý, Việt Nam); nền tảng quảng cáo nhận `danh_sach_quang_cao` (bên thứ ba, nước ngoài)

## 2 · Luồng dữ liệu

| Từ | Tới | Trường | Việt Nam hay nước ngoài | Bên nhận |
|---|---|---|---|---|
| app_dat_xe | kho_phan_tich | khach_id; lich_su_chuyen; vi_tri | Việt Nam | CaseCo (ETL mỗi đêm) |
| kho_phan_tich | kho_phan_tich (mô hình phân khúc) | khach_id; lich_su_chuyen; vi_tri → phan_khuc | Việt Nam | CaseCo |
| kho_phan_tich | danh_sach_quang_cao (nền tảng quảng cáo) | email_bam; phan_khuc | Nước ngoài | Bên thứ ba (tệp đối tượng hằng tháng) |
| app_dat_xe | crm_cskh | ho_ten; so_dien_thoai; email | Việt Nam | CaseCo (đồng bộ mỗi giờ) |
| crm_cskh | cong_cu_sms | so_dien_thoai; phan_khuc | Việt Nam | Bên xử lý (nhà mạng) |
| nền tảng quảng cáo, cong_cu_sms | kho_phan_tich | số liệu chiến dịch đã gộp (lượt tiếp cận, nhấp, dùng ưu đãi) | Việt Nam | CaseCo |

## 3 · Mục đích và cơ sở pháp lý

| Mục đích | Cơ sở (Điều 9 hay Điều 19) | Trường cần |
|---|---|---|
| Phân nhóm khách hàng theo nhu cầu và mức độ sử dụng dịch vụ để xác định đối tượng quảng cáo | `DONG_Y` (Luật 91/2025, Điều 9) | khach_id; lich_su_chuyen; vi_tri → tạo phan_khuc |
| Gửi thông tin khuyến mãi, ưu đãi và chương trình tiếp thị đến khách hàng | `DONG_Y` (Luật 91/2025, Điều 9) | khach_id; so_dien_thoai; phan_khuc; trang_thai_dong_y_quang_cao* |
| Đo lường hiệu quả chiến dịch quảng cáo qua lượt tiếp cận, lượt nhấp và lượt sử dụng ưu đãi | `DONG_Y` (Luật 91/2025, Điều 9) | khach_id; ma_chien_dich*; luot_nhap*; luot_su_dung_uu_dai* |

> Ghi chú: tên trường lấy theo `du-lieu/he-thong.csv` (hệ thống `kho_phan_tich`, `cong_cu_sms`, `danh_sach_quang_cao`). Trường có dấu * chưa có trong danh sách hệ thống, cần đối chiếu catalog Ngày 3 của nhóm. `lich_su_chuyen` chỉ được dùng cho quảng cáo khi có đồng ý riêng và đã thông báo rõ mục đích này.

## 4 · Cần thiết

- Trường thu thập mà không mục đích nào cần: `vi_tri` chi tiết và `lich_su_chuyen` từng chuyến không cần đưa sang bên nhận; chỉ cần `phan_khuc` đã tính. `ho_ten` và `email` không cần cho SMS. Phân khúc suy ra từ điểm đến nhạy cảm (bệnh viện, cơ sở tôn giáo) không được tạo.
- Cách ít xâm phạm hơn đã cân nhắc: tính phân khúc trong kho phân tích tại Việt Nam và chỉ dùng phân khúc thô (ví dụ "đi sân bay thường xuyên"); hiển thị ưu đãi trong app theo ngữ cảnh thay vì tải tệp đối tượng lên nền tảng nước ngoài; nếu vẫn tải thì chỉ gửi khách đã đồng ý, nhớ rằng `email_bam` vẫn là dữ liệu cá nhân (bút danh hóa, nền tảng khớp lại được).

## 5 · Rủi ro cho người có dữ liệu

| Rủi ro | Khả năng (1–3) | Mức hại (1–3) | Biện pháp | Owner | Điểm sau |
|---|---|---|---|---|---|
| Dùng lịch sử chuyến cho quảng cáo với khách chưa đồng ý (giống H2) | 3 | 2 | Chỉ đưa vào tệp khách đã tick đồng ý theo mẫu màn hình B; lọc theo trạng thái đồng ý trước mỗi lần xuất | Giám đốc Marketing | 2 (1×2) |
| Tệp đối tượng chuyển sang nền tảng quảng cáo nước ngoài khi chưa có hồ sơ chuyển dữ liệu ra nước ngoài | 3 | 2 | Lập hồ sơ Mẫu số 09 (Nghị định 356, Điều 18), gửi A05 trong 60 ngày; hợp đồng với nền tảng cấm dùng tệp cho mục đích khác và xóa sau chiến dịch | Nhân sự bảo vệ dữ liệu cá nhân | 2 (1×2) |
| Phân khúc lộ thông tin nhạy cảm (hay đi bệnh viện ung bướu) qua quảng cáo nhắm mục tiêu | 2 | 3 | Danh sách loại điểm đến cấm dùng để phân khúc; Nhân sự bảo vệ dữ liệu cá nhân duyệt mỗi phân khúc mới | Giám đốc Marketing | 3 (1×3) |
| Khách rút đồng ý nhưng vẫn nhận SMS hoặc vẫn nằm trong tệp quảng cáo (Y06 chưa phản hồi) | 3 | 2 | Đồng bộ trạng thái rút đồng ý tới `crm_cskh`, `cong_cu_sms`, `danh_sach_quang_cao` trong 24 giờ; phản hồi trong 2 ngày làm việc, xong trong 20 ngày | Trưởng bộ phận Chăm sóc khách hàng | 2 (1×2) |
| Nhân viên xuất dữ liệu kho phân tích ra file gửi đối tác (như file Excel tháng 9/2026) | 2 | 3 | Chặn xuất hàng loạt từ kho phân tích, chỉ xuất qua yêu cầu được duyệt và ghi nhật ký; đào tạo nhân viên | Giám đốc Marketing | 3 (1×3) |

## 6 · Kết luận

- Kết luận (chấp nhận, chấp nhận có điều kiện, dừng): CHẤP NHẬN CÓ ĐIỀU KIỆN. Điều kiện: chỉ khách đã đồng ý riêng cho quảng cáo; có hồ sơ chuyển dữ liệu ra nước ngoài trước lần tải tệp tiếp theo; không phân khúc theo điểm đến nhạy cảm; rút đồng ý đồng bộ tới mọi hệ thống trong 24 giờ. Rủi ro còn lại cao nhất: 3 (phân khúc nhạy cảm, xuất file trái phép).
- Soát chéo: owner trong DPIA trùng owner trong RACI, catalog, phân loại? Owner nghiệp vụ của dữ liệu tiếp thị trong DPIA này là Giám đốc Marketing; repo Ngày 6 không chứa RACI, catalog, phân loại của nhóm nên chưa đối chiếu được. Việc cần làm: mở fork Ngày 2, 3, 5 và sửa cho khớp trước Ngày 7.
- Người ký: Giám đốc Marketing (owner nghiệp vụ) · Nhân sự bảo vệ dữ liệu cá nhân · 07/12/2026
