# DPIA · FaceCheck và SafeScore · Nhóm Aladdin và 36 tên cướp

> Mẫu cho Lab 6. Thay mọi "…" bằng nội dung thật. Các bảng chi tiết nằm trong `luong-du-lieu.csv`, `muc-dich.csv`, `rui-ro.csv`;
> ở đây chỉ viết phần máy không tính được. Chạy `python3 scripts/kiem_dpia.py` để soát.
>
> Thứ tự các mục bám nội dung báo cáo đánh giá tác động (Mẫu số 10; Nghị định 356/2025, Điều 19 khoản 3):
> thông tin các bên → mô tả mục đích, loại dữ liệu, hoạt động xử lý, sơ đồ luồng → đánh giá tuân thủ → rủi ro, hậu quả
> → biện pháp giảm thiểu → kết luận. Hồ sơ thật gửi cơ quan chuyên trách trong 60 ngày kể từ khi bắt đầu xử lý (Luật 91, Điều 21), kèm Mẫu 02a/02b, hợp đồng xử lý dữ liệu và
> các chính sách liên quan; lab chỉ làm phần báo cáo.

## 1 · Mô tả

- Tính năng làm gì, cho ai, từ khi nào: FaceCheck quét mặt tài xế mỗi đầu ca, so với ảnh căn cước lúc tuyển để chặn cho mượn tài khoản (41 vụ trong quý 3/2026); SafeScore ghi GPS, tốc độ, gia tốc liên tục để tính điểm an toàn hằng tuần, dùng cho xếp chuyến, thưởng và kỷ luật. Áp dụng cho toàn bộ tài xế CaseCo, theo đặc tả bản 0.9; chưa triển khai, đang chờ DPIA.
- Bên kiểm soát dữ liệu: CaseCo · Bên xử lý (nhà cung cấp): FaceCheck Pte. Ltd. (API nhận diện, Singapore), nhà cung cấp dịch vụ đám mây (sao lưu, vùng Singapore); nhà cung cấp SDK phân tích là bên thứ ba, chưa rõ nơi lưu.
- Số tài xế bị ảnh hưởng (ước lượng): toàn bộ tài xế đang hoạt động; đặc tả chưa nêu con số, đã đề nghị nhóm sản phẩm bổ sung trước khi trình ký.

## 2 · Mục đích, loại dữ liệu và luồng

- Bảng mục đích ở `muc-dich.csv`, luồng ở `luong-du-lieu.csv`, sơ đồ máy sinh ở `ket-qua/dpia-tom-tat.md`.
- Dữ liệu cá nhân nhạy cảm trong luồng (chép dòng máy in) và vì sao mỗi loại là nhạy cảm: "Dữ liệu nhạy cảm trong luồng: anh_cccd, anh_khuon_mat, danh_sach_ung_dung, toa_do_gps, vector_khuon_mat". `anh_khuon_mat` và `vector_khuon_mat` là dữ liệu sinh trắc học dùng để nhận diện một người (vector vẫn là sinh trắc học dù không phải ảnh); `anh_cccd` là ảnh giấy tờ tùy thân; `toa_do_gps` là vị trí qua dịch vụ định vị, ghi liên tục nên lộ nơi ở và thói quen đi lại; `danh_sach_ung_dung` là dữ liệu theo dõi hành vi trên không gian mạng. Ngoài ra `danh_ba_dien_thoai` tuy là dữ liệu cơ bản nhưng chứa dữ liệu của người thứ ba không liên quan tới CaseCo.

## 3 · Cần thiết và cân xứng

- Quét mặt mỗi ca có cần không, hay mỗi tuần, hay chỉ khi có dấu hiệu bất thường? Vì sao: Không cần mỗi ca. 41 vụ mượn tài khoản trong một quý là con số nhỏ so với số ca, nên quét mặt toàn bộ tài xế mỗi ca là không cân xứng. Đề xuất: quét ngẫu nhiên tối đa một lần mỗi tuần, cộng thêm quét khi có dấu hiệu bất thường (đăng nhập thiết bị mới, hành khách phản ánh tài xế không giống ảnh, đổi số điện thoại). Cách ít xâm phạm hơn: so khớp trên điện thoại với mẫu đã lưu trên máy, chỉ gửi kết quả khớp về CaseCo.
- Có cần gửi `anh_cccd` sang nhà cung cấp không, hay chỉ lần đầu: Chỉ lần đầu, lúc đăng ký mẫu khuôn mặt (và nên đối chiếu ở Việt Nam). Các lần sau so với mẫu đã duyệt; không gửi ảnh căn cước ra nước ngoài mỗi ca.
- GPS mỗi giây kể cả lúc không chở khách có cần không: Không. Mục đích là đánh giá cách lái khi làm việc, nên chỉ cần dữ liệu khi đang bật nhận chuyến hoặc đang trong chuyến. Ngoài giờ đó là theo dõi đời tư. Cách ít xâm phạm hơn: tính sự kiện phanh gấp, tăng tốc gấp, quá tốc độ ngay trên điện thoại và chỉ gửi số sự kiện theo chuyến, không gửi tọa độ thô; nếu cần GPS thì giảm tần suất và lưu ngắn hạn.
- Những trường máy báo "thu thừa", nhóm xử lý thế nào: Máy in "không có" vì `danh_ba_dien_thoai` và `danh_sach_ung_dung` đã được ghi vào mục đích P6 (SDK phân tích). Nhưng P6 là `KHONG_CO` cơ sở pháp lý và không phục vụ FaceCheck hay SafeScore, nên nhóm coi hai trường này là thu thừa: tắt trong cấu hình SDK, yêu cầu nhà cung cấp SDK xóa dữ liệu đã thu (rủi ro R6). `anh_cccd` mỗi ca và GPS ngoài giờ chở khách cũng bị cắt như hai ý trên.
- Điều khoản "nhà cung cấp dùng ảnh để cải thiện mô hình": chấp nhận, đàm phán lại hay từ chối: Đàm phán lại để bỏ điều khoản; không bỏ được thì từ chối và đổi nhà cung cấp. Đây là mục đích riêng của FaceCheck (P5, `KHONG_CO`), ảnh mặt "đã ẩn danh hóa" vẫn có thể nhận diện lại, và thời hạn lưu 90 ngày dài hơn mức cần (chỉ cần tới khi trả kết quả).

## 4 · Chuyển ra nước ngoài

- Các chặng ra nước ngoài nhóm tìm được: (1) A1 `app_tai_xe → facecheck_api_singapore`: `anh_khuon_mat`, `anh_cccd` sang API FaceCheck tại Singapore; (2) C1 `kho_tai_xe → sao_luu_dam_may_singapore`: toàn bộ kho tài xế (ảnh, vector, căn cước, GPS, điểm) sao lưu hằng đêm sang đám mây vùng Singapore; (3) A5 `facecheck_api_singapore → cai_thien_mo_hinh_facecheck`: ảnh giữ 90 ngày và dùng cải thiện mô hình, vẫn ở nước ngoài; (4) C2 `app_tai_xe → sdk_phan_tich_ben_thu_ba`: danh bạ, danh sách ứng dụng, chưa rõ nơi lưu, tạm coi là nước ngoài cho tới khi đội hạ tầng xác minh.
- Hồ sơ cần lập, gửi ai, hạn bao lâu: Hồ sơ đánh giá tác động chuyển dữ liệu cá nhân ra nước ngoài (báo cáo Mẫu số 09, nộp kèm Mẫu 01a/01b; Nghị định 356/2025, Điều 18), kèm hợp đồng xử lý dữ liệu với FaceCheck và nhà cung cấp đám mây; gửi cơ quan chuyên trách bảo vệ dữ liệu cá nhân của Bộ Công an (A05) trong 60 ngày kể từ ngày đầu tiên chuyển (Luật 91/2025, Điều 20). Nhóm đề nghị lập xong trước khi bật tính năng, không đợi hết 60 ngày. Câu hỏi cho Pháp chế: một hồ sơ có phủ được cả API và sao lưu không, hay mỗi bên nhận một hồ sơ?

## 5 · Quyền của tài xế

- Tài xế được biết những gì trước khi bật tính năng: dữ liệu nào bị thu (ảnh mặt, ảnh căn cước, GPS, tốc độ, gia tốc), cho mục đích nào, ai nhận (FaceCheck Pte. Ltd. tại Singapore, nhà cung cấp đám mây), thời hạn lưu, điểm an toàn được tính và dùng thế nào, hậu quả của việc không khớp hoặc điểm thấp, và các quyền xem, sửa, xóa, phản đối, khiếu nại. Không dùng màn hình kiểu C (từ chối thì không nhận cuốc) để coi là đồng ý.
- Tài xế khiếu nại điểm an toàn hoặc khóa tài khoản sai ở đâu, ai xem lại: mục "Khiếu nại dữ liệu" trong app tài xế và tổng đài tài xế; một nhân viên bộ phận Vận hành tài xế xem lại (không phải mô hình), trả lời trong 4 giờ làm việc với khóa tài khoản và trong 2 ngày làm việc với điểm an toàn; Giám đốc vận hành tài xế chịu trách nhiệm hạn này.
- Thời hạn lưu ảnh, vector, GPS và việc khi hết hạn: ảnh mặt xóa ngay sau khi có kết quả khớp (CaseCo và FaceCheck); vector mẫu giữ tới khi tài xế nghỉ rồi xóa trong 30 ngày; `ket_qua_khop` 12 tháng; GPS thô 30 ngày; `diem_an_toan` 12 tháng. Hết hạn thì xóa tự động ở kho tài xế, sau đó bản sao lưu bị ghi đè theo vòng sao lưu; lưu bằng chứng xóa.
- Tài xế rút đồng ý hoặc phản đối ở đâu, CaseCo phải phản hồi và thực hiện trong bao lâu (Nghị định 356, Điều 5), và việc phải báo tới FaceCheck: trong app tài xế (Cài đặt › Quyền riêng tư) hoặc tổng đài; CaseCo phản hồi trong 2 ngày làm việc và thực hiện trong 15 ngày, hoặc 20 ngày vì FaceCheck và nhà cung cấp đám mây phải cùng làm. CaseCo gửi yêu cầu cho FaceCheck để ngừng xử lý và xóa ảnh đã nhận, và yêu cầu FaceCheck xác nhận bằng văn bản.
- Nếu ảnh, vector hoặc GPS bị lộ: báo tài xế trong bao lâu, báo cơ quan nào theo mẫu nào, lưu hồ sơ vi phạm bao lâu, FaceCheck phải báo CaseCo thế nào (Nghị định 356, Điều 28–29): báo tài xế bị ảnh hưởng trong 72 giờ kể từ khi phát hiện; thông báo cơ quan chuyên trách của Bộ Công an (A05) trong 72 giờ theo mẫu thông báo vi phạm của Nghị định 356; lập và lưu biên bản, hồ sơ vi phạm. FaceCheck phải báo CaseCo ngay khi phát hiện để CaseCo kịp hạn 72 giờ, ghi vào hợp đồng xử lý dữ liệu. Câu hỏi cho Pháp chế: số hiệu mẫu thông báo và thời gian lưu hồ sơ vi phạm theo Điều 28–29.

## 6 · Kết luận

**Kết luận:** DUNG

<!-- Một trong: CHAP_NHAN · CHAP_NHAN_CO_DIEU_KIEN · DUNG -->

- Điều kiện kèm theo (nếu có): Dừng triển khai cả FaceCheck và SafeScore vì cả sáu mục đích P1–P6 trong `muc-dich.csv` đều chưa có cơ sở pháp lý (không dùng được đồng ý của tài xế vì đồng ý không tự nguyện). Chỉ trình lại hội đồng khi đủ: (1) Pháp chế xác định được cơ sở cho P1 và P2 (ví dụ điều khoản trong thỏa thuận với tài xế) bằng văn bản; (2) bỏ P3 (xếp chuyến theo điểm), P4 (kỷ luật), P5 (FaceCheck cải thiện mô hình), P6 (SDK thu danh bạ, danh sách ứng dụng); (3) quét mặt không mỗi ca, không gửi `anh_cccd` mỗi ca, GPS chỉ khi đang làm việc; (4) bỏ khóa tài khoản tự động, có người xem lại; (5) đã lập hồ sơ chuyển dữ liệu ra nước ngoài và ký hợp đồng xử lý dữ liệu; (6) có lịch lưu giữ và kênh khiếu nại trong app.
- Rủi ro còn lại cao nhất và vì sao chấp nhận được hoặc không: điểm 4 sau biện pháp, ở R1 (khóa tài khoản sai sau quét mặt) và R2 (điểm an toàn sai làm giảm ưu tiên xếp chuyến); cả hai đều là quyết định tự động ảnh hưởng thu nhập. Mức 4 chỉ đạt được nếu làm đủ biện pháp; hiện chưa có biện pháp nào được triển khai, nên rủi ro thực tế vẫn ở mức 9 và không chấp nhận được. R3 (chuyển ra nước ngoài) còn 3 vì dữ liệu sinh trắc vẫn rời Việt Nam dù có hồ sơ.
- Người ký (owner nghiệp vụ): Giám đốc vận hành tài xế · Nhân sự bảo vệ dữ liệu: Nhân sự bảo vệ dữ liệu cá nhân của CaseCo · Ngày: 07/12/2026
