# Capstone · Bản nháp DPIA · Nhóm Quân Đoàn Địa Ngục

> 35 phút trong lớp, hoàn thiện trước Ngày 7. Chọn **một** tính năng thật của CaseCo trong catalog của nhóm (không phải FaceCheck,
> SafeScore). Gợi ý: chia sẻ lịch sử chuyến với đối tác bảo hiểm; ghi âm cuộc gọi tổng đài; gợi ý điểm đến; tệp đối tượng quảng cáo.
> Dùng đúng sáu bước của Lab 6. Thay mọi "…" rồi chạy `python3 -m labkit --capstone`.

## 1 · Mô tả

- Tính năng gợi ý điểm đến khi khách mở app đặt xe, gồm cá nhân hóa lúc sử dụng và huấn luyện mô hình. CaseCo là bên kiểm soát và xử lý. Nhà cung cấp đám mây là bên xử lý chặng sao lưu. Luồng huấn luyện được mô tả là nội bộ CaseCo.

## 2 · Luồng dữ liệu

| Từ | Tới | Trường | Việt Nam hay nước ngoài | Bên nhận |
|---|---|---|---|---|
| `app_dat_xe` | `kho_phan_tich` | `khach_id`; `lich_su_chuyen`; `vi_tri` (ETL mỗi đêm) | Việt Nam | CaseCo |
| `kho_phan_tich` | `tap_huan_luyen_goi_y` | `khach_id`; `lich_su_chuyen`; `vi_tri` (ảnh chụp dữ liệu mỗi quý) | Việt Nam | CaseCo |
| `tap_huan_luyen_goi_y` | mô hình gợi ý điểm đến | `lich_su_chuyen`; `vi_tri` (huấn luyện) | Việt Nam | CaseCo |
| `app_dat_xe` | mô hình gợi ý điểm đến | `khach_id`; `vi_tri` (gọi lúc khách đặt xe) | Việt Nam | CaseCo |
| `app_dat_xe` | `sao_luu` | `ho_ten`; `so_dien_thoai`; `email`; `lich_su_chuyen`; `vi_tri` (sao lưu hằng tuần) | **Nước ngoài** (đám mây vùng Singapore) | Bên xử lý |

Nơi lưu và chuyển ra nước ngoài:

- Theo `du-lieu/lineage.csv`, luồng huấn luyện đi qua `app_dat_xe`, `kho_phan_tich` và `tap_huan_luyen_goi_y`. Với Y05, xử lý dữ liệu trong tập huấn luyện và chặn sử dụng cho huấn luyện ở lần chép quý sau. Với yêu cầu xóa có phạm vi rộng hơn, rà cả các bản sao liên quan ngoài luồng huấn luyện, gồm bản sao lưu.
- Tập huấn luyện và mô hình được đặt tại Việt Nam theo phương án lab. `lich_su_chuyen` và `vi_tri` vẫn ra nước ngoài qua bản sao lưu hằng tuần tại Singapore. Chuẩn bị hồ sơ đánh giá tác động và hợp đồng với bên xử lý trước khi bật chặng chuyển theo phương án này. Thời hạn nộp hồ sơ thuộc diện phải đánh giá là 60 ngày kể từ ngày đầu tiên chuyển dữ liệu xuyên biên giới. [Luật 91/2025/QH15, Điều 20](https://chinhphu.vn/?classid=1&docid=214590&pageid=27160) · [Nghị định 356/2025/NĐ-CP, Điều 18](https://chinhphu.vn/?classid=1&docid=216387&orggroupid=2&pageid=27160)
- `kho_phan_tich` còn chảy sang `danh_sach_quang_cao` (nước ngoài, bên thứ ba) và `file_excel_doi_tac` (đối tác bảo hiểm). Hai luồng này **không** thuộc tính năng gợi ý, nhưng dùng chung kho, nên phải tách quyền truy cập để dữ liệu huấn luyện không đi theo.
- Câu hỏi cho Pháp chế: bản sao lưu ở Singapore đã có hồ sơ chuyển ra nước ngoài chưa? Nếu chưa, có phải nộp trong 60 ngày kể từ lần chuyển đầu tiên không?

## 3 · Mục đích và cơ sở pháp lý

| Mục đích | Cơ sở (Điều 9 hay Điều 19) | Trường cần |
|---|---|---|
| Gợi ý điểm đến khi khách đặt xe | `DONG_Y` - Luật 91/2025/QH15 Điều 9, xin riêng cho cá nhân hóa | `khach_id`; `vi_tri` khi `app_dat_xe` gọi mô hình ở mục 2 |
| Huấn luyện mô hình từ lịch sử chuyến | `DONG_Y` - Luật 91/2025/QH15 Điều 9, xin riêng cho huấn luyện | `lich_su_chuyen`; `vi_tri`; bản chép còn có `khach_id` nhưng chưa rõ có cần giữ trường này không |

Tôi chọn đồng ý làm căn cứ cho cả hai việc, nhưng phải xin bằng **hai ô riêng, để trống mặc định**: (1) dùng mã khách và vị trí lúc đặt xe để gợi ý điểm đến; (2) dùng lịch sử chuyến và vị trí để huấn luyện mô hình. Mỗi ô phải nói rõ dữ liệu dùng, bên nhận, thời gian giữ và cách tắt. Khách không bật ô nào vẫn đặt xe bình thường; không bật ô huấn luyện vẫn có thể bật gợi ý. CaseCo lưu thời điểm, nội dung và phiên bản màn hình mà khách đã chọn, rồi chặn người từ chối hoặc đã rút đồng ý khỏi lần chép dữ liệu tiếp theo. `ban-do-muc-dich.csv` ghi `DONG_Y` là hướng chọn căn cứ, chưa phải bằng chứng khách đã bấm chọn. Tập huấn luyện còn có `khach_id`; chỉ bỏ tên hoặc thay bằng mã khách chưa đủ để coi là dữ liệu vô danh. Bản sao lưu Singapore phục vụ khôi phục hệ thống, không tạo thêm căn cứ cho gợi ý hay huấn luyện. Vì những bước xin đồng ý và kiểm soát dữ liệu này chưa có trong phương án hiện tại, kết luận dừng ở mục 6 vẫn giữ nguyên.

## 4 · Cần thiết

- **Gợi ý lúc đặt xe.** Chỉ dùng mã khách để tra các điểm đến gần đây của chính khách khi họ bật cá nhân hóa. Dùng vị trí gần đúng hoặc điểm đón do khách nhập nếu cần xếp hạng theo khu vực. Chỉ bật vị trí chính xác khi thử nghiệm chứng minh vị trí gần đúng làm sai lệch kết quả đáng kể. Họ tên, số điện thoại và email trong bản sao vận hành không cần cho gợi ý.
- **Huấn luyện.** Xác định căn cứ cho bước tạo tập từ lịch sử chuyến khi dữ liệu còn có thể nhận dạng. Nếu dựa trên đồng ý, lưu bằng chứng đồng ý riêng cho huấn luyện và bảo đảm từ chối vẫn đặt được xe. Ngừng chép `khach_id` vào tập huấn luyện nếu không chứng minh được nhu cầu. Tách các trường định danh trước khi tạo tập. Thử thống kê đếm điểm đến theo vùng và khung giờ thay cho GPS chính xác, hành trình đầy đủ hoặc chuỗi chuyến của từng khách. Chặn công bố nhóm nhỏ. Đánh giá khả năng liên kết hoặc suy ra địa điểm nhạy cảm từ các tổ hợp vùng, giờ và điểm đến trước khi dùng tập gộp. Bỏ mã khách vẫn có thể để lộ các chuyến hiếm.
- **Phương án ít xâm phạm hơn.** Thử gợi ý theo các điểm phổ biến trong vùng khách chọn, hoặc lưu một số điểm gần đây trên thiết bị cho khách muốn cá nhân hóa. Đo tỷ lệ khách chọn gợi ý và chất lượng theo vùng trước khi thu thêm dữ liệu. Nếu phải dùng lịch sử cá nhân, tách lựa chọn cá nhân hóa khỏi lựa chọn huấn luyện và chỉ đưa trường cần vào từng luồng.
- **Phản đối huấn luyện và các bản sao.** Áp danh sách ngừng dùng ở bước tạo tập, xử lý ảnh chụp hiện có và kiểm tra lần tạo tập kế tiếp. Truy nguyên phiên bản mô hình đã dùng ảnh chụp bị ảnh hưởng để đánh giá cần ngừng dùng hoặc huấn luyện lại. Bản sao lưu vận hành phải tuân theo mục đích và lịch lưu riêng. Khi khôi phục, áp lại danh sách ngừng dùng trước khi tạo tập mới.

## 5 · Rủi ro cho người có dữ liệu

| Rủi ro | Khả năng (1–3) | Mức hại (1–3) | Biện pháp | Owner | Điểm sau |
|---|---|---|---|---|---|
| Chuỗi chuyến hiếm làm lộ nơi ở, nơi làm việc hoặc điểm đến nhạy cảm | 3 | 3 | Giảm độ chi tiết vị trí và thời gian, chặn nhóm nhỏ và kiểm thử liên kết trước khi phát hành tập | Trưởng sản phẩm gợi ý điểm đến | 3 |
| Tập huấn luyện còn dữ liệu của khách đã phản đối hoặc bị đưa lại sau khôi phục | 3 | 3 | Kiểm tra danh sách ngừng dùng ở mỗi lần tạo tập, lập sổ phiên bản và kiểm thử luồng khôi phục | Trưởng sản phẩm gợi ý điểm đến | 3 |
| Dữ liệu dùng chung kho bị đưa sang tiếp thị hoặc gửi đối tác | 2 | 3 | Tách quyền, giới hạn truy cập theo mục đích và kiểm tra nhật ký xuất dữ liệu | Trưởng sản phẩm gợi ý điểm đến | 3 |
| Lộ lịch sử chuyến ở bản sao lưu Singapore | 2 | 3 | Xác nhận phạm vi sao lưu, kiểm soát quyền truy cập, thời hạn giữ và kiểm thử xóa | Trưởng vận hành dịch vụ đặt xe | 3 |
| Cá nhân hóa làm lộ điểm đến trước đây trên thiết bị dùng chung | 2 | 2 | Cho tắt, ẩn gợi ý trước xác thực và xóa lịch sử gần đây trên thiết bị | Trưởng sản phẩm gợi ý điểm đến | 2 |

Điểm sau trong bảng là ước lượng có điều kiện. Trước khi đánh giá lại, đầu mối phụ trách cần ghi kết quả kiểm thử khả năng liên kết các chuyến hiếm, việc loại dữ liệu đã phản đối khỏi tập sau khi khôi phục và phạm vi dữ liệu trong bản sao lưu Singapore.

## 6 · Kết luận

- **Dừng phương án dùng lịch sử chuyến có thể nhận dạng để huấn luyện hoặc cá nhân hóa theo thiết kế hiện tại.** Có thể thử nghiệm riêng phương án dùng thống kê tổng hợp sau khi đánh giá khả năng nhận dạng lại. Chỉ đánh giá lại phương án cá nhân hóa khi có căn cứ theo từng mục đích, kiểm thử quy trình phản đối và xác định phạm vi hồ sơ chuyển dữ liệu. Điểm rủi ro còn lại dự kiến cao nhất là 3 nếu các biện pháp được kiểm chứng.
- Đầu mối chịu trách nhiệm theo phân vai lab là Trưởng sản phẩm gợi ý điểm đến. Repo Ngày 6 chưa có bản RACI, catalog hoặc phân loại đã duyệt của tính năng để xác nhận chức danh này khớp hồ sơ trước.
- Người ký theo phân vai capstone: **Trưởng sản phẩm gợi ý điểm đến**. Ngày chốt phương án lab: **07/12/2026**.
