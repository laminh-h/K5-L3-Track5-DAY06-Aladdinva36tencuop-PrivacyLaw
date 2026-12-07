# TEAM · Track 5 · Day 06

- **Tên nhóm:** Aladdin và 36 tên cướp
- **Lớp**
- **Nhóm đọc chéo DPIA của chúng tôi**

## Thành viên

Trên fork công khai, dùng tên GitHub và để trống họ tên, MSSV. Ghi phần việc ở Lab 6 và capstone Ngày 6 vào cột Phân công.

| STT | Tên GitHub | Họ và tên | MSSV | Phân công |
|---:|---|---|---|---|
| 1 | laminh-h | Hoàng Lam Minh | 2A202603566 | Cơ sở pháp lý và đồng ý: `co-so-phap-ly.csv`, `dong-y.csv`; DPIA: `muc-dich.csv`; mục Chu trình 1 trong `lab-6.md` |
| 2 | dihnhuonq130104 | Đinh Thị Hường | 2A202603569 | Yêu cầu của chủ thể và luồng dữ liệu: `ban-do-muc-dich.csv`, `luong-du-lieu.csv`, mục 4 `dpia.md`; mục Chu trình 2 trong `lab-6.md`; capstone: luồng dữ liệu, mục quy trình yêu cầu và chuyển ra nước ngoài của Charter |
| 3 | nghongsan | Nguyễn Thị Hồng San | 2A202603513 | Khái quát và tính cần thiết: `khai-quat.json`, mục 3 `dpia.md`; mục Chu trình 3 trong `lab-6.md`; capstone: mục cần thiết, mục kỹ thuật tăng cường quyền riêng tư của Charter |
| 4 | Thuydesign | Nguyễn Thị Thanh Thúy | 2A202603523 | Rủi ro và hoàn thiện DPIA: `rui-ro.csv`, mục 1, 2, 5, 6 `dpia.md`; mục Lab 6 trong `lab-6.md`; capstone: rủi ro, kết luận, mục DPIA và nhân sự bảo vệ dữ liệu của Charter |

## Chọn một gói việc · nhóm 4 người

Mỗi thành viên chọn **một gói** và ghi tên GitHub vào cột phụ trách; mỗi gói có một người phụ trách chính. Phần DPIA đã được chia bên trong các gói, nên không cần đăng ký lần hai. Mỗi người chịu trách nhiệm hoàn thiện đầu ra trong gói của mình; cả nhóm cùng rà soát và thống nhất bản cuối.

| Gói | Việc và file đầu ra | Người phụ trách (GitHub) |
|---|---|---|
| Cơ sở pháp lý và đồng ý | Phân tích 8 hoạt động và 4 màn hình; `ngay-06/co-so-phap-ly.csv`, `ngay-06/dong-y.csv`. Đóng góp DPIA: mục đích và cơ sở; `ngay-06/muc-dich.csv` | laminh-h |
| Yêu cầu của chủ thể và luồng dữ liệu | Lập bản đồ hệ thống/mục đích, rà lineage và yêu cầu; `ngay-06/ban-do-muc-dich.csv`. Đóng góp DPIA: luồng và chuyển dữ liệu; `ngay-06/luong-du-lieu.csv`, mục 4 của `ngay-06/dpia.md` | dihnhuonq130104 |
| Khái quát và tính cần thiết | Thử quy tắc k/l; `ngay-06/khai-quat.json`. Đóng góp DPIA: rà tính cần thiết, trường thu thừa và phương án ít xâm phạm hơn; mục 3 của `ngay-06/dpia.md` | nghongsan |
| Rủi ro và hoàn thiện DPIA | Lập rủi ro/biện pháp; `ngay-06/rui-ro.csv`. Đóng góp DPIA: rà quyền, kết luận, điều kiện và chữ ký; mục 5–6 của `ngay-06/dpia.md` | Thuydesign |

Mọi người cùng cập nhật kết quả vào `ngay-06/lab-6.md`, kiểm chứng bằng chứng và rà soát các file trước khi nộp. Capstone là phần nhóm: cùng chọn tính năng, mỗi người đóng góp theo gói đã nhận và cùng duyệt bản cuối. Phân công này không định trước kết luận pháp lý hay kết luận DPIA.

## Vai trong ba chu trình và Lab 6

Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON, Markdown), **Người đọc** (đọc to đặc tả và yêu cầu, giữ giờ, đối chiếu luật trên slide), **Người chạy** (chạy script, ghi kết quả vào `ngay-06/lab-6.md`).
Với nhóm bốn người, thành viên thứ tư hỗ trợ kiểm chứng bằng chứng/ghi biên bản; luân phiên người hỗ trợ cùng các vai chính qua các chu trình.

| Phần | Người gõ | Người đọc | Người chạy |
|---|---|---|---|
| Chu trình 1 · cơ sở pháp lý | laminh-h | dihnhuonq130104 | nghongsan (hỗ trợ: Thuydesign) |
| Chu trình 2 · yêu cầu của chủ thể | dihnhuonq130104 | nghongsan | Thuydesign (hỗ trợ: laminh-h) |
| Chu trình 3 · k-ẩn danh | nghongsan | Thuydesign | laminh-h (hỗ trợ: dihnhuonq130104) |
| Lab 6 | Thuydesign | laminh-h | dihnhuonq130104 (hỗ trợ: nghongsan) |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được.

### @dihnhuonq130104

- Việc đã làm: lập bản đồ mục đích cho 9 hệ thống và thêm `file_excel_doi_tac` mà lineage cho thấy (`ban-do-muc-dich.csv`), chạy `kiem_yeu_cau.py` cho 8 yêu cầu, vẽ 11 mũi tên luồng dữ liệu FaceCheck/SafeScore (`luong-du-lieu.csv`) và viết mục 4 (chuyển ra nước ngoài) của `dpia.md`.
- Điều học được: yêu cầu xóa phải chạm tới mọi bản sao, kể cả bản sao lưu ở nước ngoài và file Excel một nhân viên tự gửi đi; danh sách hệ thống chính thức không đủ, phải lần theo lineage. Làm đúng hạn thực hiện nhưng phản hồi trễ (Y02) vẫn là vi phạm.

### @laminh-h

- Việc đã làm: phân tích cơ sở pháp lý cho 8 hoạt động H1–H8 (`co-so-phap-ly.csv`), chấm 4 màn hình đồng ý A–D theo năm điều kiện (`dong-y.csv`), tách 6 mục đích của FaceCheck/SafeScore cho DPIA (`muc-dich.csv`) và soạn câu hỏi gửi Pháp chế về H5 (Điều 7 khoản 6).
- Điều học được: một giao diện có nút đồng ý và nút từ chối chưa đủ để chứng minh sự đồng ý hợp lệ; phải xem hậu quả thực tế khi người dùng từ chối, như màn hình C khiến tài xế không nhận được cuốc nào nên đồng ý không tự nguyện.

### @Thuydesign

- Việc đã làm: lập 10 rủi ro cho tài xế kèm biện pháp, owner và điểm sau biện pháp (`rui-ro.csv`); viết mục 1, 2, 5, 6 của `dpia.md` và đưa ra kết luận DUNG kèm điều kiện trình lại.
- Điều học được: DPIA được phép kết luận dừng; khi mọi mục đích chưa có cơ sở pháp lý thì biện pháp kỹ thuật tốt đến đâu cũng không thay được căn cứ, và rủi ro còn lại phải ghi theo biện pháp đã thật sự làm.

### @nghongsan

- Việc đã làm: thử các quy tắc khái quát trong `khai-quat.json` để bảng 12 dòng đạt k = 3 và tập 300 chuyến đạt k = 5, l = 2 (bỏ 2% số dòng); viết mục 3 (cần thiết và cân xứng) của `dpia.md`.
- Điều học được: đạt k-ẩn danh chưa có nghĩa là an toàn: nhóm 30–39 · Quận 3 · Nữ có đủ 3 người nhưng cả 3 cùng đi Bệnh viện Ung bướu, nên vẫn lộ thông tin nhạy cảm; cần thêm l-đa dạng.
