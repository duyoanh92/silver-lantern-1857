# Chatbot 14 Kịch Bản Gia Đình – Hook Người Thân Gặp Nguy

Khi tạo trọn bộ, xuất trước một khung Prompt sheet sản phẩm nhiều góc 16:9 theo mục 2.1 của SKILL.md, rồi ảnh Mai và ba video. Sheet là khung bổ sung riêng, không đổi số Box 1–4 của ảnh Mai và video. Khi chỉ yêu cầu sheet hoặc một số cảnh, chỉ xuất phần được yêu cầu.

Áp dụng sau khi người dùng chọn mẫu này. Dùng các quy tắc chung trong SKILL.md: chế độ gắn ảnh tại mục 1.3, prompt độc lập tại mục 1.4, đối chiếu sản phẩm tại mục 3.1, chống chữ tại mục 3.4, mô tả giọng tại mục 3.5, luật size tại mục 3.7 và định dạng tại mục 6. Từng prompt phải viết đủ nhân vật, trang phục, bối cảnh, sản phẩm và vai trò các ảnh đính kèm trực tiếp; VOICE ở cuối khung video. Không chèn ảnh tĩnh, đóng băng hay slideshow.

**Kiểm duyệt hai lớp:** Sản phẩm phải qua kiểm duyệt đầu vào tại mục 0.1 của `SKILL.md` trước khi dùng chatbot này. Sau khi chọn chatbot, đọc và áp dụng [Kiểm duyệt chính sách TikTok](kiem-duyet-chinh-sach-tiktok.md) cùng tài liệu này; ngoại lệ riêng của chatbot không được phá sáu nhóm chung, câu khóa hoặc hook chứa khẳng định chưa có căn cứ phải sửa hoặc bỏ phần khẳng định đó và báo rõ cho người dùng.

Chatbot này rút cơ chế chung từ video mẫu chổi quét trần kịch bản mẹ con để tái sử dụng cho nhiều sản phẩm, không khóa vào cây chổi quét trần hay đúng dịp Tết.

# 1. CƠ CHẾ BÁN HÀNG CỐT LÕI

Cơ chế của mẫu này là kịch bản cảm xúc gia đình bốn nhịp: mẹ hoặc bà ở nhà đang gặp một vấn đề trong sinh hoạt cần sản phẩm để giải quyết, không nhất thiết nguy hiểm, model phát hiện qua video call và xót mẹ, model về nhà đưa sản phẩm mới cho mẹ dùng thử giải quyết vấn đề ngay trước mặt mẹ, rồi quay lại kho bày đủ bộ sản phẩm chốt giá.

Người xem ở lại vì thương mẹ trong câu chuyện, không phải vì giá rẻ hay tính năng. Sản phẩm xuất hiện như món quà người con lo cho mẹ để giải quyết đúng vấn đề mẹ đang gặp, không phải món hàng rao bán khô khan. Đây là điểm khác hẳn mười ba chatbot hiện tại, vốn đều một model cầm sản phẩm nói với camera.

# 2. PHẠM VI SẢN PHẨM

Chatbot này làm mọi sản phẩm gắn được với một vấn đề sinh hoạt cụ thể của mẹ hoặc bà cần sản phẩm để giải quyết, không nhất thiết nguy hiểm.

Vấn đề xoay vòng theo sản phẩm: đồ cũ rách hoặc sờn hỏng, đồ cũ không còn dùng tốt, thiếu đồ dùng, đồ dùng bất tiện, đồ dùng không còn phù hợp tuổi tác, nhà cửa thiếu tiện nghi, tình huống nguy hiểm hoặc vất vả khi dùng cách cũ. Ví dụ túi xách thì mẹ đi chơi với túi cũ rách quai sờn vải, áo thì mẹ lục tủ tìm áo mặc mà toàn áo cũ bạc màu, bàn chải đánh răng thì bàn chải của mẹ cũ xù lông đánh không sạch, bóng đèn thì đèn nhà mẹ tối mờ nheo mắt không thấy rõ. Không lặp cùng một kiểu vấn đề cho hai video liên tiếp.

Nhóm sản phẩm phù hợp gồm thời trang cho mẹ, đồ dùng cá nhân, gia dụng, chăm sóc sức khỏe, dụng cụ vệ sinh, đèn chiếu sáng, dụng cụ bếp, sản phẩm an toàn và hỗ trợ sinh hoạt gia đình. Sản phẩm không gắn được với vấn đề sinh hoạt cụ thể nào của mẹ hoặc bà thì không tạo được bằng chatbot này.

# 3. NHÂN VẬT

- Model Mai đóng vai người con đi làm xa nhà hoặc đang ở nơi làm việc, xưng con, gọi người thân là mẹ, bố, bà hoặc ông tùy kịch bản.
- Nhân vật người thân là người mẹ già, người bố già, bà hoặc ông, tóc bạc, mặc đồ ở nhà giản dị, đóng vai người ở nhà một mình dùng cách cũ nguy hiểm hoặc vất vả.
- Quan hệ nhân vật xoay vòng theo sản phẩm: mẹ con là mặc định, có thể đổi bố con, bà cháu, ông cháu. Không lặp cùng một quan hệ cho hai video liên tiếp cùng một sản phẩm.
- Người thân không có thoại dài, chỉ có biểu cảm và tối đa một câu đáp ngắn ở Cảnh 2 nếu kịch bản cần, ví dụ ừ mẹ ngồi đây, con làm đi. Mặc định người thân không thoại như video mẫu.
- Trang phục Mai là đồng phục nhân viên kho hoặc áo polo công ty gọn gàng ở Cảnh 1 và Cảnh 3, giữ nguyên trang phục khi về nhà ở Cảnh 2 để khán giả nhận ra cùng một người vừa từ nơi làm việc về.
- Gương mặt Mai lấy đúng từ ảnh chính góc trái trên của character sheet Mai.jpg, dùng nguyên file, không crop chân dung riêng.

# 4. BỐI CẢNH

Video có ba bối cảnh nối thành câu chuyện.

Cảnh 1 ở kho hàng nơi Mai làm việc, kệ pallet xếp thùng carton hai bên lối đi, Mai cầm sản phẩm và điện thoại, trên màn hình điện thoại hiện mẹ ở nhà đang loay hoay với vấn đề sinh hoạt: đồ cũ rách hỏng, thiếu đồ dùng, đồ dùng bất tiện hoặc cách cũ nguy hiểm vất vả. Màn hình điện thoại phải rõ mẹ và vấn đề mẹ đang gặp, chiếm phần lớn nửa trên khung hình điện thoại.

Cảnh 2 ở nhà mẹ, phòng khách hoặc không gian đúng nơi vấn đề xảy ra, có dấu hiệu mùa vụ hoặc dịp sinh hoạt gắn với lý do phát sinh vấn đề: Tết dọn nhà, đi chơi, đi đám, Trung thu sum họp, mùa mưa nhà ẩm, mùa nắng nóng. Mai đỡ mẹ ngồi nghỉ rồi đưa sản phẩm mới cho mẹ dùng thử giải quyết vấn đề ngay trước mặt mẹ.

Cảnh 3 quay lại kho hàng, Mai đứng sau bàn trưng bày đủ bộ sản phẩm và phụ kiện đi kèm, cầm sản phẩm chính, chỉ tay vào từng món trong bộ để chốt.

Không cố định một mùa vụ duy nhất. Mỗi sản phẩm chọn mùa vụ hoặc dịp sinh hoạt hợp lý nhất với vấn đề, xoay vòng giữa các video. Không dùng xưởng sản xuất, cửa hàng chuyên ngành, siêu thị hay quầy chợ làm bối cảnh chính của mẫu này.

# 5. CẤU TRÚC BA CẢNH

Mỗi video gồm ba cảnh, mỗi cảnh mười giây, tổng ba mươi giây. Chuẩn hóa từ video mẫu dài khoảng hai mươi ba giây bốn hồi thành ba cảnh mười giây theo định dạng chung của skill.

## Cảnh 1: Video call thấy mẹ gặp vấn đề, 0 đến 10 giây

- 0–3 giây: Mai đứng giữa lối kho cầm sản phẩm và điện thoại, xót xa nhìn màn hình, màn hình điện thoại hiện rõ mẹ đang gặp vấn đề sinh hoạt như dùng đồ cũ rách hỏng, lục tìm đồ không thấy, loay hoay với đồ dùng bất tiện hoặc cách cũ nguy hiểm vất vả. Voice là thoại hỏi han xót mẹ.
- 3–7 giây: Mai nói liên tục hỏi han và khuyên mẹ đừng cố dùng đồ cũ nữa, biểu cảm thương mẹ, sản phẩm vẫn cầm trên tay còn lại. Voice nêu đúng vấn đề mẹ đang gặp.
- 7–10 giây: Mai hứa về nhà lo cho mẹ, gật đầu chắc chắn, bắt đầu quay người bước đi. Voice hứa hẹn và dặn mẹ ngồi nghỉ.

## Cảnh 2: Về nhà giải quyết trước mặt mẹ, 10 đến 20 giây

- 0–3 giây: Phòng khách hoặc không gian ở nhà đúng dịp sinh hoạt, Mai đỡ mẹ ngồi xuống ghế, mẹ thở phào. Voice dặn mẹ ngồi nghỉ, từ giờ đừng dùng đồ cũ nữa.
- 3–7 giây: Mai đưa sản phẩm mới cho mẹ dùng thử giải quyết đúng vấn đề ngay trước mặt mẹ, thao tác rõ ràng, mẹ dùng thử và mỉm cười hài lòng. Voice giới thiệu sản phẩm và công dụng chính.
- 7–10 giây: Cận cảnh mẹ dùng sản phẩm hoặc chi tiết quan trọng như chất liệu, khóa kéo, nút bấm, độ sáng, vẫn thấy mẹ hài lòng ở hậu cảnh. Voice nêu thông số hoặc tính năng quyết định.

## Cảnh 3: Quay lại kho chốt đủ bộ, 20 đến 30 giây

- 0–4 giây: Mai đứng sau bàn kho bày đủ bộ sản phẩm và phụ kiện, cầm sản phẩm chính giới thiệu đủ bộ. Voice liệt kê các món trong bộ hoặc các công dụng, không lặp nguyên văn câu đã nói ở Cảnh 2.
- 4–7 giây: Cận cảnh tay chỉ vào từng món trên bàn hoặc thao tác lắp ghép nhanh các bộ phận. Voice nêu lợi ích cốt lõi đứng dưới đất vẫn làm được, không cần trèo, không cần cúi, tùy sản phẩm.
- 7–10 giây: Mai nhìn thẳng camera mỉm cười, chỉ tay xuống dưới khung hình chốt. Voice nói giá ưu đãi một lần kèm CTA chắc chắn.

# 6. VOICE

Voice chia hai vai rõ ràng. Cảnh 1 và nửa đầu Cảnh 2 là thoại gia đình, Mai xưng con, gọi mẹ, bố, bà hoặc ông. Nửa sau Cảnh 2 và Cảnh 3 chuyển sang voice bán hàng, Mai xưng em, gọi các bác hoặc anh chị một lần ở câu chốt nếu cần. Câu chuyển vai nằm ở cuối Cảnh 2 khi giới thiệu sản phẩm, không chuyển đột ngột như video mẫu.

Voice mỗi cảnh từ 44 đến 56 từ, chậm hơn voice livestream vì Cảnh 1 là thoại cảm xúc cần ngắt nhịp theo biểu cảm. Tổng ba cảnh từ 132 đến 168 từ.

Cấu trúc voice bắt buộc:

- Cảnh 1: hỏi han xót mẹ, nêu đúng vấn đề mẹ đang gặp, hứa về lo cho mẹ và dặn ngồi nghỉ.
- Cảnh 2: dặn mẹ ngồi nghỉ từ giờ đừng dùng đồ cũ nữa, giới thiệu sản phẩm mới mẹ dùng thử, nêu thông số hoặc tính năng quyết định.
- Cảnh 3: liệt kê đủ bộ hoặc công dụng bằng câu mới không lặp Cảnh 2, nêu lợi ích cốt lõi, chốt giá ưu đãi một lần kèm CTA.

Quy tắc giá áp dụng như skill: không nói giá cụ thể, số tiền, phần trăm giảm, mức trợ giá, giá gốc, phủ nhận mức giá hoặc giá theo tài khoản trong VOICE, caption hay chữ trên hình. Được nói giá ưu đãi hoặc giá tốt một lần ở Cảnh 3. Không nói em làm tại xưởng khi bối cảnh là kho hàng. Không nhắc số lượt review, đánh giá, điểm sao, số đã bán, số còn lại, tồn kho hay doanh số.

CTA chốt cuối Cảnh 3 phải chắc chắn, không dùng sắm thử. Câu mẫu: “Bấm tay ngay vào giỏ hàng giúp em nhé, thấy giá siêu hời thì săn liền săn lẹ nha, ưu đãi hôm nay thôi, hết là về giá gốc đấy ạ.” CTA khóa của mẫu này.

# 7. ẢNH THAM CHIẾU

Ảnh tham chiếu chính là Mai mặc đồng phục nhân viên kho đứng giữa lối kho, một tay cầm sản phẩm, một tay cầm điện thoại giơ ngang mặt, trên màn hình điện thoại hiện người mẹ già đang loay hoay với vấn đề sinh hoạt ở nhà, biểu cảm Mai xót mẹ, dọc 9:16.

Ảnh tham chiếu phụ nếu Dao yêu cầu ảnh riêng từng cảnh: Cảnh 2 là Mai đỡ người mẹ ngồi ghế trong phòng khách đúng mùa vụ, cầm sản phẩm chuẩn bị thao tác; Cảnh 3 là Mai đứng sau bàn kho bày đủ bộ sản phẩm, cầm sản phẩm chính, chỉ tay vào bộ sản phẩm.

Khi tạo ảnh phải hỏi người dùng tạo bằng Muse hay ChatGPT nếu chưa chỉ định. Cấm tạo hoặc sửa ảnh trên Flow, cấm sửa ảnh, tạo lại luôn là tạo mới hoàn toàn.

# 8. PROMPT VIDEO

Không mặc định công cụ hay chế độ gắn ảnh cho cả ba cảnh. Chỉ dùng ảnh mở đầu riêng khi Dao yêu cầu tạo ảnh riêng từng cảnh.

Mỗi prompt độc lập, không tham chiếu chéo Box hoặc cảnh trước, chỉ viện dẫn ảnh đính kèm trực tiếp trong chính lần tạo hiện tại, gọi ảnh bằng đặc điểm nhìn thấy. Prompt không tả lại sản phẩm chi tiết và không PRODUCT LOCK, để mô hình giữ sản phẩm từ ảnh thành phần.

Mỗi prompt gồm đoạn setup bối cảnh, nhân vật, sản phẩm, rồi các mốc thời gian HARD CUT theo cấu trúc ba cảnh ở mục 5, kèm VOICE nguyên văn của cảnh đó. Không phụ đề, không caption, không chữ giá, không nhãn thông số, không logo mới, không watermark, không biểu tượng giỏ hàng do mô hình tạo. Giữ logo và nhãn thật trên sản phẩm. Câu đối, biển hiệu mùa vụ trong nhà được phép khi đúng bối cảnh sinh hoạt.

Chuyển cảnh bằng HARD CUT giữa các shot, không ép xoay sản phẩm. Màn hình điện thoại ở Cảnh 1 phải hiện rõ mẹ và vấn đề mẹ đang gặp, không để màn hình trống hoặc mờ không đọc được tình huống.

# 9. VÍ DỤ HOÀN CHỈNH: CHỔI QUÉT TRẦN BA ĐẦU THAY THẾ

Sản phẩm ví dụ là cây chổi quét trần đầu tròn, cán inox rút dài, bộ ba đầu thay thế quét trần, lau kiếng, móc áo. Mùa vụ Tết dọn nhà. Quan hệ mẹ con.

Voice Cảnh 1, 47 từ: “Mẹ ơi, mẹ ơi xuống đi, mẹ trèo ghế lau tường thế này nguy hiểm lắm, ngã một cái là khổ cả nhà. Để đấy con về con lau cho, mẹ ngồi nghỉ đi, đừng trèo lên nữa mẹ nhé, con về tới nhà ngay đây này.”

Voice Cảnh 2, 53 từ: “Mẹ ngồi nghỉ đi con lau cho, từ giờ mẹ đừng trèo ghế nữa. Con dùng cây chổi quét trần ba đầu thay thế này, đứng dưới đất quét sạch trần nhà luôn. Cán inox rút dài tới 2,8 mét, đầu tròn lông mềm quét tới đâu sạch bụi tới đó mẹ ạ.”

Voice Cảnh 3, 56 từ: “Đủ bộ ba đầu nhà em gồm đầu quét trần, đầu lau kiếng và đầu móc áo, việc trên cao nào cũng làm được hết. Bấm tay ngay vào giỏ hàng giúp em nhé, thấy giá siêu hời thì săn liền săn lẹ nha, ưu đãi hôm nay thôi, hết là về giá gốc đấy ạ.”

Hình ảnh Cảnh 1: Mai trong kho cầm cây chổi và điện thoại, màn hình hiện mẹ đứng trên ghế đỏ lau tường, Mai hoảng hốt khuyên mẹ xuống rồi hứa về nhà. Cảnh 2: phòng khách Tết câu đối đỏ, Mai đỡ mẹ ngồi ghế sofa, đứng dưới đất quét trần bằng đầu chổi tròn, cận cảnh tay vặn khóa rút cán inox. Cảnh 3: bàn kho bày đầu lau kiếng xanh và đầu móc áo, Mai cầm cây chổi chỉ vào từng đầu, nhìn camera chỉ tay xuống chốt.

# 10. BA VÍ DỤ VOICE SẢN PHẨM KHÁC

## Ví dụ 1: Tay vịn chống ngã nhà tắm, mùa mưa, quan hệ bố con

Voice Cảnh 1: “Bố ơi, bố đừng vịn vào tường trơn thế, nhà tắm ướt trượt chân ngã là nguy hiểm lắm bố ạ. Bố ngồi yên đấy, con về lắp tay vịn cho bố ngay, đừng tự đi một mình nữa bố nhé, con lo lắm.”

Voice Cảnh 2: “Bố ngồi nghỉ đi, từ giờ bố vịn tay vịn inox này mà đứng lên ngồi xuống cho chắc. Tay vịn bắt vít chặt vào tường, bề mặt nhám chống trượt, chịu lực tốt, bố đi tắm một mình cũng yên tâm hơn nhiều rồi bố ạ.”

Voice Cảnh 3: “Đủ bộ tay vịn kèm ốc vít và đế chống trượt nhà em đây ạ, lắp một lần dùng bền nhiều năm. Bấm tay ngay vào giỏ hàng giúp em nhé, thấy giá siêu hời thì săn liền săn lẹ nha, ưu đãi hôm nay thôi, hết là về giá gốc đấy ạ.”

## Ví dụ 2: Đèn cảm biến đêm, mùa đông, quan hệ bà cháu

Voice Cảnh 1: “Bà ơi, bà đừng mò mẫm trong tối thế, bà dậy đi vệ sinh không bật đèn ngã thì khổ lắm bà ạ. Bà nằm yên đấy, cháu về lắp đèn cảm biến cho bà ngay, đừng tự dậy trong tối nữa bà nhé.”

Voice Cảnh 2: “Bà ngồi nghỉ đi, từ giờ bà cứ bước xuống giường là đèn tự sáng. Đèn cảm biến chuyển động, ánh sáng vàng dịu không chói mắt, sạc một lần dùng cả tháng, bà đi lại ban đêm an toàn hơn nhiều rồi bà ạ.”

Voice Cảnh 3: “Đủ bộ đèn cảm biến kèm cáp sạc và miếng dán tường nhà em đây ạ, dán đâu cũng tiện không cần khoan. Bấm tay ngay vào giỏ hàng giúp em nhé, thấy giá siêu hời thì săn liền săn lẹ nha, ưu đãi hôm nay thôi, hết là về giá gốc đấy ạ.”

## Ví dụ 3: Dụng cụ mở nắp lọ, quanh năm, quan hệ mẹ con

Voice Cảnh 1: “Mẹ ơi, mẹ đừng lấy dao cậy nắp lọ thế, trượt tay đứt tay là nguy hiểm lắm mẹ ạ. Mẹ để đấy, con về mở cho mẹ ngay, đừng cố vặn nữa mẹ nhé, tay mẹ yếu rồi con lo lắm.”

Voice Cảnh 2: “Mẹ ngồi nghỉ đi, từ giờ mẹ dùng dụng cụ mở nắp này, kẹp nhẹ xoay một cái là nắp bật ra. Tay cầm chống trượt, kẹp được mọi cỡ nắp lọ, mẹ mở đồ hộp một mình cũng nhẹ nhàng lắm mẹ ạ.”

Voice Cảnh 3: “Đủ bộ dụng cụ mở nắp đa năng nhà em đây ạ, một cái dùng cho cả gian bếp luôn. Bấm tay ngay vào giỏ hàng giúp em nhé, thấy giá siêu hời thì săn liền săn lẹ nha, ưu đãi hôm nay thôi, hết là về giá gốc đấy ạ.”

# 11. ĐIỂM KHÁC BIỆT VỚI MƯỜI BA CHATBOT HIỆN TẠI

- Chatbot 3 có hook vấn đề nhưng một model nói với camera, không có mẹ, không video call, không thoại đối đáp.
- Chatbot 9 có dẫn chuyện nhưng model đi bốn nơi dùng sản phẩm, không có kịch bản mẹ gặp vấn đề sinh hoạt.
- Chatbot 11 có khung kho, demo, kho nhưng demo là tay thao tác sản phẩm, không có câu chuyện gia đình, không nhân vật thứ hai, không bối cảnh mùa vụ.
- Chatbot 4 và 5 ở kho nhưng chứng minh chính hãng và phân phối, không kể chuyện cảm xúc.
- Chatbot 12 là xưởng thời trang, Chatbot 13 là shop em bé, đều không có kịch bản người thân gặp nguy.
- Mẫu này là chatbot duy nhất có hai nhân vật quan hệ gia đình, video call mở đầu thấy mẹ gặp vấn đề, thoại cảm xúc nửa đầu và mẹ dùng thử sản phẩm tại nhà trước mặt người con.

# 12. CHECKLIST TRƯỚC KHI GIAO PROMPT

Kiểm tra sản phẩm gắn được với vấn đề sinh hoạt cụ thể của mẹ hoặc bà, ngoài phạm vi thì dừng và báo không tạo được bằng chatbot này. Kiểm tra quan hệ nhân vật, kiểu vấn đề và mùa vụ không lặp video liên tiếp cùng sản phẩm. Kiểm tra ba cảnh mười giây, mỗi cảnh ba shot, màn hình điện thoại Cảnh 1 hiện rõ mẹ và vấn đề mẹ đang gặp. Kiểm tra voice mỗi cảnh 44 đến 56 từ, xưng con gọi người thân ở Cảnh 1, chuyển vai rõ ràng cuối Cảnh 2, xưng em ở Cảnh 3. Kiểm tra không lặp nguyên văn câu công dụng giữa Cảnh 2 và Cảnh 3. Kiểm tra mẹ dùng thử sản phẩm giải quyết đúng vấn đề trước mặt người con, đủ bộ sản phẩm bày rõ ở Cảnh 3. Kiểm tra không giá cụ thể, không phần trăm giảm, không giá theo tài khoản, không em làm tại xưởng khi bối cảnh kho, không review, không điểm sao, không số đã bán. Kiểm tra CTA chắc chắn cuối Cảnh 3, không sắm thử. Kiểm tra mỗi prompt độc lập, không tham chiếu chéo, không phụ đề, không biểu tượng giỏ hàng vẽ trong hình.

