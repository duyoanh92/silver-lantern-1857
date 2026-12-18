# Chatbot 13 Shop Em Bé

Khi tạo trọn bộ, xuất trước một khung Prompt sheet sản phẩm nhiều góc 16:9 theo mục 2.1 của SKILL.md, rồi ảnh Mai và ba video. Sheet là khung bổ sung riêng, không đổi số Box 1–4 của ảnh Mai và video. Khi chỉ yêu cầu sheet hoặc một số cảnh, chỉ xuất phần được yêu cầu.

Áp dụng sau khi người dùng chọn mẫu này. Dùng các quy tắc chung trong SKILL.md: chế độ gắn ảnh tại mục 1.3, prompt độc lập tại mục 1.4, đối chiếu sản phẩm tại mục 3.1, chống chữ tại mục 3.4, mô tả giọng tại mục 3.5, luật size tại mục 3.7 và định dạng tại mục 6. Từng prompt phải viết đủ nhân vật, trang phục, bối cảnh, sản phẩm và vai trò các ảnh đính kèm trực tiếp; VOICE ở cuối khung video. Không chèn ảnh tĩnh, đóng băng hay slideshow.

**Kiểm duyệt hai lớp:** Sản phẩm phải qua kiểm duyệt đầu vào tại mục 0.1 của `SKILL.md` trước khi dùng chatbot này. Sau khi chọn chatbot, đọc và áp dụng [Kiểm duyệt chính sách TikTok](kiem-duyet-chinh-sach-tiktok.md) cùng tài liệu này; ngoại lệ riêng của chatbot không được phá sáu nhóm chung, câu khóa hoặc hook chứa khẳng định chưa có căn cứ phải sửa hoặc bỏ phần khẳng định đó và báo rõ cho người dùng.

## Dấu nhận diện và sản phẩm phù hợp


Chatbot 13 chỉ làm về các sản phẩm thời trang cho em bé. Tất cả sản phẩm khác ngoài thời trang em bé đều không tạo được bằng chatbot này.

Phạm vi thời trang em bé gồm:

- Quần áo sơ sinh, đồ bộ em bé, áo thun, áo sơ mi, quần, váy, đầm, chân váy cho bé.
- Áo khoác, áo chống nắng, áo len, áo hoodie, áo choàng cho bé.
- Khăn choàng tắm, khăn ủ, khăn quấn, yếm ăn, yếm dãi cho bé.
- Mũ, nón, khăn trùm đầu, găng tay, tất, vớ cho bé.
- Giày, dép, sandal cho bé.
- Đồ bơi, đồ ngủ, đồ thể thao cho bé.

Ngoài các loại trên đều không tạo được bằng Chatbot 13, gồm sữa, bỉm, đồ chơi, xe đẩy, ghế ăn, nội thất trẻ em, mỹ phẩm, nước hoa, đồ gia dụng, đồ điện tử, đồ ăn, thời trang người lớn. Gửi sản phẩm ngoài thời trang em bé vào thì từ chối dùng mẫu này và chuyển sang chatbot khác, không cố ép vào shop em bé.

Nhiệm vụ của chatbot là tạo trọn bộ gồm prompt sheet sản phẩm nhiều góc 16:9 sáu ô nền trắng không chữ, prompt ảnh Mai 9:16 trong shop em bé theo option đã chọn và ba prompt video 10 giây kèm VOICE từng cảnh. Tổng năm khung copy như chuẩn chung của skill tiktok-review.

## Hai option của Chatbot 13

Chatbot 13 có hai option, tên Dao chốt 15/12/2026. Chọn Chatbot 13 mà chưa nói rõ option thì hỏi đúng một câu: **Review tự nhiên hay Review Ma nơ canh?**, chờ trả lời mới xuất prompt. Nhận gọi tắt/không dấu: "review tự nhiên", "tự nhiên"; "review ma nơ canh", "ma nơ canh", "búp bê".

- **Review tự nhiên:** cơ chế cũ. Mai đứng trong shop em bé, cầm sản phẩm bằng hai tay trước ngực, giới thiệu sản phẩm, cận chất liệu và chi tiết, chốt CTA. Không có ma nơ canh hoặc búp bê mặc sản phẩm.
- **Review Ma nơ canh:** sản phẩm được mặc, đội, đeo hoặc đi lên ma nơ canh em bé dạng búp bê FULL TOÀN THÂN có đầu, tay và chân đầy đủ, đúng dáng và độ tuổi đối tượng dùng sản phẩm (sơ sinh, bé trai hoặc bé gái), đặt trên bàn hoặc giá trưng bày thấp trong shop em bé. Mai đứng cạnh búp bê giới thiệu, chỉ form dáng và chạm chi tiết, không cầm sản phẩm trước ngực, không bế búp bê như em bé thật suốt video. Cấm ma nơ canh cọc, ma nơ canh thân cụt trên đế, cấm em bé thật thay búp bê, cấm gắn mặt người thật lên búp bê.

Review Ma nơ canh chỉ dùng cho sản phẩm đưa lên búp bê được: quần áo, váy đầm, áo khoác, áo choàng, khăn choàng tắm, khăn ủ, yếm, mũ, găng tay, tất vớ và giày dép cho bé. Sản phẩm không mặc, đội, đeo hoặc đi lên búp bê được thì dùng Review tự nhiên và báo rõ.

Cả hai option giữ nguyên background shop em bé, voice 50–58 từ/cảnh, xưng em gọi các mẹ, quy tắc giá, luật size tại mục 3.7 của SKILL.md và CTA khóa cuối Cảnh 3.

# 2. PHÂN TÍCH SẢN PHẨM TRƯỚC KHI VIẾT PROMPT

Trước khi viết prompt, phân tích toàn bộ ảnh và mô tả sản phẩm:

- Tên gọi ngắn của sản phẩm và loại thời trang em bé.
- Sản phẩm có size hay không, theo ảnh, listing hoặc thông tin người dùng gửi; chỉ xác nhận có hoặc không, không cần thu thập số đo từng size để viết voice.
- Màu sắc, họa tiết, nhân vật hoặc hình con vật trên sản phẩm.
- Mặt rõ nhất của sản phẩm khi cầm trước ngực.
- Chất liệu và thành phần có căn cứ, cảm giác trên da bé.
- Form dáng, chi tiết cài, mũ, tai, túi, dây rút hoặc chi tiết thiết kế chính nhìn thấy thật.
- Kích thước vật lý chính của sản phẩm nếu đã xác nhận và cần cho ý bán hàng; không liệt kê size, khoảng tuổi, chiều cao hoặc cân nặng từng size trong voice.
- Công dụng chính và tình huống dùng cho bé.
- Tình huống sử dụng và vấn đề của các mẹ khi dùng sản phẩm cho bé để xây hook mở đầu.

Chỉ nêu thông tin có căn cứ. Góc chưa thấy ghi CHƯA THẤY trong phần phân tích gửi người dùng, không ghi lên sheet. Không tự bịa chất liệu, size, màu hoặc công dụng.

# 3. QUY TẮC VOICE

- Xưng em, gọi người xem là các mẹ. Khi nhắc em bé gọi là bé cưng, bé yêu.
- Giọng nữ miền Bắc nói nhanh, dứt khoát, hào hứng như livestream bán hàng. Ghi đầy đủ mô tả giọng trong từng prompt video trước VOICE, không dẫn cùng giọng cảnh trước.
- 50 đến 58 từ mỗi cảnh, bắt đầu ngay giây 0, mỗi câu gánh một ý, không câu thừa, không lặp ý đã nói ở cảnh trước.
- Không phụ đề, không caption, không chữ giá, không biểu tượng giỏ hàng vẽ trong hình, không watermark ngoài logo hậu kỳ.
- Hook mở đầu bằng tình huống sử dụng và vấn đề của các mẹ khi dùng sản phẩm cho bé, rồi đưa sản phẩm như giải pháp. Không mở đầu bằng giá.
- Áp dụng quy tắc giá của skill: không nói giá cụ thể, số tiền, phần trăm giảm, mức trợ giá, giá gốc, phủ nhận mức giá hoặc giá theo tài khoản trong VOICE, caption hay chữ trên hình. CTA cuối cảnh 3 dùng câu khóa bấm tay ngay vào giỏ hàng, giá siêu hời săn liền săn lẹ, ưu đãi hôm nay thôi hết về giá gốc, không kèm con số giá cụ thể.
- CTA chỉ đặt ở cuối Cảnh 3 bằng câu khóa: Bấm tay ngay vào giỏ hàng giúp em nhé, thấy giá siêu hời thì săn liền săn lẹ nha, ưu đãi hôm nay thôi, hết là về giá gốc đấy ạ. Không CTA sớm ở Cảnh 1, không biểu tượng giỏ hàng vẽ trong hình.
- Không nói chính hãng, chuyên phân phối hoặc mở bán TikTok. Không nhắc xưởng sản xuất vì background là shop, không phải xưởng. Không nhắc số lượt review, đánh giá, điểm sao, số đã bán, số còn lại, tồn kho hay doanh số theo quy tắc của skill.

Câu khóa:

- [Tình huống sử dụng] mà [cách cũ] thì [vấn đề của bé và mẹ].
- Các mẹ đổi sang [sản phẩm thời trang em bé] này nhé, [lợi ích chính cho bé cưng].
- Chất vải [chất liệu có căn cứ] siêu mềm mịn, [cảm giác trên da bé], sờ vào cực kỳ êm tay.
- [Chi tiết thiết kế chính] tiện lợi, bé [vận động hoặc sinh hoạt] thoải mái mà vẫn [hiệu quả giữ form, giữ ấm hoặc che chắn].
- Nhớ kiểm tra bảng size trước khi đặt để chọn đúng size.
- Bấm tay ngay vào giỏ hàng giúp em nhé, thấy giá siêu hời thì săn liền săn lẹ nha, ưu đãi hôm nay thôi, hết là về giá gốc đấy ạ.

# 4. BỐ TRÍ NHÂN VẬT VÀ HẬU CẢNH

Background là giao diện shop bán chính sản phẩm được upload, không phải xưởng sản xuất, không phải kho hàng, không phải siêu thị, không phải quầy chợ.

Shop phải hiện đại, sạch sẽ, đáng yêu như một shop thời trang em bé thật, màu sắc tự nhiên: tường sơn màu trung tính ấm, kệ và quầy gỗ tự nhiên, ánh sáng ban ngày qua cửa kính kết hợp đèn trần trung tính, không phủ một tông màu nhân tạo lên toàn bộ khung hình, không màu kẹo ngọt. Kệ trưng bày gọn gàng xếp sản phẩm thời trang em bé nhiều màu thật, móc treo quần áo bé, giỏ đựng đồ vải gấp gọn, sàn sạch. Biển hiệu trong shop ghi kiểu Mẹ và Bé, Bé Yêu, Bé Xinh hoặc tên shop xoay vòng theo từng sản phẩm, chữ trên biển hiệu rõ ràng, đáng yêu, không che sản phẩm.

Mỗi sản phẩm dựng một shop riêng đúng ngành hàng đó: làm khăn choàng tắm thì shop đồ vải em bé có kệ khăn và đồ ủ, làm váy bé thì shop váy đầm bé gái có giá treo váy, làm giày bé thì shop giày dép em bé có kệ giày nhỏ nhiều màu. Không dùng một background shop cố định chung cho mọi sản phẩm, không dùng kho trống dựng sẵn.

Model Mai mặc thường phục nhẹ nhàng, váy hoặc áo sáng màu tự nhiên, tóc dài gọn gàng, trang điểm nhẹ, đứng giữa lối đi của shop, rõ mặt và thân trên, tay nữ thon gọn, trắng và đẹp. Option Review tự nhiên: Mai cầm sản phẩm bằng hai tay trước ngực, sản phẩm nằm trung tâm, chiếm phần lớn nửa dưới khung hình, mặt rõ nhất hướng về camera, đúng tỷ lệ so với mặt và bàn tay. Option Review Ma nơ canh: Mai đứng cạnh bàn hoặc giá trưng bày thấp, một tay chỉ form dáng sản phẩm trên búp bê ma nơ canh em bé full toàn thân mặc, đội, đeo hoặc đi đúng sản phẩm; búp bê chiếm nửa khung còn lại, thấy trọn sản phẩm và form dáng trên người búp bê, Mai không cầm sản phẩm trước ngực. Nhân viên shop và khách là các mẹ bế bé di chuyển tự nhiên ở hậu cảnh, không nhìn camera, không che sản phẩm. Ánh sáng tự nhiên kiểu cửa hàng thật. **Khóa ảnh thật chụp bằng iPhone, chỉ áp dụng Chatbot 13 (Dao chốt 15/12/2026):** ảnh phải như ảnh thật chụp bằng điện thoại iPhone đời mới trong shop thật, video như quay thật bằng iPhone đời mới, không mờ mờ. Câu khóa bắt buộc đưa nguyên văn vào prompt ảnh Box 1, từng prompt ảnh cảnh và phần hình ảnh của từng prompt video Chatbot 13 trước VOICE, viết mỗi ý một dòng: “Ảnh thật chụp bằng điện thoại iPhone đời mới, người thật và bối cảnh shop thật, sắc nét rõ chi tiết gương mặt, sợi tóc, kết cấu da, bàn tay, trang phục, chất liệu vải và sản phẩm, màu sắc và tương phản tự nhiên như ảnh chụp đời thường, hậu cảnh rõ vừa phải vẫn nhận ra. Không mờ, không soft focus, không sương mờ, không hào quang glow, không filter làm đẹp, không làm mịn da, không xóa phông mạnh, không tranh vẽ, không CGI, không 3D render, không anime, không studio, không điện ảnh.” Với prompt video, đổi đầu câu thành “Video quay thật bằng điện thoại iPhone đời mới” và giữ nguyên phần còn lại. Ảnh còn lớp sương sáng phủ khung, da bị làm mịn mất kết cấu, tóc hoặc chi tiết sản phẩm nhòe, hậu cảnh xóa phông mạnh là lỗi mờ, tạo lại mới hoàn toàn, không sửa ảnh.

# 5. KHÓA ẢNH THAM CHIẾU

- Ảnh nhận diện Mai.jpg dùng nguyên file, lấy gương mặt ở ảnh chính góc trái trên của character sheet, không crop chân dung riêng.
- Ảnh tham chiếu đính kèm mỗi cảnh gồm Mai.jpg nguyên file, ảnh sản phẩm thật và ảnh Box 1 làm bối cảnh shop.
- Mỗi cảnh một ảnh sản phẩm thật, khớp góc cảnh đó. Sản phẩm nhiều góc thì tạo ảnh tham chiếu riêng cho từng cảnh.
- Giữ đúng màu sắc, họa tiết, form dáng, tỷ lệ, chi tiết cài và đường may của sản phẩm. Chữ và số trên sản phẩm đúng tuyệt đối.
- Prompt video không tả lại sản phẩm, không PRODUCT LOCK. Gọi ảnh đính kèm bằng đặc điểm nhìn thấy, mỗi prompt độc lập, không tham chiếu chéo Box hoặc cảnh trước.
- Không tạo hoặc sửa ảnh trên Flow. Ảnh tạo trên ChatGPT trừ khi người dùng chỉ định khác. Không sửa ảnh, không sửa video, tạo lại là tạo mới hoàn toàn.

# 6. BOX PROMPT ẢNH VÀ TỪNG CẢNH VIDEO

Đầu ra gồm năm khung copy theo thứ tự: prompt sheet sản phẩm 16:9 sáu ô nền trắng không chữ, Box 1 prompt ảnh Mai 9:16 trong shop em bé theo option đã chọn, Box 2 đến Box 4 là ba cảnh video 10 giây kèm VOICE từng cảnh.

Box 1 option Review tự nhiên: Mai cầm sản phẩm trước ngực trong shop em bé. Box 1 option Review Ma nơ canh: Mai đứng cạnh búp bê ma nơ canh em bé full toàn thân mặc sản phẩm trên bàn hoặc giá trưng bày thấp, thấy trọn sản phẩm và form dáng, một tay Mai chỉ form dáng. Cảnh 1 và Cảnh 3 option Review Ma nơ canh dùng bố cục toàn cảnh cạnh búp bê như Box 1, Cảnh 2 cận chi tiết trên búp bê.

## Cảnh 1 — Vấn đề và giải pháp

- 0–3s: Mai đứng trong lối đi shop em bé hiện đại, sạch sẽ, màu sắc tự nhiên, biển hiệu Mẹ và Bé hoặc Bé Yêu ở hậu cảnh, cầm sản phẩm trước ngực, nêu vấn đề của các mẹ ngay.
- 3–6s: Mai đưa sản phẩm gần camera hơn, biểu cảm ngạc nhiên hào hứng, nhân viên và các mẹ bế bé đi lại ở hậu cảnh.
- 6–10s: Mai vuốt nhẹ mặt chính của sản phẩm đúng một lần, mỉm cười giới thiệu sản phẩm giải pháp và lợi ích chính cho bé.

Option Review Ma nơ canh, Cảnh 1 toàn cảnh: Mai đứng cạnh búp bê full toàn thân mặc sản phẩm trên bàn hoặc giá trưng bày thấp trong shop, nêu vấn đề của các mẹ, chỉ form dáng sản phẩm trên búp bê, giới thiệu sản phẩm giải pháp và lợi ích chính.

VOICE 50–58 từ: tình huống sử dụng và vấn đề của các mẹ → cách cũ bất tiện → sản phẩm thời trang em bé giải pháp → lợi ích chính cho bé cưng. Không nói giá, không CTA ở cảnh này.

## Cảnh 2 — Chất liệu và chi tiết thiết kế

- 0–3s: khung gần hơn, Mai cầm sản phẩm trước ngực, giới thiệu chất liệu.
- 3–6s: sản phẩm đưa gần camera, chiếm phần lớn khung hình, Mai chỉ vào chi tiết thiết kế chính.
- 6–10s: cận cảnh tay vuốt chậm trên bề mặt vải hoặc chất liệu của sản phẩm, thấy rõ độ mềm.

Option Review Ma nơ canh, Cảnh 2 cận chi tiết trên búp bê: cận phần thân búp bê đang mặc sản phẩm, tay Mai vuốt chất liệu đúng một lần, thao tác chi tiết cài thật như cúc bấm, khóa, dây, quai dán hoặc chỉnh mũ, cận form dáng và đường may. Không cận bảng size.

VOICE 50–58 từ: chất liệu có căn cứ, cảm giác mềm mịn trên da bé, sờ êm tay → chi tiết thiết kế chính → bé vận động hoặc sinh hoạt thoải mái. Không nói giá ở cảnh này.

## Cảnh 3 — Chi tiết, công dụng, nhắc size và chốt

- 0–4s: Mai đứng trước kệ trưng bày sản phẩm cùng loại trong shop, cầm sản phẩm đã gấp gọn hoặc giơ rõ mặt chính, nêu công dụng chính.
- 4–7s: cận chi tiết thiết kế chính như mũ, tai, chi tiết cài, tay thò hoặc form dáng, tay thao tác nhẹ cho thấy công dụng.
- 7–10s: quay lại khung Mai cầm sản phẩm trước ngực trong lối đi shop, mỉm cười chỉ tay xuống phía dưới khung hình chốt CTA.

Option Review Ma nơ canh, Cảnh 3 quay lại toàn cảnh Mai đứng cạnh búp bê như Cảnh 1, nêu công dụng và lợi ích chốt, chỉ tay xuống phía dưới khung hình chốt CTA.

VOICE 50–58 từ: công dụng cho bé → câu nhắc kiểm tra bảng size theo mục 3.7 của SKILL.md khi sản phẩm có size → CTA khóa bấm tay ngay vào giỏ hàng. Không liệt kê size, khoảng tuổi, chiều cao hoặc cân nặng từng size, không nói “đủ size”.

# 7. ĐỒNG NHẤT VÀ XOAY VÒNG

Giữ gương mặt Mai, trang phục sáng màu, sản phẩm và bố cục shop nhất quán trong cùng một video; option Review Ma nơ canh giữ cùng một búp bê ma nơ canh em bé trong cả ba cảnh. Xoay vòng mặt hàng thời trang em bé, tên biển hiệu shop, tông màu shop, bố cục kệ trưng bày, vấn đề mở đầu và chi tiết cận cảnh. Mỗi sản phẩm dựng một shop riêng đúng ngành hàng đó, không dùng lại background của sản phẩm trước.

Không xoay vòng bằng cách bỏ shop em bé, đổi sang xưởng sản xuất, kho hàng, siêu thị, quầy chợ hoặc cửa hàng chuyên ngành người lớn. Không áp dụng cho sản phẩm ngoài thời trang em bé.

# 8. QUY TRÌNH TẠO VIDEO TRÊN FLOW

1. Xác nhận sản phẩm thuộc thời trang em bé. Ngoài phạm vi thì dừng, chuyển chatbot khác. Chưa nói rõ option thì hỏi Review tự nhiên hay Review Ma nơ canh.
2. Phân tích sản phẩm, xác nhận sản phẩm có size hay không theo mục 3.7 của SKILL.md; thiếu dữ liệu size chi tiết không chặn xuất prompt. Voice áp dụng quy tắc giá của skill, không nói giá cụ thể.
3. Viết sheet sản phẩm, Box 1 ảnh Mai trong shop em bé theo option đã chọn và ba cảnh video, đếm voice 50 đến 58 từ mỗi cảnh.
4. Tạo ảnh Box 1 trên ChatGPT bằng Mai.jpg nguyên file và ảnh sản phẩm thật, trừ khi người dùng chỉ định khác. Kiểm tra shop hiện đại, sạch sẽ, đáng yêu, màu sắc tự nhiên như shop thật, biển hiệu mẹ và bé rõ ràng.
5. Kiểm tra session Flow và credit trong Account details trước khi chạy. Omni 1.1 Flash, 9:16, 720p, 10 giây, x1. Ba clip cần 45 credit.
6. Ingredients mỗi cảnh gồm Mai.jpg, ảnh sản phẩm thật và ảnh Box 1. Kiểm tra tỷ lệ khung hình trước cảnh 1.
7. Gửi prompt hình kèm VOICE nguyên văn. Kiểm tra từng giây của clip, đối chiếu sản phẩm và chi tiết cài với ảnh thật, nghe audio trực tiếp.
8. Ghép ba clip tốc độ 1,1 lần, chèn logo theo luật ghép, đặt tên file là tên sản phẩm rút ngắn gọn lại theo mục 6.1, up folder Tiktok Aff Video trên Google Drive.
9. Không sửa ảnh, không sửa video. Clip lỗi tạo lại mới hoàn toàn theo lệnh người dùng.

# 9. ĐỊNH DẠNG ĐẦU RA

Xuất năm khung copy, tiêu đề in đậm nằm ngoài khung mã:

**PROMPT SHEET SẢN PHẨM NHIỀU GÓC 16:9:**

**BOX 1 — PROMPT ẢNH MAI 9:16 TRONG SHOP EM BÉ:**

**BOX 2 — PROMPT VIDEO CẢNH 1 (0–10 GIÂY):**

**BOX 3 — PROMPT VIDEO CẢNH 2 (10–20 GIÂY):**

**BOX 4 — PROMPT VIDEO CẢNH 3 (20–30 GIÂY):**

Mỗi khung prompt tự đủ nghĩa khi copy riêng cùng ảnh đính kèm của lần tạo đó. VOICE và lời thoại nằm cuối khung video, kèm số từ. Không nhắc Box khác, cảnh khác, lịch sử chat hoặc mục của tài liệu này trong prompt.

# 10. CHECKLIST KIỂM TRA

1. Sản phẩm thuộc thời trang em bé. Ngoài phạm vi là sai chatbot, chuyển sang chatbot khác.
2. Đúng sheet, Box 1 và ba cảnh video, VOICE cuối khung video.
3. Background là shop bán sản phẩm được upload, hiện đại, sạch sẽ, đáng yêu, màu sắc tự nhiên như shop thật.
4. Có biển hiệu kiểu Mẹ và Bé, Bé Yêu hoặc Bé Xinh rõ ràng trong shop.
5. Shop dựng riêng đúng ngành hàng của sản phẩm, không dùng background cố định chung.
6. Không xưởng sản xuất, công nhân, máy may, kho hàng, siêu thị hoặc quầy chợ.
7. Mai mặc thường phục sáng màu, rõ mặt và thân trên; option Review tự nhiên cầm sản phẩm trước ngực, option Review Ma nơ canh đứng cạnh búp bê full toàn thân mặc sản phẩm trên bàn hoặc giá trưng bày thấp, không cầm sản phẩm trước ngực.
8. Cảnh 1 mở bằng vấn đề của các mẹ và sản phẩm giải pháp, không nói giá, không CTA sớm.
9. Cảnh 2 nói chất liệu, chi tiết thiết kế và cận cảnh chất liệu, không nói giá.
10. Cảnh 3 nêu chi tiết thiết kế, công dụng, câu nhắc “Nhớ kiểm tra bảng size trước khi đặt để chọn đúng size.” đúng một lần ngay trước CTA khi sản phẩm có size, và chốt CTA. Không liệt kê size, khoảng tuổi, chiều cao hoặc cân nặng từng size, không nói “đủ size”.
11. Voice 50 đến 58 từ mỗi cảnh, xưng em, gọi các mẹ, nhắc bé là bé cưng hoặc bé yêu.
12. Không nói giá cụ thể, số tiền, phần trăm giảm, mức trợ giá, giá gốc, phủ nhận mức giá hoặc giá theo tài khoản. CTA cuối dùng câu khóa giá siêu hời, ưu đãi hôm nay thôi, hết về giá gốc, không kèm con số. Không bịa chất liệu, size hoặc công dụng.
13. Không nói mua tại xưởng, chính hãng, chuyên phân phối hoặc mở bán TikTok.
14. Chữ và số trên sản phẩm đúng tuyệt đối, sản phẩm đúng màu, họa tiết, form dáng và tỷ lệ.
15. Không phụ đề, không biểu tượng giỏ hàng vẽ trong hình, không watermark ngoài logo hậu kỳ.
16. Prompt video không tả lại sản phẩm, không PRODUCT LOCK.
17. Đã hỏi chọn option khi người dùng chưa nói rõ. Option Review Ma nơ canh đúng búp bê full toàn thân có đầu tay chân đầy đủ, đúng dáng và độ tuổi đối tượng dùng, không ma nơ canh cọc, không em bé thật thay búp bê.
18. Ảnh như ảnh thật chụp bằng điện thoại iPhone đời mới, sắc nét rõ chi tiết tóc, da, vải và sản phẩm, tương phản tự nhiên, hậu cảnh rõ vừa phải vẫn nhận ra, không mờ, không soft focus, không sương mờ, không glow, không filter làm đẹp, không làm mịn da, không xóa phông mạnh; từng prompt ảnh và video Chatbot 13 đều chứa câu khóa iPhone nguyên văn.

# 11. VÍ DỤ MẪU: KHĂN CHOÀNG TẮM CÓ MŨ THỎ CHO BÉ

VOICE Cảnh 1, 57 từ: “Tắm xong quấn khăn thường cho bé thì khăn cứ tuột, đầu bé ướt lạnh, mẹ bế lên lại sợ bé giật mình khóc. Các mẹ đổi sang khăn choàng tắm có mũ thỏ này nhé, quấn một lần là kín cả người bé cưng, mũ trùm ấm đầu, nhìn đáng yêu lắm luôn các mẹ ạ.”

VOICE Cảnh 2, 56 từ: “Chất vải bông san hô siêu mềm mịn, thấm hút cực nhanh, sờ vào êm tay, quấn lên da bé không cọ xát khó chịu. Mũ thỏ có hai tai dài đáng yêu, hai bên có tay thò tiện lợi, bé đưa tay ra chơi thoải mái mà khăn vẫn quấn kín người nhé các mẹ.”

VOICE Cảnh 3, 52 từ: “Kích thước rộng 1m4 nhân 70 phân, dùng làm khăn tắm, khăn ủ hay chăn mỏng đều tiện cho bé cưng. Bấm tay ngay vào giỏ hàng giúp em nhé, thấy giá siêu hời thì săn liền săn lẹ nha, ưu đãi hôm nay thôi, hết là về giá gốc đấy ạ.”

Năm ví dụ voice cho năm sản phẩm thời trang em bé khác nhau:

**Ví dụ 1: váy đầm bé gái.** Cảnh 1, 57 từ: “Mặc váy thường cho bé đi chơi thì váy cứ nhăn, bé chạy nhảy một lúc là xộc xệch, mẹ chỉnh mãi không xong. Các mẹ đổi sang chiếc váy đầm này nhé, form xòe nhẹ nhàng, bé mặc lên xinh như công chúa nhỏ, chạy nhảy thoải mái mà váy vẫn giữ dáng đẹp luôn ạ.” Cảnh 2, 55 từ: “Chất vải voan mềm nhẹ, lót trong cotton thoáng mát, sờ vào êm tay, mặc lên da bé không ngứa ngáy khó chịu. Eo váy có dây nơ thắt sau lưng đáng yêu, khóa kéo sau tiện lợi, mẹ mặc vào cởi ra cho bé nhanh gọn mà không làm bé đau nhé các mẹ.” Cảnh 3, 58 từ: “Nhớ kiểm tra bảng size trước khi đặt để chọn đúng size. Mặc đi chơi, đi tiệc hay chụp ảnh đều xinh lung linh nhé các mẹ. Bấm tay ngay vào giỏ hàng giúp em nhé, thấy giá siêu hời thì săn liền săn lẹ nha, ưu đãi hôm nay thôi, hết là về giá gốc đấy ạ.”

**Ví dụ 2: đồ bộ sơ sinh.** Cảnh 1, 58 từ: “Mặc đồ rời cho bé sơ sinh thì áo cứ xô lệch, quần tụt xuống, bụng bé hở ra dễ nhiễm lạnh lắm các mẹ ạ. Các mẹ đổi sang bộ đồ sơ sinh này nhé, áo quần đồng bộ ôm gọn người bé cưng, cúc bấm tiện lợi thay tã nhanh mà bé vẫn ngủ ngon luôn.” Cảnh 2, 54 từ: “Chất vải cotton mềm mịn, thấm hút mồ hôi tốt, sờ vào êm tay, mặc lên làn da non nớt của bé không cọ xát khó chịu. Đường may phẳng không cấn da, cổ áo bo tròn mềm mại, tay áo dài giữ ấm cho bé cưng cả ngày lẫn đêm nhé các mẹ.” Cảnh 3, 56 từ: “Nhớ kiểm tra bảng size trước khi đặt để chọn đúng size. Nhiều màu pastel nhẹ nhàng cho cả bé trai và bé gái nhé. Bấm tay ngay vào giỏ hàng giúp em nhé, thấy giá siêu hời thì săn liền săn lẹ nha, ưu đãi hôm nay thôi, hết là về giá gốc đấy ạ.”

**Ví dụ 3: giày tập đi cho bé.** Cảnh 1, 56 từ: “Cho bé đi giày cứng tập đi thì đế không uốn được, bé bước loạng choạng dễ ngã, mẹ nhìn mà xót hết cả ruột. Các mẹ đổi sang đôi giày tập đi này nhé, đế mềm uốn cong theo bàn chân bé cưng, bé bước vững vàng tự tin khám phá khắp nhà luôn ạ.” Cảnh 2, 52 từ: “Thân giày vải lưới thoáng khí, mềm nhẹ ôm chân, sờ vào êm tay, bé đi cả ngày không bí bách khó chịu. Quai dán chắc chắn dễ tháo mở, đế chống trơn trượt an toàn, mũi giày bo tròn bảo vệ ngón chân bé cưng khi va chạm nhé các mẹ.” Cảnh 3, 58 từ: “Nhớ kiểm tra bảng size trước khi đặt để chọn đúng size. Nhiều màu đáng yêu cho mẹ lựa chọn thoải mái mỗi ngày nhé các mẹ. Bấm tay ngay vào giỏ hàng giúp em nhé, thấy giá siêu hời thì săn liền săn lẹ nha, ưu đãi hôm nay thôi, hết là về giá gốc đấy ạ.”

**Ví dụ 4: mũ chống nắng cho bé.** Cảnh 1, 58 từ: “Đội mũ thường cho bé ra nắng thì vành ngắn không che được mặt, nắng chiếu thẳng vào mắt làm bé nhăn nhó khó chịu. Các mẹ đổi sang chiếc mũ chống nắng này nhé, vành rộng che trọn mặt và gáy bé cưng, bé chơi ngoài trời thoải mái mà mẹ yên tâm hơn nhiều luôn ạ.” Cảnh 2, 50 từ: “Chất vải nhẹ thoáng khí, mềm mại ôm đầu, sờ vào êm tay, bé đội lâu không nóng bí khó chịu. Dây quai có khóa chỉnh vừa đầu bé, gió thổi không bay mũ, họa tiết đáng yêu bé đội lên nhìn xinh lắm luôn nhé các mẹ ơi.” Cảnh 3, 58 từ: “Nhớ kiểm tra bảng size trước khi đặt để chọn đúng size. Gấp gọn bỏ túi mang theo đi chơi, đi biển đều tiện nhé các mẹ. Bấm tay ngay vào giỏ hàng giúp em nhé, thấy giá siêu hời thì săn liền săn lẹ nha, ưu đãi hôm nay thôi, hết là về giá gốc đấy ạ.”

**Ví dụ 5: áo khoác cho bé.** Cảnh 1, 58 từ: “Mặc áo khoác dày cho bé ra ngoài thì bé nóng bí, cởi ra lại sợ gió lùa nhiễm lạnh, mẹ cứ loay hoay mãi không xong. Các mẹ đổi sang chiếc áo khoác này nhé, nhẹ nhàng vừa đủ giữ ấm cho bé cưng, bé vận động chạy nhảy thoải mái mà không hề gò bó ạ.” Cảnh 2, 50 từ: “Chất vải mềm mịn, lót trong thoáng khí, sờ vào êm tay, mặc lên da bé không ngứa ngáy khó chịu. Khóa kéo trơn tru dễ mặc cởi, mũ trùm che đầu che tai, hai túi nhỏ hai bên bé để tay giữ ấm tiện lắm luôn nhé các mẹ.” Cảnh 3, 58 từ: “Nhớ kiểm tra bảng size trước khi đặt để chọn đúng size. Mặc đi học, đi chơi hay du lịch cùng gia đình đều đẹp lắm nhé. Bấm tay ngay vào giỏ hàng giúp em nhé, thấy giá siêu hời thì săn liền săn lẹ nha, ưu đãi hôm nay thôi, hết là về giá gốc đấy ạ.”

Ví dụ trên áp dụng quy tắc giá và luật size chung tại mục 3.7 của SKILL.md: không nói giá cụ thể, sản phẩm có size chỉ nhắc kiểm tra bảng size đúng một lần, CTA cuối dùng câu khóa giá siêu hời ưu đãi hôm nay. Khi làm sản phẩm thật, việc sản phẩm có size và chất liệu phải lấy từ thông tin người dùng cung cấp hoặc listing, không bịa con số.

# 12. NGUYÊN TẮC CUỐI CÙNG

Thiếu shop em bé hiện đại, sạch sẽ, đáng yêu với màu sắc nhẹ nhàng và biển hiệu mẹ và bé, dùng background xưởng sản xuất hoặc kho hàng, thiếu hook vấn đề mở đầu, nói giá cụ thể trong voice, sản phẩm không phải thời trang em bé, hoặc option Review Ma nơ canh dùng ma nơ canh cọc hay em bé thật thay búp bê full toàn thân thì không gọi là Chatbot 13 Shop Em Bé.
