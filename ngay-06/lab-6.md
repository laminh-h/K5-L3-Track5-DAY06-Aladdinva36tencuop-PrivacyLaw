# Lab 6 · Ghi kết quả · Nhóm Aladdin và 36 tên cướp

> Ghi đúng kết quả máy in ra. Mỗi "…" phải được thay trước khi chạy `python3 -m labkit`.

## Chu trình 1 · Cơ sở pháp lý

- Việc nhóm cãi nhau lâu nhất (mã H5), và kết luận sau khi chữa: phân biệt giữa việc xin đồng ý cho một mục đích xử lý thông thường và hành vi bán dữ liệu cá nhân có thể thuộc trường hợp bị cấm; nếu bị cấm thì không thể coi sự đồng ý là cách hợp thức hóa. Căn cứ dự kiến: Luật 91/2025 Điều 7 khoản 6 ("Mua, bán dữ liệu cá nhân, trừ trường hợp luật có quy định khác"), mới đối chiếu qua nguồn thứ cấp (hethongphapluat.com), chưa có văn bản gốc; cần giảng viên/Pháp chế xác nhận.
- Một việc cùng dữ liệu nhưng khác mục đích thì khác kết luận (nêu cặp mã): H1 và H2. Hai hoạt động cùng sử dụng dữ liệu hành trình/vị trí: H1 dùng để thực hiện chuyến đã đặt (DUOC, THOA_THUAN); H2 dùng lịch sử chuyến để gửi quảng cáo (KHONG, cần đồng ý riêng).
- Màn hình đồng ý duy nhất hợp lệ, và điều kiện hỏng của màn hình C: Màn hình B là màn hình duy nhất có sự đồng ý hợp lệ vì đáp ứng đầy đủ năm điều kiện: tự nguyện, từng mục đích, biết rõ, khẳng định và rút được. Màn hình C không hợp lệ vì vi phạm điều kiện tự nguyện. Mặc dù tài xế có quyền chọn "Để sau", nhưng nếu từ chối thì họ không thể nhận bất kỳ cuốc xe nào. Điều này khiến tài xế bị đặt vào tình thế phải đồng ý để duy trì cơ hội làm việc và thu nhập. Vì vậy, sự đồng ý không thực sự tự nguyện. Qua đó, có thể thấy một giao diện có nút đồng ý và nút từ chối chưa đủ để chứng minh sự đồng ý hợp lệ. Cần xem xét hậu quả thực tế khi người dùng từ chối.

## Chu trình 2 · Yêu cầu của chủ thể

| Yêu cầu | Hạn thực hiện máy tính | Tình trạng máy in | Nhóm có đồng ý không |
|---|---|---|---|
| Y02 (xóa) | 05/12 (30 ngày, vì có bên xử lý và bản sao bên ngoài) | phản hồi trễ 3 ngày (hạn phản hồi 09/11, phản hồi 12/11); thực hiện xong 04/12, đúng hạn | Có. Thực hiện đúng hạn nhưng phản hồi trễ vẫn là vi phạm |
| Y05 (phản đối dùng để huấn luyện) | 12/12 (15 ngày) | phản hồi trễ 1 ngày; CHƯA XONG, còn 4 ngày (tính đến 08/12) | Có. Phải ngừng dùng dữ liệu K144 ở `kho_phan_tich` (phần huấn luyện) và `tap_huan_luyen_goi_y` trước 12/12 |
| Y06 (rút đồng ý tiếp thị) | 23/12 (20 ngày, vì `cong_cu_sms` và `danh_sach_quang_cao` là bên ngoài) | CHƯA PHẢN HỒI, đã TRỄ (hạn phản hồi 07/12); thực hiện còn 15 ngày | Có. Cần phản hồi khách ngay; dừng SMS và rút khỏi tệp quảng cáo |
| Y08 (xóa) | 30/12 (30 ngày) | CHƯA XONG, còn 22 ngày; phản hồi đúng hạn | Có. Giữ `he_thong_ke_toan` theo luật, xóa ở 9 nơi còn lại |

- Bản sao mà lineage cho thấy nhưng bản đồ ban đầu không có: `file_excel_doi_tac`, file Excel một nhân viên xuất từ `kho_phan_tich` gửi đối tác bảo hiểm (tháng 9/2026). Nhóm thêm vào bản đồ với mục đích `KHAC`, cơ sở `KHONG_CO`; đây là chia sẻ không có cơ sở (giống H5), cần yêu cầu đối tác xóa, ghi nhận như sự cố và báo Nhân sự bảo vệ dữ liệu cá nhân. Ngoài ra `sao_luu` ở Singapore cũng là bản sao phải xử lý khi xóa.
- Khách Y02 đòi xóa, hệ thống nào phải giữ lại và vì sao: chỉ `he_thong_ke_toan` (hóa đơn điện tử, chứng từ thanh toán) được giữ, vì luật kế toán bắt lưu chứng từ (Luật Kế toán 88/2015/QH13, Điều 41; Nghị định 174/2016/NĐ-CP, Điều 12: tối thiểu 10 năm; cần Pháp chế xác nhận). Chỉ giữ phần hóa đơn, ngừng dùng cho mục đích khác. Chín nơi còn lại phải xóa, kể cả `sao_luu` (Singapore) và `file_excel_doi_tac` ở đối tác bảo hiểm.

## Chu trình 3 · k-ẩn danh

- Quy tắc khái quát cho bảng 12 dòng, k và l máy in: tuổi theo khoảng 10 năm (`{"khoang": 10}`), giữ quận, giữ giới tính, không bỏ dòng → 4 nhóm, k = 3, l = 1, ĐẠT.
- Nhóm nào vẫn lộ dù đã 3-ẩn danh, vì sao: nhóm 30–39 · Quận 3 · Nữ. Cả 3 người cùng đi Bệnh viện Ung bướu (l = 1), nên ai biết một phụ nữ 30–39 tuổi ở Quận 3 có trong bảng là suy ra được người đó đi bệnh viện ung bướu (tấn công đồng nhất). k-ẩn danh chỉ che danh tính, không che giá trị nhạy cảm; cần l-đa dạng (l ≥ 2).
- (Mở rộng, nếu làm) quy tắc cho tập 300 chuyến, k, l, tỷ lệ dòng bị bỏ: bỏ cột tuổi, giữ quận, giữ giới tính, bỏ nhóm nhỏ hơn 5 → 26 nhóm, k = 5, l = 2, bỏ 6/300 dòng (2,0%), ĐẠT. Phương án khác cũng đạt: tuổi khoảng 10 năm gộp từ 50+, bỏ quận, giữ giới tính → k = 7, l = 4, không bỏ dòng nhưng mất toàn bộ thông tin vị trí.

## Lab 6 · DPIA

- Số chặng ra nước ngoài máy tìm được: 4 (API FaceCheck, sao lưu đám mây Singapore, FaceCheck dùng ảnh cải thiện mô hình, SDK bên thứ ba chưa rõ nơi lưu) · số trường thu thừa: máy in 0, vì danh bạ và danh sách ứng dụng đã nằm trong P6; nhóm coi 2 trường này là thừa vì P6 `KHONG_CO` cơ sở và không phục vụ tính năng (xử lý ở mục 3 `dpia.md`).
- Rủi ro còn lại cao nhất sau biện pháp: 4 (R1 khóa tài khoản tự động sau quét mặt, R2 điểm an toàn hạ ưu tiên xếp chuyến) · kết luận trong `dpia.md`: DUNG
- Câu hỏi nhóm muốn gửi Pháp chế: (H5) Việc CaseCo bán lịch sử chuyến đi của khách hàng cho công ty bảo hiểm để họ định giá phí bảo hiểm xe có thuộc hành vi mua, bán dữ liệu cá nhân bị nghiêm cấm theo Điều 7 khoản 6 Luật 91/2025/QH15 không? Ngoại lệ "trừ trường hợp luật có quy định khác" được áp dụng trong những trường hợp nào? Sự đồng ý của khách hàng có được xem là căn cứ ngoại lệ cho hành vi mua bán này không?

**Kết luận:** DUNG. Cả sáu mục đích của FaceCheck và SafeScore chưa có cơ sở pháp lý (đồng ý của tài xế không tự nguyện), có 4 chặng ra nước ngoài chưa có hồ sơ, và hai quyết định tự động ảnh hưởng thu nhập tài xế. Chỉ trình lại khi Pháp chế xác nhận cơ sở cho P1, P2, bỏ P3–P6 và làm đủ biện pháp trong `rui-ro.csv`.

## Nguồn AI (theo RULES.md)

- @laminh-h (gói Cơ sở pháp lý và đồng ý, capstone mục 3 và hai ý đầu mục "Bảo vệ dữ liệu cá nhân" của Charter): dùng trợ lý AI Claude để giải thích quy trình và các mã hợp lệ, gõ nội dung vào `co-so-phap-ly.csv`, `dong-y.csv`, `muc-dich.csv`, `lab-6.md`, `capstone/`, chạy `kiem_co_so.py`, `kiem_dong_y.py`, `kiem_dpia.py`, `labkit` và góp ý bằng câu hỏi. Kết luận pháp lý (ket_luan, co_so, nguyen_tac, chấm năm điều kiện, mục đích DPIA) do thành viên tự quyết.
- Trích dẫn Luật 91/2025 Điều 7 khoản 6 (H5): trợ lý AI tìm qua nguồn thứ cấp hethongphapluat.com, chưa đối chiếu văn bản gốc; cần giảng viên/Pháp chế xác nhận.
- Gói Yêu cầu của chủ thể và luồng dữ liệu (`ban-do-muc-dich.csv`, `luong-du-lieu.csv`, mục 4 `dpia.md`), gói Khái quát và tính cần thiết (`khai-quat.json`, mục 3 `dpia.md`), gói Rủi ro và hoàn thiện DPIA (`rui-ro.csv`, mục 1, 2, 5, 6 `dpia.md`), các mục Chu trình 2, 3, Lab 6 trong file này và phần capstone còn lại: trợ lý AI Claude soạn nội dung theo yêu cầu của nhóm và chạy `kiem_yeu_cau.py`, `kiem_an_danh.py`, `kiem_dpia.py`, `labkit`. Các rủi ro R1–R10, kết luận DUNG, căn cứ giữ hóa đơn (Luật Kế toán 88/2015 Điều 41, Nghị định 174/2016 Điều 12) và các hạn 72 giờ, 60 ngày do AI gợi ý; nhóm cần kiểm lại với slide và văn bản gốc.
