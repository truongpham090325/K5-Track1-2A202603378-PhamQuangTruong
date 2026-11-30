# AI PRODUCT ANALYSIS – DUOLINGO MAX

- **Họ tên:** Phạm Quang Trường
- **Mã học viên:** 2A202603378
- **Lĩnh vực:** Giáo dục (EdTech)
- **Lý do chọn sản phẩm:** Duolingo Max là sản phẩm AI tiêu biểu nhất của ngành EdTech để trả lời câu hỏi "lớp bọc quanh model mỏng hay dày". Nó được xây dựng trực tiếp trên GPT-4 của OpenAI ngay ngày model này ra mắt, và đến tháng 11/2026 – chỉ 3 năm rưỡi sau – Duolingo chính thức **ngừng bán** Duolingo Max, đồng thời đưa tính năng AI "đắt giá" nhất của nó (Video Call) xuống gói rẻ hơn. Vì vậy, Duolingo Max cho ta một **kết luận thực nghiệm** (chứ không chỉ lý thuyết) về điều gì sẽ mất giá trị khi model nền mạnh lên. Sản phẩm đáp ứng đủ điều kiện nghiên cứu: có ngày ra mắt rõ ràng, có lịch sử 3+ năm, dữ liệu tài chính và nguồn công khai phong phú.

> **Lưu ý về thời điểm:** Nghiên cứu thực hiện ngày 30/11/2026. Việc Duolingo Max bị "sunset" (ngừng bán từ tháng 11/2026) là sự kiện mới nhất, được ghi nhận trong thư gửi cổ đông Q3/2026. Đây không phải lý do loại bỏ sản phẩm khỏi nghiên cứu; ngược lại, nó là bằng chứng mạnh nhất để trả lời câu hỏi trung tâm.

---

## PHẦN 0. GIỚI THIỆU SẢN PHẨM

| Tiêu chí                     | Nội dung                                                                                                                                       |
| ---------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| **Tên sản phẩm / Công ty**   | Duolingo Max – Duolingo, Inc. (NASDAQ: DUOL), trụ sở Pittsburgh, Mỹ                                                                            |
| **Thời điểm ra mắt**         | 14/03/2023 (cùng ngày OpenAI công bố GPT-4)                                                                                                    |
| **Vấn đề giải quyết**        | Người học ngoại ngữ thiếu cơ hội **luyện nói/hội thoại** và **hiểu vì sao mình sai** khi học một mình, vì không phải ai cũng có gia sư 1-1     |
| **Nhóm khách hàng mục tiêu** | Học sinh, sinh viên và người đi làm học ngoại ngữ (ban đầu: người nói tiếng Anh học tiếng Tây Ban Nha và Pháp trên iOS)                        |
| **Vai trò của AI**           | Tạo phản hồi giải thích lỗi sai theo ngữ cảnh, và đóng vai "người đối thoại" AI để luyện hội thoại                                             |
| **Model AI sử dụng**         | Ban đầu là **GPT-4 của OpenAI** (đối tác ra mắt sớm); về sau đa dạng hóa sang **Anthropic** và **model mã nguồn mở/trọng số mở** (open-weight) |

**Nguồn tham khảo chính cho Phần 0:** [Blog chính thức Duolingo – Introducing Duolingo Max](https://blog.duolingo.com/duolingo-max/), [Thông cáo báo chí Duolingo 14/03/2023](http://investors.duolingo.com/news-releases/news-release-details/duolingo-max-shows-future-ai-education), [TechCrunch 14/03/2023](https://techcrunch.com/2023/03/14/duolingo-launches-new-subscription-tier-with-access-to-ai-tutor-powered-by-gpt-4), [Case study của OpenAI](https://openai.com/customer-stories/duolingo).

Giải thích ngắn về sản phẩm:

- **Explain My Answer** (Giải thích câu trả lời): sau khi làm bài, người dùng nhấn để mở chat với "Duo" và nhận giải thích vì sao đúng/sai, theo đúng lỗi cụ thể của mình ([TechCrunch](https://techcrunch.com/2023/03/14/duolingo-launches-new-subscription-tier-with-access-to-ai-tutor-powered-by-gpt-4)).
- **Roleplay** (Đóng vai): luyện hội thoại theo kịch bản (gọi cà phê ở Paris, mua đồ với Eddy...) do **chuyên gia người viết kịch bản**, AI điều khiển cuộc trò chuyện, cuối buổi có phản hồi về độ chính xác và độ phức tạp câu trả lời ([TechCrunch](https://techcrunch.com/2023/03/14/duolingo-launches-new-subscription-tier-with-access-to-ai-tutor-powered-by-gpt-4)).
- **Video Call with Lily** (ra mắt 24/09/2024, sau này trở thành tính năng chủ chốt): gọi video nói chuyện tự do với nhân vật Lily bằng chính ngôn ngữ đang học ([blog Duolingo – Video Call](https://blog.duolingo.com/video-call/)).

> Lưu ý: hai tính năng ra mắt tháng 3/2023 là **Explain My Answer** và **Roleplay**; **Video Call** được thêm vào tháng 9/2024 (trang blog gốc của Duolingo Max đã được cập nhật theo thời gian, nên cần đối chiếu với [TechCrunch](https://techcrunch.com/2023/03/14/duolingo-launches-new-subscription-tier-with-access-to-ai-tutor-powered-by-gpt-4) và [thông cáo báo chí](http://investors.duolingo.com/news-releases/news-release-details/duolingo-max-shows-future-ai-education) để xác định đúng tính năng ban đầu).

---

## §1. TIMELINE – CÁC NƯỚC ĐI LỚN

| Thời điểm      | Nước đi lớn                                                                                                                             | Bối cảnh lúc đó                                                                                                               | Vì sao đây là nước đi lớn                                                                                                               | Nguồn                                                                                                                                                                                                                                                                                                                                                                  |
| -------------- | --------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **09/2022**    | Duolingo bắt đầu hợp tác với OpenAI, nhận **quyền truy cập sớm GPT-4** (trước cả khi ChatGPT ra mắt công khai)                          | GPT-4 còn đang được huấn luyện; Duolingo đã dùng AI nội bộ (Birdbrain) nhiều năm nhưng "chat" cũ bằng GPT-3 chưa đủ tốt       | Đặt Duolingo vào vị thế "launch partner" – được tiếp cận model mạnh nhất trước công chúng, tạo lợi thế đi đầu                           | [OpenAI customer story](https://openai.com/customer-stories/duolingo), [InnoLead 07/2023](https://old.innovationleader.com/technology/duolingo-partnering-with-openai)                                                                                                                                                                                                 |
| **14/03/2023** | **Ra mắt Duolingo Max** với Explain My Answer + Roleplay, giá $29.99/tháng hoặc $167.99/năm                                             | Cùng ngày OpenAI công bố GPT-4; cơn sốt AI tạo sinh bùng nổ toàn cầu                                                          | Là một trong những sản phẩm tiêu dùng đầu tiên thương mại hóa GPT-4; định hình mô hình "AI như một gói thuê bao cao cấp"                | [Blog Duolingo](https://blog.duolingo.com/duolingo-max/), [TechCrunch](https://techcrunch.com/2023/03/14/duolingo-launches-new-subscription-tier-with-access-to-ai-tutor-powered-by-gpt-4)                                                                                                                                                                             |
| **13/05/2024** | **Cú sốc GPT-4o:** cổ phiếu Duolingo giảm ~3.5–7% trong vài phút (mất ~$250–340M vốn hóa) khi OpenAI demo dịch giọng nói thời gian thực | OpenAI công bố GPT-4o đa phương thức, giọng nói real-time, rẻ hơn 50% API                                                     | Lần đầu thị trường định giá rõ rủi ro "model nền tự ăn vào sản phẩm"; nhà đầu tư lo ChatGPT thay thế Duolingo                           | [Analytics India Mag](https://analyticsindiamag.com/ai-trends/10-must-watch-openai-gpt-4o-demos), [Android Central](https://www.androidcentral.com/apps-software/openai-gpt-4o-launch-demo), [Economic Times](https://economictimes.indiatimes.com/tech/technology/gpt-4o-set-to-disrupt-conversational-ai-edtech-and-call-centre-business/printarticle/110149283.cms) |
| **24/09/2024** | **Ra mắt Video Call with Lily** – tính năng "gọi video" nói chuyện tự do với nhân vật AI                                                | Duolingo mở rộng Max từ "giải thích + đóng vai viết" sang **luyện nói** – kỹ năng khó nhất, ít được luyện nhất                | Biến Max từ gói "tiện ích" thành gói "luyện nói"; đây là tính năng khiến người dùng thực sự trả tiền                                    | [Blog Duolingo – Video Call](https://blog.duolingo.com/video-call/)                                                                                                                                                                                                                                                                                                    |
| **01/01/2026** | **Explain My Answer miễn phí cho mọi người học**                                                                                        | Chi phí AI giảm mạnh; Duolingo chuyển chiến lược sang "ưu tiên tăng trưởng người dùng"                                        | Báo hiệu tính năng AI đầu tiên bị "hàng hóa hóa" – giá trị loại một bắt đầu mất đi                                                      | [Blog Duolingo – Explain My Answer now free](https://blog.duolingo.com/explain-my-answer-now-free/)                                                                                                                                                                                                                                                                    |
| **14/01/2026** | **Video Call with Falstaff** (chế độ người mới bắt đầu) ra mắt                                                                          | Duolingo muốn đưa người mới học vào luyện nói sớm hơn, giảm rào cản tâm lý                                                    | Mở rộng phạm vi AI từ "người trung cấp" sang "người mới"; thể hiện tham vọng thay gia sư                                                | [Blog Duolingo – Falstaff](https://blog.duolingo.com/beginner-video-call-with-falstaff/)                                                                                                                                                                                                                                                                               |
| **03/11/2026** | **Sunset Duolingo Max:** ngừng bán Max từ tháng 11, đưa Video Call vào gói Super cho mọi thuê bao                                       | Chi phí một cuộc gọi AI giảm từ ~$0.30 xuống <$0.01 nhờ model mã nguồn mở; Duolingo ưu tiên tăng trưởng người dùng (DAU +29%) | **Nước đi quyết định:** thừa nhận các tính năng AI không còn đáng để bán riêng ở mức giá cao; lớp bọc quanh model đã mất quyền định giá | [Thư cổ đông Q3/2026](https://investors.duolingo.com/static-files/e1ee336e-b024-486f-875c-afd722653067), [SEC 8-K](https://www.sec.gov/Archives/edgar/data/1562088/000162828026069474/q3fy26duolingo9-30x26share.htm), [Observer 10/11/2026](https://observer.com/2026/11/luis-von-ahn-duolingo-max-super-ai-subscriptions/)                                           |

**Nhận xét xuyên suốt timeline:** Có thể thấy một **đường cong rõ ràng**. Giai đoạn 2022–2023, Duolingo dùng model mạnh (GPT-4) để tạo ra một gói thuê bao đắt tiền. Nhưng khi model mạnh lên và rẻ đi (GPT-4 → GPT-4o → open-weight), các tính năng AI lần lượt bị **giải phóng khỏi paywall**: Explain My Answer miễn phí (1/2026), Video Call xuống Super (2026), và cuối cùng Max bị ngừng bán (11/2026). Đây là minh chứng trực tiếp cho khái niệm "giá trị loại một" trong đề bài.

---

## §2. JTBD VÀ FOUR FORCES

### 2.1. Jobs To Be Done

**JTBD cốt lõi:**

> "Khi tôi đang tự học một ngoại ngữ và không có ai để luyện nói, cũng không hiểu vì sao mình cứ mắc lỗi, tôi muốn **được thực hành hội thoại và được giải thích lỗi sai ngay tại thời điểm mắc lỗi mà không sợ bị đánh giá**, để tôi có thể **thực sự nói và dùng được ngôn ngữ đó trong đời thực** một cách tự tin."

Lưu ý: JTBD này **không** mô tả tính năng (không nói "tôi muốn có nút Explain My Answer hay Video Call"). Nó mô tả _tiến bộ_ mà người học muốn đạt được.

**Người dùng thực sự "thuê" Duolingo Max để làm gì?**
Không phải để "có AI" – mà để **bù đắp cho chỗ thiếu của việc học một mình**: (1) được **nói** và **phản xạ** ngôn ngữ thay vì chỉ chọn đáp án; (2) được **hiểu lý do sai** để không lặp lại; (3) trong một môi trường **không xấu hổ** (AI không phán xét). Điều này được CEO Luis von Ahn phát biểu trực tiếp: "Most people don't have access to a one-on-one human tutor... AI will allow us to eventually recreate the experience of a human tutor and scale it to everyone" ([thông cáo báo chí 14/03/2023](http://investors.duolingo.com/news-releases/news-release-details/duolingo-max-shows-future-ai-education)).

**Trước khi có sản phẩm, người dùng dùng giải pháp gì?**

| Giải pháp cũ                            | Điểm bất tiện                                                                                          |
| --------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| Lớp học truyền thống / trung tâm        | Đắt, lịch cố định, không linh hoạt với người bận rộn                                                   |
| Gia sư 1-1 (italki, Preply...)          | Rất đắt, phải hẹn giờ, nhiều người **ngại nói trước người lạ**                                         |
| Sách giáo khoa, YouTube                 | Không tương tác, **không sửa lỗi**, dễ bỏ giữa chừng                                                   |
| Duolingo bản miễn phí/Super (trước Max) | Chỉ chấm **đúng/sai** mà không giải thích vì sao; không có luyện hội thoại                             |
| ChatGPT (sau 11/2022)                   | Làm được nhưng **rời rạc**: phải tự soạn prompt, không gắn với giáo trình, không biết trình độ của bạn |

Căn cứ: trước khi có Max, Duolingo từng thử "chat" bằng kịch bản cố định (scripted) nhưng không đủ linh hoạt ([OpenAI customer story](https://openai.com/customer-stories/duolingo)). Người dùng trên Reddit xác nhận điểm đau: "The main draw for me was 'explain my answer'... I'm pretty lazy and can rarely be bothered to google the stuff that doesn't make sense to me" ([r/duolingo, 5/2024](https://www.reddit.com/r/duolingo/comments/1clks2q/duolingo_max_impartial_review_as_of_may_2024/)).

### 2.2. Four Forces Model

| Lực                                                                 | Nội dung phân tích                                                                                                                                                                                                           |
| ------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Push – Lực đẩy** (điều khiến người dùng muốn rời bỏ giải pháp cũ) | Chi phí gia sư/lớp học cao; **nỗi sợ/xấu hổ khi nói trước người thật**; sự bất tiện của lịch học cố định; và nỗi bực vì Duolingo cũ "chỉ nói đúng/sai rồi bỏ qua" mà không cho biết vì sao                                   |
| **Pull – Lực kéo** (điều khiến sản phẩm mới hấp dẫn)                | Phản hồi **tức thời theo đúng ngữ cảnh lỗi**; luyện nói **không áp lực** với nhân vật vui nhộn; **rẻ hơn gia sư hàng chục lần**; tiện lợi (ngay trong app, mọi lúc mọi nơi); gắn với gamification (XP, streak) đã quen thuộc |
| **Habit – Thói quen** (điều giữ chân người dùng ở cách cũ)          | Đã quen chuỗi streak/XP trên Duolingo miễn phí; thói quen học theo sách/video; tâm lý "app miễn phí là đủ"; ngại thay đổi thói quen học tập                                                                                  |
| **Anxiety – Nỗi lo** (lo ngại khi chuyển sang sản phẩm mới)         | Lo **AI nói sai / bịa (hallucinate)** khi giải thích ngữ pháp; lo **tốn tiền cho thứ ChatGPT làm miễn phí**; lo mất quyền riêng tư; lo phụ thuộc vào một gói đắt tiền mà không chắc hiệu quả                                 |

**Kiểm chứng bằng đánh giá người dùng (phân biệt trích dẫn vs giả thuyết):**

_Trích dẫn người dùng thực tế (Reddit):_

- Về **Pull** – người dùng xác nhận giá trị luyện nói: "It has gotten me over my frozen brain and shyness to speak... I've finally able to hold small conversations mainly because of Roleplays and phonecalls with Lily" ([r/duolingo, 8/2025](https://www.reddit.com/r/duolingo/comments/1myo5ca/does_someone_finds_max_plan_helpful)).
- Về **Anxiety (thay thế bằng ChatGPT)** – đây là tín hiệu mạnh nhất và lặp lại nhiều lần: "The fact is I can go to an AI client and do the exact same thing for FREE. I can go to chatGPT, again for free, and give it a prompt to do a quick role play" ([r/duolingo, 7/2025](https://www.reddit.com/r/duolingo/comments/1lva2m2/i_am_very_impressed_by_duolingo_maxs_roleplay_but/)); "I would never pay for Duolingo Max just to talk to AI when I can talk for free to ChatGPT" ([r/duolingo, 11/2024](https://www.reddit.com/r/duolingo/comments/1gw01xe/max_is_not_worth_it)).
- Về **Anxiety (AI sai)** – "The AI explanations... rarely answer the questions I actually have... essentially a coin flip as to whether or not it's going to give a good response" ([r/duolingo, 5/2024](https://www.reddit.com/r/duolingo/comments/1clks2q/duolingo_max_impartial_review_as_of_may_2024/)).

_Giả thuyết phân tích của tôi (không phải trích dẫn):_ Lực **Pull** là lực mạnh nhất trong việc **kéo người dùng thử nghiệm ban đầu** – vì nó đánh trúng nỗi đau "không ai để luyện nói" và "không hiểu vì sao sai" với mức giá thấp hơn gia sư nhiều. Tuy nhiên, lực quyết định **kết cục dài hạn** lại là **Anxiety dưới dạng "ChatGPT thay thế"**: khi model nền mạnh lên và miễn phí/giá rẻ, người dùng nhận ra giá trị loại một của Max có thể đạt được ở nơi khác với chi phí bằng 0. Bằng chứng khách quan ủng hộ giả thuyết này: Max chỉ chiếm **một con số phần trăm nhỏ** tổng số thuê bao và doanh thu (theo CFO trên cuộc gọi thu nhập Q3/2026, dẫn lại trong [duoguides.com](https://duoguides.com/duolingo-max-discontinued-what-happens-subscription/) và [financialsumo.com](https://financialsumo.com/art/duolingo-s-ai-cost-cuts-meet-a-retention-test-116161)), cho thấy người dùng đa số **không sẵn sàng trả giá cao** cho riêng các tính năng AI.

**Xác định lực mạnh nhất và yếu tố khiến người dùng từ bỏ:**

- **Lực mạnh nhất (ban đầu): Pull** – sức hấp dẫn của "gia sư AI trong túi" với giá rẻ là thứ đã tạo ra nhóm người dùng Max đầu tiên.
- **Vì sao Pull quan trọng:** Nó là động cơ chuyển đổi hành vi; nếu không có lực kéo đủ mạnh (giải thích lỗi + luyện nói không áp lực), không ai trả thêm tiền so với Super.
- **Yếu tố có thể khiến người dùng từ bỏ sản phẩm (và đã thực sự xảy ra):** khả năng **thay thế bằng ChatGPT/trợ lý AI miễn phí** với chất lượng tương đương cho các tác vụ cơ bản (roleplay, giải thích ngữ pháp). Khi chi phí chuyển đổi gần bằng 0 và chất lượng chênh lệch không đủ lớn, người dùng không giữ lại gói đắt tiền.

---

## §3. WRAPPER HAY MOAT – PHÂN TÍCH CHUYÊN SÂU

### 3.1. Bóc tách các lớp sản phẩm

| Lớp                                     | Có/Không       | Bằng chứng                                                                                                                                                                                                                                                                                                                                                                                                     | Vai trò đối với người dùng                                                           |
| --------------------------------------- | -------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| **1. Model nền**                        | Có             | GPT-4 (ra mắt), sau đó GPT-4o và **model mã nguồn mở/trọng số mở**; dùng cả Anthropic. Nguồn: [thông cáo báo chí](http://investors.duolingo.com/news-releases/news-release-details/duolingo-max-shows-future-ai-education), [transcript Q3/2026](https://stockanalysis.com/stocks/duol/transcripts/725415-q3-2026/)                                                                                            | Cung cấp khả năng hội thoại và giải thích ngữ pháp tự nhiên                          |
| **2. Giao diện và Prompt**              | Có             | Duolingo viết prompt System/Assistant/User để tạo nhân vật Lily "thiếu nữ emo hay châm biếm", điều chỉnh đúng trình độ CEFR, đúng mục đích từng cuộc gọi. Nguồn: [blog "How Duolingo uses AI to Create the Perfect Speaking Practice"](https://blog.duolingo.com/ai-and-video-call/)                                                                                                                           | Tạo cảm giác "nói chuyện với nhân vật", không phải chatbot vô hồn; khống chế độ khó  |
| **3. Quy trình (workflow)**             | Có             | Kịch bản Roleplay do **chuyên gia người viết**, gắn với vị trí bài học của người dùng; vòng phản hồi (báo lỗi, thumbs up/down) để huấn luyện lại. Nguồn: [TechCrunch](https://techcrunch.com/2023/03/14/duolingo-launches-new-subscription-tier-with-access-to-ai-tutor-powered-by-gpt-4), [blog Duolingo](https://blog.duolingo.com/duolingo-max/)                                                            | Đảm bảo nội dung an toàn, đúng giáo trình, không "trôi" khỏi mục tiêu học            |
| **4. Tích hợp vào công việc hằng ngày** | Có             | Video Call là các "nút" trên lộ trình học; Roleplay là "Side Quests" có XP; gắn streak và Practice Hub. Nguồn: [blog Duolingo](https://blog.duolingo.com/duolingo-max/), [Help Center](https://www.duolingo.com/help/what-is-duolingo-max)                                                                                                                                                                     | Biến luyện nói thành thói quen trong vòng lặp gamification đã có sẵn                 |
| **5. Dữ liệu riêng**                    | Có (một phần)  | Hệ thống cá nhân hóa **Birdbrain** (Half-Life Regression) huấn luyện trên **1.25 tỷ bài tập mỗi ngày**; dữ liệu lỗi của người học. Nguồn: [IEEE Spectrum](https://spectrum.ieee.org/duolingo), [InnoLead](https://old.innovationleader.com/technology/duolingo-partnering-with-openai). _Lưu ý:_ Birdbrain là hệ riêng, **không** phải là Max; Max dùng dữ liệu người học chủ yếu để "gắn đúng vị trí bài học" | Cá nhân hóa độ khó và thời điểm ôn tập (thuộc về nền tảng Duolingo, không riêng Max) |
| **6. Cách đánh giá chất lượng**         | Có             | Phòng "Efficacy Research Lab" chạy nghiên cứu A/B (ví dụ: người dùng Video Call cải thiện nói tốt hơn nhóm không dùng). Nguồn: [blog nghiên cứu 30/03/2026](https://blog.duolingo.com/video-call-research-report), [nghiên cứu Falstaff 10/03/2026](https://blog.duolingo.com/falstaff-calls-research)                                                                                                         | Tạo niềm tin "học có hiệu quả", phân biệt với chatbot thông thường                   |
| **7. Kênh phân phối và lòng tin**       | Có             | Thương hiệu Duolingo ("nền tảng học online #1 thế giới"), 64.9M DAU, kênh app store, phễu freemium. Nguồn: [thư cổ đông Q3/2026](https://investors.duolingo.com/static-files/e1ee336e-b024-486f-875c-afd722653067)                                                                                                                                                                                             | Hạ rào cản thử nghiệm; người dùng tin tưởng nội dung được kiểm duyệt                 |
| **8. Mức độ phụ thuộc vào model**       | Cao → giảm dần | Ban đầu phụ thuộc 100% vào GPT-4; nay **đa model** (open-weight + frontier). CEO: "for the majority of our users, open-weight models are about as good as frontier models". Nguồn: [transcript Q3/2026](https://stockanalysis.com/stocks/duol/transcripts/725415-q3-2026/)                                                                                                                                     | Quyết định chi phí và khả năng phòng thủ của sản phẩm                                |

### 3.2. Kiểm tra bằng câu hỏi "Model ngày mai"

Với mỗi lớp "Có", đặt câu hỏi: _"Nếu model nền ngày mai tự làm được tính năng chính, lớp này còn giúp khách hàng tốt hơn ở điểm nào?"_

| Lớp                     | Khả năng khi model mạnh lên                                               | Phân loại                       | Lý do                                                                                                                                |
| ----------------------- | ------------------------------------------------------------------------- | ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| 1. Model nền            | Model tốt lên → lợi thế "có model sớm" biến mất                           | (Không xếp)                     | Đây chính là model, không phải lớp bọc                                                                                               |
| 2. Giao diện & Prompt   | Model mạnh tự viết prompt tốt, tự "đóng vai"; kỹ thuật prompt bị hàng hóa | **Giá trị loại một**            | Prompt để tạo giọng nhân vật dễ bị sao chép; ChatGPT cũng có thể được prompt thành "gia sư châm biếm"                                |
| 3. Quy trình            | Chuyên gia + giáo trình vẫn cần thiết để đảm bảo đúng trình độ, an toàn   | **Giá trị loại hai** (một phần) | Model mạnh không tự biết "trình độ CEFR A1 của học viên đang ở đâu" và "nên dạy gì tiếp theo" – đó là quyết định thuộc về giáo trình |
| 4. Tích hợp hằng ngày   | Vòng lặp gamification + streak + XP không phụ thuộc model                 | **Giá trị loại hai**            | Đối thủ có model tốt vẫn phải xây lại toàn bộ hệ sinh thái giữ chân người dùng                                                       |
| 5. Dữ liệu riêng        | Dữ liệu lỗi của 1.25 tỷ bài tập/ngày không có sẵn cho đối thủ             | **Giá trị loại hai**            | Đây là tài sản tích lũy theo thời gian và quy mô người dùng, không thể mua sẵn                                                       |
| 6. Đánh giá chất lượng  | Bằng chứng hiệu quả học tập (nghiên cứu riêng) tăng niềm tin              | **Giá trị loại hai** (một phần) | Nghiên cứu efficacy là tài sản thương hiệu, nhưng đối thủ cũng có thể tự làm nghiên cứu                                              |
| 7. Phân phối & lòng tin | Thương hiệu + 64.9M DAU + app store không bị model làm suy yếu            | **Giá trị loại hai**            | Model mạnh không tự tạo ra 65 triệu người dùng hằng ngày                                                                             |
| 8. Phụ thuộc model      | Càng phụ thuộc ít (đa model) càng an toàn                                 | **Giá trị loại một** (điểm yếu) | Lớp này là _rủi ro_, không phải tài sản; giảm phụ thuộc = giảm rủi ro                                                                |

**Nhận xét quan trọng:** Các lớp **đúng nghĩa là "bọc quanh model"** của Duolingo Max (giao diện, prompt, kịch bản hội thoại) chủ yếu là **giá trị loại một** – chúng bù đắp cho model còn yếu và sẽ mất đi khi model mạnh. Trong khi đó, các lớp bền (dữ liệu, tích hợp, phân phối, quy trình giáo trình) thực chất thuộc về **nền tảng Duolingo** có từ trước, không phải do Max tạo ra. Điều này lý giải vì sao Max có thể bị "sunset" mà Duolingo vẫn tăng trưởng.

### 3.3. Kiểm tra bằng câu hỏi "Chép trong 6 tháng"

Chỉ áp dụng cho các lớp được phân loại là **bền** (giá trị loại hai).

| Lớp bền                                   | Điều kiện để sao chép                                                               | Độ khó sao chép | Lý do                                                                                                 |
| ----------------------------------------- | ----------------------------------------------------------------------------------- | --------------- | ----------------------------------------------------------------------------------------------------- |
| Quy trình (giáo trình + chuyên gia)       | Cần đội ngũ chuyên gia ngôn ngữ, xây giáo trình theo CEFR, cơ chế kiểm duyệt AI     | Trung bình      | Xây được nhưng tốn thời gian; tuy nhiên nội dung giáo trình có thể mua/thuê chuyên gia                |
| Tích hợp hằng ngày (gamification)         | Xây lại toàn bộ vòng lặp streak/XP/League + nhân vật có "tính cách"                 | Cao             | Khó sao chép vì phụ thuộc thiết kế sản phẩm và văn hóa cộng đồng đã hình thành nhiều năm              |
| Dữ liệu riêng (Birdbrain)                 | Cần **hàng tỷ điểm dữ liệu bài tập + lỗi** tích lũy theo năm từ hàng chục triệu DAU | Rất cao         | Không thể "mua" hay "thuê" dữ liệu hành vi học tập ở quy mô này; chỉ có được bằng thời gian và quy mô |
| Đánh giá chất lượng (nghiên cứu efficacy) | Cần chạy nghiên cứu dài hạn, xây lòng tin công bố khoa học                          | Trung bình      | Đối thủ có thể tự làm nghiên cứu, nhưng thiếu dữ liệu người dùng để chứng minh ở quy mô lớn           |
| Phân phối & lòng tin                      | Cần thương hiệu + hàng chục triệu DAU + vị trí app store top đầu                    | Rất cao         | Hiệu ứng mạng và thương hiệu là tài sản tích lũy nhiều năm, không sao chép nhanh được                 |

**Trả lời câu hỏi về hãng model nền:**

1. **Đối thủ cần nguồn lực gì?** Để sao chép các lớp bền, đối thủ cần _dữ liệu hành vi học tập quy mô lớn + đội ngũ chuyên gia giáo dục + nhiều năm xây thương hiệu + quy mô người dùng_. Đây là tổ hợp hiếm, khó dồn trong 6 tháng.

2. **Cần dữ liệu/chuyên gia/thời gian/quan hệ khách hàng không?** Có – cả bốn. Dữ liệu (Birdbrain), chuyên gia (ngôn ngữ + thiết kế học tập), thời gian (tích lũy thương hiệu và hiệu ứng mạng), và quan hệ khách hàng (65M DAU).

3. **Hãng phát triển model nền đã tham gia thị trường này chưa?** **Đã – một cách gián tiếp.** OpenAI chưa ra sản phẩm "học ngôn ngữ" riêng có giáo trình/gamification, nhưng **ChatGPT đã trở thành sản phẩm thay thế thực tế** cho luyện hội thoại và giải thích ngữ pháp. Bằng chứng: người dùng tự nói "dùng ChatGPT miễn phí thay vì Max" ([Reddit 7/2025](https://www.reddit.com/r/duolingo/comments/1lva2m2/i_am_very_impressed_by_duolingo_maxs_roleplay_but/), [Reddit 11/2024](https://www.reddit.com/r/duolingo/comments/1gw01xe/max_is_not_worth_it)); và GPT-4o có dịch/giọng nói real-time khiến cổ phiếu Duolingo giảm ([Analytics India Mag](https://analyticsindiamag.com/ai-trends/10-must-watch-openai-gpt-4o-demos)). Google Gemini cũng cạnh tranh tương tự.

4. **Có bằng chứng hãng model nền đang mở rộng sang lĩnh vực tương tự không?** **Có xu hướng.** OpenAI đẩy mạnh giọng nói real-time (GPT-4o, "Advanced Voice"), các bản demo dịch ngôn ngữ trực tiếp được truyền thông đánh giá là "đe dọa Google Translate và Duolingo" ([Android Central](https://www.androidcentral.com/apps-software/openai-gpt-4o-launch-demo)). Dù chưa có sản phẩm EdTech hoàn chỉnh, ranh giới ngày càng mỏng.

5. **Các lớp có liên kết hỗ trợ lẫn nhau không?** Có, rất chặt: **dữ liệu riêng** nuôi **cá nhân hóa**, được giao qua **tích hợp gamification** (giữ chân người dùng), tạo ra thêm **dữ liệu** và củng cố **thương hiệu/phân phối** – một vòng lặp khép kín. Đây chính là "con hào" thực sự của Duolingo.

**Điểm mấu chốt:** Hãng model nền (OpenAI) có thể dễ dàng "ăn" phần **lớp bọc mỏng** (giải thích ngữ pháp, roleplay) – và thực tế đã làm điều đó thông qua ChatGPT. Nhưng để "ăn" được **vòng lặp dữ liệu – cá nhân hóa – gamification – thương hiệu** thì OpenAI phải tự xây một sản phẩm tiêu dùng hoàn chỉnh, điều nằm ngoài năng lực lõi của một phòng lab model.

### 3.4. Kết luận độ dày lớp bọc

Áp dụng khung 3 mức, tôi kết luận **theo từng cấp** để chính xác:

- **Lớp bọc của "Duolingo Max" (bản thân gói thuê bao AI): MỎNG.** Ba tính năng tạo nên Max (Explain My Answer, Roleplay, Video Call) chủ yếu là **giao diện + prompt + kịch bản quanh model nền**. Bằng chứng thực nghiệm: Explain My Answer bị miễn phí hóa (1/2026), Video Call bị hạ xuống gói Super (2026), và Max bị ngừng bán (11/2026) – tất cả vì model mạnh lên và rẻ đi khiến các tính năng này không còn đủ sức tự "đứng" ở một mức giá cao riêng biệt.
- **Lớp bọc của "Duolingo" (nền tảng bên dưới): DÀY.** Dữ liệu Birdbrain, vòng lặp gamification, thương hiệu, và 64.9M DAU tạo ra con hào mà model nền không thể thay thế trong ngắn hạn.

**Kết luận chính thức theo mẫu bắt buộc:**

> "Lớp bọc của **Duolingo Max** là **mỏng**, vì các tính năng đóng gói trong Max chủ yếu là giao diện và prompt quanh GPT-4/model mã nguồn mở, thuộc giá trị loại một – chúng đã bị hàng hóa hóa khi model mạnh lên và rẻ đi, dẫn đến việc Explain My Answer bị miễn phí hóa, Video Call bị đưa xuống gói Super, và chính Max bị ngừng bán vào tháng 11/2026. **Kết luận này sai nếu** Duolingo chứng minh được các tính năng AI vẫn giữ được quyền định giá riêng (người dùng tiếp tục trả phí cao cho AI dù ChatGPT miễn phí), hoặc nếu có một lớp dữ liệu/đánh giá riêng nào đó ngăn chặn được việc người dùng dùng ChatGPT thay thế – điều hiện chưa có bằng chứng."

---

## §4. DỰ ĐOÁN 6–12 THÁNG TIẾP THEO (12/2026 – 11/2027)

### Dự đoán 1: Video Call trở thành tính năng "đại trà" cho mọi người dùng, và Duolingo ngừng hẳn việc bán AI như một gói riêng biệt

1. **Sản phẩm có khả năng làm gì?** Đưa Video Call (và các biến thể như Falstaff) xuống **gói miễn phí hoặc Super phổ thông** với giới hạn dùng, thay vì giữ như đặc quyền thuê bao cao cấp; AI trở thành công cụ **giữ chân và tăng tương tác** hơn là nguồn thu trực tiếp.
2. **Dựa trên lớp bền nào?** Lớp 4 (tích hợp hằng ngày) và lớp 7 (phân phối & lòng tin): AI được dùng để làm sâu vòng lặp streak/XP và thu hút thêm người dùng, đúng với chiến lược "ưu tiên tăng trưởng người dùng".
3. **Dựa trên nước đi nào?** Nước đi 11/2026 (sunset Max, đưa Video Call vào Super) và nước đi 1/2026 (Explain My Answer miễn phí) – một chuỗi "giải phóng AI khỏi paywall" rõ ràng.
4. **Dựa trên lực nào?** Lực **Anxiety (thay thế bằng ChatGPT)** đã buộc Duolingo phải hạ giá trị AI xuống để giữ người dùng, và lực **Pull** giờ được dùng để giữ chân toàn bộ nền tảng thay vì chỉ bán cho nhóm trả phí cao.
5. **Vì sao có khả năng xảy ra?** Chi phí một cuộc gọi AI đã giảm từ $0.30 xuống **dưới $0.01** nhờ model mã nguồn mở ([transcript Q3/2026](https://stockanalysis.com/stocks/duol/transcripts/725415-q3-2026/)), nên kinh tế đơn vị cho phép phổ cập; CEO nói Video Call ở Super sẽ tiếp cận **gấp ~10 lần** số người dùng so với Max ([financialsumo](https://financialsumo.com/art/duolingo-s-ai-cost-cuts-meet-a-retention-test-116161)).
6. **Điều gì có thể khiến dự đoán sai?** Nếu chi phí AI tăng trở lại (model đắt hơn, quy định mới), hoặc nếu Duolingo tìm được tính năng AI **mới thực sự khác biệt** (ví dụ đánh giá phát âm chuyên sâu, gia sư thích ứng theo cảm xúc) đủ sức tạo ra một gói cao cấp mới.

### Dự đoán 2: Duolingo đẩy mạnh "AI-first" trong sản xuất nội dung và hạ tầng đa model, tăng tốc độ ra bài học mới

1. **Sản phẩm có khả năng làm gì?** Dùng AI tạo sinh để sản xuất **hàng chục nghìn đơn vị bài học mỗi quý** (đã tăng từ ~1.800/quý năm 2024 lên **20.500/quý Q1/2026**, theo [Imagine.ai](https://imagine.ai/research/duolingo)) và tiếp tục **đa dạng hóa model** (open-weight + frontier) để cắt chi phí, mở rộng sang nhiều ngôn ngữ "dài đuôi".
2. **Dựa trên lớp bền nào?** Lớp 5 (dữ liệu riêng) và lớp 8 (giảm phụ thuộc model): dữ liệu học tập nuôi AI tạo nội dung đúng trình độ; hạ tầng đa model giảm rủi ro bị một nhà cung cấp chi phối.
3. **Dựa trên nước đi nào?** Hợp tác với OpenAI từ 9/2022 và tuyên bố "AI-first" (4/2025) cho thấy AI đã chuyển từ "tính năng" thành "xương sống sản xuất nội dung".
4. **Dựa trên lực nào?** Lực **Habit** và **Pull**: càng nhiều nội dung đúng trình độ, càng giữ chân người dùng lâu hơn và tăng sức hấp dẫn cho nhóm ngôn ngữ ít được phục vụ.
5. **Vì sao có khả năng xảy ra?** Duolingo công khai coi AI là công cụ tăng tốc sản xuất nội dung, và "đối với đa số người dùng, model mã nguồn mở gần bằng model frontier" ([transcript Q3/2026](https://stockanalysis.com/stocks/duol/transcripts/725415-q3-2026/)) – nghĩa là chi phí biên cho nội dung AI tiếp tục giảm.
6. **Điều gì có thể khiến dự đoán sai?** Nếu chất lượng nội dung do AI tạo bị cộng đồng đánh giá kém (lỗi ngữ pháp, thiếu bản sắc), buộc Duolingo quay lại kiểm duyệt thủ công và giảm tốc độ.

---

## §5. AI LOG – NHẬT KÝ SỬ DỤNG AI

| Công việc                                                        | AI hay người thực hiện                               | Cách kiểm chứng                                                                                                                                              |
| ---------------------------------------------------------------- | ---------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Tìm kiếm thông tin (timeline, tính năng, giá, số liệu tài chính) | **AI** (web search)                                  | Đối chiếu với **nguồn gốc**: blog/website chính thức của Duolingo, thông cáo báo chí investor relations, hồ sơ SEC (10-Q, 8-K), transcript cuộc gọi thu nhập |
| Tổng hợp và sắp xếp sự kiện thành timeline                       | **AI hỗ trợ, người thực hiện rà soát**               | Kiểm tra từng mốc có ngày tháng và link truy cập được; loại bỏ các sự kiện không có nguồn gốc                                                                |
| Phân tích JTBD, Four Forces                                      | **AI đề xuất giả thuyết, người thực hiện đối chiếu** | Đối chiếu với đánh giá người dùng thực tế trên Reddit (phân biệt rõ "trích dẫn" vs "giả thuyết")                                                             |
| Phân tích 8 lớp sản phẩm & phân loại giá trị loại 1/loại 2       | **AI hỗ trợ, người thực hiện quyết định phân loại**  | Mỗi lớp đều phải có "bằng chứng" cụ thể kèm nguồn; lớp nào không đủ chứng cứ thì ghi "chưa đủ bằng chứng"                                                    |
| Kết luận độ dày lớp bọc & dự đoán                                | **Người thực hiện tự đánh giá và kết luận**          | Dựa trên bằng chứng thực nghiệm (Max bị sunset) chứ không theo cảm tính                                                                                      |
| Kiểm tra tính cập nhật của thông tin                             | **AI hỗ trợ, người thực hiện xác nhận**              | Xác nhận tại thời điểm 30/11/2026: sự kiện sunset Max (3/11/2026) là mới nhất, được nhiều nguồn độc lập xác nhận                                             |

**Cam kết trung thực:** Tôi **chưa trực tiếp sử dụng** Duolingo Max và **chưa tự khảo sát** người dùng. Mọi đánh giá về trải nghiệm người dùng trong bài đều được **trích dẫn từ các nguồn công khai** (Reddit, blog) và được ghi rõ là "trích dẫn", phân biệt với "giả thuyết phân tích" của tôi.

---

## Tài liệu tham khảo

1. Duolingo Blog – "Introducing Duolingo Max, a learning experience powered by GPT-4" (14/03/2023): https://blog.duolingo.com/duolingo-max/
2. Duolingo Investor Relations – Thông cáo báo chí "Duolingo Max Shows the Future of AI Education" (14/03/2023): http://investors.duolingo.com/news-releases/news-release-details/duolingo-max-shows-future-ai-education
3. TechCrunch – "Duolingo launches new subscription tier with access to AI tutor powered by GPT-4" (14/03/2023): https://techcrunch.com/2023/03/14/duolingo-launches-new-subscription-tier-with-access-to-ai-tutor-powered-by-gpt-4
4. OpenAI – Customer story "Filling crucial language learning gaps": https://openai.com/customer-stories/duolingo
5. IEEE Spectrum – "How Duolingo's AI Learns What You Need to Learn" (05/02/2023): https://spectrum.ieee.org/duolingo
6. InnoLead – "Duolingo: Partnering with OpenAI" (07/07/2023): https://old.innovationleader.com/technology/duolingo-partnering-with-openai
7. Duolingo Blog – "Duolingo's Video Call Offers Realistic Conversation Practice" (24/09/2024): https://blog.duolingo.com/video-call/
8. Duolingo Blog – "How Duolingo uses AI to Create the Perfect Speaking Practice" (22/04/2025): https://blog.duolingo.com/ai-and-video-call/
9. Duolingo Blog – "Explain My Answer is now free for all learners" (01/01/2026): https://blog.duolingo.com/explain-my-answer-now-free/
10. Duolingo Blog – "Our new Video Call with Falstaff" (14/01/2026): https://blog.duolingo.com/beginner-video-call-with-falstaff/
11. Duolingo Blog – "Research report: Our Video Call feature boosts learners' speaking skills" (30/03/2026): https://blog.duolingo.com/video-call-research-report
12. Duolingo Investor Relations – Shareholder Letter Q3 2026 (03/11/2026): https://investors.duolingo.com/static-files/e1ee336e-b024-486f-875c-afd722653067
13. SEC EDGAR – Duolingo Q3 2026 (03/11/2026): https://www.sec.gov/Archives/edgar/data/1562088/000162828026069474/q3fy26duolingo9-30x26share.htm
14. Duolingo Q3 2026 Earnings Call Transcript (03/11/2026): https://stockanalysis.com/stocks/duol/transcripts/725415-q3-2026/
15. Observer – "Duolingo's Luis von Ahn Phases Out Max, Expands A.I. Calls" (10/11/2026): https://observer.com/2026/11/luis-von-ahn-duolingo-max-super-ai-subscriptions/
16. Analytics India Magazine – "10 Must Watch OpenAI GPT-4o Demos" (14/05/2024): https://analyticsindiamag.com/ai-trends/10-must-watch-openai-gpt-4o-demos
17. Android Central – "OpenAI now has an AI model with vision" (14/05/2024): https://www.androidcentral.com/apps-software/openai-gpt-4o-launch-demo
18. The Economic Times – "GPT-4o set to disrupt conversational AI, edtech and call centre business" (15/05/2024): https://economictimes.indiatimes.com/tech/technology/gpt-4o-set-to-disrupt-conversational-ai-edtech-and-call-centre-business/printarticle/110149283.cms
19. FourWeekMBA – "Duolingo Cut AI Video Call Cost From $0.30 to Under 1 Cent" (09/11/2026): https://fourweekmba.com/ai-duolingo-cut-ai-video-call-cost-from-0-30-to-under-1-cent
20. Imagine.ai – "Duolingo: Enterprise AI Deployment Profile" (01/11/2026): https://imagine.ai/research/duolingo
21. Duolingo Help Center – "What is Duolingo Max?": https://www.duolingo.com/help/what-is-duolingo-max
22. Đánh giá người dùng Reddit (r/duolingo):
    - "Duolingo Max Impartial Review" (05/2024): https://www.reddit.com/r/duolingo/comments/1clks2q/duolingo_max_impartial_review_as_of_may_2024
    - "I am very impressed by Duolingo max's roleplay. But it does not justify the price" (07/2025): https://www.reddit.com/r/duolingo/comments/1lva2m2/i_am_very_impressed_by_duolingo_maxs_roleplay_but/
    - "Does someone finds MAX plan helpful?" (08/2025): https://www.reddit.com/r/duolingo/comments/1myo5ca/does_someone_finds_max_plan_helpful
    - "Max is not worth it" (11/2024): https://www.reddit.com/r/duolingo/comments/1gw01xe/max_is_not_worth_it

---

## Tự đánh giá bài làm (thang điểm 100)

| Phần             | Điểm tối đa | Điểm tự chấm | Ghi chú                                                                                                                                                                                  |
| ---------------- | ----------: | -----------: | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Timeline         |          10 |            9 | Đủ 7 mốc lớn, có ngày tháng và nguồn gốc; còn thiếu một vài mốc trung gian (định giá lại năm 2024, mở rộng 188 quốc gia) chưa đưa vào bảng                                               |
| JTBD và bốn lực  |          30 |           26 | JTBD đúng cấu trúc, Four Forces đầy đủ và có kiểm chứng Reddit; phần "lực mạnh nhất" nên làm rõ hơn định lượng (chưa có số liệu survey chính thức)                                       |
| Wrapper hay Moat |          40 |           36 | Lập luận trọng tâm chặt chẽ, có bằng chứng thực nghiệm (Max sunset); còn hạn chế ở việc phân biệt rạch ròi "lớp thuộc Max" vs "lớp thuộc Duolingo" ở lớp 5 và 6 chưa tách bạch tuyệt đối |
| Dự đoán          |          10 |            8 | Hai dự đoán cụ thể, có cơ sở; còn thiếu khung thời gian định lượng chính xác hơn                                                                                                         |
| AI Log           |          10 |            8 | Phân biệt rõ AI vs người; chưa liệt kê chi tiết từng bước kiểm chứng từng nguồn                                                                                                          |
| **Tổng**         |     **100** |       **87** |                                                                                                                                                                                          |

**Các phần còn yếu/cần bổ sung bằng chứng:**

1. **Chưa có khảo sát người dùng trực tiếp** – mọi đánh giá trải nghiệm dựa trên nguồn công khai (Reddit), nên phần Four Forces và "điểm bất tiện giải pháp cũ" là suy luận từ dữ liệu thứ cấp, không phải dữ liệu sơ cấp.
2. **Số liệu "Max chiếm bao nhiêu % doanh thu"** chỉ là "một con số phần trăm nhỏ" (single-digit) theo CFO, chưa có con số chính xác công bố.
3. **Tuyên bố "AI-first tháng 4/2025"** chỉ có nguồn thứ cấp (Imagine.ai), chưa đối chiếu được với phát ngôn gốc chính thức của Duolingo.
4. **Phân loại lớp 6 (đánh giá chất lượng)** là "giá trị loại hai một phần" – lập luận còn chưa thật sắc vì chưa phân tích được nghiên cứu efficacy khó sao chép đến mức nào.
