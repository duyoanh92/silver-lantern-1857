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

## Option Đổ Hàng Ra Vỉa Hè Bán (Dao thêm 18/12/2026; viết lại chính xác theo 5 video mẫu 21/12/2026)

Option ngang cấp với Tự Động Đổ Hàng, Có Người Đổ Hàng và Xe Tải Đổ Hàng – Cận Chi Tiết. Cơ chế khóa cứng: sạp hàng mặt đất liền khối với model ở nguyên sạp vỉa hè cả video 30 giây 3 cảnh × 10 giây, khách lựa trực tiếp quanh hàng là nhân vật chính thứ hai, khối giữa chứng minh sản phẩm ngay tại sạp, đổ thêm hàng hoặc đóng gói diễn ra song song làm bằng chứng số lượng, camera nhịp rộng → gần → thao tác → rộng → gần chốt, model nói thẳng camera cầm sản phẩm trên tay, hook giá ưu đãi ngay giây đầu. Bề mặt đổi theo sản phẩm: cách xếp hàng, màu sắc, bao chứa đổ hàng, vị trí và tư thế model, thao tác khách, thao tác chứng minh, cách cầm sản phẩm chốt, thời điểm chiều tối hay buổi tối.

**Bước suy luận bố trí từ bản chất sản phẩm (bắt buộc trước khi viết prompt, Dao chốt 21/12/2026):** khóa câu hỏi, đáp án tự suy theo từng sản phẩm. Trả lời 5 câu: (1) sản phẩm to nhỏ, nặng nhẹ thế nào, cầm một tay được, hai tay hay không cầm được; (2) hàng mềm gấp được, hàng cứng xếp chồng và bới lựa được, hàng dễ vỡ xếp chồng cẩn thận từng chồng, hàng sắc nhọn xếp dãy cùng chiều lưỡi quay một hướng, đồ điện cơ khí điện tử và sản phẩm to xếp dãy ngay ngắn bê từng chiếc đặt xuống, hay hàng nặng cồng kềnh xếp dãy một lớp trên mặt đất; (3) khách xem hàng bằng thao tác nào; (4) người dùng thật dùng sản phẩm bằng thao tác nào ngay tại sạp; (5) model ở vị trí nào thì hàng chạm sát người và nhìn rõ mặt. Từ 5 đáp án suy ra cách xếp hàng, vị trí model, vị trí và thao tác của khách, thao tác Cảnh 2 và cách chốt Cảnh 3. Ví dụ ba cực: áo thun mềm nhẹ gấp chồng phân loại màu thành dãy, khách ngồi xổm lật chồng, người dùng mặc thử quay vòng, model ngồi đầu dãy cầm áo chốt; thùng nhựa cứng nhẹ xếp chồng và dãy, khách cầm lên mở nắp xem, model ngồi cạnh bên chồng thùng; máy nổ nặng cồng kềnh xếp dãy một lớp trên mặt đất, khách đứng cạnh sờ thân máy xem bảng điều khiển, người dùng giật nổ máy tại chỗ, model đứng cạnh bên dãy máy tay vịn thân máy chốt.

**Xây sạp hàng ban đầu:** bạt chữ nhật dài trải sát mặt đất dọc mép đường chợ, một phần trên vỉa hè lát gạch, một phần tràn mép lòng đường, sát mặt tiền hàng quán một bên, mở ra phía đường một bên cho khách ngồi xổm lựa. Mặt bạt thấp hơn mặt ghế model ngồi, tiền cảnh thấy chân ghế, mép bạt và mặt đất. Sạp gọn một dải dọc mép đường, lối đi bộ còn trống dọc mặt tiền, lòng đường xe máy chạy qua được, hàng quán sáng đèn hai bên và phía đối diện. Model và sạp hàng một khối liền nhau cả ba cảnh, hàng chạm sát người model, cùng một mặt đất, vị trí model đổi theo sản phẩm: ngồi giữa hàng, ngồi cạnh bên, ngồi đầu dãy hàng, đứng cạnh bên, ngồi trên hàng. Mô tả trạng thái đúng bằng câu khẳng định rõ vị trí, quan hệ không gian, độ cao và điểm chạm; prompt viết toàn mô tả khẳng định trạng thái đúng.

**Bố trí sản phẩm ban đầu theo bản chất:** hàng mềm gấp được gấp thành từng chồng vuông vức phân loại theo màu, các chồng xếp thành dãy dài dọc bạt, mặt hàng thấp đều, vùng khách đã bới hàng xòe thành đống mềm thấp quanh chỗ khách ngồi, chồng hàng để trên đùi model lúc chốt khi sản phẩm nhẹ cầm được. Hàng cứng nhẹ bới lựa được chất thành đống thấp phủ kín bạt, nhiều màu lẫn nhau, sản phẩm nằm đủ hướng tự nhiên như hàng vừa đổ ra, khách bới tìm màu và size. Hàng dễ vỡ như bát đĩa sành sứ, ly thủy tinh, đồ gốm xếp thành từng chồng ngay ngắn trên bạt, mỗi chồng cùng mẫu xếp chồng lên nhau, các chồng xếp thành dãy phủ kín bạt, người phụ bê từng chồng bằng hai tay đặt xuống bạt, khách cầm từng chiếc lên ngắm soi kiểm tra miệng và đáy. Hàng sắc nhọn như liềm, dao, kéo, cưa xếp thành dãy ngay ngắn cùng chiều trên bạt, mọi lưỡi quay về một phía trong dãy, cán quay ra phía khách cầm, mỗi chiếc một vị trí riêng sát nhau thành hàng, người phụ bê từng bó đã buộc cán đặt xuống dãy, khách cầm cán nhấc từng chiếc lên xem lưỡi. Đồ điện, cơ khí, điện tử và sản phẩm to như điện thoại, loa, màn hình, máy in, máy cơ khí xếp thành dãy ngay ngắn trên bạt, mỗi chiếc một vị trí riêng cùng chiều mặt trước quay phía khách, máy to xếp một lớp, máy nhỏ còn hộp xếp chồng hộp ngay ngắn thành dãy, người phụ bê từng chiếc hoặc từng hộp bằng hai tay đặt xuống dãy, khách cầm từng chiếc lên xem cổng cắm, nút bấm và mặt trước. Phụ kiện điện nhỏ bền như cục sạc, dây sạc, USB thuộc hàng cứng nhẹ đổ đống thấp được. Hàng nặng cồng kềnh xếp dãy một lớp trên mặt đất, mỗi chiếc một vị trí riêng, model đứng hoặc ngồi cạnh bên dãy hàng. Màu sắc theo hàng thật, nhiều màu cùng lúc; sản phẩm chỉ có một màu thì hàng một màu. Hàng phủ kín bạt chạm sát ghế model và chân khách, số lượng lớn tự làm bằng chứng rẻ và đông người mua. Thêm hàng bằng cách đúng bản chất hàng: túi nilon lớn đổ xuống với hàng nhẹ bền, bê thêm từng chiếc với hàng nặng, tung từng chiếc lên đống với hàng mềm nhẹ, bê từng chồng hai tay đặt xuống với hàng dễ vỡ, bê từng bó buộc cán đặt xuống với hàng sắc nhọn, bê từng chiếc hoặc từng hộp hai tay đặt xuống với đồ điện cơ khí điện tử và sản phẩm to.

**Khách xem hàng:** khách đúng đối tượng sản phẩm ngồi xổm sát hai bên bạt cùng mặt đất với hàng, tay cầm sản phẩm lên xem đúng thao tác của sản phẩm, mặt khách rõ nét, khách gần hàng ngang khoảng cách model, lựa liên tục cả ba cảnh, không nhìn camera. Người phụ đổ thêm hàng đầu và cuối video, đóng gói cho khách hậu cảnh, có thể kiêm người dùng thử.

**Khóa kín khung, mô tả khẳng định thay câu cấm giá (Dao chốt 21/12/2026):** ghi nguyên văn các dòng sau vào prompt ảnh và prompt video của option này:
```text
Mặt bạt phủ kín sản phẩm liền mạch quanh model và khách
Trên mặt bạt chỉ có sản phẩm xếp sát nhau và tay người cầm sản phẩm lên xem
Hàng trải thành lớp thấp liền mạch từ mép dưới tiền cảnh kéo tới sau lưng model, mặt hàng cao ngang mắt cá chân người ngồi xổm, thấp hơn mặt ghế model ngồi, mọi khoảng giữa các chồng và dãy hàng đều có sản phẩm lấp kín, bề mặt hàng ở mọi điểm đều là sản phẩm
Bốn góc khung hình đều là sản phẩm, tay khách, thân khách và mặt vỉa hè
Hậu cảnh phía trên vai model là mái hiên, bóng cây, đèn đường và ánh đèn hàng quán ở phía xa mờ thành vệt sáng loang màu, mặt tiền hàng quán nằm ngoài vùng nét
Model cao khoảng một mét sáu ngồi ghế nhựa thấp, đầu thấp hơn vai người đứng, khách ngồi xổm đầu ngang ngực model, sản phẩm đúng kích thước thật, chiếc cầm trên tay to bằng chiếc trên bạt
Toàn bộ khung hình chỉ gồm model, khách, hàng trên bạt và đường phố phía sau
```

- **Cảnh 1 — Mở sạp, model giới thiệu:** khung đầu tiên góc rộng từ trên cao vừa thấy hết sạp hàng, toàn bộ bạt và hàng trọn khung, mép bạt và mép hàng không bị cắt, model trong hàng hoặc đầu dãy hàng nhìn xuống hàng đang được đổ ra, chưa nhìn camera, người phụ đổ thêm hàng, khách hai bên lựa hàng, hook bằng cảnh đông khách và hàng đang đổ ngay giây đầu. Ngay giây đầu camera từ góc rộng từ từ tiến về phía model, chậm rãi đều, model giữ nguyên vị trí trong sạp suốt Cảnh 1, ngẩng mặt cầm sản phẩm giơ trước ngực nói thẳng camera, tay chỉ vào sản phẩm, khách hai bên vẫn bới lựa, voice 44–48 từ nhấn giá ưu đãi, số lượng lớn và lợi ích sản phẩm, voice không cần nói đổ ra vỉa hè. Nhịp riêng của option này thắng nhịp Cảnh 1 chung của Chatbot 2.
**Logic suy luận, không fix cứng sản phẩm (Dao chốt 21/12/2026):** skill không ghi danh sách sản phẩm, không có prompt riêng cho từng sản phẩm. Mọi sản phẩm đều qua cùng một logic: hỏi thuộc tính vật lý, ghép đáp án thành bốn quyết định cách xếp hàng, cách thêm hàng, vị trí model, thao tác khách, rồi viết mô tả tự nhiên của cảnh chợ thật. Sáu bản prompt dưới đây chỉ là sáu ví dụ đáp án đã ghép sẵn để tham chiếu cách viết, sản phẩm nào cũng suy luận lại từ thuộc tính của nó, đáp án khác ví dụ thì thay bốn dòng quyết định theo đáp án suy ra. Hỏi 7 câu có hoặc không: (1) mềm gấp được; (2) dễ vỡ khi va chạm; (3) có lưỡi sắc, mũi nhọn gây đứt tay; (4) có mạch điện, màn hình, cơ cấu chính xác, hỏng khi ném; (5) nặng hoặc to, một người bê một chiếc; (6) lỏng hoặc bột đóng chai hộp, đổ tràn được; (7) cần sạch, tiếp xúc da miệng thực phẩm. Từ đáp án suy ra bốn quyết định. Cách xếp: mềm gấp thành chồng phân loại, dễ vỡ xếp chồng cùng mẫu, sắc nhọn xếp dãy cùng chiều lưỡi một hướng cán phía khách, điện cơ khí chính xác xếp dãy cùng chiều mặt trước phía khách, nặng to xếp dãy một lớp, lỏng bột đóng chai hộp xếp dãy đứng thẳng nắp quay lên, cần sạch xếp chồng hoặc dãy còn nguyên nắp nguyên bọc, mặt hàng là nắp và bọc ngoài, còn lại cứng nhẹ bền đổ đống thấp. Sản phẩm mang nhiều thuộc tính thì lấy thuộc tính chặt nhất quyết định cách xếp, ví dụ màn hình vừa dễ vỡ vừa điện tử xếp dãy một lớp mặt trước phía khách, dao điện vừa sắc vừa điện xếp dãy cùng chiều cán phía khách. Cách thêm hàng: chỉ hàng cứng nhẹ bền và hàng mềm nhẹ mới đổ từ túi nilon hoặc tung lên đống, mọi thuộc tính còn lại bê từng chiếc, từng chồng, từng bó hoặc từng hộp bằng hai tay đặt xuống. Vị trí model: hàng mềm và cứng nhẹ bền model ngồi giữa hàng hoặc đầu dãy hàng, hàng dễ vỡ, sắc nhọn, điện cơ khí chính xác, cần sạch model ngồi ghế nhựa thấp cạnh bên ngoài dãy hàng, hàng chạm sát ghế một phía, thân model ở ngoài vùng hàng vỡ và lưỡi sắc, hàng nặng to model đứng cạnh bên dãy. Thao tác khách: cầm đúng phần an toàn của sản phẩm, cán với hàng sắc, thân với hàng dễ vỡ và điện tử, lật chồng với hàng mềm, bới tìm với hàng đổ đống, mở nắp ngửi xem nhãn với hàng đóng chai hộp, cầm nguyên hộp nguyên bọc xem nắp và bọc ngoài, mở một hộp mẫu xem lòng trong với hàng cần sạch. Sáu bản prompt mẫu dưới đây là sáu đáp án đã ghép sẵn của các tổ hợp thuộc tính thường gặp, sản phẩm lạ thì lấy ví dụ gần nhất làm khung viết và thay bốn dòng cách xếp, thêm hàng, vị trí model, thao tác khách bằng đáp án suy từ 7 câu, giữ nguyên khung sạp, khách, mô tả tự nhiên và khóa kín khung.

- **Prompt ảnh khung đầu mẫu (Dao chốt 20/12/2026, viết lại chính xác 21/12/2026):** sáu bản nguyên văn theo sáu nhóm bản chất sản phẩm, chọn đúng một bản theo bước suy luận bố trí, chỉ thay [SẢN PHẨM], [TRANG PHỤC] và [MỐC THỜI GIAN], giữ nguyên mọi dòng còn lại. Đính kèm ảnh nhận diện Mai nguyên file và một ảnh sản phẩm thật; khi tạo ảnh test không có ảnh sản phẩm thật thì bỏ câu đính kèm sản phẩm và ghi rõ mẫu, màu sắc của hàng theo hàng thật.

**Bản 1 — hàng mềm gấp được (áo quần, tất, khăn, chăn mỏng):**
```text
Tạo mới hoàn toàn một ảnh dọc 9:16, STRICT ASPECT RATIO LOCK vertical portrait, phong cách ảnh điện thoại đời thường, khung hình đầu tiên của video
Ảnh đính kèm thứ nhất là ảnh nhận diện cô gái người bán, giữ đúng gương mặt và nhận diện của cô
Ảnh đính kèm thứ hai là ảnh sản phẩm thật, giữ đúng mẫu và màu sản phẩm
Góc camera rộng từ trên cao vừa, nhìn thấy hết sạp hàng
Toàn bộ tấm bạt và hàng nằm trọn trong khung hình, mép bạt và mép hàng nguyên vẹn trong khung
Tấm bạt chữ nhật dài trải sát mặt đất dọc mép đường chợ, một phần trên vỉa hè lát gạch, một phần tràn mép lòng đường, sát mặt tiền hàng quán một bên, lối đi bộ còn trống dọc mặt tiền, lòng đường xe máy chạy qua được
[SẢN PHẨM] gấp thành từng chồng vuông vức phân loại theo màu, các chồng xếp thành dãy dài dọc bạt, mặt hàng thấp đều cao ngang mắt cá chân người ngồi xổm, vùng khách bới hàng xòe thành đống mềm thấp quanh chỗ khách ngồi
Mặt bạt thấp hơn mặt ghế cô gái ngồi, tiền cảnh thấy chân ghế, mép bạt và mặt đất, hàng chạm sát ghế cô gái và chân khách
[MỐC THỜI GIAN: chiều tối trời còn sáng mờ cuối ngày không cần đèn, hoặc buổi tối trời tối hẳn đèn đường và đèn hàng quán sáng trưng chiếu rõ sạp hàng và mọi người]
Một người phụ đứng ở đầu dãy hàng đổ thêm [SẢN PHẨM] từ túi nilon lớn xuống dãy hàng trên bạt, toàn thân người phụ nằm trọn trong khung hình
Cô gái người bán mặc [TRANG PHỤC], ngồi ghế nhựa thấp ở đầu dãy hàng, hàng bao quanh hai bên và trước mặt chạm sát ghế, nhìn xuống hàng đang được đổ ra, chưa nhìn camera
Cô gái cao khoảng một mét sáu ngồi trên ghế nhựa thấp cao khoảng hai mươi lăm phân, đầu cô thấp hơn vai người phụ đang đứng bên cạnh, khách ngồi xổm quanh bạt đầu ngang ngực cô, mọi người là người thật cùng kích thước trong một cảnh chợ thật, sản phẩm nằm trên bạt đúng kích thước thật của nó, chiếc khách cầm trên tay to bằng chiếc nằm trên bạt ngay cạnh
Ba khách ngồi xổm dọc mép bạt phía lòng đường, hai khách ngồi xổm dọc mép bạt phía mặt tiền, mỗi khách tay lật một chồng hàng, cầm sản phẩm lên xem, mặt khách rõ nét, khách gần hàng ngang khoảng cách cô gái
Mặt bạt phủ kín sản phẩm liền mạch quanh cô gái và khách
Trên mặt bạt chỉ có sản phẩm xếp sát nhau và tay người cầm sản phẩm lên xem
Hàng trải thành lớp thấp liền mạch từ mép dưới tiền cảnh kéo tới sau lưng cô gái, mặt hàng cao ngang mắt cá chân người ngồi xổm, thấp hơn mặt ghế cô gái ngồi, mọi khoảng giữa các chồng hàng đều có sản phẩm lấp kín, bề mặt hàng ở mọi điểm đều là sản phẩm
Bốn góc khung hình đều là sản phẩm, tay khách, thân khách và mặt vỉa hè
Hậu cảnh phía trên vai cô gái là mái hiên, bóng cây, đèn đường và ánh đèn hàng quán ở phía xa mờ thành vệt sáng loang màu, mặt tiền hàng quán nằm ngoài vùng nét
Toàn bộ khung hình chỉ gồm cô gái, khách, hàng trên bạt và đường phố phía sau
Ánh sáng rõ mặt người và rõ sản phẩm, màu sắc tự nhiên
```

**Bản 2 — hàng cứng nhẹ bới lựa được (dép, giày, mũ, túi, đồ nhựa nhẹ):**
```text
Tạo mới hoàn toàn một ảnh dọc 9:16, STRICT ASPECT RATIO LOCK vertical portrait, phong cách ảnh điện thoại đời thường, khung hình đầu tiên của video
Ảnh đính kèm thứ nhất là ảnh nhận diện cô gái người bán, giữ đúng gương mặt và nhận diện của cô
Ảnh đính kèm thứ hai là ảnh sản phẩm thật, giữ đúng mẫu và màu sản phẩm
Góc camera rộng từ trên cao vừa, nhìn thấy hết sạp hàng
Toàn bộ tấm bạt và hàng nằm trọn trong khung hình, mép bạt và mép hàng nguyên vẹn trong khung
Tấm bạt chữ nhật dài trải sát mặt đất dọc mép đường chợ, một phần trên vỉa hè lát gạch, một phần tràn mép lòng đường, sát mặt tiền hàng quán một bên, lối đi bộ còn trống dọc mặt tiền, lòng đường xe máy chạy qua được
[SẢN PHẨM] chất thành đống thấp phủ kín bạt, nhiều màu lẫn nhau, sản phẩm nằm đủ hướng tự nhiên như hàng vừa đổ ra, mặt đống hàng cao ngang mắt cá chân người ngồi xổm, thấp hơn mặt ghế cô gái ngồi
Mặt bạt thấp hơn mặt ghế cô gái ngồi, tiền cảnh thấy chân ghế, mép bạt và mặt đất, hàng chạm sát ghế cô gái và chân khách
[MỐC THỜI GIAN: chiều tối trời còn sáng mờ cuối ngày không cần đèn, hoặc buổi tối trời tối hẳn đèn đường và đèn hàng quán sáng trưng chiếu rõ sạp hàng và mọi người]
Một người phụ đứng ở mép bạt đổ thêm [SẢN PHẨM] từ túi nilon lớn xuống đống hàng trên bạt, toàn thân người phụ nằm trọn trong khung hình
Cô gái người bán mặc [TRANG PHỤC], ngồi ghế nhựa thấp ngay trong đống hàng, hàng bao quanh hai bên và trước mặt chạm sát ghế, nhìn xuống hàng đang được đổ ra, chưa nhìn camera
Cô gái cao khoảng một mét sáu ngồi trên ghế nhựa thấp cao khoảng hai mươi lăm phân, đầu cô thấp hơn vai người phụ đang đứng bên cạnh, khách ngồi xổm quanh bạt đầu ngang ngực cô, mọi người là người thật cùng kích thước trong một cảnh chợ thật, sản phẩm nằm trên bạt đúng kích thước thật của nó, chiếc khách cầm trên tay to bằng chiếc nằm trên bạt ngay cạnh
Ba khách ngồi xổm sát mép bạt phía lòng đường, hai khách ngồi xổm sát mép bạt phía mặt tiền, mỗi khách tay cầm sản phẩm lên xem đúng thao tác của sản phẩm, mặt khách rõ nét, khách gần hàng ngang khoảng cách cô gái
Mặt bạt phủ kín sản phẩm liền mạch quanh cô gái và khách
Trên mặt bạt chỉ có sản phẩm xếp sát nhau và tay người cầm sản phẩm lên xem
Hàng trải thành lớp thấp liền mạch từ mép dưới tiền cảnh kéo tới sau lưng cô gái, mặt hàng cao ngang mắt cá chân người ngồi xổm, thấp hơn mặt ghế cô gái ngồi, mọi khoảng trống trên bạt đều có sản phẩm lấp kín, bề mặt hàng ở mọi điểm đều là sản phẩm
Bốn góc khung hình đều là sản phẩm, tay khách, thân khách và mặt vỉa hè
Hậu cảnh phía trên vai cô gái là mái hiên, bóng cây, đèn đường và ánh đèn hàng quán ở phía xa mờ thành vệt sáng loang màu, mặt tiền hàng quán nằm ngoài vùng nét
Toàn bộ khung hình chỉ gồm cô gái, khách, hàng trên bạt và đường phố phía sau
Ánh sáng rõ mặt người và rõ sản phẩm, màu sắc tự nhiên
```

**Bản 3 — hàng nặng cồng kềnh (máy nổ, thùng tôn, bao gạo, quạt cây):**
```text
Tạo mới hoàn toàn một ảnh dọc 9:16, STRICT ASPECT RATIO LOCK vertical portrait, phong cách ảnh điện thoại đời thường, khung hình đầu tiên của video
Ảnh đính kèm thứ nhất là ảnh nhận diện cô gái người bán, giữ đúng gương mặt và nhận diện của cô
Ảnh đính kèm thứ hai là ảnh sản phẩm thật, giữ đúng mẫu và màu sản phẩm
Góc camera rộng từ trên cao vừa, nhìn thấy hết sạp hàng
Toàn bộ dãy hàng nằm trọn trong khung hình, hai đầu dãy hàng nguyên vẹn trong khung
Dãy hàng xếp dọc mép đường chợ, một phần trên vỉa hè lát gạch, một phần tràn mép lòng đường, sát mặt tiền hàng quán một bên, lối đi bộ còn trống dọc mặt tiền, lòng đường xe máy chạy qua được
[SẢN PHẨM] xếp thành dãy một lớp trên mặt đất, mỗi chiếc một vị trí riêng sát nhau thành hàng dài, mặt hàng cao đúng chiều cao thật của sản phẩm
Tiền cảnh thấy mép vỉa hè, mặt đất và chân dãy hàng, hàng chạm sát chân cô gái và chân khách
[MỐC THỜI GIAN: chiều tối trời còn sáng mờ cuối ngày không cần đèn, hoặc buổi tối trời tối hẳn đèn đường và đèn hàng quán sáng trưng chiếu rõ sạp hàng và mọi người]
Một người phụ bê thêm một chiếc [SẢN PHẨM] đặt vào cuối dãy hàng, toàn thân người phụ nằm trọn trong khung hình
Cô gái người bán mặc [TRANG PHỤC], đứng cạnh bên dãy hàng, một tay vịn vào sản phẩm sát người, nhìn xuống dãy hàng, chưa nhìn camera
Cô gái cao khoảng một mét sáu ngồi trên ghế nhựa thấp cao khoảng hai mươi lăm phân, đầu cô thấp hơn vai người phụ đang đứng bên cạnh, khách ngồi xổm quanh bạt đầu ngang ngực cô, mọi người là người thật cùng kích thước trong một cảnh chợ thật, sản phẩm nằm trên bạt đúng kích thước thật của nó, chiếc khách cầm trên tay to bằng chiếc nằm trên bạt ngay cạnh
Ba khách đứng sát dãy hàng phía lòng đường, hai khách đứng sát dãy hàng phía mặt tiền, mỗi khách tay chạm vào sản phẩm xem đúng thao tác của sản phẩm, mặt khách rõ nét, khách gần hàng ngang khoảng cách cô gái
Mặt đất quanh dãy hàng phủ kín sản phẩm liền mạch quanh cô gái và khách
Trên mặt đất chỉ có sản phẩm xếp sát nhau và tay người chạm vào sản phẩm xem
Dãy hàng liền mạch từ mép dưới tiền cảnh kéo tới sau lưng cô gái, mọi khoảng giữa các chiếc đều sát nhau, bề mặt hàng ở mọi điểm đều là sản phẩm
Bốn góc khung hình đều là sản phẩm, tay khách, thân khách và mặt vỉa hè
Hậu cảnh phía trên vai cô gái là mái hiên, bóng cây, đèn đường và ánh đèn hàng quán ở phía xa mờ thành vệt sáng loang màu, mặt tiền hàng quán nằm ngoài vùng nét
Toàn bộ khung hình chỉ gồm cô gái, khách, dãy hàng và đường phố phía sau
Ánh sáng rõ mặt người và rõ sản phẩm, màu sắc tự nhiên
```

**Bản 4 — hàng dễ vỡ (bát đĩa sành sứ, ly thủy tinh, đồ gốm):**
```text
Tạo mới hoàn toàn một ảnh dọc 9:16, STRICT ASPECT RATIO LOCK vertical portrait, phong cách ảnh điện thoại đời thường, khung hình đầu tiên của video
Ảnh đính kèm thứ nhất là ảnh nhận diện cô gái người bán, giữ đúng gương mặt và nhận diện của cô
Ảnh đính kèm thứ hai là ảnh sản phẩm thật, giữ đúng mẫu và màu sản phẩm
Góc camera rộng từ trên cao vừa, nhìn thấy hết sạp hàng
Toàn bộ tấm bạt và hàng nằm trọn trong khung hình, mép bạt và mép hàng nguyên vẹn trong khung
Tấm bạt chữ nhật dài trải sát mặt đất dọc mép đường chợ, một phần trên vỉa hè lát gạch, một phần tràn mép lòng đường, sát mặt tiền hàng quán một bên, lối đi bộ còn trống dọc mặt tiền, lòng đường xe máy chạy qua được
[SẢN PHẨM] xếp thành từng chồng ngay ngắn trên bạt, mỗi chồng cùng mẫu xếp chồng lên nhau, các chồng xếp thành dãy phủ kín bạt, mặt hàng thấp đều cao ngang mắt cá chân người ngồi xổm, thấp hơn mặt ghế cô gái ngồi
Mặt bạt thấp hơn mặt ghế cô gái ngồi, tiền cảnh thấy chân ghế, mép bạt và mặt đất, hàng chạm sát ghế cô gái và chân khách
[MỐC THỜI GIAN: chiều tối trời còn sáng mờ cuối ngày không cần đèn, hoặc buổi tối trời tối hẳn đèn đường và đèn hàng quán sáng trưng chiếu rõ sạp hàng và mọi người]
Một người phụ đứng ở mép bạt bê một chồng [SẢN PHẨM] bằng hai tay đặt xuống dãy hàng trên bạt, toàn thân người phụ nằm trọn trong khung hình
Cô gái người bán mặc [TRANG PHỤC], ngồi ghế nhựa thấp cạnh bên ngoài dãy hàng, hàng chạm sát ghế một phía, thân cô ở ngoài vùng hàng dễ vỡ, nhìn xuống dãy hàng, chưa nhìn camera
Cô gái cao khoảng một mét sáu ngồi trên ghế nhựa thấp cao khoảng hai mươi lăm phân, đầu cô thấp hơn vai người phụ đang đứng bên cạnh, khách ngồi xổm quanh bạt đầu ngang ngực cô, mọi người là người thật cùng kích thước trong một cảnh chợ thật, sản phẩm nằm trên bạt đúng kích thước thật của nó, chiếc khách cầm trên tay to bằng chiếc nằm trên bạt ngay cạnh
Ba khách ngồi xổm sát mép bạt phía lòng đường, hai khách ngồi xổm sát mép bạt phía mặt tiền, mỗi khách cầm một chiếc sản phẩm lên ngắm soi kiểm tra miệng và đáy, mặt khách rõ nét, khách gần hàng ngang khoảng cách cô gái
Mặt bạt phủ kín sản phẩm liền mạch quanh cô gái và khách
Trên mặt bạt chỉ có sản phẩm xếp sát nhau và tay người cầm sản phẩm lên xem
Hàng trải thành lớp thấp liền mạch từ mép dưới tiền cảnh kéo tới sau lưng cô gái, mặt hàng cao ngang mắt cá chân người ngồi xổm, thấp hơn mặt ghế cô gái ngồi, mọi khoảng giữa các chồng hàng đều có sản phẩm lấp kín, bề mặt hàng ở mọi điểm đều là sản phẩm
Bốn góc khung hình đều là sản phẩm, tay khách, thân khách và mặt vỉa hè
Hậu cảnh phía trên vai cô gái là mái hiên, bóng cây, đèn đường và ánh đèn hàng quán ở phía xa mờ thành vệt sáng loang màu, mặt tiền hàng quán nằm ngoài vùng nét
Toàn bộ khung hình chỉ gồm cô gái, khách, hàng trên bạt và đường phố phía sau
Ánh sáng rõ mặt người và rõ sản phẩm, màu sắc tự nhiên
```

**Bản 5 — hàng sắc nhọn (liềm, dao, kéo, cưa):**
```text
Tạo mới hoàn toàn một ảnh dọc 9:16, STRICT ASPECT RATIO LOCK vertical portrait, phong cách ảnh điện thoại đời thường, khung hình đầu tiên của video
Ảnh đính kèm thứ nhất là ảnh nhận diện cô gái người bán, giữ đúng gương mặt và nhận diện của cô
Ảnh đính kèm thứ hai là ảnh sản phẩm thật, giữ đúng mẫu và màu sản phẩm
Góc camera rộng từ trên cao vừa, nhìn thấy hết sạp hàng
Toàn bộ tấm bạt và hàng nằm trọn trong khung hình, mép bạt và mép hàng nguyên vẹn trong khung
Tấm bạt chữ nhật dài trải sát mặt đất dọc mép đường chợ, một phần trên vỉa hè lát gạch, một phần tràn mép lòng đường, sát mặt tiền hàng quán một bên, lối đi bộ còn trống dọc mặt tiền, lòng đường xe máy chạy qua được
[SẢN PHẨM] xếp thành dãy ngay ngắn cùng chiều trên bạt, mọi lưỡi quay về một phía trong dãy, cán quay ra phía khách cầm, mỗi chiếc một vị trí riêng sát nhau thành hàng dài phủ kín bạt, mặt hàng thấp đều cao ngang mắt cá chân người ngồi xổm, thấp hơn mặt ghế cô gái ngồi
Mặt bạt thấp hơn mặt ghế cô gái ngồi, tiền cảnh thấy chân ghế, mép bạt và mặt đất, hàng chạm sát ghế cô gái và chân khách
[MỐC THỜI GIAN: chiều tối trời còn sáng mờ cuối ngày không cần đèn, hoặc buổi tối trời tối hẳn đèn đường và đèn hàng quán sáng trưng chiếu rõ sạp hàng và mọi người]
Một người phụ đứng ở mép bạt bê một bó [SẢN PHẨM] đã buộc cán bằng hai tay đặt xuống dãy hàng trên bạt, toàn thân người phụ nằm trọn trong khung hình
Cô gái người bán mặc [TRANG PHỤC], ngồi ghế nhựa thấp cạnh bên dãy hàng, hàng chạm sát ghế, tay cầm cán một chiếc sản phẩm, nhìn xuống dãy hàng, chưa nhìn camera
Cô gái cao khoảng một mét sáu ngồi trên ghế nhựa thấp cao khoảng hai mươi lăm phân, đầu cô thấp hơn vai người phụ đang đứng bên cạnh, khách ngồi xổm quanh bạt đầu ngang ngực cô, mọi người là người thật cùng kích thước trong một cảnh chợ thật, sản phẩm nằm trên bạt đúng kích thước thật của nó, chiếc khách cầm trên tay to bằng chiếc nằm trên bạt ngay cạnh
Ba khách ngồi xổm sát mép bạt phía lòng đường, hai khách ngồi xổm sát mép bạt phía mặt tiền, mỗi khách cầm cán một chiếc sản phẩm nhấc lên xem lưỡi, mặt khách rõ nét, khách gần hàng ngang khoảng cách cô gái
Mặt bạt phủ kín sản phẩm liền mạch quanh cô gái và khách
Trên mặt bạt chỉ có sản phẩm xếp sát nhau và tay người cầm cán sản phẩm lên xem
Hàng trải thành lớp thấp liền mạch từ mép dưới tiền cảnh kéo tới sau lưng cô gái, mặt hàng cao ngang mắt cá chân người ngồi xổm, thấp hơn mặt ghế cô gái ngồi, mọi khoảng giữa các dãy hàng đều có sản phẩm lấp kín, bề mặt hàng ở mọi điểm đều là sản phẩm
Bốn góc khung hình đều là sản phẩm, tay khách, thân khách và mặt vỉa hè
Hậu cảnh phía trên vai cô gái là mái hiên, bóng cây, đèn đường và ánh đèn hàng quán ở phía xa mờ thành vệt sáng loang màu, mặt tiền hàng quán nằm ngoài vùng nét
Toàn bộ khung hình chỉ gồm cô gái, khách, hàng trên bạt và đường phố phía sau
Ánh sáng rõ mặt người và rõ sản phẩm, màu sắc tự nhiên
```

**Bản 6 — đồ điện, cơ khí, điện tử, sản phẩm to (điện thoại, loa, màn hình, máy in, máy cơ khí):**
```text
Tạo mới hoàn toàn một ảnh dọc 9:16, STRICT ASPECT RATIO LOCK vertical portrait, phong cách ảnh điện thoại đời thường, khung hình đầu tiên của video
Ảnh đính kèm thứ nhất là ảnh nhận diện cô gái người bán, giữ đúng gương mặt và nhận diện của cô
Ảnh đính kèm thứ hai là ảnh sản phẩm thật, giữ đúng mẫu và màu sản phẩm
Góc camera rộng từ trên cao vừa, nhìn thấy hết sạp hàng
Toàn bộ tấm bạt và hàng nằm trọn trong khung hình, mép bạt và mép hàng nguyên vẹn trong khung
Tấm bạt chữ nhật dài trải sát mặt đất dọc mép đường chợ, một phần trên vỉa hè lát gạch, một phần tràn mép lòng đường, sát mặt tiền hàng quán một bên, lối đi bộ còn trống dọc mặt tiền, lòng đường xe máy chạy qua được
[SẢN PHẨM] xếp thành dãy ngay ngắn trên bạt, mỗi chiếc một vị trí riêng cùng chiều mặt trước quay phía khách, các dãy sát nhau phủ kín bạt, mặt hàng cao đúng chiều cao thật của sản phẩm, thấp hơn mặt ghế cô gái ngồi
Mặt bạt thấp hơn mặt ghế cô gái ngồi, tiền cảnh thấy chân ghế, mép bạt và mặt đất, hàng chạm sát ghế cô gái và chân khách
[MỐC THỜI GIAN: chiều tối trời còn sáng mờ cuối ngày không cần đèn, hoặc buổi tối trời tối hẳn đèn đường và đèn hàng quán sáng trưng chiếu rõ sạp hàng và mọi người]
Một người phụ đứng ở mép bạt bê một chiếc [SẢN PHẨM] bằng hai tay đặt xuống dãy hàng trên bạt, toàn thân người phụ nằm trọn trong khung hình
Cô gái người bán mặc [TRANG PHỤC], ngồi ghế nhựa thấp cạnh bên dãy hàng, hàng chạm sát ghế, tay cầm một chiếc sản phẩm, nhìn xuống dãy hàng, chưa nhìn camera
Cô gái cao khoảng một mét sáu ngồi trên ghế nhựa thấp cao khoảng hai mươi lăm phân, đầu cô thấp hơn vai người phụ đang đứng bên cạnh, khách ngồi xổm quanh bạt đầu ngang ngực cô, mọi người là người thật cùng kích thước trong một cảnh chợ thật, sản phẩm nằm trên bạt đúng kích thước thật của nó, chiếc khách cầm trên tay to bằng chiếc nằm trên bạt ngay cạnh
Ba khách ngồi xổm sát mép bạt phía lòng đường, hai khách ngồi xổm sát mép bạt phía mặt tiền, mỗi khách cầm một chiếc sản phẩm lên xem cổng cắm, nút bấm và mặt trước, mặt khách rõ nét, khách gần hàng ngang khoảng cách cô gái
Mặt bạt phủ kín sản phẩm liền mạch quanh cô gái và khách
Trên mặt bạt chỉ có sản phẩm xếp sát nhau và tay người cầm sản phẩm lên xem
Hàng trải thành lớp thấp liền mạch từ mép dưới tiền cảnh kéo tới sau lưng cô gái, mặt hàng cao đúng chiều cao thật của sản phẩm, thấp hơn mặt ghế cô gái ngồi, mọi khoảng giữa các dãy hàng đều có sản phẩm lấp kín, bề mặt hàng ở mọi điểm đều là sản phẩm
Bốn góc khung hình đều là sản phẩm, tay khách, thân khách và mặt vỉa hè
Hậu cảnh phía trên vai cô gái là mái hiên, bóng cây, đèn đường và ánh đèn hàng quán ở phía xa mờ thành vệt sáng loang màu, mặt tiền hàng quán nằm ngoài vùng nét
Toàn bộ khung hình chỉ gồm cô gái, khách, hàng trên bạt và đường phố phía sau
Ánh sáng rõ mặt người và rõ sản phẩm, màu sắc tự nhiên
```

- **Cảnh 2 — Chứng minh tại sạp:** người dùng thật đúng đối tượng dùng sản phẩm thật ngay cạnh hàng, thao tác đúng công dụng suy từ bản chất sản phẩm, model ngồi hoặc đứng cạnh chỉ tay dẫn, xen cận tay thật chạm chất liệu và chi tiết sản phẩm, khách xung quanh xem và lựa tiếp, mỗi nhịp chứng minh đúng một lợi ích có căn cứ, voice 40–46 từ.
- **Cảnh 3 — Quay lại góc rộng, tiến gần chốt:** quay lại góc rộng toàn sạp, người phụ đổ thêm hàng hoặc đóng gói hậu cảnh, khách vẫn lựa hai bên, model cầm sản phẩm hoặc chồng hàng; camera tiến gần lần hai, model cầm sản phẩm trước ngực cười nói chốt, tay chỉ xuống dưới khung, CTA giỏ hàng góc trái bên dưới, cười giữ 2–3 giây cuối, voice 40–46 từ. Sản phẩm nặng cầm không được thì model đứng cạnh bên hàng tay vịn sản phẩm chốt. Sản phẩm có size hoặc phân loại kích cỡ phải chọn thì voice đọc đúng một lần câu "Nhớ kiểm tra bảng size trước khi đặt để chọn đúng size." ở Cảnh 3 ngay trước CTA, tính vào giới hạn từ của cảnh.

Chỉ dùng cho sản phẩm bày số lượng lớn tại sạp mặt đất được, khách lựa và sờ thử trực tiếp được, chứng minh công dụng ngay tại sạp được; sản phẩm cần giữ vệ sinh hoặc bày tại sạp mặt đất không hợp thì dùng option khác, hàng dễ vỡ xếp chồng cẩn thận từng chồng vẫn dùng được. Hàng, sản phẩm và model giữ nguyên mẫu và trang phục cả ba cảnh, neo cùng ảnh sản phẩm thật. Đám đông lựa hàng sôi động, mỗi khách một thao tác riêng. Voice không nói giá cụ thể, phần trăm giảm; khẳng định công dụng có căn cứ hoặc có cảnh chứng minh.

**Hai mốc thời gian (Dao thêm 18/12/2026):** chọn option Đổ Hàng Ra Vỉa Hè Bán mà chưa nói rõ mốc thời gian thì hỏi thêm đúng một câu: chiều tối hay buổi tối. **Chiều tối:** trời còn sáng mờ cuối ngày, không cần đèn, ánh sáng tự nhiên còn đủ nhìn rõ hàng và model. **Buổi tối:** trời đã tối hẳn, đèn đường và đèn hàng quán sáng trưng chiếu rõ hàng, model và khách lựa hàng.

**Bỏ fix cứng mở hộp sang (Dao chốt 18/12/2026):** Cảnh 2 của Xe Tải Đổ Hàng – Cận Chi Tiết không mặc định mở hộp sang hay shop sang; Cảnh 2 đổi theo sản phẩm và bối cảnh, có thể mở hộp, cận chi tiết hoặc demo tại nơi phù hợp với sản phẩm.
