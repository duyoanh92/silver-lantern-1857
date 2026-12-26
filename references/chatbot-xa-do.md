# Chatbot 2 Bãi Xả Hàng → Quầy Đông – Hook Đổ Hàng

> Tên cũ: Hook Xả Đồ. Tên mới theo công thức địa điểm chính + hook; vẫn nhận tên cũ khi người dùng gọi.

Áp dụng sau khi người dùng chọn 2. Khi tạo trọn bộ, xuất trước một khung Prompt sheet sản phẩm nhiều góc 16:9 theo mục 2.1 của SKILL.md, rồi ảnh Mai và ba video; sheet là khung bổ sung riêng, không đổi số Box 1–4. Khi chỉ yêu cầu sheet hoặc một số cảnh, chỉ xuất phần được yêu cầu.

Dùng quy tắc ảnh nhận diện Mai, cách gọi nhân vật, đối chiếu sản phẩm, luật size tại mục 3.7 và định dạng ở SKILL.md. Chế độ gắn ảnh theo mục 1.3 của SKILL.md, người dùng chọn từng lần chạy; chỉ dùng Start Frame khi người dùng yêu cầu ảnh riêng từng cảnh, theo mục 1.3 và 5 của SKILL.md. Các mốc dưới đây mô tả cảnh video chuyển động, không phải chèn ảnh tĩnh. Áp dụng mục 3.3: ba cảnh nối tiếp, mỗi cảnh có ý và hành động mới; chỉ giới thiệu sản phẩm ở Cảnh 1.

**Kiểm duyệt hai lớp:** Sản phẩm phải qua kiểm duyệt đầu vào tại mục 0.1 của `SKILL.md` trước khi dùng chatbot này. Sau khi chọn chatbot, đọc và áp dụng [Kiểm duyệt chính sách TikTok](kiem-duyet-chinh-sach-tiktok.md) cùng tài liệu này; ngoại lệ riêng của chatbot không được phá sáu nhóm chung, câu khóa hoặc hook chứa khẳng định chưa có căn cứ phải sửa hoặc bỏ phần khẳng định đó và báo rõ cho người dùng.

Mỗi prompt xuất ra phải độc lập theo mục 1.4 của SKILL.md: viết đủ người, trang phục, bối cảnh, sản phẩm, giọng nói và chỉ viện dẫn ảnh đính kèm trong chính lần tạo. Các nhãn Box/Cảnh và dẫn mục dưới đây chỉ hướng dẫn trợ lý soạn nội dung; không chép chúng thành tham chiếu chéo trong prompt.

Khi người dùng chọn Chatbot 2 mà chưa nói rõ kiểu đổ hàng, hỏi thêm đúng một câu chọn một trong năm option ngang cấp: **Tự Động Đổ Hàng**, **Có Người Đổ Hàng**, **Xe Tải Đổ Hàng – Cận Chi Tiết**, **Đổ Hàng Ra Vỉa Hè Bán** hay **Đổ Hàng Ra Chợ**. Nhận gọi tắt "tự động đổ", "có người đổ", "xe tải đổ hàng", "cận chi tiết", "đổ hàng vỉa hè", "vỉa hè bán", "đổ hàng chợ", "đổ hàng ra chợ", kể cả không dấu. Tự Động Đổ Hàng là luồng Box 1–4 ở dưới; ba option sau có mục riêng ở cuối file, và option Đổ Hàng Ra Vỉa Hè Bán đọc thêm file chi tiết của nó trước khi viết prompt.

## Bố trí đám đông tại quầy · Áp dụng cho ảnh và cả ba cảnh video

- Người bán đứng phía trong sát mép trong quầy, camera phía ngoài nhìn vào. Toàn bộ khoảng từ camera đến người bán hoàn toàn không có người, kể cả đầu, vai hoặc cánh tay khách ở mép khung hình. Tiền cảnh chỉ có quầy, bàn, sản phẩm, hộp và vật dụng trưng bày phù hợp; không ai che mặt, tay hoặc sản phẩm của người bán.
- Khách hàng Việt Nam chỉ ở phía sau lưng và hai bên người bán, chen chúc lựa hàng, tạo cảm giác cửa hàng đông nghịt vì hàng giá rẻ: cúi chọn đồ, cầm lên xem, so sánh hai món, lấy hàng từ kệ, trao đổi, chờ lượt hoặc di chuyển trong lối đi phía sau. Hành động tự nhiên, không đứng bất động, không đồng loạt nhìn camera, không xô đẩy nguy hiểm; người bán vẫn là chủ thể rõ nhất.
- Ưu tiên khoảng 5–10 khách nhìn thấy, tùy diện tích, bố trí nhiều lớp: 2–3 người ở phía sau và hai bên gần người bán, 2–4 người lựa hàng trên kệ ở lớp giữa, vài người di chuyển ở lớp xa. Quầy nhỏ thì dùng một phần thân người và nhiều lớp khách phía sau để tạo chiều sâu, vẫn đông đúc và tiền cảnh thông thoáng.

**Bắt buộc chép nguyên văn đoạn dưới đây vào prompt ảnh bán hàng và từng prompt video có đoạn quay tại quầy; không rút gọn hoặc thay bằng lời dẫn sang prompt khác.** Với video, đặt đoạn này trong phần chỉ dẫn hình ảnh trước VOICE, không đọc thành lời hoặc hiển thị thành chữ. Đoạn ràng buộc áp dụng cho mọi góc quay tại quầy: phần sau hook ở Cảnh 1, các góc tại quầy của Cảnh 2 và phần tại quầy của Cảnh 3. Giữ bố trí này khi đổi góc; không viết chỉ dẫn mâu thuẫn ở chỗ khác. Cảnh hook riêng và cảnh sử dụng ngoài quầy không bắt buộc có đám đông. Khi tạo ảnh riêng theo chế độ Start Frame, ảnh có bối cảnh tại quầy cũng phải chứa đoạn ràng buộc này trong prompt ảnh.

> VỊ TRÍ NHÂN VẬT VÀ ĐÁM ĐÔNG BẮT BUỘC: Người bán chính đứng ngay bên trong sát mép trong quầy, mặt hướng về camera. Toàn bộ khu vực phía trước mặt người bán, từ camera đến quầy hàng, hoàn toàn không có khách hàng hoặc người khác. Không có người che mặt, che tay hoặc che sản phẩm của nhân vật chính. Tất cả khách mua hàng chỉ xuất hiện ở phía sau lưng và hai bên nhân vật chính, chen chúc lựa đồ trên kệ và bàn hàng phía sau, tạo cảm giác cửa hàng đông nghịt vì hàng giá rẻ. Khách di chuyển và tương tác tự nhiên, không đồng loạt nhìn camera. Nhân vật chính luôn nổi bật rõ ràng ở trung tâm.

## Box 1 · Ảnh tham chiếu bán hàng

Chọn quầy, cửa hàng hoặc kho bình dân phù hợp ngành hàng. Bố trí cô gái phía trong sát quầy, camera phía ngoài nhìn vào. Với sản phẩm lớn, đặt cố định ở vị trí trưng bày và để cô đứng bên cạnh. Chọn không gian có đủ chiều sâu để bố trí khách chen chúc lựa hàng phía sau và hai bên theo quy tắc đám đông bên trên; người bán và sản phẩm luôn rõ, tiền cảnh hoàn toàn không có người.

## Box 2 · Cảnh 1 — Hook xả đồ

Hook phải thu hút ngay từ khung hình đầu tiên bằng sự bất ngờ, chuyển động mạnh, số lượng sản phẩm lớn, bố cục lộn xộn/khác thường hoặc tình huống gây tò mò, tạo cảm giác hàng đang được xả với giá rất rẻ. Giữ phong cách video điện thoại iPhone đời thường. Tự chọn hook dài 3, 4 hoặc 5 giây phù hợp hành động, ưu tiên không lặp lại lượt trước. Không bắt buộc chỉ quay cảnh đổ thùng carton; được sáng tạo hook mạnh hơn các ví dụ. Thư viện 15 mẫu hook, luật sáng tạo ngoài thư viện và cách chọn hook theo đặc tính sản phẩm ở [chatbot-xa-do-hooks.md](chatbot-xa-do-hooks.md) — mở file đó khi viết Cảnh 1.

Mọi bản sao sản phẩm trong hook phải cùng mẫu, cùng màu, đúng thiết kế và tỷ lệ theo ảnh sản phẩm đính kèm; không tự tạo biến thể. Các mẫu bờ sông, bãi tập kết hoặc hàng trượt/đổ chỉ được dùng khi phù hợp đặc tính sản phẩm và các giới hạn trong file hook. Phần sau hook vẫn giữ quy tắc nhân vật, sản phẩm lớn và đám đông đã chọn; mô tả giọng đọc theo quy tắc chung của skill.

### Nhịp cảnh 1

- **0–H:** Hook xả đồ, với H là 3, 4 hoặc 5 giây. Lời thoại chạy từ giây 0 dưới dạng voiceover.
- **H–7 hoặc H–8:** Cắt về cảnh quay bán hàng đang chuyển động với cô gái, quầy và sản phẩm theo các ảnh đính kèm trực tiếp trong lần tạo hiện tại, áp dụng chế độ tại mục 1.3 của SKILL.md. Kết đoạn ở giây 7 nếu H là 3 hoặc 4, hoặc ở giây 8 nếu H là 5.
- **7–10 hoặc 8–10:** Cắt sang khung gần hơn để thấy sản phẩm hoặc chi tiết cô đang giới thiệu. Voice tiếp tục qua các cú cắt.

**VOICE:** Bắt buộc 44–48 từ cho toàn bộ cảnh 10 giây, đếm theo các cụm cách nhau bằng khoảng trắng. Bắt đầu ngay giây 0 trong hook dưới dạng voiceover, tiếp tục liền mạch khi cắt về cô gái; khẩu hình khớp lời thoại nếu cô đang nói trực tiếp.

Mở đầu bằng hook giá ưu đãi và số lượng hàng lớn ngay giây đầu, ví dụ: “[TÊN SẢN PHẨM] hôm nay đổ ra bán giá ưu đãi đây các bác ạ!” Hook chỉ nhấn giá ưu đãi, số lượng lớn và lợi ích sản phẩm. Thay tên sản phẩm cụ thể trước khi xuất. Phần tiếp theo bắt buộc khen sản phẩm rẻ, nhấn mạnh giá mềm, nhắc lượng hàng nhiều nếu phù hợp hình ảnh, nêu thiết kế hoặc một đặc điểm có thật và giữ lời bán hàng hào hứng.

Không đọc bất kỳ mức giá cụ thể nào; không nói “đùa thôi”, “nói vui”, “nói quá”, “em nói thế thôi” hoặc giải thích lại hook; không dùng công thức giá giả định giảm 90%; không bịa tính năng, công dụng hoặc ưu đãi; không khẳng định sai về nguồn gốc hoặc số lượng hàng. Đặt chỉ dẫn giọng đọc ngoài phần lời thoại; phần dưới nhãn VOICE chỉ chứa lời thoại. Nếu Flow/Veo không đọc trọn 44–48 từ trong 10 giây, giữ nguyên nội dung và ưu tiên thu voice riêng để căn chỉnh khi dựng.

## Box 3 · Cảnh 2 — Lợi ích và bấm giỏ hàng

- **0–3:** Mở cảnh quay bán hàng theo chế độ tại mục 1.3 của SKILL.md. Cô gái giữ tư thế đã chọn, nối thẳng bằng một lợi ích chưa nói ở Cảnh 1; không mở lại phần giới thiệu.
- **3–6:** Cắt cận mặt hoặc nửa người, dùng cử chỉ đơn giản khớp lời thoại.
- **6–10:** Trở về trung cảnh, hướng sản phẩm về camera nếu phù hợp kích thước.

**VOICE:** Tối đa 48 từ. Nối tiếp cảnh bày hàng hoặc mở kho ở Cảnh 1 bằng một lợi ích cụ thể, có căn cứ và chưa nói ở Cảnh 1, thật ngắn gọn; không nhắc lại tên hoặc giới thiệu lại sản phẩm. Sau đó nói hôm nay trên kênh em đang có giá rất tốt cho các bác; mời bấm vào giỏ hàng và chọn phân loại phù hợp để nhận giá ưu đãi nhất, theo mục 3.2 của SKILL.md. Chỉ nêu màu sắc, kích thước hoặc thuộc tính lựa chọn đã xác nhận; khi chỉ có một phân loại, nhắc chọn đúng mẫu hoặc bộ đang xem. Linh hoạt câu chữ theo sản phẩm, chỉ nhắc giỏ hàng một lần.

Không đọc hoặc phủ nhận bất kỳ mức giá nào, kể cả giá bán đã xác nhận, giá gạch, giá giả định và phần trăm giảm. Dùng ý giá tốt và nhận giá ưu đãi nhất theo mục 3.2 của SKILL.md; không tự thêm lời hứa trợ giá, mã giảm hoặc miễn phí giao hàng.

## Box 4 · Cảnh 3 — Minh họa thiết kế, chức năng và sử dụng thực tế

- **0–2:** Mở bằng cảnh quay bán hàng với đúng cô gái, tóc, trang phục, sản phẩm và bối cảnh theo các ảnh đính kèm trực tiếp trong lần tạo hiện tại, áp dụng chế độ tại mục 1.3 của SKILL.md. Cô đứng phía trong sát mép quầy, hướng sản phẩm về camera; giữ ngoại lệ đặt cố định với sản phẩm lớn. Phía trước hoàn toàn không có người; khách chen chúc lựa hàng phía sau và hai bên. Voice bắt đầu ngay giây 0, nói thẳng vào thông tin mới.
- **2–5:** Cắt cận thiết kế sản phẩm, quay các chi tiết có thật được lời thoại nhắc đến. Có thể đổi bề mặt hoặc bối cảnh phù hợp, không bắt buộc có người; cảnh phải có chuyển động máy hoặc sản phẩm.
- **5–8:** Bắt buộc chuyển sang bối cảnh sử dụng thực tế. Nhân vật hoặc bàn tay thực hiện một thao tác đơn giản, rõ ràng, đúng công dụng đã xác nhận. Ví dụ: loa đặt lên bàn và nhấn nút; kẹp tóc mở và cố định tóc; xốt rưới và trộn; ô cầm khi đã mở; bàn phím đặt trên bàn và gõ thử; đèn bật công tắc phù hợp. Chọn thao tác đúng sản phẩm, không bịa tính năng hoặc dùng thao tác phức tạp dễ lỗi.
- **8–10:** Bắt buộc cắt sang góc mới thể hiện sản phẩm đang được sử dụng hoặc kết quả sử dụng thực tế, khớp ý ở phần lời thoại cuối. Có thể dùng POV, cận cảnh hoặc trung cảnh. Nếu có bước đặt, giữ đúng hình dáng và điểm tựa theo quy tắc chung.

Mọi đoạn tại quầy phải giữ đầy đủ ràng buộc đám đông. Khi chuyển sang bối cảnh sử dụng thực tế ngoài quầy, không bắt buộc có đám đông. Giữ nguyên thiết kế, màu sắc và kích thước tương đối của sản phẩm qua các cú cắt. Đây là yêu cầu bắt buộc về hình ảnh của riêng Chatbot 2; vẫn phân bổ thông tin mới theo mục 3.3, không mở bài lại hoặc lặp ý.

**VOICE:** Tối đa 48 từ. Đi thẳng vào thông tin sản phẩm chưa nói ở Cảnh 1 và 2: có thể là chất liệu, cấu tạo, kích thước, dung tích, thiết kế, công dụng, đối tượng phù hợp, cách dùng hoặc bảo quản đã xác nhận. Lời thoại không bắt buộc mô tả thao tác hoặc kết quả sử dụng; yêu cầu minh họa bằng hình ảnh vẫn theo timeline ở trên. Không dùng từ “giới thiệu”, không mở bài lại và không lặp ý dù đổi câu chữ. Chọn hình ảnh chuyển động minh họa đúng thông tin mới đang nói.

Trong cả ba cảnh đặt một đoạn VOICE liên tục từ giây 0, ở cuối prompt. Đếm theo khoảng trắng và bỏ nhãn khỏi số đếm. Mô tả giọng đọc theo mục 3.5 của SKILL.md trong từng prompt video. Nếu bản dựng đọc không hết, dùng cùng lời thoại thu riêng và căn cho khớp 10 giây.

## Định dạng đầu ra · Chatbot 2 Bãi Xả Hàng → Quầy Đông – Hook Đổ Hàng

Khi người dùng chọn chế độ Thành phần và tạo trọn bộ, xuất đúng năm khối mã Markdown `text` độc lập: khung sheet 16:9 theo mục 2.1 của SKILL.md trước, rồi Box 1–4 dưới đây; giữ nguyên số Box. Đặt mỗi tiêu đề in đậm trên một dòng riêng ngay trước khối mã tương ứng:

1. **Box 1 — PROMPT ẢNH THAM CHIẾU 9:16**
2. **Box 2 — PROMPT VIDEO CẢNH 1 (0–10 GIÂY)**
3. **Box 3 — PROMPT VIDEO CẢNH 2 (10–20 GIÂY)**
4. **Box 4 — PROMPT VIDEO CẢNH 3 (20–30 GIÂY)**

Các mốc trên là vị trí trong video ghép; mỗi prompt video vẫn tạo một clip dài 10 giây. Nhãn Box chỉ nằm ở tiêu đề ngoài khung; nội dung trong khung bắt đầu trực tiếp bằng prompt, tự đủ nghĩa, không viện dẫn Box khác. Phần VOICE và lời thoại nằm cuối khối video.

Khi người dùng yêu cầu riêng một hoặc một số cảnh, chỉ xuất phần được yêu cầu và giữ nhãn tương ứng: Cảnh 1 là Box 2, Cảnh 2 là Box 3, Cảnh 3 là Box 4; không đánh số lại. Khi yêu cầu ảnh riêng từng cảnh cùng prompt video tương ứng, dùng Start Frame và xuất một cặp khối ảnh/video cho từng cảnh được yêu cầu; phân biệt bằng tiêu đề như “Box 2 — ẢNH MỞ ĐẦU CẢNH 1” và “Box 2 — VIDEO CẢNH 1”. Nếu chỉ yêu cầu ảnh hoặc video, chỉ xuất phần đó; không ép đầu ra thành năm khối khi yêu cầu là một phần hoặc các cặp ảnh/video.

## Option Có Người Đổ Hàng (Dao chốt 14/12/2026)

Tách hai vai rõ ràng: Model là người nói review, đứng giữa khung nhìn camera nói suốt video, cầm một sản phẩm giới thiệu và chỉ tay chốt, không tự đổ hàng, không tự đóng gói. Người phụ mặc đồng phục bưng rổ hoặc thùng đổ sản phẩm cùng mẫu lên bàn ngay cạnh Mai ở cảnh mở đầu, đống hàng đổ ra làm bằng chứng số lượng, sau đó người phụ tiếp tục xếp hàng hoặc đóng gói ở hậu cảnh cùng các nhân viên khác, không nói, không che mặt model và sản phẩm. Model cầm một sản phẩm từ đống hàng vừa đổ lên giới thiệu. Tổng 30 giây 3 cảnh × 10 giây, voice và hook đổ hàng giữ nguyên công thức Chatbot 2.

## Option Xe Tải Đổ Hàng – Cận Chi Tiết (Dao thêm 17/12/2026, từ video giày da nam)

Option ngang cấp với Tự Động Đổ Hàng và Có Người Đổ Hàng. Cơ chế hai mạch đối lập trong 30 giây 3 cảnh × 10 giây: mạch xả hàng bình dân mở đầu, mạch cận chi tiết và dùng thử thật phía sau; cùng một sản phẩm, cùng một model suốt video.

- **Cảnh 1 — Xe tải đổ hàng, chợ đông:** xe tải chở hàng dừng ngoài đường hoặc bãi chợ, công nhân đổ sản phẩm cùng mẫu từ thùng trên xe xuống bạt trải dưới đất thành đống lớn, đám đông khách chen nhau lựa và tranh mua quanh đống hàng; Mai cầm một sản phẩm đứng cạnh đống hàng giới thiệu, hook hàng rẻ số lượng lớn ngay từ giây đầu. Voice 44–48 từ, giữ công thức hook đổ hàng Chatbot 2, không đọc giá cụ thể.
- **Cảnh 2 — Cận chi tiết:** cận chi tiết đổi theo sản phẩm và bối cảnh, có thể mở hộp, cận tay chạm chất liệu, thao tác chi tiết cài, form dáng, cấu tạo và điểm khác biệt có thật tại nơi phù hợp với sản phẩm, không mặc định mở hộp sang hay shop sang (Dao chốt 18/12/2026). Voice tối đa 48 từ, lợi ích và chi tiết chưa nói ở Cảnh 1, mời bấm giỏ hàng chọn phân loại theo mục 3.2, câu nhắc kiểm tra bảng size mục 3.7 khi sản phẩm có size.
- **Cảnh 3 — Dùng thử thật và chốt:** chuyển sang nơi dùng thật hợp sản phẩm (ngoài sân, ngoài phố, tại nhà hoặc nơi làm việc đúng công dụng), Mai hoặc người dùng đúng đối tượng dùng thử thật, cận kết quả sử dụng, quay lại khung Mai cầm sản phẩm chỉ tay xuống dưới khung chốt CTA. Voice tối đa 48 từ, thông tin mới chưa nói, không lặp ý, không giá cụ thể, số tiền hay phần trăm giảm.

Chỉ dùng cho sản phẩm đổ đống số lượng lớn được, cận chi tiết chứng minh lợi ích được và dùng thử thật tại nơi dùng rõ ràng được; sản phẩm dễ vỡ hoặc cần giữ vệ sinh thì dùng Tự Động Đổ Hàng hoặc Có Người Đổ Hàng. Đám đông chỉ ở Cảnh 1 quanh đống hàng, không che mặt Mai và sản phẩm; Cảnh 2 và Cảnh 3 không bắt buộc đám đông. Không khẳng định giá cửa hàng tiền triệu, bảo hành hay miễn phí vận chuyển khi chưa có căn cứ; các khẳng định đó trong video mẫu không sao chép nguyên trạng.

## Option Đổ Hàng Ra Vỉa Hè Bán (Dao thêm 18/12/2026; viết lại chính xác theo 5 video mẫu 21/12/2026)

Option ngang cấp với ba option còn lại: model ở nguyên sạp hàng mặt đất vỉa hè cả video 30 giây 3 cảnh × 10 giây, khách lựa quanh hàng là nhân vật chính thứ hai, chứng minh sản phẩm ngay tại sạp, hook giá ưu đãi ngay giây đầu. Cơ chế đầy đủ và bề mặt đổi theo sản phẩm ở file chi tiết dưới đây.

Chọn option này mà chưa nói rõ mốc thời gian thì hỏi thêm đúng một câu: chiều tối hay buổi tối. Chỉ hai mốc này: **chiều tối** trời còn sáng mờ cuối ngày, không cần đèn, ánh sáng tự nhiên còn đủ nhìn rõ hàng và model; **buổi tối** trời đã tối hẳn, đèn đường và đèn hàng quán sáng trưng chiếu rõ hàng, model và khách lựa hàng.

Toàn bộ chi tiết — suy luận bố trí từ bản chất sản phẩm (7 câu thuộc tính → cách xếp, cách thêm hàng, vị trí model, thao tác khách), xây sạp, khách xem hàng, khóa kín khung nguyên văn, ba cảnh, điều kiện dùng option và sáu bản prompt ảnh khung đầu mẫu nguyên văn — ở [chatbot-xa-do-via-he.md](chatbot-xa-do-via-he.md). **Khi chọn option này, bắt buộc đọc file đó trước khi viết prompt**; nhịp Cảnh 1 và giới hạn voice 40–46 từ của cả ba cảnh trong file đó thắng nhịp và giới hạn chung ở trên.

## Option Đổ Hàng Ra Chợ (Dao thêm 23/12/2026, copy từ Đổ Hàng Ra Vỉa Hè Bán, tham khảo video giày boot rằn ri chợ)

Option ngang cấp với bốn option còn lại của Chatbot 2. Copy toàn bộ cơ chế Đổ Hàng Ra Vỉa Hè Bán: model ở nguyên sạp hàng mặt đất cả video 30 giây 3 cảnh × 10 giây, khách lựa quanh hàng là nhân vật chính thứ hai, chứng minh sản phẩm ngay tại sạp, hook giá ưu đãi ngay giây đầu, suy luận bố trí từ thuộc tính sản phẩm, khóa kín khung mô tả khẳng định, trong khung hình không có bảng giá hay bảng treo giá gì hết, không số tiền, không QR; mọi mặt phẳng phủ kín hàng, người và bạt. Khóa khung chợ: người bán hàng cùng với model mặc định có mặt ở sạp, ở phía mặt xa của chiếc bạt cạnh thùng carton đang chứa đầy hàng, là người duy nhất lấy sản phẩm từ trong thùng carton ra đặt vào sạp hàng, model giữ vị trí trong hoặc cạnh đống hàng khung đầu nhìn xuống hàng chưa nhìn camera, giây đầu mới ngẩng mặt nói thẳng camera như cơ chế cũ, tư thế và trang phục người bán hàng cùng ngẫu nhiên, toàn thân nằm trọn trong khung hình; background chợ mô tả cụ thể một nơi xác định do người viết prompt nghĩ ra cho lần tạo này, khác hẳn nơi của lần tạo trước, chữ ngẫu nhiên chung chung để model tạo ảnh tự chọn background cho ra vài chợ mặc định lặp lại; chợ sống: người đi chợ qua lại phía sau và hai bên sạp, xe máy, xe đạp, xe đẩy hàng chạy trên lòng đường chợ, hàng quán lân cận có người ra vào, số lượng và hướng đi ngẫu nhiên như chợ thật đang đông; lối đi chợ phía sau và hai bên sạp trống cho người đi chợ và xe qua lại, hàng chỉ nằm trên bạt của sạp. Sạp luôn nằm một bên đường, sát mép đường hoặc sát hàng quán một phía, lòng đường và lối đi phía còn lại trống cho người và xe qua lại. Mặt đường và lối đi chợ khô ráo ở cả ba mốc thời gian, không cần sạch sẽ, có rác chợ thật rải rác như túi nilon, giấy vụn, lá khô ven lối đi như video mẫu. Tám tới mười một vị khách đủ giới tính, độ tuổi khác nhau cầm sản phẩm lựa quanh sạp, vị trí và tư thế từng khách ngẫu nhiên, mỗi khách một vị trí và tư thế riêng như người thật đang lựa hàng, phân bố quanh sạp như chợ thật. Mật độ chợ thật (Dao chốt 25/12/2026 theo bốn video chợ đêm mẫu): khung cảnh chợ tự nhiên như ngoài đời thật, hàng lấp đầy tiền cảnh tràn ra hai mép khung và bị khung hình cắt cụt, camera gần thấp ngang tầm người ngồi lựa hàng; người bán ngồi thấp giữa hàng, khách ngồi xổm hoặc ghế nhựa thấp chen quanh bạt cúi xuống lựa, thân người che nhau một phần, ghế nhựa, dép lê, túi nilon, bao tải để lẫn quanh chân; sạp nối sạp không khoảng trống, ngay sau và hai bên sạp chính là sạp hàng khác, giá treo hàng, bàn hàng, mái bạt nilon hoặc dù lớn che trên đầu, dãy sạp kéo dài hết hai bên phố tới cuối khung; nhiều nguồn sáng chồng nhau, bóng đèn treo từng sạp, đèn chao, đèn đường, ánh sáng loang không đều chỗ sáng chỗ tối, màu đèn vàng trắng lẫn nhau; dòng người đi bộ chen giữa lối ngay sau lưng khách, xe máy dựng hàng dài sát mép sạp và chạy sát mép bạt, người ngồi ở bàn hàng bên cạnh, không vùng trống nào trong khung; rác giấy vụn trên mặt đường, dây điện, biển hiệu cũ, nhà mặt phố phía sau bị sạp và đèn che gần hết chỉ còn thấy một phần.

Khác Đổ Hàng Ra Vỉa Hè Bán ở bối cảnh chợ, bối cảnh chợ, bố cục sạp, vị trí và tư thế khách đều ngẫu nhiên mỗi lần tạo, một tỉ tổ hợp khác nhau, lần tạo này không giống lần tạo nào; xung quanh hàng quán và sạp hàng khác đúng nơi đó, người đi chợ và xe đi lại phía sau. Chọn option này chưa nói rõ mốc thì hỏi thêm đúng một câu chọn mốc thời gian: ban ngày, chiều tối hay buổi tối. Ban ngày trời sáng rõ nắng khô như video mẫu; chiều tối trời sáng mờ cuối ngày không cần đèn; buổi tối trời tối hẳn đèn đường và đèn hàng quán sáng trưng chiếu rõ sạp. Chi tiết ba cảnh và suy luận bố trí đọc ở [chatbot-xa-do-via-he.md](chatbot-xa-do-via-he.md). Khi dùng prompt ảnh khung đầu mẫu của file đó cho option chợ, thay bối cảnh vỉa hè bằng bối cảnh chợ và áp khóa chợ thắng prompt mẫu: mốc thời gian theo lựa chọn ban ngày, chiều tối hoặc buổi tối; sạp luôn một bên đường sát hàng quán, bạt nằm trọn phía sạp, lòng đường trống, tám tới mười một khách quanh sạp trên cùng mặt đất với bạt, chân chạm mặt đất, thân ở ngoài vùng hàng, tay vươn vào cầm hàng, vị trí và tư thế ngẫu nhiên, bối cảnh chợ và người đi xe đi ngẫu nhiên của lần tạo đó; mặt đường khô ráo có rác chợ thật ở cả ba mốc.

## Detail Files

- `~/workspace/custom-skills/tiktok-review/references/chatbot-xa-do-hooks.md` — thư viện 15 mẫu hook xả đồ, luật sáng tạo hook ngoài thư viện và chọn hook theo đặc tính sản phẩm. Mở bằng `muse.read` khi viết Cảnh 1 của Chatbot 2.
- `~/workspace/custom-skills/tiktok-review/references/chatbot-xa-do-via-he.md` — toàn bộ option Đổ Hàng Ra Vỉa Hè Bán: suy luận bố trí từ thuộc tính sản phẩm, xây sạp, khóa kín khung, ba cảnh và sáu bản prompt ảnh khung đầu mẫu nguyên văn. Mở bằng `muse.read` mỗi khi người dùng chọn option này, trước khi viết prompt.
