# Chatbot 3 Nơi Gặp Vấn Đề → Quầy Chợ – Hook Không Có Sản Phẩm

> Tên cũ: Hook Nếu không có sản phẩm sẽ như thế nào. Tên mới theo công thức địa điểm chính + hook; vẫn nhận tên cũ khi người dùng gọi.

Khi tạo trọn bộ, xuất trước một khung Prompt sheet sản phẩm nhiều góc 16:9 theo mục 2.1 của SKILL.md, rồi ảnh Mai và ba video. Sheet là khung bổ sung riêng, không đổi số Box 1–4 của ảnh Mai và video. Khi chỉ yêu cầu sheet hoặc một số cảnh, chỉ xuất phần được yêu cầu.

Áp dụng sau khi người dùng chọn 3. Dùng quy tắc ảnh nhận diện Mai, cách gọi nhân vật, đối chiếu sản phẩm, luật size tại mục 3.7 và định dạng ở SKILL.md. Chế độ gắn ảnh theo mục 1.3 của SKILL.md, người dùng chọn từng lần chạy; chỉ dùng Start Frame khi người dùng yêu cầu ảnh riêng từng cảnh, theo mục 1.3 và 5 của SKILL.md. Các mốc dưới đây mô tả cảnh video chuyển động, không phải chèn ảnh tĩnh. Áp dụng mục 3.3: ba cảnh nối tiếp, mỗi cảnh có ý và hành động mới; chỉ giới thiệu sản phẩm ở Cảnh 1.

**Kiểm duyệt hai lớp:** Sản phẩm phải qua kiểm duyệt đầu vào tại mục 0.1 của `SKILL.md` trước khi dùng chatbot này. Sau khi chọn chatbot, đọc và áp dụng [Kiểm duyệt chính sách TikTok](kiem-duyet-chinh-sach-tiktok.md) cùng tài liệu này; ngoại lệ riêng của chatbot không được phá sáu nhóm chung, câu khóa hoặc hook chứa khẳng định chưa có căn cứ phải sửa hoặc bỏ phần khẳng định đó và báo rõ cho người dùng.

Mỗi prompt xuất ra phải độc lập theo mục 1.4 của SKILL.md: viết đủ người, trang phục, bối cảnh, sản phẩm, giọng nói và chỉ viện dẫn ảnh đính kèm trong chính lần tạo. Các nhãn Box/Cảnh và dẫn mục dưới đây chỉ hướng dẫn trợ lý soạn nội dung; không chép chúng thành tham chiếu chéo trong prompt.

## Hai option của Chatbot 3 (Dao chốt tên 14/12/2026)

Tên option đặt theo cơ chế dựng, **không gắn background cố định**; background linh hoạt theo từng sản phẩm. Cả hai option đều dựng **cắt cảnh cứng nhiều nhịp (HARD CUT), không phải một shot**, chuẩn 30 giây gồm 3 cảnh × 10 giây, voice đúng 44 từ mỗi cảnh, xưng em gọi các bác, không nói giá cụ thể.

- **Option 1: Vấn Đề Trước – Sản Phẩm Sau** — cơ chế hiện tại của tài liệu này (Box 1–4 bên dưới). Cảnh 1: 0–5 giây vấn đề khi chưa có sản phẩm, HARD CUT giây 5 sang cảnh bán hàng giới thiệu sản phẩm như giải pháp, 8–10 cận sản phẩm. Cảnh 2: lợi ích mới + giá tốt, bấm giỏ hàng chọn phân loại theo mục 3.2 của SKILL.md. Cảnh 3: bổ sung thông tin mới tại bối cảnh bán hàng, không bắt buộc demo hay kết quả sử dụng.
- **Option 2: Demo Trước – Kết Quả Sau** — model cầm sản phẩm ngay từ khung đầu tại nơi dùng hợp với sản phẩm, demo dùng thật rồi khoe kết quả thật. Background là nơi dùng của từng sản phẩm (bếp, phòng tắm, sân nhà, bàn làm việc...), trang phục hợp nơi dùng; không khóa một background cho mọi sản phẩm. Timeline đầy đủ ở mục Option 2 cuối tài liệu này. Sản phẩm không demo và khoe kết quả được tại nơi dùng thì không dùng option 2; báo người dùng chọn option 1 hoặc chatbot khác.

**Câu hỏi bắt buộc:** người dùng chọn Chatbot 3 mà chưa nói rõ option thì hỏi đúng một câu: **"Vấn Đề Trước – Sản Phẩm Sau hay Demo Trước – Kết Quả Sau"**, chờ trả lời mới xuất prompt. Người dùng đã gọi rõ option thì áp dụng trực tiếp, không hỏi lại. Nhận gọi tắt và viết không dấu: "vấn đề trước", "sản phẩm sau", "van de truoc", "san pham sau" → Option 1; "demo trước", "kết quả sau", "demo truoc", "ket qua sau" → Option 2.

## Box 1 · Ảnh tham chiếu bán hàng

Box 1–4 dưới đây là timeline của **Option 1: Vấn Đề Trước – Sản Phẩm Sau**. Với **Option 2: Demo Trước – Kết Quả Sau**, Box 1 là ảnh Mai tại nơi dùng hợp với sản phẩm, cầm sản phẩm ngay từ khung đầu, trang phục hợp nơi dùng; ba cảnh video theo mục Option 2 cuối tài liệu này.

Ưu tiên bối cảnh nông thôn Việt Nam phù hợp ngành hàng, như quầy chợ, cửa hàng nhỏ hoặc kho bình dân. Chọn góc trung cảnh hoặc trung cảnh rộng dễ tái hiện. Giữ khoảng từ camera đến cô gái thông thoáng. Khách nếu có ở phía sau và hai bên. Với sản phẩm nhỏ, có thể cầm ngang ngực. Sản phẩm vừa đặt trên quầy. Với sản phẩm lớn hoặc cồng kềnh, đặt cố định đúng kích thước ở nền nhà, vị trí trưng bày hoặc lắp đặt, và để cô đứng bên cạnh.

## Box 2 · Cảnh 1 — Vấn đề khi chưa có sản phẩm

Chọn một bất tiện thường ngày mà công dụng đã xác nhận của sản phẩm giải quyết được. Ví dụ, tìm đồ trong đống đồ bừa bộn để mở cho tủ nhiều ngăn, hoặc lau xong vẫn còn dấu chân bùn để mở cho cây lau nhà. Cho thấy hành động ngay từ khung đầu và để tình huống diễn ra ở một bối cảnh đời thường phù hợp. Chọn vấn đề có hậu quả vừa phải, thể hiện được bằng hình ảnh.

- **0–2:** Quay hành động cho thấy vấn đề, voice bắt đầu từ giây 0.
- **HARD CUT giây 2 · 2–5:** Từ một khung mới, cho thấy hậu quả hoặc phản ứng rõ hơn.
- **HARD CUT giây 5 · 5–8:** Cắt về cảnh quay bán hàng đang chuyển động theo chế độ tại mục 1.3 của SKILL.md. Giữ khuôn mặt, tóc, trang phục, sản phẩm, vị trí, quầy, hậu cảnh và ánh sáng đặc trưng. Cô giới thiệu sản phẩm như giải pháp.
- **HARD CUT giây 8 · 8–10:** Cận chính sản phẩm trong ảnh sản phẩm đính kèm trực tiếp, đúng kích thước và thiết kế.

**VOICE:** Đúng 44 từ. Nửa đầu nêu vấn đề và nửa sau giải thích công dụng thật của sản phẩm. Đặt điểm chuyển ý về giải pháp quanh giây 5. Không đọc giá trong cảnh 1.

## Box 3 · Cảnh 2 — Lợi ích và bấm giỏ hàng

- **0–3:** Mở cảnh quay bán hàng theo chế độ tại mục 1.3 của SKILL.md. Cô gái nối thẳng bằng một lợi ích mới gắn với bất tiện ở Cảnh 1; không kể lại vấn đề hoặc mở lại phần giới thiệu.
- **HARD CUT giây 3 · 3–6:** Cận người bán, biểu cảm và cử chỉ khớp lời thoại.
- **HARD CUT giây 6 · 6–8:** Cận đúng sản phẩm.
- **HARD CUT giây 8 · 8–10:** Trở về trung cảnh người bán.

**VOICE:** Đúng 44 từ. Mở ngắn gọn bằng một lợi ích có căn cứ chưa nói ở Cảnh 1, bổ sung cách sản phẩm xử lý bất tiện đó; không kể lại vấn đề, nhắc lại tên hoặc giới thiệu lại sản phẩm. Sau đó nói hôm nay trên kênh em đang có giá rất tốt cho các bác; mời bấm vào giỏ hàng và chọn phân loại phù hợp để nhận giá ưu đãi nhất, theo mục 3.2 của SKILL.md. Chỉ nêu màu sắc, kích thước hoặc thuộc tính lựa chọn đã xác nhận; khi chỉ có một phân loại, nhắc chọn đúng mẫu hoặc bộ đang xem. Linh hoạt câu chữ theo sản phẩm, chỉ nhắc giỏ hàng một lần. Để lời thoại chạy xuyên qua các cú cắt ở giây 6 và 8 khi cần, tránh dồn câu kết vào 2 giây cuối.

Không đọc hoặc phủ nhận bất kỳ mức giá nào, kể cả giá bán đã xác nhận, giá gạch, giá giả định và phần trăm giảm. Dùng ý giá tốt và nhận giá ưu đãi nhất theo mục 3.2 của SKILL.md; không tự thêm lời hứa trợ giá, mã giảm hoặc miễn phí giao hàng.

## Box 4 · Cảnh 3 — Bổ sung thông tin sản phẩm chưa nói

- **0–2:** Mở cảnh quay bán hàng với cô gái, sản phẩm và bối cảnh theo chế độ tại mục 1.3 của SKILL.md, nói thẳng vào thông tin mới.
- **HARD CUT giây 2 · 2–5:** Cận chi tiết minh họa thông tin mới đang nói, có chuyển động máy hoặc sản phẩm.
- **HARD CUT giây 5 · 5–8:** Đổi góc để làm rõ thông tin tiếp theo chưa nói; có thể chỉ vào, xoay sản phẩm hoặc thao tác nếu phù hợp.
- **HARD CUT giây 8 · 8–10:** Hình ảnh khớp ý mới ở câu cuối; không bắt buộc kết quả sử dụng. Nếu có bước đặt, giữ hình dáng và điểm tựa theo quy tắc chung.

**VOICE:** Đúng 44 từ. Đi thẳng vào thông tin sản phẩm chưa nói ở Cảnh 1 và 2: có thể là chất liệu, cấu tạo, kích thước, dung tích, thiết kế, công dụng, đối tượng phù hợp, cách dùng hoặc bảo quản đã xác nhận. Không bắt buộc thao tác hoặc kết quả sử dụng. Không dùng từ “giới thiệu”, không mở bài lại và không lặp ý dù đổi câu chữ. Chọn hình ảnh chuyển động minh họa đúng thông tin mới đang nói.

Trong cả ba cảnh, mỗi HARD CUT đổi sang khung hình có bố cục và hành động riêng. Mô tả từng khung thay cho một cú lia hoặc zoom liên tục. Đặt một đoạn VOICE liên tục từ giây 0, ở cuối prompt. Đếm theo khoảng trắng, bỏ nhãn khỏi số đếm. Mô tả giọng đọc theo mục 3.5 của SKILL.md trong từng prompt video. Nếu phải ghép riêng hook với đoạn bán hàng, giữ HARD CUT ở giây 5 và dùng một đoạn VOICE liên tục cho toàn cảnh.

## Option 2: Demo Trước – Kết Quả Sau · Timeline ba cảnh

Xây từ cơ chế video nước rửa chén tại bếp (bồn chén bẩn, model cầm chai ngay từ đầu, cận nhãn, bơm rửa đĩa thật, khoe giá chén sạch) nhưng khái quát cho mọi sản phẩm demo và khoe kết quả được tại nơi dùng. Background là nơi dùng hợp từng sản phẩm, đổi theo sản phẩm; trang phục hợp nơi dùng. Dựng cắt cảnh cứng nhiều nhịp, không phải một shot: mỗi HARD CUT đổi khung hình, bố cục và hành động. Chuẩn 30 giây gồm 3 cảnh × 10 giây. Voice đúng 44 từ mỗi cảnh, xưng em gọi các bác, không giá cụ thể, không dùng từ "giới thiệu", ba cảnh nối tiếp không lặp nội dung theo mục 3.3 của SKILL.md.

### Cảnh 1 — Vấn đề tại nơi dùng, sản phẩm trên tay ngay từ đầu

- **0–3:** Trung cảnh tại nơi dùng, vấn đề nhìn thấy rõ ngay khung đầu (ví dụ bồn chén bẩn dầu mỡ, sàn bẩn, đồ bừa bộn); Mai cầm sản phẩm trên tay, biểu cảm và cử chỉ hướng vào vấn đề.
- **HARD CUT giây 3 · 3–6:** Đổi góc, Mai đưa sản phẩm về phía camera, chỉ vào chi tiết chính giải quyết vấn đề.
- **HARD CUT giây 6 · 6–10:** Cận sản phẩm và nhãn thật đúng thiết kế, tay giữ ổn định, chuyển động máy nhẹ; không tự vẽ thêm chữ hay thông số ngoài nhãn thật.

**VOICE:** Đúng 44 từ. Nửa đầu nêu vấn đề tại nơi dùng, nửa sau nêu tên sản phẩm một lần và đặc điểm chính có căn cứ giải quyết vấn đề đó. Không đọc giá trong cảnh 1.

### Cảnh 2 — Demo dùng thật tại nơi dùng

- **0–3:** Cận thao tác chuẩn bị dùng thật (mở nắp, bơm, gắn, bật...) tại nơi dùng.
- **HARD CUT giây 3 · 3–6:** Cận thao tác sử dụng thật lên đúng vật hoặc bề mặt đang gặp vấn đề ở Cảnh 1.
- **HARD CUT giây 6 · 6–8:** Đổi góc cận thao tác tiếp nối, cho thấy sản phẩm đang xử lý vấn đề.
- **HARD CUT giây 8 · 8–10:** Trung cảnh Mai tại nơi dùng, cầm sản phẩm, cử chỉ mời bấm giỏ hàng khớp lời thoại.

**VOICE:** Đúng 44 từ. Mở bằng một lợi ích mới chưa nói ở Cảnh 1 gắn với thao tác demo đang thấy; sau đó nói hôm nay trên kênh em đang có giá rất tốt cho các bác, mời bấm vào giỏ hàng và chọn phân loại phù hợp để nhận giá ưu đãi nhất, theo mục 3.2 của SKILL.md. Chỉ nêu màu sắc, kích thước hoặc thuộc tính lựa chọn đã xác nhận; chỉ nhắc giỏ hàng một lần; không đọc hoặc phủ nhận bất kỳ mức giá nào.

### Cảnh 3 — Khoe kết quả thật và chốt tại nơi dùng

- **0–3:** Khoe kết quả thật sau demo (ví dụ giá úp chén đĩa sạch bóng, bề mặt sạch, đồ gọn gàng), chuyển động máy quét qua kết quả.
- **HARD CUT giây 3 · 3–6:** Cận chi tiết kết quả hoặc chi tiết sản phẩm minh họa thông tin mới chưa nói ở Cảnh 1 và 2.
- **HARD CUT giây 6 · 6–10:** Trung cảnh Mai cầm sản phẩm chốt tại nơi dùng, biểu cảm hài lòng, chỉ xuống dưới khung; giữ nguyên trang phục và nơi dùng của hai cảnh trước.

**VOICE:** Đúng 44 từ. Đi thẳng vào kết quả thật đang thấy kèm một thông tin mới chưa nói (chất liệu, cấu tạo, dung tích, cách dùng, bảo quản hoặc đối tượng phù hợp đã xác nhận); không kể lại vấn đề, không giới thiệu lại sản phẩm, không lặp ý dù đổi câu chữ.

**Điều kiện dùng option 2:** sản phẩm phải demo được bằng thao tác thật và khoe được kết quả nhìn thấy tại nơi dùng trong 30 giây. Sản phẩm không demo hoặc không khoe kết quả được tại nơi dùng thì không dùng option 2; báo người dùng chọn Option 1: Vấn Đề Trước – Sản Phẩm Sau hoặc chatbot khác, không tự bịa demo hay kết quả.
