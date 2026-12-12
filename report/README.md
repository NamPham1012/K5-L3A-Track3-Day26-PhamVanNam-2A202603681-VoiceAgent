# Báo cáo nộp bài

## Người nộp

- Họ tên và MSSV: Phạm Văn Nam — 2A202603681 (theo tên thư mục repo; cần người nộp xác nhận).
- Lớp: L3A (theo tên thư mục repo).
- Domain đã chọn: kiến thức Voice Agent và hướng dẫn lab Day 26.

## Video demo

Dài 1–2 phút, có đủ: một câu trả lời đúng, một câu ngoài phạm vi bị từ chối, một lần ngắt lời bot.
Đặt quyền *Bất kỳ ai có đường liên kết đều xem được*.

Link video: https://drive.google.com/file/d/15lFtkkWcpCDlQDO8LbINQpaAWGdMleKr/view?usp=sharing

## Khai báo sử dụng AI

| Công cụ | Dùng cho phần nào |
| --- | --- |
| OpenAI Codex | Phân tích yêu cầu, bổ sung FAQ và bộ đánh giá, cập nhật tài liệu và chạy kiểm thử offline. |

Đã ghi bản demo cục bộ `logs/demo-day26-synthetic-final.mp4` (khoảng 73 giây) và người dùng
đã cung cấp link Drive ở trên. Bản này quay cửa sổ kiểm thử riêng kết nối WebRTC tới pipeline thật, dùng giọng hỏi
tổng hợp và hiển thị transcript thực; không phải bản quay giao diện trình duyệt gốc.
Agent trả lời đúng câu về video, từ chối câu giá vàng và bị ngắt khi trả lời về pipeline;
transcript phiên ghi nhận `interrupted=true` rồi agent trả lời câu nói chen. Cần xem lại video,
xác nhận coach chấp nhận giọng tổng hợp và giao diện kiểm thử trước khi dùng để nộp.
Yêu cầu tải tệp không có cookie đăng nhập trả HTTP 200 và nội dung khớp bản cục bộ; chưa
kiểm tra thao tác phát video trong trình duyệt ẩn danh.

## Ghi nhận và bước tiếp theo

Một lượt hỏi thật về số cấu hình tuning đã được trả lời đúng và người dùng xác nhận nghe được.
STT viết sai một phần câu hỏi nhưng lượt này vẫn truy hồi đúng; chưa đủ dữ liệu để kết luận
chất lượng toàn bộ hệ thống. Đã đo ba cấu hình bằng cùng năm câu giọng tổng hợp qua WebRTC;
kết quả và giới hạn ở `ARCHITECTURE.md` và `docs/EVALUATION.md`. Nên kiểm chứng thêm với
micro và hỏi toàn bộ `eval/questions.json` bằng giọng người thật nếu coach yêu cầu.

Lượt đánh giá riêng đã phát đủ 19 câu bằng giọng tổng hợp qua pipeline thật: chấm theo ý
câu đầu vào được 10/16 câu trong phạm vi và từ chối 3/3 câu ngoài phạm vi, trong đó một câu
ngoài phạm vi bị STT nghe sai. Kết quả cho thấy retrieval offline 19/19 không đảm bảo độ
chính xác của toàn pipeline; cần cải thiện và kiểm tra cách đọc các thuật ngữ, STT và VAD.

Đã phân tích sáu câu sai và thêm gợi ý STT tùy chọn, để trống mặc định. Thử trên năm clip
mới qua pipeline cho 3/5 khi không gợi ý và 4/5 khi có gợi ý chung; mẫu nhỏ và lựa chọn câu
đã biết lỗi khiến kết quả chưa chứng minh cải thiện tổng quát. Một phép thử STT trực tiếp
khác cũng cho thấy gợi ý đôi khi làm sai lệch nội dung, nên cần đánh giá thêm trên giọng và
câu độc lập trước khi bật mặc định.

Người dùng xác nhận khi nói chen, agent dừng và trả lời; chưa có transcript hoặc số đo riêng
được đối chiếu cho lượt đó.

Quay video màn hình có tiếng 1–2 phút với một câu đúng tài liệu, một câu ngoài phạm vi bị từ
chối và một lần ngắt lời có chủ đích. Tải lên Google Drive, bật quyền xem bằng liên kết và
dán link ở trên; kiểm tra link bằng cửa sổ ẩn danh trước khi nộp.

Đề yêu cầu hỏi đủ bộ bằng giọng nói và lấy transcript, nhưng không nói rõ có chấp nhận
âm thanh tổng hợp hay không; quy định yêu cầu số liệu đo thật và không để AI tạo số liệu.
Các số trong báo cáo là kết quả thu từ pipeline thực với âm thanh đầu vào do AI tổng hợp,
không phải kết quả bịa; cần coach xác nhận phương pháp có được chấp nhận trước khi nộp.
GitHub chưa ghi nhận lượt chạy CI nào tại lần kiểm tra; thay đổi hiện tại vẫn ở máy cục bộ,
chưa có bằng chứng nộp LMS. Người nộp cần xác nhận thông tin cá nhân, kiểm tra CI cho phiên
bản sẽ nộp và tự nộp link repo trên LMS.

Không dùng AI thì ghi "Không sử dụng".
