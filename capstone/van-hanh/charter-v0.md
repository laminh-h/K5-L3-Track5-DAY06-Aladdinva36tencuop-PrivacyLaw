# Charter quản trị dữ liệu CaseCo · v0 · Nhóm …

> Charter này lớn dần qua 13 ngày. Chép các mục đã nộp ở Checkpoint 1 (Ngày 2–5) từ fork Ngày 5, kể cả phần sửa theo phản hồi. Ngày 6 điền mục "Bảo vệ dữ liệu cá nhân". Các mục khác để nguyên dòng "Điền ở Ngày …".

## Phạm vi và mục tiêu

Điền ở Ngày 12.

## Vai trò

Điền ở Ngày 5: chép bảng RACI nhóm làm ở Ngày 2 vào đây (bắt buộc cho Checkpoint 1). Ngày 12 rà lại.

## Glossary & catalog

- Ai sở hữu chương trình catalog (chức danh): …
- Baseline độ phủ "đủ cả ba" (owner, mô tả đã duyệt, dữ liệu cá nhân) trên các dòng catalog, ngày đo (lấy từ `python3 -m labkit`): …
- Mục tiêu sau 90 ngày (số, hạn và một chỉ số chất lượng đi kèm): …
- Quy tắc mô tả do AI viết: …
- Luồng duyệt thuật ngữ (ai đề xuất, ai duyệt, trạng thái nào): …
- Nhịp rà lại catalog và glossary: …
- Chỉ số này có thể bị "làm đẹp" thế nào, và nhóm chặn bằng cách nào: …

## Lineage và chất lượng dữ liệu

Điền ở Ngày 4 (chép từ fork Ngày 4).

> Thay dòng "Điền ở Ngày 4." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Owner chương trình chất lượng dữ liệu (chức danh): <một chức danh, không phải đơn vị hay Data Engineering>
> - CDE trọng yếu và số quy tắc của mỗi CDE: <từ capstone/chat-luong/quy-tac-cde.md>
> - Mức sự cố 1/2/3 và SLA khoanh vùng: <từ capstone/chat-luong/sla.csv>
> - Quy tắc nào chặn pipeline, quy tắc nào chỉ cảnh báo, và vì sao: <...>
> - Lineage cột và thay đổi nguồn nguy hiểm nhất: <link capstone/chat-luong/lineage-cot.md>
> - Hợp đồng với bên cung cấp: số ngày báo trước khi đổi kiểu hoặc đơn vị: <...>
> - Chi phí một lỗi theo quy tắc 1-10-100 (phòng ngừa, sửa, để lọt): <một ví dụ của CaseCo>
> - Kết quả do trợ lý AI nháp được duyệt thế nào (skill caseco-dq-rule, caseco-dq-incident): <...>
> - Nhịp rà quy tắc và ngưỡng: <...>

## Phân loại, truy cập và vòng đời

Điền ở Ngày 5.

> Thay dòng "Điền ở Ngày 5." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Bốn lớp dữ liệu của CaseCo và quy tắc xử lý tối thiểu của mỗi lớp (lưu, truyền, chia sẻ, dán vào công cụ AI): <...>
> - Cách lớp nội bộ khớp với phân loại pháp lý (dữ liệu cá nhân cơ bản, nhạy cảm; dữ liệu quan trọng, cốt lõi): <...>
> - Ai duyệt phân loại một trường mới, và trong bao lâu: <...>
> - Mô hình truy cập (RBAC, ABAC hay kết hợp) và một ví dụ điều kiện ABAC: <link ngay-05/ma-tran-truy-cap.csv>
> - Ai duyệt cấp quyền vào dữ liệu Hạn chế, và nhịp rà quyền: <...>
> - Kỹ thuật bảo vệ cho từng lớp khi lưu, khi hiển thị, khi đưa sang phân tích: <...>
> - Khóa token và khóa mã hóa do ai giữ, ở đâu: <...>
> - Lịch lưu giữ, người ký lệnh xóa, cách lưu bằng chứng xóa, và ai được đặt hoặc gỡ lệnh giữ pháp lý: <link ngay-05/lich-luu-giu.csv>
> - Một câu hỏi về căn cứ pháp lý đã gửi Pháp chế và đang chờ trả lời: <...>

## Bảo vệ dữ liệu cá nhân

- Cơ sở pháp lý cho ba hoạt động xử lý chính của CaseCo, theo Luật 91/2025 (Điều 9 hoặc Điều 19):
  - Cung cấp dịch vụ vận chuyển: `THOA_THUAN` (Điều 19) – xử lý dữ liệu cần thiết để thực hiện chuyến đi mà khách hàng đã đặt.
  - Quảng cáo, tiếp thị: `DONG_Y` (Điều 9) – cần sự đồng ý tự nguyện, rõ ràng và riêng cho mục đích quảng cáo.
  - Xác minh danh tính và đánh giá an toàn tài xế (FaceCheck, SafeScore): `KHONG_CO` theo DPIA Lab 6 (`ngay-06/muc-dich.csv`, P1–P2) – không dùng được `DONG_Y` vì màn hình C khiến tài xế mất cơ hội nhận chuyến nếu từ chối, nên đồng ý không tự nguyện; chưa xác định được căn cứ khác. Đã gửi Pháp chế hỏi thỏa thuận với tài xế có quy định riêng về xác minh danh tính không; chưa có căn cứ thì chưa triển khai.
- Cách xin, lưu bằng chứng và cho rút lại sự đồng ý (theo từng mục đích, không mặc định): CaseCo thiết kế màn hình xin đồng ý theo mẫu B: lựa chọn đồng ý được để trống mặc định, không bắt buộc khách hàng phải đồng ý để tiếp tục sử dụng dịch vụ. Mỗi mục đích xử lý có lựa chọn riêng, nêu rõ loại dữ liệu, mục đích sử dụng, đơn vị xử lý và quyền của khách hàng. Khi khách hàng chủ động tích chọn, hệ thống lưu mã khách hàng, mục đích đồng ý, nội dung và phiên bản thông báo, thời điểm đồng ý và trạng thái lựa chọn. Khách hàng có thể rút lại đồng ý ngay trong ứng dụng bằng thao tác dễ tìm, tương đương với thao tác đồng ý. Khi nhận yêu cầu rút, CaseCo cập nhật trạng thái, ngừng xử lý dữ liệu cho mục đích tương ứng và ghi nhận thời điểm thực hiện (Luật 91/2025, Điều 9; Điều 10 về rút lại sự đồng ý).
- Quy trình yêu cầu của chủ thể: kênh nhận là app, email và tổng đài, mọi yêu cầu ghi vào một sổ yêu cầu chung; xác minh bằng mã OTP gửi về số điện thoại đã đăng ký hoặc đăng nhập app; owner chịu hạn là Trưởng bộ phận Chăm sóc khách hàng. Thời hạn (Nghị định 356, Điều 5): phản hồi trong 2 ngày làm việc; thực hiện trong 10 ngày với xem, sửa, cung cấp (15 ngày nếu có bên ngoài cùng làm), 15 ngày với rút đồng ý, phản đối, hạn chế (20 ngày), 20 ngày với xóa (30 ngày). Danh sách hệ thống phải xử lý theo mục đích ở `ngay-06/ban-do-muc-dich.csv`, gồm cả `sao_luu` và `file_excel_doi_tac`. Bài học từ 8 yêu cầu: Y02 phản hồi trễ 3 ngày, Y05 trễ 1 ngày, Y06 chưa phản hồi quá hạn.
- Danh sách các chặng chuyển dữ liệu ra nước ngoài và tình trạng hồ sơ đánh giá: (1) `sao_luu` cơ sở dữ liệu khách sang đám mây Singapore; (2) `danh_sach_quang_cao` tải lên nền tảng quảng cáo nước ngoài; (3) ảnh mặt và ảnh căn cước tài xế tới API FaceCheck Singapore; (4) sao lưu kho tài xế sang Singapore; (5) SDK phân tích trong app tài xế, chưa rõ nơi lưu. Tình trạng: chưa chặng nào có hồ sơ đánh giá tác động chuyển dữ liệu ra nước ngoài (Mẫu số 09, Nghị định 356 Điều 18; nộp A05 trong 60 ngày kể từ lần chuyển đầu, Luật 91 Điều 20). Chặng (1) và (2) đang chạy nên ưu tiên lập trước; (3)–(5) gắn với FaceCheck/SafeScore đang dừng.
- DPIA đã làm, kết luận, rủi ro còn lại và người ký: FaceCheck và SafeScore (`ngay-06/dpia.md`): kết luận DUNG vì P1–P6 chưa có cơ sở pháp lý; rủi ro còn lại cao nhất 4 sau biện pháp (khóa tài khoản tự động, điểm an toàn hạ ưu tiên xếp chuyến); ký: Giám đốc vận hành tài xế, Nhân sự bảo vệ dữ liệu cá nhân, 07/12/2026. Tệp đối tượng quảng cáo (`capstone/dpia-nhap.md`, bản nháp): chấp nhận có điều kiện, rủi ro còn lại 3; ký: Giám đốc Marketing.
- Kỹ thuật tăng cường quyền riêng tư cho dữ liệu chia sẻ, công bố (k, l, ngưỡng gộp tối thiểu): bảng công bố phải đạt k ≥ 5 và l ≥ 2 với cột nhạy cảm (điểm đến), bỏ không quá 5% số dòng (tập 300 chuyến đạt k = 5, l = 2, bỏ 2%, quy tắc ở `ngay-06/khai-quat.json`); bảng 12 dòng trên slide đạt k = 3 nhưng l = 1 nên không được công bố. Số liệu gộp (như số chuyến theo quận để điều phối) không hiển thị ô dưới 5 người. Email chia sẻ cho nền tảng quảng cáo chỉ được băm, và vẫn coi là dữ liệu cá nhân.
- Nhân sự bảo vệ dữ liệu cá nhân và người nhận báo cáo vi phạm: Nhân sự bảo vệ dữ liệu cá nhân của CaseCo (chức danh, báo cáo trực tiếp Ban điều hành) nhận mọi báo cáo vi phạm từ nhân viên và từ bên xử lý (FaceCheck, nhà mạng, nhà cung cấp đám mây phải báo ngay khi phát hiện theo hợp đồng); trong 72 giờ kể từ khi phát hiện thông báo A05 và người bị ảnh hưởng (Nghị định 356, Điều 28–29), lập và lưu hồ sơ vi phạm. File Excel gửi đối tác bảo hiểm tháng 9/2026 được ghi nhận là vi phạm đầu tiên cần xử lý.

> Thay dòng "Điền ở Ngày 6." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Cơ sở pháp lý cho ba hoạt động xử lý chính của CaseCo, theo Luật 91/2025 (Điều 9 hoặc Điều 19): <...>
> - Cách xin, lưu bằng chứng và cho rút lại sự đồng ý (theo từng mục đích, không mặc định): <...>
> - Quy trình yêu cầu của chủ thể: kênh nhận, cách xác minh, owner chịu hạn, thời hạn theo Nghị định 356 Điều 5: <link ngay-06/ban-do-muc-dich.csv>
> - Danh sách các chặng chuyển dữ liệu ra nước ngoài và tình trạng hồ sơ đánh giá: <...>
> - DPIA đã làm, kết luận, rủi ro còn lại và người ký: <link ngay-06/dpia.md>
> - Kỹ thuật tăng cường quyền riêng tư cho dữ liệu chia sẻ, công bố (k, l, ngưỡng gộp tối thiểu): <link ngay-06/khai-quat.json>
> - Nhân sự bảo vệ dữ liệu cá nhân và người nhận báo cáo vi phạm: <...>
