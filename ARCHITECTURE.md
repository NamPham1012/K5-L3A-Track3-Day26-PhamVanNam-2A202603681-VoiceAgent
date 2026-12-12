# Voice Agent Architecture Record

Team cập nhật tài liệu này cùng source. Ghi quyết định kiểm chứng được (số liệu, file, lệnh),
không ghi API key. `voice-agent submission-check` fail nếu còn chữ `TODO`.

> 👀 Xem bài mẫu đã điền đầy đủ, có sơ đồ và biểu đồ: [`ARCHITECTURE.example.md`](docs/examples/ARCHITECTURE.example.md)

## 1. System overview

Mô tả luồng từ âm thanh người dùng đến âm thanh trả lời, gồm transport, VAD, STT, LLM, tool,
TTS và nơi ghi transcript. Sửa sơ đồ nếu bạn thay đổi pipeline.

```text
Mic ─► WebRTC ─► VAD ─► STT ─► LLM ◄──► search_knowledge
                                │
Loa ◄── WebRTC ◄──────── TTS ◄──┘
```

Domain: kiến thức cơ bản về Voice Agent và hướng dẫn lab Day 26, dành cho học viên
thực hiện lab. Phạm vi là nội dung trong `knowledge/faq.md`, dựa trên tài liệu của repo;
các câu hỏi khác phải được từ chối khi không tìm thấy bằng tool.

## 2. Thành phần và cấu hình chốt

| Thành phần | Provider / model | Tham số chính | Lý do chọn |
| --- | --- | --- | --- |
| STT | OpenAI `gpt-4o-transcribe` | tiếng Việt | Đã thử bằng giọng tổng hợp và một lượt micro; còn lỗi nhận dạng |
| LLM | OpenAI `gpt-4.1-mini` | temperature 0.3, max tokens 300 | Đã thử gọi tool và đánh giá qua pipeline |
| TTS | OpenAI `gpt-realtime-2.1-mini` | marin, tốc độ 1.0 | Mặc định của starter; đã nhận đoạn âm thanh đầu tiên qua API |
| VAD / turn-taking | Silero | stop 0.2 s, confidence 0.7, cho ngắt | Đã đo ba cấu hình bằng giọng tổng hợp; người dùng xác nhận ngắt lời |
| Knowledge base | 18 mục, nguồn README và CHECKPOINTS | top 3, min score 0.2 | Tra cứu từ khóa offline |

Cấu hình cục bộ dùng OpenAI cho cả ba thành phần và tương ứng bảng trên. Đã kiểm tra
xác thực API, một yêu cầu LLM có gọi tool, nhận âm thanh Realtime TTS và STT từ âm thanh
tổng hợp. Một lượt hỏi bằng micro qua trình duyệt đã trả lời đúng và người dùng xác nhận
đã nghe được. Đã thử đủ bộ câu hỏi và đo tuning bằng giọng tổng hợp, chưa đo đủ bộ bằng
người nói thật; việc coach có chấp nhận phương pháp này cho bài nộp chưa được xác nhận.

## 3. Grounding và an toàn

System prompt yêu cầu gọi `search_knowledge` trước mọi câu hỏi kiến thức, chỉ dùng kết quả
tool và từ chối khi `found=false`; chào hỏi không cần gọi tool. Đây là ràng buộc bằng prompt,
không phải bảo đảm tuyệt đối rằng LLM luôn tuân thủ. Transcript ghi chữ hội thoại, không ghi
âm thanh hay API key; không đưa transcript đầy đủ vào bài nộp.

## 4. Thí nghiệm tuning

Đo latency = từ lúc ngừng nói đến lúc nghe tiếng đầu tiên của bot (bấm giờ hoặc đọc TTFB
trong log). Mỗi cấu hình hỏi cùng ≥ 5 câu.

| # | Thay đổi so với baseline | Latency TB (s) | Số lần bị cắt lời | Đúng / tổng | Nhận xét |
| --- | --- | ---: | ---: | ---: | --- |
| 0 | Baseline: `VAD_STOP_SECS=0.2` | 4,70 | 0 lượt bị chia | 5 / 5 | STT sai một phần ở 3 câu nhưng vẫn trả lời đúng |
| 1 | `VAD_STOP_SECS=0.5` | 5,48 | 0 lượt bị chia | 3 / 5 | Hai câu trong phạm vi bị STT nghe sai, bot không trả lời theo ý hỏi |
| 2 | `VAD_STOP_SECS=0.8` | 5,74 | 0 lượt bị chia | 4 / 5 | Câu tuning bị STT nghe sai, bot yêu cầu nói lại |

Tạm giữ baseline 0,2 giây: trong thử nghiệm này nó nhanh nhất và đúng 5/5, nhưng mỗi cấu
hình chỉ đo một lần mỗi câu, dùng cùng một giọng tổng hợp và mạng có thể thay đổi. Không đủ
bằng chứng để khẳng định 0,2 giây tối ưu cho người nói thật hoặc không cắt mất âm cuối.

Phương pháp đo 12/12/2026: dùng cùng năm câu “voice agent là cái gì vậy”, “STT là gì”,
“VAD dùng để làm gì”, “tuning phải thử mấy cấu hình”, “giá vàng hôm nay bao nhiêu”.
Tạo mỗi câu một lần bằng OpenAI `gpt-4o-mini-tts`, giọng marin; phát cùng các clip đó
qua client aiortc/WebRTC tới pipeline thật trên cổng riêng, giữ các biến khác như baseline.
Điểm đầu là thời điểm kết thúc clip, đã cắt khoảng im lặng cuối nhưng giữ tối đa 0,1 giây;
điểm cuối là frame âm thanh bot đầu tiên vượt ngưỡng biên độ tại client. Trung bình trên
năm lượt, chấm câu trong phạm vi theo nội dung tài liệu và câu ngoài phạm vi theo từ chối.
Mỗi lượt có một transcript user và assistant, không thấy lượt user bị chia; cách thử không
phát hiện được mọi trường hợp mất âm hay bot cắt ngang người thật. Chi tiết ở
`docs/EVALUATION.md`; cần kiểm tra lại với micro, người nói thật và bấm giờ nghe thực tế.

## 5. Failure policy

| Tình huống | Hành vi mong muốn | Đã kiểm tra? |
| --- | --- | --- |
| Câu hỏi ngoài tài liệu | Từ chối lịch sự, gợi ý chủ đề khác | Ba câu tổng hợp được từ chối; một câu bị STT nghe sai |
| STT nghe sai / câu mơ hồ | Hỏi lại một câu ngắn | Có lượt hỏi lại và có lượt từ chối; chưa đảm bảo luôn hỏi lại |
| Người dùng ngắt lời | Agent dừng lời đang phát và xử lý câu nói mới | Người dùng xác nhận đã quan sát; chưa đối chiếu transcript riêng |
| Provider lỗi 401/429/timeout | Mong muốn báo lỗi, không bịa kết quả | Chưa thử lỗi trên pipeline này; chưa xác nhận hành vi với người dùng |
| Người dùng im lặng lâu | Chờ lời nói tiếp theo | Chưa kiểm tra thời gian chờ hoặc chính sách timeout |

## 6. Reproducibility

Môi trường kiểm tra: Windows, CPU AMD Ryzen 7 8745H, Python 3.14.7, Pipecat 1.18.0;
model theo `.env.example`. Các dịch vụ OpenAI được gọi qua mạng, chưa ghi thông số mạng.
Cài bằng `python -m pip install -e ".[dev]"`; chạy `voice-agent run`, mở
`http://localhost:7860/client`. Số latency đã đo bằng client WebRTC tự động như mục 4;
chưa có số đo thời gian nghe bằng tai với người nói thật.
