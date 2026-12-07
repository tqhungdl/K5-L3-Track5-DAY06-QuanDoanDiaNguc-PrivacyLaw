# Capstone · Bản nháp DPIA · Nhóm …

> 35 phút trong lớp, hoàn thiện trước Ngày 7. Chọn **một** tính năng thật của CaseCo trong catalog của nhóm (không phải FaceCheck,
> SafeScore). Gợi ý: chia sẻ lịch sử chuyến với đối tác bảo hiểm; ghi âm cuộc gọi tổng đài; gợi ý điểm đến; tệp đối tượng quảng cáo.
> Dùng đúng sáu bước của Lab 6. Thay mọi "…" rồi chạy `python3 -m labkit --capstone`.

## 1 · Mô tả

- Tính năng: … · Bên kiểm soát: … · Bên xử lý, bên thứ ba: …

## 2 · Luồng dữ liệu

| Từ | Tới | Trường | Việt Nam hay nước ngoài | Bên nhận |
|---|---|---|---|---|
| … | … | … | … | … |

## 3 · Mục đích và cơ sở pháp lý

| Mục đích | Cơ sở (Điều 9 hay Điều 19) | Trường cần |
|---|---|---|
| Gợi ý điểm đến cho khách dựa trên các chuyến trước | Chưa có căn cứ được chứng minh trong hồ sơ; cần sự đồng ý riêng cho cá nhân hóa theo Luật 91/2025/QH15 Điều 9 trước khi triển khai | `khach_id`; `lich_su_chuyen`; chỉ dùng `vi_tri` nếu chứng minh cần cho gợi ý ngay tại thời điểm đặt xe |
| Huấn luyện và cập nhật mô hình gợi ý điểm đến từ tập dữ liệu đã chép | Chưa có căn cứ được chứng minh trong hồ sơ; cần đánh giá mục đích huấn luyện riêng và xin đồng ý riêng theo Điều 9 nếu vẫn xử lý dữ liệu cá nhân | `lich_su_chuyen`; `vi_tri` ở mức tối thiểu sau khi giảm khả năng nhận dạng; không mặc định cần `khach_id` |

`du-lieu/he-thong.csv` ghi nhận `tap_huan_luyen_goi_y` chứa `khach_id`, `lich_su_chuyen`, `vi_tri`; `du-lieu/lineage.csv` cho thấy bản chép từ `kho_phan_tich` mỗi quý. Nhóm cần xác minh thông báo và bằng chứng đồng ý riêng cho gợi ý và huấn luyện, đồng thời đối chiếu lại các trường với luồng do Bạn 2 lập. Nếu dữ liệu được khử nhận dạng thực sự trước khi huấn luyện, cần chứng minh không thể nhận dạng lại thay vì chỉ bỏ tên hoặc dùng mã khách.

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
