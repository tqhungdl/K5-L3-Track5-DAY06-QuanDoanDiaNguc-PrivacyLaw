# Lab 6 · Ghi kết quả · Nhóm Quân Đoàn Địa Ngục

> Ghi đúng kết quả máy in ra. Mỗi "…" phải được thay trước khi chạy `python3 -m labkit`.

## Chu trình 1 · Cơ sở pháp lý

- Ca chọn để thảo luận lại: **H7**, điều phối xe bằng số chuyến tổng hợp. Cần phân biệt căn cứ xử lý dữ liệu nguồn với việc sử dụng bảng gộp sau khi đã kiểm tra khả năng nhận dạng lại.
- **H1 và H2** đều liên quan dữ liệu chuyến đi. H1 dùng vị trí chuyến để thực hiện đặt xe và tính cước. H2 dùng lịch sử chuyến để tiếp thị, trong khi khách chưa bật đồng ý tiếp thị.
- **B** là màn hình duy nhất được đánh giá hợp lệ. **C** thiếu tính tự nguyện do chọn “Để sau” khiến tài xế không nhận được chuyến. [Bảng cơ sở pháp lý](co-so-phap-ly.csv) · [Bảng đồng ý](dong-y.csv)

## Chu trình 2 · Yêu cầu của chủ thể

| Yêu cầu | Hạn thực hiện máy tính | Tình trạng máy in | Nhóm có đồng ý không |
|---|---|---|---|
| Y02 (xóa) | 05/12 (30 ngày vì có bên xử lý, bên thứ ba cùng làm) | phản hồi trễ 3 ngày (hạn 09/11, phản hồi 12/11); xong 04/12 trong hạn; giữ `he_thong_ke_toan` | Đồng ý. Nhưng "xong" chỉ đúng nếu đã xóa cả `sao_luu` (Singapore), `danh_sach_quang_cao` (nền tảng quảng cáo) và bản `file_excel_doi_tac` đã gửi bảo hiểm; hồ sơ chưa có bằng chứng |
| Y05 (phản đối dùng để huấn luyện) | 12/12 (15 ngày) | phản hồi trễ 1 ngày (hạn 01/12, phản hồi 02/12); chưa xong, còn 4 ngày | Đồng ý. Chỉ `tap_huan_luyen_goi_y` có mục đích HUAN_LUYEN; phải loại khách khỏi tập và khỏi lần chép quý sau từ `kho_phan_tich` |
| Y06 (rút đồng ý tiếp thị) | 23/12 (20 ngày vì `cong_cu_sms` là bên xử lý) | chưa phản hồi, đã trễ (hạn 07/12); chưa xong, còn 15 ngày | Đồng ý. Phải phản hồi ngay và báo nhà mạng gỡ số khỏi danh sách SMS, gỡ khỏi `danh_sach_quang_cao` |
| Y08 (xóa) | 30/12 (30 ngày) | chưa xong, còn 22 ngày; giữ `he_thong_ke_toan` | Đồng ý. Lần này phải xử lý luôn `file_excel_doi_tac` (đã có trong bản đồ) |

- Bản sao mà lineage cho thấy nhưng bản đồ ban đầu không có: `file_excel_doi_tac`. Một nhân viên xuất Excel từ `kho_phan_tich` gửi đối tác bảo hiểm (9/2026), không có mục đích hay cơ sở pháp lý (ghi `KHAC`, `KHONG_CO`). Nó nằm ngoài CaseCo nên máy coi là bên ngoài, hạn xóa thành 30 ngày. Cần thu hồi hoặc yêu cầu đối tác xóa và xác nhận bằng văn bản.
- Khách Y02 đòi xóa, hệ thống nào phải giữ lại và vì sao: `he_thong_ke_toan` (hóa đơn điện tử, chứng từ thanh toán), giữ theo Luật Kế toán 88/2015/QH13, Điều 41 (Luật 91/2025, Điều 19 khoản 1 điểm đ). Chỉ giữ phần chứng từ, chặn dùng cho mọi mục đích khác. 9 nơi còn lại phải xóa, kể cả bản sao lưu ở Singapore.

## Chu trình 3 · k-ẩn danh

- Gộp tuổi theo khoảng 10 năm, giữ quận và giới tính. Máy in 12 dòng, 4 nhóm, **k = 3, l = 1**, bỏ 0 dòng.
- Nhóm **nữ, Quận 3, 30–39 tuổi** có cả 3 dòng cùng điểm đến **Bệnh viện Ung bướu**, nên biết nhóm là suy ra được điểm đến.

## Lab 6 · DPIA

- Máy in **3 chặng** được gắn nhãn ra nước ngoài (2 đã xác định đi Singapore và 1 chặng SDK chưa biết nơi xử lý), **0 trường** nằm ngoài hợp các trường đã khai báo ở bảng mục đích. Việc xuất hiện trong cột trường cần chưa chứng minh tính cần thiết. Hai trường SDK được yêu cầu tắt trong phương án.
- Bảng rủi ro có **7 dòng**. Điểm cao nhất trước biện pháp là **9**. Điểm sau biện pháp cao nhất dự kiến là **3** nếu các biện pháp được triển khai và kiểm chứng. P6 chỉ có phương án đồng ý riêng dự kiến. Biện pháp hiện tại trong R2 là bỏ quyền tái sử dụng ảnh khỏi hợp đồng. Kết luận DPIA **DUNG** vì còn mục đích chưa chứng minh căn cứ và biện pháp chưa được kiểm chứng.
- Câu hỏi cho Pháp chế: tài xế có thuộc phạm vi người lao động để xem xét ngoại lệ lưu dữ liệu trên đám mây ở chặng sao lưu không, và hồ sơ chuyển dữ liệu hiện có bao phủ chặng nào? [DPIA và nguồn pháp lý](dpia.md) · [Bảng rủi ro và biện pháp](rui-ro.csv)

**Kết luận:** Hồ sơ lab ghi rõ các mục đích, bản sao, giới hạn ẩn danh và điều kiện để đánh giá lại các tính năng. Phương án FaceCheck/SafeScore hiện tại dừng.
