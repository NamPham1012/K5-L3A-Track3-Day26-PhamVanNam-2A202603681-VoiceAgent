# Knowledge base mẫu — Voice Agent cơ bản

Mỗi mục bắt đầu bằng "## Câu hỏi". Phần bên dưới là câu trả lời mà agent được phép dùng.
Domain: hướng dẫn lab Voice Agent, dựa trên README.md và CHECKPOINTS.md của repository này.

## Voice agent là gì?
Voice agent là hệ thống trò chuyện bằng giọng nói: nghe người dùng nói, hiểu ý định, có thể gọi công cụ để lấy thông tin, rồi trả lời lại bằng giọng nói theo thời gian thực.

## Pipeline cascade STT LLM TTS hoạt động như thế nào?
Pipeline cascade gồm ba bước nối tiếp. Speech-to-Text chuyển giọng nói thành văn bản, mô hình ngôn ngữ LLM đọc văn bản và tạo câu trả lời, sau đó Text-to-Speech đọc câu trả lời thành giọng nói. Ưu điểm là dễ thay từng thành phần và dễ debug.

## Speech-to-Text STT là gì?
Speech-to-Text, hay nhận dạng giọng nói, là mô hình chuyển âm thanh thành văn bản. Ví dụ Whisper, GPT-4o Transcribe hoặc Deepgram Nova. Chất lượng STT ảnh hưởng trực tiếp tới việc agent hiểu đúng câu hỏi.

## Text-to-Speech TTS là gì?
Text-to-Speech là mô hình tổng hợp giọng nói từ văn bản. Có thể chỉnh giọng đọc, tốc độ và phong cách. TTS dạng streaming giúp phát âm thanh ngay khi có câu đầu tiên, giảm thời gian chờ.

## VAD phát hiện giọng nói là gì?
VAD, viết tắt của Voice Activity Detection, xác định lúc nào người dùng đang nói và lúc nào im lặng. Dự án này dùng Silero VAD. Tham số stop secs quyết định im lặng bao lâu thì coi là người dùng đã nói xong.

## Độ trễ latency trong voice agent là gì?
Độ trễ là khoảng thời gian từ lúc người dùng ngừng nói đến lúc nghe được âm thanh đầu tiên của bot. Hội thoại tự nhiên cần độ trễ dưới khoảng một giây. Độ trễ gồm thời gian chờ VAD, STT, thời gian ra token đầu tiên của LLM và thời gian ra âm thanh đầu tiên của TTS.

## Làm sao để giảm độ trễ?
Có thể giảm stop secs của VAD, chọn model LLM nhỏ và nhanh, giới hạn số token trả lời, dùng TTS streaming và đặt server gần người dùng. Đổi lại, stop secs quá nhỏ sẽ dễ cắt ngang khi người dùng ngập ngừng.

## Barge-in hay ngắt lời là gì?
Barge-in là khả năng người dùng nói chen ngang khi bot đang nói. Khi phát hiện người dùng nói, bot dừng phát âm thanh và lắng nghe câu mới. Trong dự án này bật tắt bằng biến ALLOW INTERRUPTIONS.

## Function calling giúp gì cho voice agent?
Function calling cho phép LLM gọi công cụ như tra cứu tài liệu, kiểm tra đơn hàng hay đặt lịch. Nhờ vậy câu trả lời dựa trên dữ liệu thật thay vì mô hình tự đoán, giảm hiện tượng bịa thông tin.

## Pipecat là gì?
Pipecat là framework mã nguồn mở bằng Python để xây dựng voice agent thời gian thực. Pipecat ghép các thành phần như transport, STT, LLM, TTS thành một pipeline và hỗ trợ nhiều nhà cung cấp dịch vụ khác nhau.

## Tài liệu knowledge base cần bao nhiêu mục?
Checkpoint 2 yêu cầu tối thiểu 15 mục trong knowledge/faq.md, mỗi mục dùng heading câu hỏi và phần trả lời.

## Bộ đánh giá cần bao nhiêu câu hỏi?
Checkpoint 3 yêu cầu ít nhất 15 câu, trong đó ít nhất 3 câu ngoài phạm vi có expect là null.

## Ngưỡng retrieval accuracy là bao nhiêu?
Lệnh voice-agent eval cần đạt ít nhất 80 phần trăm retrieval accuracy trên bộ đánh giá.

## Tuning cần thử bao nhiêu cấu hình?
Checkpoint 4 yêu cầu thử ít nhất 3 cấu hình, mỗi cấu hình hỏi cùng ít nhất 5 câu và ghi số liệu thực tế.

## Video demo cần thể hiện những tình huống nào?
Video dài 1 đến 2 phút, có một câu trả lời đúng, một câu ngoài phạm vi bị từ chối và một lần người dùng ngắt lời bot.

## Video demo được lưu và chia sẻ ở đâu?
Tải video lên Google Drive, cho phép bất kỳ ai có liên kết xem và đặt liên kết trong report/README.md.

## Nộp bài lab lên LMS như thế nào?
Mỗi cá nhân tự nộp link repository lên LMS, kể cả khi làm nhóm; thành viên cùng nhóm nộp chung một link.

## Transcript hội thoại lưu ở đâu?
Mỗi phiên ghi transcript JSONL trong thư mục logs; bài nộp chỉ đưa trích đoạn vào tài liệu đánh giá.
