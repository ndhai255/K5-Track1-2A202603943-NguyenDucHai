# Teardown · Duolingo

Họ tên: Nguyễn Đức Hải · Mã học viên: 2A202603943

Vì sao chọn sản phẩm này: Duolingo đưa AI tạo sinh vào sản phẩm ngay ngày GPT-4 ra mắt, nhưng dạy ngoại ngữ và trò chuyện lại đúng là việc model nền làm ngày càng tốt. Vì vậy đây là ca thử rõ cho câu hỏi: thói quen và nội dung học có giữ được người học khi model mạnh lên không?

## §1. Timeline

| Thời điểm | Nước đi | Bối cảnh lúc đó | Vì sao đây là nước đi lớn | Link |
|---|---|---|---|---|
| 14/03/2023 | Ra gói Duolingo Max (29,99 USD/tháng) với Roleplay và Explain My Answer, chạy GPT-4 | OpenAI công bố GPT-4 cùng ngày; Duolingo từng thử GPT-3 nhưng chưa đủ tốt | Lần đầu Duolingo bán AI của hãng khác thành một gói riêng, đắt hơn Super | [TechCrunch](https://techcrunch.com/2023/03/14/duolingo-launches-new-subscription-tier-with-access-to-ai-tutor-powered-by-gpt-4), [OpenAI](https://openai.com/index/duolingo) |
| 30/04/2025 | Ra 148 khoá học mới làm bằng AI tạo sinh | Ngay sau memo "AI-first" của CEO cuối tháng 4/2025, gây phản ứng mạnh về việc giảm dùng cộng tác viên | 100 khoá đầu mất khoảng 12 năm, 148 khoá này mất khoảng 1 năm: làm nội dung không còn là rào cản lớn, với Duolingo lẫn với đối thủ | [TechCrunch](https://techcrunch.com/2025/04/30/duolingo-launches-148-courses-created-with-ai-after-sharing-plans-to-replace-contractors-with-ai), [Entrepreneur](https://www.entrepreneur.com/business-news/duolingo-ceo-clarifies-ai-stance-after-backlash-read-the-memo/492141) |
| 02/2026 | Ưu tiên tăng người dùng và dạy tốt hơn thay vì thu tiền, chấp nhận mất khoảng 50 triệu USD bookings | Người dùng phàn nàn bản miễn phí bị bóp sau khi đổi tim sang năng lượng (07/2025); Google Translate vừa thêm đếm ngày học liên tiếp (12/2025); gọi video AI đã rẻ hơn lúc ra mắt trên 10 lần | Đổi mục tiêu công ty: nhắm 100 triệu người dùng hằng ngày (DAU) năm 2028, đặt cược vào quy mô và thói quen chứ không vào giá bán AI | [Yahoo Finance](https://finance.yahoo.com/news/duolingo-drops-third-trades-50m-180504643.html), [Android Authority](https://www.androidauthority.com/quitting-duolingo-energy-system-3599842/), [Google, 12/2025](https://blog.google/products/search/gemini-capabilities-translation-upgrades/) |
| 11/2026 | Ngừng bán Max cho khách mới, vì Video Call không giới hạn sẽ nằm trong Super: đã mở cho người mới mua Super từ quý trước, dự kiến tới mọi người dùng Super cuối 2026 | Q3/2026: DAU đạt 64,9 triệu (+29%), một phần nhờ hợp tác với game Brawl Stars và Eggy Party; doanh thu tăng 14% (chậm hơn hẳn tốc độ tăng DAU, khớp với ưu tiên quy mô từ 02/2026); chi phí AI trên mỗi đơn vị giảm | Tính năng AI đắt nhất không còn đứng riêng thành một gói: AI thành thứ phải có, không phải thứ để bán riêng | [Thư cổ đông Q3/2026](https://www.sec.gov/Archives/edgar/data/0001562088/000162828026069474/q3fy26duolingo9-30x26share.htm) |

Bốn nước đi cùng một mạch: AI đi từ *gói bán riêng* (2023), sang *công cụ sản xuất nội dung* (2025), rồi thành *tính năng của gói thường* (2026).

## §2. JTBD và bốn lực

**Nhóm người dùng:** sinh viên hoặc người mới đi làm, tự học ngoại ngữ ở trình độ bắt đầu, không theo lớp vì lịch không cố định.

**JTBD:** "Khi có 5–10 phút rảnh xen giữa việc học và việc làm, tôi muốn có sẵn một bài vừa sức để làm ngay, để giữ được việc học ngoại ngữ đều đặn mà không bỏ cuộc giữa chừng."

**Cách cũ:** đăng ký lớp theo lịch; tự học bằng sách, YouTube, thẻ từ vựng; hoặc học vài tuần rồi bỏ (giả định).

| Lực | Nội dung | Bằng chứng |
|---|---|---|
| Đẩy | Lớp học buộc theo lịch. Tự học thì phải tự nghĩ hôm nay học gì và không ai nhắc | Sinh viên bỏ môn ngoại ngữ ở ANU nêu lý do trùng lịch và việc làm thêm (khảo sát 2009, [ANU Press](https://press-files.anu.edu.au/downloads/press/n1931/html/ch04.xhtml)); vế "không ai nhắc" là giả định |
| Kéo | Mở ra là có bài ngắn, miễn phí, không phải soạn; có streak, bảng xếp hạng và nhắc nhở để quay lại | Hơn một nửa DAU có streak từ 7 ngày; người dùng mới giai đoạn đầu đến hoàn toàn tự nhiên ([cựu CPO Duolingo, bài 2023](https://www.lennysnewsletter.com/p/how-duolingo-reignited-user-growth); bài không ghi năm cụ thể cho hai ý này) |
| Thói quen | Quen có thầy cô giải thích và sửa lỗi; quen sách có ngữ pháp trình bày đầy đủ | Khảo sát 117 sinh viên học tiếng Anh ở Thái Lan: thiên về kiểu sửa lỗi viết rõ ràng, có giải thích ngữ pháp ([Frontiers in Psychology, 2021](https://pmc.ncbi.nlm.nih.gov/articles/PMC8060554)). Suy từ đó sang việc quen thầy cô và sách là giả định |
| Nỗi lo | Học mãi không dùng được; chạy theo streak và XP thay vì học; đang học thì hết năng lượng; nội dung do AI làm bị sai | [Trustpilot](https://uk.trustpilot.com/review/duolingo.com?page=2): 1,5/5, 67% là 1 sao, có review ngày 18/11/2026 chê không học được điều cần; [PCWorld](https://www.pcworld.com/article/2924235/why-i-fell-out-of-love-with-duolingo.html): streak hơn 1.200 ngày nhưng streak và XP lấn át việc học, nên huỷ Super; vẫn dùng bản miễn phí hầu hết các ngày; [Android Authority](https://www.androidauthority.com/quitting-duolingo-energy-system-3599842/): bỏ chuỗi hơn 700 ngày vì năng lượng |

**Lực mạnh nhất: lực kéo**, vì với người tự học cái thiếu nhất là lý do để quay lại mỗi ngày chứ không phải nội dung (giả định: nội dung miễn phí đã có sẵn trên YouTube và sách), và Duolingo nhắm đúng chỗ đó: hơn một nửa DAU từng có streak từ 7 ngày. Lực cản đáng ngại nhất là nỗi lo "học mà không dùng được": nó không chặn người dùng vào, nhưng khiến họ huỷ gói trả tiền (ca PCWorld) hoặc rời đi (giả định).

Lưu ý: streak không nằm ở ô "thói quen", vì ô đó là thói quen với *cách cũ*. Streak giữ người dùng *ở lại* Duolingo nên được xét ở §3.

## §3. Wrapper hay moat

### Bậc 1 và 2 · Bóc lớp, thử "model ngày mai"

Câu hỏi cho từng lớp: nếu model nền ngày mai tự dạy và tự trò chuyện được như Duolingo, lớp này còn giúp người học ở điểm nào?

| Lớp | Có? | Bằng chứng | Nhãn | Vì sao |
|---|---|---|---|---|
| Model nền | Có, vừa thuê vừa tự làm | Thuê [GPT-4](https://openai.com/index/duolingo) cho Max; tự phát triển [Birdbrain](https://blog.duolingo.com/learning-how-to-help-you-learn-introducing-birdbrain) để đoán độ khó bài tập | Phần thuê: **bù model yếu**. Birdbrain: xét ở lớp dữ liệu | Model thuê thì ai cũng thuê được |
| Giao diện và prompt (Roleplay, Explain My Answer, Video Call) | Có | [TechCrunch](https://techcrunch.com/2023/03/14/duolingo-launches-new-subscription-tier-with-access-to-ai-tutor-powered-by-gpt-4), [thư Q3/2026](https://www.sec.gov/Archives/edgar/data/0001562088/000162828026069474/q3fy26duolingo9-30x26share.htm) | **Bù model yếu** | Trò chuyện và giải thích lỗi là việc model làm được trực tiếp. Duolingo thôi bán riêng gói này cũng khớp với nhận định đó |
| Nội dung khoá học cơ bản | Có | [148 khoá trong khoảng 1 năm](https://techcrunch.com/2025/04/30/duolingo-launches-148-courses-created-with-ai-after-sharing-plans-to-replace-contractors-with-ai), chủ yếu cho người mới | **Bù model yếu** | AI làm nhanh cho Duolingo thì cũng làm nhanh cho đối thủ |
| Quy trình học (lộ trình, streak, ôn tập, bảng xếp hạng) | Có | Một thử nghiệm Streak Wager tăng giữ chân ngày 7 thêm [14%](https://blog.duolingo.com/how-streaks-keep-duolingo-learners-committed-to-their-language-goals) (số liệu 2017); thư Q3/2026 vẫn nêu hàng trăm thử nghiệm về thông báo và streak | **Bền** | Model mạnh hơn không tự sinh ra lộ trình và lịch ôn. Nhưng "chủ động quay lại với người dùng" không còn là thứ riêng: ChatGPT Pulse đã chủ động gửi cập nhật mỗi ngày ([OpenAI, 09/2025](https://openai.com/index/introducing-chatgpt-pulse/)), dù bài công bố không nhắc học ngoại ngữ |
| Tích hợp vào việc hằng ngày | Không rõ rệt | Có nhắc nhở nhưng không nằm trong lịch, email hay công cụ làm việc (giả định, chưa thấy nguồn) | Không tính là lớp giữ | Duolingo vẫn là app riêng, người dùng phải tự mở |
| Dữ liệu riêng của khách | Có | Birdbrain liên tục ước lượng người học biết gì và bài khó đến đâu ([blog 2020](https://blog.duolingo.com/learning-how-to-help-you-learn-introducing-birdbrain)) | **Bền** | Model mới không có sẵn lịch sử đúng–sai của từng người học; nhưng giá trị chỉ lộ ra khi người học ở lại đủ lâu |
| Cách đánh giá chất lượng | Có, nhưng đang yếu đi | Chuyên gia lên kế hoạch nội dung ([blog 2022](https://blog.duolingo.com/how-duolingo-experts-work-with-ai)); review 11/2026 chê khoá "gần như hoàn toàn do AI" ([Trustpilot](https://uk.trustpilot.com/review/duolingo.com?page=2)) | **Bền**, yếu | Định nghĩa "dạy tốt" cần người có chuyên môn, nhưng bài blog không nêu bước kiểm nội dung AI và người dùng đang nghi ngờ |
| Kênh và lòng tin | Có | 64,9 triệu DAU ([thư Q3/2026](https://www.sec.gov/Archives/edgar/data/0001562088/000162828026069474/q3fy26duolingo9-30x26share.htm)); người dùng mới giai đoạn đầu đến tự nhiên ([bài 2023](https://www.lennysnewsletter.com/p/how-duolingo-reignited-user-growth)); Q3/2026 có thêm "hàng triệu" người dùng mới và quay lại từ hợp tác game (cùng thư) | **Bền**, đang bị bào mòn | Model không tự có thương hiệu và cộng đồng; memo AI-first và điểm Trustpilot 1,5 cho thấy lòng tin có thể mất |
| Phụ thuộc model | Có | Thư Q3/2026 liệt kê nhà cung cấp AI bên ngoài là một rủi ro; không nêu tên hãng | Không gắn nhãn: là rủi ro, không phải lớp giá trị | Giả định: đổi hãng được, vì phần dùng model là tính năng lẻ còn lộ trình học nằm ngoài model |

**Nối với §2:** quy trình học giúp người dùng làm JTBD tốt nhất (có bài vừa sức, quay lại đều). Lực giữ mạnh nhất là nhịp quay lại hằng ngày mà lộ trình, nhắc nhở và streak cùng tạo ra. Riêng con số streak giữ người yếu hơn tôi nghĩ ban đầu (xem Phản biện).

### Bậc 3 · Thử "chép trong 6 tháng" (chỉ các lớp bền)

| Lớp bền | Muốn chép cần gì | Hãng model đã vào chưa? | Ghép với lớp khác? |
|---|---|---|---|
| Quy trình học | Cơ chế streak: đã bị chép (Google). Lộ trình: vài tháng (giả định). Chuỗi ngày người dùng đã tích lũy: không chuyển sang app khác được (giả định) | Có. Google Translate thêm luyện tập có bài riêng cho người học ([Fortune, 08/2025](https://fortune.com/2025/08/27/duolingo-existential-crisis-ai-google-translate-language-learning-live-translation/)); GPT-5 dựng app dạy tiếng Pháp trong khoảng 3 phút ([Yahoo, 08/2025](https://finance.yahoo.com/news/duolingo-stock-soars-after-earnings-forfeits-roughly-half-its-gains-after-openai-gpt-5-demo-190748745.html)). Google còn chạm vào phần giữ người: thêm mục tiêu học và đếm ngày học liên tiếp ([Google, 12/2025](https://blog.google/products/search/gemini-capabilities-translation-upgrades/); [Android Authority, 06/2026](https://www.androidauthority.com/google-translate-practice-widget-android-3682119/) xác nhận là streak). Chỉ có ở một số nước và cặp ngôn ngữ | Có (giả định). Streak làm người học quay lại, nhờ vậy có dữ liệu |
| Dữ liệu người học | Lượng người học lớn và nhiều năm làm bài. Khó trong 6 tháng (giả định) | Chưa thấy nguồn công khai | Có. Birdbrain dùng dữ liệu để chọn độ khó ([2020](https://blog.duolingo.com/learning-how-to-help-you-learn-introducing-birdbrain)); vế "bài vừa sức giữ người ở lại" là giả định |
| Đánh giá chất lượng | Thuê chuyên gia ngôn ngữ, khoảng 6–12 tháng (giả định). Chép được | Chưa thấy nguồn công khai | Yếu, vì đang dồn sang AI |
| Kênh và lòng tin | Thương hiệu và cộng đồng tích qua nhiều năm. Khó (giả định), dù Google và OpenAI có sẵn kênh lớn hơn | Google có kênh qua Translate nhưng người dùng đến để dịch, không phải để học (giả định) | Có. Người dùng đông tạo truyền miệng và thêm dữ liệu (giả định) |

**Phản biện, ba điểm chống lại chữ "dày":**

1. **Streak dễ chép và giữ người không chắc.** Google Translate đã có streak. Tác giả [Android Authority](https://www.androidauthority.com/quitting-duolingo-energy-system-3599842/) bỏ app dù có streak hơn 700 ngày. Tác giả [PCWorld](https://www.pcworld.com/article/2924235/why-i-fell-out-of-love-with-duolingo.html) viết rằng mất streak là "the best thing that could've happened" nhưng vẫn dùng app hầu hết các ngày. Chính cựu CPO Duolingo thừa nhận phát hiện về streak 10 ngày phần nhiều là tương quan ([nguồn](https://www.lennysnewsletter.com/p/how-duolingo-reignited-user-growth)).
2. **Vòng lặp chưa được chứng minh đủ.** Tôi dựa vào *quay lại → dữ liệu → bài vừa sức → quay lại*, nhưng mắt xích cuối là giả định.
3. **DAU tăng không hẳn do vòng lặp.** Q3/2026 có phần của hợp tác game. Thư không tách phần này.

**Điều vẫn đỡ kết luận:** sau khi Google có streak (12/2025), tỷ lệ DAU/MAU của Duolingo vẫn từ khoảng 37% (50,5/135,3 triệu, Q3/2025) lên khoảng 42% (64,9/153,1 triệu, Q3/2026; tôi tính từ [thư Q3/2026](https://www.sec.gov/Archives/edgar/data/0001562088/000162828026069474/q3fy26duolingo9-30x26share.htm)), tức người dùng mở app đều hơn. Đây là tương quan, có thể cũng bị hợp tác game làm lệch.

### Bậc 4 · Kết luận

**Độ dày: vừa tới dày.** Phần dày là dữ liệu học và kênh. Phần vừa là quy trình học, vì cơ chế chép được. Tích hợp hằng ngày không có, chuyên môn và lòng tin đang yếu đi. Ba lớp model, giao diện AI và nội dung cơ bản thì mỏng.

> "Lớp bọc của Duolingo vừa tới dày, vì phần trò chuyện và nội dung cơ bản thì model làm được, nhưng quy trình học, dữ liệu học và thương hiệu ghép với nhau thành nhịp quay lại mỗi ngày khó chép trọn bộ. Kết luận này sai nếu trong bốn quý Q4/2026–Q3/2027 có hai quý liên tiếp DAU tăng dưới 10% so với cùng kỳ, hoặc DAU/MAU thấp hơn cùng kỳ năm trước, hoặc tăng trưởng DAU chỉ giữ được nhờ chiến dịch kéo người dùng ngắn hạn (như hợp tác game) trong khi lượng người dùng trả phí hay doanh thu chững lại."

Mốc 10% là giả định của tôi: thấp hơn hẳn mức 23% (Q2) và 29% (Q3/2026, [thư Q3/2026](https://www.sec.gov/Archives/edgar/data/0001562088/000162828026069474/q3fy26duolingo9-30x26share.htm)) nên khó coi là dao động thường. Thêm DAU/MAU và vế doanh thu/người trả phí để người dùng mới từ hợp tác game không che mất việc giữ người hay chuyển đổi thực chất đang kém đi.

## §4. Dự đoán

**Dự đoán:** đến hết tháng 11/2027, Duolingo sẽ cho người dùng miễn phí gọi Video Call với số lượt hoặc thời lượng giới hạn, và dành bản không giới hạn cho Super.

**Dựa trên lớp:** bỏ dần lớp "giao diện và prompt" (bù model yếu) ra khỏi vai trò thu tiền, để nuôi lớp "quy trình học" và "kênh" (bền).

**Lập luận:**

- Nước đi 11/2026 hoàn tất dần việc chuyển Video Call không giới hạn từ Max xuống Super (bắt đầu từ quý trước với người mới mua). Bước kế tiếp hợp lý là xuống bản miễn phí.
- Nước đi 02/2026 ưu tiên tăng người dùng, và chi phí Video Call đã giảm trên 10 lần ([Yahoo Finance](https://finance.yahoo.com/news/duolingo-drops-third-trades-50m-180504643.html)), nên mở giới hạn cho người miễn phí có thể vẫn chịu được.
- Lực kéo ở §2 cần người dùng quay lại; một lượt gọi miễn phí mỗi tuần cũng giảm nỗi lo "học mà không dùng được" (giả định).
- Rủi ro tự ăn thịt gói Super (cannibalization): với người học 5–10 phút/ngày, nếu cho gọi miễn phí quá thoải mái sẽ giảm lý do nâng cấp; nhưng mức giới hạn chặt (ví dụ 1 lượt/tuần hoặc giới hạn vài phút) chỉ đủ để nếm thử, còn người muốn luyện phản xạ thường xuyên vẫn phải lên Super (giả định).

**Điểm xuất phát:** khi làm bài này, tôi mở bản miễn phí và không thấy Video Call; một nguồn thứ cấp cũng ghi như vậy ([Language App Guide, 09/2026](https://languageappguide.com/pricing/duolingo-cost/)).

**Sai nếu:** hết tháng 11/2027 Video Call vẫn chỉ có ở gói trả tiền, hoặc biên gộp giảm mạnh khiến công ty thu hẹp tính năng AI (thư Q3/2026 đã báo biên gộp Q4 giảm 90 điểm cơ bản khi mở rộng AI).

## §5. AI log

Tôi dùng Claude (Claude Code) để đọc đề, tìm nguồn và viết gần như toàn bộ câu chữ của memo, kể cả đoạn "vì sao chọn" và bảng AI log này.

| Việc | AI hay tôi? | Kiểm lại thế nào |
|---|---|---|
| Chọn Duolingo | Tôi | Sản phẩm có trong danh sách gợi ý của đề; AI tìm được hơn 3 nước đi có nguồn và có review người dùng |
| Đọc đề, tìm nguồn, tổng hợp timeline | AI | AI mở lại các trang đã dẫn; nguồn không mở được thì đổi hoặc bỏ (danh sách dưới). Tôi đã tự mở hết các link trong memo |
| Nháp câu JTBD và bốn lực | AI | Tôi dùng thử app để xem trải nghiệm thật; các ý chưa có nguồn được ghi "giả định" |
| Nháp nhãn bền / bù model yếu, bậc 3 | AI | Tôi duyệt lại nhãn bằng câu "model ngày mai" cho từng lớp |
| Kết luận, mốc 10%, dự đoán (bản đầu) | AI nháp, tôi quyết | Tôi được đề nghị ba phương án (dày / vừa / dày nhưng đổi mốc) và chọn "dày" cùng mốc 10% |
| Chấm thử theo rubric và sửa lại memo | AI chấm và sửa, tôi yêu cầu | AI đề nghị đổi sang "vừa tới dày", thêm DAU/MAU và viết lại phần Phản biện; tôi yêu cầu sửa cho đúng. AI mở lại các nguồn liên quan đến chỗ sửa |
| Soát chéo nhãn với bạn cùng bàn | Tôi | Đã soát chéo nhãn ở §3 ở bản trước lần sửa cuối |
| Dùng thử app, xem bản miễn phí có Video Call không | Tôi | Đã mở app: bản miễn phí không có Video Call, nên giữ dự đoán ở §4 |

Những chỗ AI phát hiện sai hoặc không chắc khi kiểm nguồn:

- **Bỏ** số "khoảng 1 tỷ bài tập mỗi ngày": trang nguồn chỉ tải được tiêu đề, không xác nhận được.
- **Bỏ** số người có streak 365 ngày: hai nguồn mâu thuẫn (trên 10 triệu so với trên 3 triệu).
- **Đổi nguồn** cho 148 khoá học: trang gốc của Duolingo chặn truy cập tự động (lỗi 403), nên dẫn TechCrunch.
- **Không dùng** blog Duolingo Max cho tính năng lúc ra mắt: bài đề ngày 2023 nhưng nhắc Video Call, có vẻ đã được sửa về sau.
- **Sửa sau khi chấm thử:** bản đầu ghi Video Call vào Super từ 11/2026, thực ra bắt đầu từ quý trước với người mới mua; bản đầu ghi chưa thấy hãng model chạm vào phần giữ người, thực ra Google Translate đã có streak; bản đầu dẫn PCWorld thiếu ý tác giả vẫn dùng bản miễn phí. Lần rà soát tiếp theo bổ sung đối chiếu tốc độ tăng DAU (+29%) với doanh thu (+14%) ở §1, siết điều kiện bác bỏ ở §3 Bậc 4 để tránh nhiễu từ hợp tác game, và thêm lập luận về rủi ro cannibalization ở §4.
- **Giữ nhưng ghi rõ giới hạn:** khảo sát ANU là của 2009, số liệu thử nghiệm Streak Wager là của 2017, blog Birdbrain là 2020, blog chuyên gia là 2022. Trustpilot lệch về người không hài lòng.
