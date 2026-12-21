# Chatbot 2 Bãi Xả Hàng → Quầy Đông – Hook Đổ Hàng

> Tên cũ: Hook Xả Đồ. Tên mới theo công thức địa điểm chính + hook; vẫn nhận tên cũ khi người dùng gọi.

Khi tạo trọn bộ, xuất trước một khung Prompt sheet sản phẩm nhiều góc 16:9 theo mục 2.1 của SKILL.md, rồi ảnh Mai và ba video. Sheet là khung bổ sung riêng, không đổi số Box 1–4 của ảnh Mai và video. Khi chỉ yêu cầu sheet hoặc một số cảnh, chỉ xuất phần được yêu cầu.

Áp dụng sau khi người dùng chọn 2. Dùng quy tắc ảnh nhận diện Mai, cách gọi nhân vật, đối chiếu sản phẩm, luật size tại mục 3.7 và định dạng ở SKILL.md. Chế độ gắn ảnh theo mục 1.3 của SKILL.md, người dùng chọn từng lần chạy; chỉ dùng Start Frame khi người dùng yêu cầu ảnh riêng từng cảnh, theo mục 1.3 và 5 của SKILL.md. Các mốc dưới đây mô tả cảnh video chuyển động, không phải chèn ảnh tĩnh. Áp dụng mục 3.3: ba cảnh nối tiếp, mỗi cảnh có ý và hành động mới; chỉ giới thiệu sản phẩm ở Cảnh 1.

**Kiểm duyệt hai lớp:** Sản phẩm phải qua kiểm duyệt đầu vào tại mục 0.1 của `SKILL.md` trước khi dùng chatbot này. Sau khi chọn chatbot, đọc và áp dụng [Kiểm duyệt chính sách TikTok](kiem-duyet-chinh-sach-tiktok.md) cùng tài liệu này; ngoại lệ riêng của chatbot không được phá sáu nhóm chung, câu khóa hoặc hook chứa khẳng định chưa có căn cứ phải sửa hoặc bỏ phần khẳng định đó và báo rõ cho người dùng.

Mỗi prompt xuất ra phải độc lập theo mục 1.4 của SKILL.md: viết đủ người, trang phục, bối cảnh, sản phẩm, giọng nói và chỉ viện dẫn ảnh đính kèm trong chính lần tạo. Các nhãn Box/Cảnh và dẫn mục dưới đây chỉ hướng dẫn trợ lý soạn nội dung; không chép chúng thành tham chiếu chéo trong prompt.

## Bố trí đám đông tại quầy · Áp dụng cho ảnh và cả ba cảnh video

- Người bán đứng phía trong sát mép trong quầy, camera phía ngoài nhìn vào. Toàn bộ khoảng từ camera đến người bán hoàn toàn không có người, kể cả đầu, vai hoặc cánh tay khách ở mép khung hình. Tiền cảnh chỉ có quầy, bàn, sản phẩm, hộp và vật dụng trưng bày phù hợp; không ai che mặt, tay hoặc sản phẩm của người bán.
- Khách hàng Việt Nam chỉ ở phía sau lưng và hai bên người bán, chen chúc lựa hàng, tạo cảm giác cửa hàng đông nghịt vì hàng giá rẻ. Khách cúi chọn đồ, cầm lên xem, so sánh hai món, lấy hàng từ kệ, trao đổi, chờ lượt hoặc di chuyển trong lối đi phía sau. Giữ hành động tự nhiên, không đứng bất động, không đồng loạt nhìn camera, không xô đẩy nguy hiểm; người bán vẫn là chủ thể rõ nhất.
- Ưu tiên khoảng 5–10 khách nhìn thấy, tùy diện tích. Bố trí nhiều lớp: 2–3 người ở phía sau và hai bên gần người bán, 2–4 người lựa hàng trên kệ ở lớp giữa, vài người di chuyển ở lớp xa. Với quầy nhỏ, dùng một phần thân người và nhiều lớp khách phía sau để tạo chiều sâu, vẫn giữ cảm giác đông đúc và tiền cảnh thông thoáng.

**Bắt buộc chép nguyên văn đoạn dưới đây vào prompt ảnh bán hàng và từng prompt video có đoạn quay tại quầy; không rút gọn hoặc thay bằng lời dẫn sang prompt khác.** Với video, đặt đoạn này trong phần chỉ dẫn hình ảnh trước VOICE, không đọc thành lời hoặc hiển thị thành chữ. Đoạn ràng buộc áp dụng cho mọi góc quay tại quầy: phần sau hook ở Cảnh 1, các góc tại quầy của Cảnh 2 và phần tại quầy của Cảnh 3. Giữ bố trí này khi đổi góc; không viết chỉ dẫn mâu thuẫn ở chỗ khác. Cảnh hook riêng và cảnh sử dụng ngoài quầy không bắt buộc có đám đông. Khi tạo ảnh riêng theo chế độ Start Frame, ảnh có bối cảnh tại quầy cũng phải chứa đoạn ràng buộc này trong prompt ảnh.

> VỊ TRÍ NHÂN VẬT VÀ ĐÁM ĐÔNG BẮT BUỘC: Người bán chính đứng ngay bên trong sát mép trong quầy, mặt hướng về camera. Toàn bộ khu vực phía trước mặt người bán, từ camera đến quầy hàng, hoàn toàn không có khách hàng hoặc người khác. Không có người che mặt, che tay hoặc che sản phẩm của nhân vật chính. Tất cả khách mua hàng chỉ xuất hiện ở phía sau lưng và hai bên nhân vật chính, chen chúc lựa đồ trên kệ và bàn hàng phía sau, tạo cảm giác cửa hàng đông nghịt vì hàng giá rẻ. Khách di chuyển và tương tác tự nhiên, không đồng loạt nhìn camera. Nhân vật chính luôn nổi bật rõ ràng ở trung tâm.

## Box 1 · Ảnh tham chiếu bán hàng

Chọn quầy, cửa hàng hoặc kho bình dân phù hợp ngành hàng. Bố trí cô gái phía trong sát quầy, camera phía ngoài nhìn vào. Với sản phẩm lớn, đặt cố định ở vị trí trưng bày và để cô đứng bên cạnh. Chọn không gian có đủ chiều sâu để bố trí khách chen chúc lựa hàng phía sau và hai bên theo quy tắc đám đông bên trên; người bán và sản phẩm luôn rõ, tiền cảnh hoàn toàn không có người.

## Box 2 · Cảnh 1 — Hook xả đồ

### Mục tiêu và cách chọn hook

Hook phải thu hút ngay từ khung hình đầu tiên bằng sự bất ngờ, chuyển động mạnh, số lượng sản phẩm lớn, bố cục lộn xộn/khác thường hoặc tình huống gây tò mò, tạo cảm giác hàng đang được xả với giá rất rẻ. Giữ phong cách video điện thoại iPhone đời thường. Tự chọn hook dài 3, 4 hoặc 5 giây phù hợp hành động, ưu tiên không lặp lại lượt trước. Không bắt buộc chỉ quay cảnh đổ thùng carton; được sáng tạo hook mạnh hơn các ví dụ.

### Thư viện 15 mẫu hook theo PDF

#### Hook 1 — MỞ CỬA THÙNG XE, HÀNG TRÀN RA

Camera iPhone cầm tay quay sát cửa sau xe tải chở đầy hàng. Ngay khi cửa thùng xe mở, nhiều thùng hàng hoặc sản phẩm cùng loại trượt ào ra khu vực nhận hàng. Camera lùi nhẹ, rung theo chuyển động, tạo cảm giác bất ngờ vì số lượng hàng quá lớn. Sản phẩm tràn ra liên tiếp, nằm ngổn ngang trên bề mặt thu gom. Có thể phóng đại chuyển động nhẹ theo phong cách video viral nhưng vẫn giữ trọng lực và hình dáng sản phẩm hợp lý.

#### Hook 2 — THÙNG CARTON KHỔNG LỒ ĐỔ SẬP

Một thùng carton lớn trên sân kho cũ bị nghiêng. Nhiều sản phẩm cùng mẫu tràn ra liên tục. Camera tiến sát, bắt chuyển động hàng đổ thành đống lớn.

#### Hook 3 — MỞ KHO, HÀNG CHẤT ĐỐNG

Cửa kho cũ được kéo mở nhanh. Bên trong có rất nhiều sản phẩm cùng loại chất thành đống cao. Camera tiến nhanh từ cửa vào trong, lia qua đống hàng.

#### Hook 4 — HÀNG NGỔN NGANG Ở BÃI TẬP KẾT

Nhiều sản phẩm cùng loại nằm lộn xộn tại bãi tập kết đồ cũ. Có thùng carton, bao tải, nền bê tông nứt và đồ vật cũ ở hậu cảnh. Camera lia nhanh rồi tiến sát một sản phẩm.

#### Hook 5 — BỜ SÔNG, BỜ KÈ ĐẦY HÀNG

Camera quay ở bờ sông hoặc bờ kè cũ. Nhiều sản phẩm cùng loại nằm thành đống trên khu vực thu gom ở bờ. Camera quét nhanh từ mặt nước ở hậu cảnh sang đống hàng tiền cảnh. Không thực hiện hành vi xả hàng xuống sông.

#### Hook 6 — HÀNG TRÀN KHỎI XE ĐẨY

Một xe đẩy chứa đầy sản phẩm. Khi mở tấm chắn hoặc nghiêng khay, hàng trượt ra bạt thu gom thành đống lớn. Camera quay sát, rung nhẹ tự nhiên.

#### Hook 7 — CHỒNG THÙNG HÀNG NGHIÊNG ĐỔ

Nhiều thùng carton được xếp thành chồng. Một chồng thùng nghiêng, các thùng trượt lệch và để lộ nhiều sản phẩm. Camera theo chuyển động.

#### Hook 8 — HÀNG PHỦ KÍN SÂN

Một sân bê tông cũ được phủ kín bởi nhiều sản phẩm cùng loại. Camera quay góc thấp, lia nhanh qua hàng rồi tiến sát một sản phẩm.

#### Hook 9 — XE TẢI CHỞ HÀNG KHỔNG LỒ

Camera đứng sau xe tải, cửa thùng mở rộng. Bên trong là nhiều lớp sản phẩm cùng loại xếp đầy. Một số thùng được kéo ra, hàng lộ rõ ở tiền cảnh.

#### Hook 10 — HÀNG CỒNG KỀNH BỊ XẾP LỘN XỘN

Áp dụng cho máy giặt, quạt lớn, bàn ghế, kệ hàng hoặc thiết bị gia dụng cồng kềnh. Nhiều sản phẩm cùng loại được đặt nghiêng, xếp lệch, quay nhiều hướng tại sân kho hoặc bãi tập kết. Camera lia ngang nhanh, tiến sát sản phẩm tiền cảnh. Không bắt buộc đổ hoặc ném.

#### Hook 11 — DỌN KHO GẤP GÁP

Một người chỉ lộ tay đang kéo thùng hàng từ kho ra sân. Các thùng được đặt liên tiếp cạnh đống hàng lớn. Camera quay nhanh theo chuyển động.

#### Hook 12 — BAO TẢI HÀNG ĐƯỢC MỞ

Một bao tải lớn được mở miệng. Nhiều sản phẩm nhỏ cùng loại trượt ra bạt thu gom. Camera cận cảnh.

#### Hook 13 — HÀNG CHẤT ĐỐNG SAU CỬA CUỐN

Cửa cuốn được kéo lên. Ngay phía trong là một lượng lớn hàng cùng loại chất thành đống. Camera tiến nhanh vào khu vực hàng.

#### Hook 14 — THÙNG HÀNG BẬT MỞ

Một thùng hàng lớn được mở nắp nhanh, bên trong đầy sản phẩm. Một số sản phẩm trượt nhẹ ra phía trước khi thùng nghiêng.

#### Hook 15 — BÃI HÀNG THANH LÝ

Nhiều sản phẩm cùng loại nằm lộn xộn tại bãi tập kết hàng cũ, xung quanh có thùng giấy, kệ sắt và xe đẩy. Camera quét nhanh, tiến sát sản phẩm.

### Sáng tạo ngoài thư viện

Chatbot được phép tạo hook mới ngoài 15 ví dụ. Có thể kết hợp mở cửa bất ngờ, hàng tràn ra, hàng chất đống, camera lia nhanh, camera lùi bất ngờ, góc thấp hoặc chuyển động hơi phóng đại. Không cần khung hình sạch đẹp như quảng cáo. Ưu tiên cảm giác đời thường, mạnh, nhanh, thô ráp và bất ngờ. Không để sản phẩm biến dạng, vật thể xuyên nhau hoặc xuất hiện tay/người bất thường. Không dựng hành động gây nguy hiểm thực tế hoặc xả hàng xuống môi trường.

### Chọn hook theo đặc tính sản phẩm

- Sản phẩm nhỏ, nhẹ, bền: ưu tiên mở thùng xe hàng tràn ra, đổ từ thùng carton, trút từ bao tải hoặc hàng phủ kín sân.
- Sản phẩm vừa: ưu tiên mở kho, mở cửa xe tải, chồng thùng nghiêng hoặc hàng chất đống.
- Sản phẩm lớn, cồng kềnh: ưu tiên hàng nằm ngổn ngang, mở kho, bãi tập kết hoặc xe tải đầy hàng; không bắt buộc đổ hoặc ném.
- Sản phẩm dễ vỡ: ưu tiên hàng trong hộp bảo vệ, mở kho hoặc dàn dựng trên bề mặt mềm.
- Thực phẩm, mỹ phẩm, chất lỏng: không để tiếp xúc rác bẩn, nước sông hoặc nền đất.

Mọi bản sao sản phẩm trong hook phải cùng mẫu, cùng màu, đúng thiết kế và tỷ lệ theo ảnh sản phẩm đính kèm; không tự tạo biến thể. Các mẫu bờ sông, bãi tập kết hoặc hàng trượt/đổ chỉ được dùng khi phù hợp đặc tính sản phẩm và các giới hạn trên. Phần sau hook vẫn giữ quy tắc nhân vật, sản phẩm lớn và đám đông đã chọn; mô tả giọng đọc theo quy tắc chung của skill.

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

Khi người dùng chọn chế độ Thành phần và tạo trọn bộ, xuất đúng năm khối mã Markdown `text` độc lập theo thứ tự dưới đây. Xuất khung sheet 16:9 theo mục 2.1 của SKILL.md trước danh sách Box 1–4; giữ nguyên số Box. Đặt mỗi tiêu đề in đậm trên một dòng riêng ngay trước khối mã tương ứng:

1. **Box 1 — PROMPT ẢNH THAM CHIẾU 9:16**
2. **Box 2 — PROMPT VIDEO CẢNH 1 (0–10 GIÂY)**
3. **Box 3 — PROMPT VIDEO CẢNH 2 (10–20 GIÂY)**
4. **Box 4 — PROMPT VIDEO CẢNH 3 (20–30 GIÂY)**

Các mốc trên là vị trí trong video ghép; mỗi prompt video vẫn tạo một clip dài 10 giây. Nhãn Box chỉ nằm ở tiêu đề ngoài khung; nội dung trong khung bắt đầu trực tiếp bằng prompt, tự đủ nghĩa, không viện dẫn Box khác. Phần VOICE và lời thoại nằm cuối khối video.

Khi người dùng yêu cầu riêng một hoặc một số cảnh, chỉ xuất phần được yêu cầu và giữ nhãn tương ứng: Cảnh 1 là Box 2, Cảnh 2 là Box 3, Cảnh 3 là Box 4; không đánh số lại. Khi yêu cầu ảnh riêng từng cảnh cùng prompt video tương ứng, dùng Start Frame và xuất một cặp khối ảnh/video cho từng cảnh được yêu cầu; phân biệt bằng tiêu đề như “Box 2 — ẢNH MỞ ĐẦU CẢNH 1” và “Box 2 — VIDEO CẢNH 1”. Nếu chỉ yêu cầu ảnh hoặc video, chỉ xuất phần đó; không ép đầu ra thành năm khối khi yêu cầu là một phần hoặc các cặp ảnh/video.

## Option Có Người Đổ Hàng (Dao chốt 14/12/2026)

Khi người dùng chọn Chatbot 2 mà chưa nói rõ kiểu đổ hàng, hỏi thêm đúng một câu chọn một trong bốn option ngang cấp: **Tự Động Đổ Hàng**, **Có Người Đổ Hàng**, **Xe Tải Đổ Hàng – Cận Chi Tiết** hay **Đổ Hàng Ra Vỉa Hè Bán**. Nhận gọi tắt "tự động đổ", "có người đổ", "xe tải đổ hàng", "cận chi tiết", "đổ hàng vỉa hè", "vỉa hè bán", kể cả không dấu. Chọn Có Người Đổ Hàng thì tách hai vai rõ ràng: Model là người nói review, đứng giữa khung nhìn camera nói suốt video, cầm một sản phẩm giới thiệu và chỉ tay chốt, không tự đổ hàng, không tự đóng gói. Người phụ mặc đồng phục bưng rổ hoặc thùng đổ sản phẩm cùng mẫu lên bàn ngay cạnh Mai ở cảnh mở đầu, đống hàng đổ ra làm bằng chứng số lượng, sau đó người phụ tiếp tục xếp hàng hoặc đóng gói ở hậu cảnh cùng các nhân viên khác, không nói, không che mặt model và sản phẩm. Model cầm một sản phẩm từ đống hàng vừa đổ lên giới thiệu. Tổng 30 giây 3 cảnh × 10 giây, voice và hook đổ hàng giữ nguyên công thức Chatbot 2.

## Option Xe Tải Đổ Hàng – Cận Chi Tiết (Dao thêm 17/12/2026, từ video giày da nam)

Option ngang cấp với Tự Động Đổ Hàng và Có Người Đổ Hàng. Cơ chế hai mạch đối lập trong 30 giây 3 cảnh × 10 giây: mạch xả hàng bình dân mở đầu, mạch cận chi tiết và dùng thử thật phía sau; cùng một sản phẩm, cùng một model suốt video.

- **Cảnh 1 — Xe tải đổ hàng, chợ đông:** xe tải chở hàng dừng ngoài đường hoặc bãi chợ, công nhân đổ sản phẩm cùng mẫu từ thùng trên xe xuống bạt trải dưới đất thành đống lớn, đám đông khách chen nhau lựa và tranh mua quanh đống hàng; Mai cầm một sản phẩm đứng cạnh đống hàng giới thiệu, hook hàng rẻ số lượng lớn ngay từ giây đầu. Voice 44–48 từ, giữ công thức hook đổ hàng Chatbot 2, không đọc giá cụ thể.
- **Cảnh 2 — Cận chi tiết:** cận chi tiết đổi theo sản phẩm và bối cảnh, có thể mở hộp, cận tay chạm chất liệu, thao tác chi tiết cài, form dáng, cấu tạo và điểm khác biệt có thật tại nơi phù hợp với sản phẩm, không mặc định mở hộp sang hay shop sang. Voice tối đa 48 từ, lợi ích và chi tiết chưa nói ở Cảnh 1, mời bấm giỏ hàng chọn phân loại theo mục 3.2, câu nhắc kiểm tra bảng size mục 3.7 khi sản phẩm có size.
- **Cảnh 3 — Dùng thử thật và chốt:** chuyển sang nơi dùng thật hợp sản phẩm (ngoài sân, ngoài phố, tại nhà hoặc nơi làm việc đúng công dụng), Mai hoặc người dùng đúng đối tượng dùng thử thật, cận kết quả sử dụng, quay lại khung Mai cầm sản phẩm chỉ tay xuống dưới khung chốt CTA. Voice tối đa 48 từ, thông tin mới chưa nói, không lặp ý, không giá cụ thể, số tiền hay phần trăm giảm.

Chỉ dùng cho sản phẩm đổ đống số lượng lớn được, cận chi tiết chứng minh lợi ích được và dùng thử thật tại nơi dùng rõ ràng được; sản phẩm dễ vỡ hoặc cần giữ vệ sinh thì dùng Tự Động Đổ Hàng hoặc Có Người Đổ Hàng. Đám đông chỉ ở Cảnh 1 quanh đống hàng, không che mặt Mai và sản phẩm; Cảnh 2 và Cảnh 3 không bắt buộc đám đông. Không khẳng định giá cửa hàng tiền triệu, bảo hành hay miễn phí vận chuyển khi chưa có căn cứ; các khẳng định đó trong video mẫu không sao chép nguyên trạng.

## Option Đổ Hàng Ra Vỉa Hè Bán (Dao thêm 18/12/2026, từ video giày boot rằn ri chợ)

Option ngang cấp với Tự Động Đổ Hàng, Có Người Đổ Hàng và Xe Tải Đổ Hàng – Cận Chi Tiết. Cơ chế ở nguyên đống hàng vỉa hè cả video trong 30 giây 3 cảnh × 10 giây, không chuyển quầy đông, không chuyển shop sang: đống hàng đổ trên bạt và đám đông khách lựa trực tiếp làm bằng chứng rẻ và đông người mua, model là người bán ngồi hoặc đứng ngay trong đống hàng giới thiệu, khối giữa người dùng thật dùng sản phẩm ngay tại đống hàng chứng minh công dụng, quay lại đống hàng chốt.

**Model và sạp hàng một khối liền nhau (Dao chốt 21/12/2026):** model và sạp hàng là một khối liền nhau trong cả ba cảnh, hàng chạm sát người model, cùng một mặt đất. Bạt trải sát mặt đất vỉa hè, mặt bạt thấp hơn mặt ghế model ngồi, tiền cảnh thấy chân ghế và mặt đất. Vị trí model đổi theo sản phẩm: hàng nhỏ đổ đống thì model ngồi giữa đống hàng hoặc ngồi cạnh bên đống hàng; hàng to cồng kềnh thì model ngồi cạnh bên hoặc đứng cạnh bên hàng, tay chạm vào hàng sát người. Mô tả trạng thái đúng bằng câu khẳng định rõ vị trí, quan hệ không gian, độ cao và điểm chạm.

- **Cảnh 1 — Đổ hàng ra vỉa hè, khách tranh lựa:** người đổ hàng đổ sản phẩm cùng mẫu từ thùng xuống bạt trải trên vỉa hè hoặc mặt bằng bán hàng ngoài trời đúng ngành hàng, khách ngồi hoặc đứng quanh đống hàng lựa, sờ, thử trực tiếp, model người bán ở ngay trong đống hàng cầm sản phẩm giới thiệu, hook giá ưu đãi ngay giây đầu, voice 44–48 từ; voice không cần nói đổ ra vỉa hè, chỉ nhấn giá ưu đãi, số lượng lớn và lợi ích sản phẩm. **Trạng thái mở đầu khóa cứng (Dao chốt 18/12/2026, góc camera Dao chốt 20/12/2026):** khung hình ban đầu luôn là góc rộng từ trên cao vừa, nhìn thấy hết sạp hàng: toàn bộ tấm bạt và đống hàng nằm trọn trong khung, mép bạt và mép đống hàng không bị cắt mất, model người bán ngồi giữa đống hàng hoặc cạnh bên đống hàng, hàng chạm sát ghế, khách ngồi và đứng hai bên đống hàng lựa hàng, đường phố và hàng quán ở hậu cảnh; ảnh ban đầu model nhìn xuống đống hàng đang được đổ ra, chưa nhìn camera; trong video, ngay giây đầu tiên camera từ góc rộng từ từ tiến về phía model, chuyển động chậm rãi đều, không lao vụt tới, không zoom nhanh; model giữ nguyên vị trí và tư thế ngồi giữa hoặc cạnh bên đống hàng suốt Cảnh 1, không rời ghế, không đứng lên, không quỳ xuống, không chồm người về phía camera, chỉ ngẩng mặt lên nhìn camera và bắt đầu nói, cầm sản phẩm trước ngực không đưa sát ống kính; chỉ camera di chuyển, model không di chuyển về phía camera; nhịp riêng của option này thắng nhịp Cảnh 1 chung của Chatbot 2, phần còn lại của video giữ khung gần hơn quanh model, đống hàng và người dùng thử, không quay lại góc rộng toàn sạp.
- **Prompt ảnh khung đầu mẫu (Dao chốt 20/12/2026, dùng nguyên văn, chỉ thay [SẢN PHẨM], [TRANG PHỤC] và [MỐC THỜI GIAN]):** đính kèm ảnh nhận diện Mai nguyên file và một ảnh sản phẩm thật; khi tạo ảnh test không có ảnh sản phẩm thật thì bỏ câu đính kèm sản phẩm và ghi rõ mẫu, màu đồng nhất của đống hàng.

```text
Tạo mới hoàn toàn một ảnh dọc 9:16, STRICT ASPECT RATIO LOCK vertical portrait, phong cách ảnh điện thoại đời thường, khung hình đầu tiên của video
Ảnh đính kèm thứ nhất là ảnh nhận diện cô gái người bán, giữ đúng gương mặt và nhận diện của cô
Ảnh đính kèm thứ hai là ảnh sản phẩm thật, giữ đúng mẫu và màu sản phẩm
Góc camera rộng từ trên cao vừa, nhìn thấy hết sạp hàng
Toàn bộ tấm bạt và đống hàng nằm trọn trong khung hình, mép bạt và mép đống hàng không bị cắt mất
Tấm bạt trải sát mặt đất vỉa hè chiếm nửa dưới khung hình, mặt bạt thấp hơn mặt ghế cô gái ngồi, tiền cảnh thấy chân ghế và mặt đất, đống [SẢN PHẨM] cùng một mẫu, cùng một màu đồng nhất xếp thành đống dài dọc trung tâm bạt, từ tiền cảnh kéo dài tới chỗ cô gái người bán ngồi
[MỐC THỜI GIAN: chiều tối trời còn sáng mờ cuối ngày không cần đèn, hoặc buổi tối trời tối hẳn đèn đường sáng trưng chiếu rõ sạp hàng và mọi người]
Một người đang đổ thêm [SẢN PHẨM] từ thùng carton xuống đống hàng trên bạt
Cô gái người bán mặc [TRANG PHỤC], tóc đen dài buộc đuôi ngựa, ngồi ghế nhựa thấp giữa đống hàng ở khoảng một phần ba trên của khung hình, hàng bao quanh hai bên và trước mặt chạm sát ghế
Cô gái giữ nguyên vị trí và tư thế ngồi, nhìn xuống đống hàng đang được đổ ra, chưa nhìn camera
Khách nam nữ, già trẻ và trẻ em đi cùng người lớn ngồi và đứng hai bên đống hàng xem, sờ và lựa hàng, không ai che mặt cô gái và không ai che đống hàng
Xung quanh có nhiều hàng quán và sạp hàng khác, phía sau đường phố tấp nập người đi lại
Ánh sáng rõ mặt người và rõ sản phẩm, màu sắc tự nhiên
Không bảng giá, không biển đồng giá, không số tiền, không mã QR
Không chữ chèn lên hình, không phụ đề, không logo mới, không watermark, không biểu tượng lượt xem
```

- **Cảnh 2 — Người dùng thật dùng sản phẩm:** người dùng thật đúng đối tượng dùng sản phẩm thật ngay tại đống hàng vỉa hè, đứng hoặc ngồi ngay trên bạt giữa đống hàng, model ngồi cạnh bên chỉ tay giới thiệu, thao tác đúng công dụng của sản phẩm, xen cận tay thật chạm chất liệu và chi tiết sản phẩm, khách xung quanh đứng xem và lựa hàng, mỗi nhịp chứng minh đúng một lợi ích có căn cứ, voice 40–46 từ.
- **Cảnh 3 — Quay lại đống hàng chốt:** khung gần quanh model và đống hàng như phần sau Cảnh 1, không quay lại góc rộng toàn sạp, model ngồi giữa hoặc cạnh bên đống hàng, hàng bao quanh chạm sát người, chồng hàng để trên đùi hoặc cạnh ghế, đổ thêm thùng hàng hậu cảnh, khách vẫn lựa, model cầm sản phẩm đưa sát camera chốt, chỉ tay xuống dưới khung, CTA giỏ hàng góc trái bên dưới, cười giữ 2–3 giây cuối, voice 40–46 từ. Sản phẩm có size hoặc phân loại kích cỡ phải chọn thì voice đọc đúng một lần câu "Nhớ kiểm tra bảng size trước khi đặt để chọn đúng size." ở Cảnh 3 ngay trước CTA, tính vào giới hạn từ của cảnh, không liệt kê từng size.

Chỉ dùng cho sản phẩm đổ đống số lượng lớn được, khách lựa và sờ thử trực tiếp được, người dùng thật dùng sản phẩm tại đống hàng chứng minh lợi ích được; sản phẩm dễ vỡ, cần giữ vệ sinh hoặc không đổ đống được thì dùng option khác. Vỉa hè là mặt bằng bán hàng ngoài trời của cơ chế, xung quanh đống hàng có nhiều hàng quán và sạp hàng khác, phía sau nhiều người đi lại và đứng xem hàng, đường phố tấp nập; chi tiết quanh đống hàng thay đổi theo ngành hàng và nơi bán, không fix cứng một kiểu chợ, một sản phẩm hay một trang phục model. Đống hàng, sản phẩm và model giữ nguyên mẫu và trang phục cả ba cảnh, neo cùng ảnh sản phẩm thật. Đám đông lựa hàng sôi động nhưng không xô đẩy nguy hiểm, không ai bị thương. Voice không nói giá cụ thể, phần trăm giảm; khẳng định công dụng phải có căn cứ hoặc có cảnh chứng minh. Trong khung hình cấm bảng giá, biển đồng giá, số tiền và mã QR thanh toán.

**Hai mốc thời gian (Dao thêm 18/12/2026):** chọn option Đổ Hàng Ra Vỉa Hè Bán mà chưa nói rõ mốc thời gian thì hỏi thêm đúng một câu: chiều tối hay buổi tối. **Chiều tối:** trời còn sáng mờ cuối ngày, không cần đèn, ánh sáng tự nhiên còn đủ nhìn rõ đống hàng và model. **Buổi tối:** trời đã tối hẳn, bắt buộc có đèn đường sáng trưng chiếu rõ đống hàng, model và khách lựa hàng, không cảnh tối mờ thiếu sáng.

**Bỏ fix cứng mở hộp sang (Dao chốt 18/12/2026):** Cảnh 2 của Xe Tải Đổ Hàng – Cận Chi Tiết không mặc định mở hộp sang hay shop sang; Cảnh 2 đổi theo sản phẩm và bối cảnh, có thể mở hộp, cận chi tiết hoặc demo tại nơi phù hợp với sản phẩm.
