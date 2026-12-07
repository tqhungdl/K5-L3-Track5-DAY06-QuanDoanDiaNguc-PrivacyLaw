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

- **Cơ sở pháp lý.** Xử lý vị trí cần thiết để ghép xe và tính cước theo thỏa thuận đặt xe (Luật 91/2025/QH15, Điều 19 khoản 1 điểm d). Tin nhắn tiếp thị cần đồng ý riêng theo Điều 9. Lưu chứng từ kế toán theo nghĩa vụ luật định (Điều 19 khoản 1 điểm đ và Luật Kế toán, Điều 41). [Bảng cơ sở pháp lý](../../ngay-06/co-so-phap-ly.csv)
- **Quản lý đồng ý.** Xin riêng theo mục đích bằng lựa chọn chủ động, mặc định tắt. Lưu nội dung, phiên bản thông báo, thời điểm và hành động xác nhận. Cho phép rút trong phần Quyền riêng tư, lưu sự kiện rút và đồng bộ danh sách ngừng xử lý tới bên nhận. [Đánh giá màn hình đồng ý](../../ngay-06/dong-y.csv)
- **Yêu cầu của chủ thể.** Tiếp nhận trong app hoặc qua đầu mối bảo vệ dữ liệu. Xác minh bằng tài khoản đã đăng nhập hoặc kênh tương đương. Trưởng chăm sóc khách hàng theo dõi hạn của yêu cầu khách hàng. Trưởng vận hành tài xế theo dõi yêu cầu tài xế. Phản hồi trong 2 ngày làm việc. Với yêu cầu hợp lệ, theo dõi các mốc Điều 5 của Nghị định 356: 15 ngày cho rút đồng ý, hạn chế hoặc phản đối, 10 ngày cho xem, sửa hoặc cung cấp, 20 ngày cho xóa. Khi bên xử lý hoặc bên thứ ba phải tham gia theo từng trường hợp quy định, dùng mốc tương ứng 20, 15 hoặc 30 ngày. Dùng bản đồ và lineage để truy vết bên nhận, bản sao và căn cứ giữ lại. [Bản đồ mục đích](../../ngay-06/ban-do-muc-dich.csv) · [DPIA Lab 6](../../ngay-06/dpia.md)
- **Chuyển dữ liệu ra nước ngoài.** Luồng tài xế có FaceCheck và sao lưu kho tài xế tại Singapore, cùng SDK chưa rõ nơi xử lý được đánh dấu để rà soát. Luồng khách hàng có sao lưu app tại Singapore và tệp đối tượng quảng cáo gửi đến nền tảng nước ngoài theo bản đồ hệ thống. Repo chưa có bằng chứng nộp hồ sơ đánh giá tác động cho các chặng này. Lập hoặc cập nhật hồ sơ phù hợp với các chặng đã xác minh. [Luồng dữ liệu tài xế](../../ngay-06/luong-du-lieu.csv) · [DPIA capstone](../dpia-nhap.md)
- **DPIA và người ký.** Phương án hiện tại của FaceCheck/SafeScore dừng, điểm rủi ro sau biện pháp dự kiến cao nhất là 3, người ký theo phân vai lab là Trưởng vận hành tài xế. FaceCheck dự kiến dựa trên thỏa thuận cho P1–P2, còn việc dùng ảnh để cải thiện mô hình ở P6 mới có phương án đồng ý riêng và cần bằng chứng khử nhận dạng. [Bảng mục đích](../../ngay-06/muc-dich.csv) Capstone dừng phương án dùng lịch sử chuyến có thể nhận dạng theo thiết kế hiện tại, điểm sau biện pháp dự kiến cao nhất là 3, người ký theo phân vai lab là Trưởng sản phẩm gợi ý điểm đến. [DPIA Lab 6](../../ngay-06/dpia.md) · [DPIA capstone](../dpia-nhap.md)
- **Dữ liệu chia sẻ, công bố.** Bài lab gộp tuổi theo khoảng 10 năm và đạt k = 3, l = 1. Mức 3 là ngưỡng gộp tối thiểu của bài. Với bảng có giá trị nhạy cảm, phương án công bố cần ít nhất hai giá trị nhạy cảm khác nhau trong từng nhóm và kiểm tra thêm khả năng suy luận hoặc liên kết. Gộp thêm hoặc loại nhóm không đạt trước khi chia sẻ. [Cấu hình ẩn danh](../../ngay-06/khai-quat.json)
- **Đầu mối bảo vệ dữ liệu.** Trong tình huống lab, Nhân sự bảo vệ dữ liệu cá nhân CaseCo tiếp nhận yêu cầu và báo cáo vi phạm từ vận hành, an toàn thông tin và nhà cung cấp. Đầu mối này điều phối biên bản, thông báo người bị ảnh hưởng và gửi Mẫu 08 tới cơ quan chuyên trách bảo vệ dữ liệu cá nhân thuộc Bộ Công an khi áp dụng. [Quy trình xử lý sự cố](../../ngay-06/dpia.md#5--quyền-của-tài-xế)
