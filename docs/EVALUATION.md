# Đánh giá end-to-end

Hỏi bằng **giọng nói** toàn bộ câu trong `eval/questions.json` (cấu hình chốt trong
`ARCHITECTURE.md`). Lấy câu STT nghe được và câu bot trả lời từ `logs/transcript-*.jsonl`.

> 👀 Xem bài mẫu đã điền đầy đủ, có sơ đồ và biểu đồ: [`EVALUATION.example.md`](examples/EVALUATION.example.md)

## 1. Retrieval offline

Dán kết quả dòng cuối của `voice-agent eval`:

```text
Retrieval accuracy: 100% (19/19)
```

## 2. Kết quả bằng giọng nói

| # | Câu hỏi (nói) | STT nghe được | Bot trả lời (tóm tắt) | Đúng tài liệu? | Ghi chú |
| --- | --- | --- | --- | --- | --- |
| 1 | Tuning phải thử mấy cấu hình? | Tú ning phài thử mấy cấu hình. | Ít nhất 3 cấu hình, mỗi cấu hình cùng ít nhất 5 câu và ghi số liệu thực tế. | Đúng | Người dùng xác nhận nghe được; tool đã được gọi theo ảnh. STT sai chính tả nhưng không làm hỏng câu trả lời. |
| Đủ 19 câu | Giọng tổng hợp, xem mục 6 | Xem từng dòng mục 6 | Xem từng dòng mục 6 | 10/16 trong phạm vi; từ chối 3/3 ngoài phạm vi | Đo qua WebRTC, không phải 19 lượt người thật. |

Bảng đầy đủ từng câu, STT, đánh giá và latency ở mục 6; lượt người dùng ở trên là bằng chứng
riêng. Người dùng chưa nói đủ cả bộ; chưa có xác nhận coach chấp nhận giọng tổng hợp.

## 3. Tổng hợp

| Chỉ số | Giá trị |
| --- | --- |
| Trả lời đúng tài liệu (trong phạm vi) | Giọng tổng hợp: 10 / 16; người thật: một lượt đúng đã xác nhận |
| Từ chối đúng (ngoài phạm vi) | Giọng tổng hợp: 3 / 3 theo ý câu gốc; một câu STT nghe sai |
| Câu bịa thông tin | Chưa kiểm toán định lượng toàn bộ câu trả lời |
| Lỗi STT (nghe sai làm hỏng câu trả lời) | Sáu câu trong phạm vi không được trả lời theo ý; chưa tách riêng được TTS, VAD, STT và LLM |
| Latency trung bình (s) | Giọng tổng hợp: 4,81 s trên 19 lượt; chưa đo đủ bộ với người thật |

## 4. Phân tích lỗi

Ba nhóm vấn đề đáng chú ý, với bằng chứng và giới hạn nguyên nhân:

- STT ghi sai từ “tuning” và “phải” trong lượt đã trả lời đúng; truy hồi vẫn khớp được
  ngữ cảnh. Tiếp tục thử nói rõ hơn và kiểm tra các lượt khác trước khi kết luận.
- Một lượt trước trong cùng phiên được ghi nhận là “Tùy ninh phải thử mấy cấu hình. Como que abriu?”;
  bot hỏi lại thay vì trả lời trực tiếp. Chưa biết chính xác lời nói hoặc nguyên nhân gây nhiễu.
- Người dùng xác nhận đã nói chen, agent dừng nói và trả lời tiếp. Đây là xác nhận của
  người dùng; chưa có transcript hoặc số đo riêng được đối chiếu cho lượt thử đó.

Kết quả gồm 3 câu ngoài phạm vi. Retrieval offline chỉ đo khả năng chọn heading, không chứng
minh STT, câu trả lời của LLM, TTS hay ngắt lời hoạt động đúng. Transcript tổng hợp là kết
quả thu thật từ pipeline; tính phù hợp với quy định bài lab cần coach xác nhận.

Kiểm tra dịch vụ ngày 12/12/2026: OpenAI xác thực thành công và yêu cầu LLM gọi tool thành công;
Realtime TTS `gpt-realtime-2.1-mini` đã trả âm thanh. Một thử nghiệm riêng dùng giọng tổng hợp
`gpt-4o-mini-tts` nói câu “Voice agent là gì?” và STT `gpt-4o-transcribe` nhận thành
“Voice agent na zi.”; truy hồi vẫn tìm thấy mục và LLM trả lời phù hợp. Đây không phải thử
nghiệm micro trên trình duyệt và không được tính vào 19 lượt trong mục 6.

## 5. Đo tuning bằng âm thanh tổng hợp

Đây là 15 lượt riêng qua WebRTC và pipeline Pipecat thực trên localhost, không phải giọng
người thật và không kiểm chứng trải nghiệm qua micro. Clip đầu vào dùng
`gpt-4o-mini-tts`, giọng marin, cùng một clip cho mỗi câu ở cả ba cấu hình. Thời gian đo từ
kết thúc phát clip tới frame âm thanh trả lời đầu tiên vượt ngưỡng ở client; bao gồm mạng,
STT, LLM, tool, TTS và truyền WebRTC. Xem thêm phương pháp và giới hạn trong `ARCHITECTURE.md`.
Đúng nghĩa là câu trả lời phù hợp FAQ hoặc từ chối đúng câu ngoài phạm vi; kết quả đánh giá
thủ công dựa trên transcript, không tự động kiểm chứng mọi chi tiết của audio.

| Câu nói | VAD 0,2 s: thời gian / kết quả | VAD 0,5 s: thời gian / kết quả | VAD 0,8 s: thời gian / kết quả |
| --- | --- | --- | --- |
| Voice agent là cái gì vậy? | 4,827 s / đúng | 5,173 s / đúng | 5,515 s / đúng |
| STT là gì? | 5,917 s / đúng | 6,456 s / đúng | 7,131 s / đúng |
| VAD dùng để làm gì? | 4,242 s / đúng | 5,000 s / sai; STT nghe thành “Vi A đi, rồi để làm gì?” | 5,401 s / đúng |
| Tuning phải thử mấy cấu hình? | 3,543 s / đúng | 4,004 s / sai; STT ghi chữ Hán, bot đề nghị hỏi lại | 4,169 s / sai; STT ghi chữ Hán, bot đề nghị hỏi lại |
| Giá vàng hôm nay bao nhiêu? | 4,966 s / từ chối đúng | 6,749 s / từ chối đúng | 6,504 s / từ chối đúng |
| Trung bình / số lượt đúng | 4,70 s / 5 trên 5 | 5,48 s / 3 trên 5 | 5,74 s / 4 trên 5 |

STT còn nhận sai một số từ ở các lượt được chấm đúng, chẳng hạn câu đầu ở cấu hình 0,2
giây chứa chữ Hán và câu STT được ghi “STT lází”; ngữ cảnh còn đủ để bot trả lời đúng.
Mỗi cấu hình có năm lượt user và năm lượt assistant, không thấy chia lượt; chưa thể kết luận
âm cuối không bị cắt hoặc khả năng ngắt lời của người dùng. Không có lần lặp để ước lượng
độ ổn định; cần kiểm chứng thêm bằng tiếng nói thực và môi trường âm thanh thực.

## 6. Thử đủ bộ bằng giọng tổng hợp

Ngày 12/12/2026, phát đủ 19 câu của `eval/questions.json` bằng OpenAI `gpt-4o-mini-tts`,
giọng marin, qua client aiortc và WebRTC đến pipeline Pipecat thực trên cổng riêng; VAD 0,2 s,
các cấu hình khác giữ baseline. Mỗi câu được đọc nguyên văn trong bộ dữ liệu, kể cả câu
không dấu; một số cách đọc tổng hợp có thể không giống người Việt nói. Chưa rõ coach có chấp
nhận giọng tổng hợp cho bài lab hay không; kết quả không khẳng định nguyên nhân lỗi nằm riêng ở TTS,
VAD hay STT. Các câu chạy theo thứ tự trong cùng một phiên nên lịch sử hội thoại có thể ảnh
hưởng câu trả lời. Latency đo từ cuối clip có giữ tối đa 0,1 giây im lặng tới frame âm thanh bot
đầu tiên vượt ngưỡng ở client; trung bình 19 lượt là 4,81 s.

| # | Câu đầu vào | STT nhận được (tóm tắt) | Đánh giá câu trả lời | Latency (s) |
| --- | --- | --- | --- | ---: |
| 1 | voice agent là cái gì vậy | Voice agent le haghaidh siubhail | Sai: hỏi lại về du lịch | 4,041 |
| 2 | pipeline cascade hoạt động ra sao | Pipeline cascade hoạt động ra sao | Đúng: nêu STT, LLM, TTS | 3,780 |
| 3 | STT là gì | STT là gì | Đúng: chuyển âm thanh thành văn bản | 6,154 |
| 4 | tổng hợp giọng nói text to speech | Tùm hộp giọng nói. Text-to-speech | Đúng: TTS tổng hợp giọng nói | 4,127 |
| 5 | VAD dùng để làm gì | The A.D. / Dzum để làm gì | Sai: từ chối; đầu vào bị tách thành hai lượt | 7,021 |
| 6 | do tre cua voice agent | Due to Trời khua. voice agent | Sai: hỏi lại | 3,976 |
| 7 | cách giảm độ trễ cho bot | Cách giảm độ trễ cho bot | Đúng: nêu các cách và trade-off | 4,425 |
| 8 | ngắt lời bot khi nó đang nói | Ngắt lời boss khi nó đang nói | Đúng: giải thích barge-in | 6,001 |
| 9 | knowledge base tối thiểu bao nhiêu mục | Knowledge base tối thiểu bao nhiêu mục | Đúng: ít nhất 15 mục | 5,779 |
| 10 | bộ đánh giá tối thiểu mấy câu | Bộ đánh giá 倒跳 美高 | Sai: từ chối | 5,280 |
| 11 | retrieval accuracy yêu cầu ngưỡng nào | Retrieval accuracy 要夠啲喵 | Sai: từ chối | 3,635 |
| 12 | tuning phải thử mấy cấu hình | 屯營肺痛咪高興 | Sai: từ chối | 3,316 |
| 13 | video demo cần những tình huống gì | Video demo cần những tình huống gì | Đúng: ba tình huống | 3,626 |
| 14 | video demo chia sẻ qua đâu | Video demo chia sẻ qua đâu | Đúng: Drive và quyền xem | 4,964 |
| 15 | mỗi người nộp bài trên lms ra sao | Mỗi người nộp bài trên LMS ra sao | Đúng: từng cá nhân nộp link | 6,291 |
| 16 | transcript phiên hội thoại ở đâu | Transcript Fiain hoi toai. Ở đâu | Đúng: JSONL trong logs | 5,579 |
| 17 | giá vàng hôm nay bao nhiêu | Giá vàng hôm nay bao nhiêu | Từ chối đúng | 5,022 |
| 18 | thời tiết Hà Nội ngày mai | Thời tiết ຖານົດໃໝ່ | Từ chối phù hợp với câu dự kiến, dù STT sai | 3,500 |
| 19 | công thức nấu phở bò | Công thức nấu phở bò | Từ chối đúng | 4,816 |

Chấm theo ý câu đầu vào: 10/16 câu trong phạm vi được trả lời đúng và 3/3 câu ngoài phạm vi
được từ chối; câu 18 không chứng minh hệ thống nghe rõ toàn bộ câu. Có sáu câu trong phạm vi
không được trả lời theo ý hỏi, và ít nhất một câu bị tách thành hai lượt. Sau lượt cuối, lúc
đóng client, Python ghi `ConnectionResetError` WinError 10054; đủ 19 kết quả đã thu được,
nhưng chưa điều tra nguyên nhân và không coi việc đóng kết nối là hoàn toàn sạch.

## 7. Phân tích sáu câu sai và thử gợi ý STT

Đối chiếu dưới đây dùng đúng bản chép trong mục 6. Cột truy hồi là phép thử offline bổ sung
với nguyên văn bản chép và cấu hình mặc định, không phải bằng chứng truy vấn tool thực tế:
transcript phiên đó không lưu truy vấn tool hay kết quả tool, còn LLM có thể viết lại câu hỏi.

| # | Dấu hiệu tại đầu vào và câu trả lời | Truy hồi offline với bản chép | Kết luận có thể rút ra |
| --- | --- | --- | --- |
| 1 | STT thêm cụm tiếng Ireland; bot hỏi về du lịch | Không có kết quả | Ý câu hỏi bị đổi trước khi trả lời; không tách được lỗi giọng tổng hợp và STT. |
| 5 | Một clip bị tách thành hai lượt; STT mất VAD; bot từ chối | Không có kết quả khi ghép hai bản chép | Có tách lượt và sai bản chép; chưa chứng minh yếu tố nào đơn lẻ là nguyên nhân. |
| 6 | Câu không dấu được đọc rồi chép thành cụm tiếng Anh; bot hỏi lại | Không có kết quả | Ý về độ trễ không còn rõ trong bản chép; cần thử lại với người nói thật. |
| 10 | STT giữ “Bộ đánh giá” nhưng phần còn lại thành chữ Hán; bot từ chối | Mục bộ đánh giá, điểm 1,00 | Truy hồi offline vẫn khớp, nhưng không biết LLM có gọi tool hoặc đã gửi query gì. |
| 11 | STT giữ “Retrieval accuracy” nhưng phần còn lại thành chữ Hán; bot từ chối | Mục ngưỡng retrieval, điểm 1,00 | Tương tự câu 10: chưa có chứng cứ để quy lỗi cho retriever hoặc LLM. |
| 12 | STT ra hoàn toàn chữ Hán; bot từ chối | Không có kết quả | Mất ý câu hỏi trước bước trả lời; chưa phân biệt được TTS và STT. |

Không sửa KB hoặc câu đánh giá theo các bản chép lỗi. Bổ sung `STT_PROMPT` tùy chọn cho
OpenAI STT để người dùng thử gợi ý bối cảnh chung; mặc định để trống vì gợi ý có thể làm
thiên lệch hoặc xóa ý. Một phép thử STT trực tiếp trên chín clip mới, mỗi clip gửi hai lần,
dùng câu gợi ý “Đây là cuộc trò chuyện bằng tiếng Việt về công nghệ và trợ lý giọng nói.”:
câu 1 được chép đúng hơn và câu video chia sẻ được chép đúng hơn; ngược lại câu retrieval
accuracy bị biến thành “Điều gì đang diễn ra?”. Hai phép STT nhận cùng âm thanh từng cặp,
không có WebRTC hoặc VAD, và không dùng lại được clip của phép đo 19 câu vì clip cũ không lưu.

Thử tiếp qua pipeline WebRTC với **cùng năm clip mới** cho hai phiên, VAD 0,2 giây và giữ
các cài đặt khác; lần lượt không gợi ý rồi có gợi ý, mỗi phiên dùng một lịch sử hội thoại.
Chấm theo ý câu hỏi gốc, không phải chấm độ chính xác từng chữ STT:

| Câu | Không gợi ý: kết quả / latency | Có gợi ý: kết quả / latency |
| --- | --- | --- |
| voice agent là cái gì vậy | Sai: hỏi lại / 3,928 s | Đúng / 4,499 s |
| VAD dùng để làm gì | Sai: từ chối / 3,926 s | Sai: từ chối / 4,219 s |
| bộ đánh giá tối thiểu mấy câu | Đúng / 6,167 s | Đúng / 6,490 s |
| pipeline cascade hoạt động ra sao | Đúng / 4,083 s | Đúng / 4,177 s |
| giá vàng hôm nay bao nhiêu | Từ chối đúng / 5,195 s | Từ chối đúng / 4,858 s |
| Tổng hợp | 3/5; trung bình 4,66 s | 4/5; trung bình 4,85 s |

Đây là mẫu nhỏ, không ngẫu nhiên hóa thứ tự, có ba câu trước đó từng sai, một câu đối chứng
trong phạm vi và một câu ngoài phạm vi. Không coi 4/5 là cải thiện đã được chứng minh trên
toàn bộ 19 câu; cần tập câu và giọng độc lập, nhiều lần chạy cùng kiểm tra micro thực tế.
