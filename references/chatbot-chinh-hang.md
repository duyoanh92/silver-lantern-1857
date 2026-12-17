# Chatbot 4 Kho Đóng Gói – Hook Chính Hãng Yên Tâm

> Tên cũ: Hook Chính Hãng — Dùng Yên Tâm. Tên mới theo công thức địa điểm chính + hook; vẫn nhận tên cũ khi người dùng gọi.

Khi tạo trọn bộ, xuất trước một khung Prompt sheet sản phẩm nhiều góc 16:9 theo mục 2.1 của SKILL.md, rồi ảnh Mai và ba video. Sheet là khung bổ sung riêng, không đổi số Box 1–4 của ảnh Mai và video. Khi chỉ yêu cầu sheet hoặc một số cảnh, chỉ xuất phần được yêu cầu.

Áp dụng sau khi người dùng chọn 4. Dùng nhận diện Mai, đối chiếu sản phẩm và quy tắc chung ở SKILL.md: chế độ gắn ảnh tại mục 1.3, mỗi prompt độc lập tại mục 1.4, chống chữ thừa tại mục 3.4, mô tả giọng đọc tại mục 3.5, luật size tại mục 3.7 và định dạng tại mục 6. Chế độ gắn ảnh theo mục 1.3 của SKILL.md, người dùng chọn từng lần chạy; chỉ dùng Start Frame khi người dùng yêu cầu ảnh riêng từng cảnh. Mỗi prompt video phải mô tả đầy đủ nhân vật, trang phục, kho, sản phẩm, vai trò các ảnh đính kèm trực tiếp và giọng đọc; không gọi ngầm Box khác hay cảnh trước.

**Kiểm duyệt hai lớp:** Sản phẩm phải qua kiểm duyệt đầu vào tại mục 0.1 của `SKILL.md` trước khi dùng chatbot này. Sau khi chọn chatbot, đọc và áp dụng [Kiểm duyệt chính sách TikTok](kiem-duyet-chinh-sach-tiktok.md) cùng tài liệu này; ngoại lệ riêng của chatbot không được phá sáu nhóm chung, câu khóa hoặc hook chứa khẳng định chưa có căn cứ phải sửa hoặc bỏ phần khẳng định đó và báo rõ cho người dùng.

Khung lời thoại, câu chốt, số từ và timeline của Chatbot 4 là hướng dẫn riêng, thay cho mục 3.2 và 3.3 của SKILL.md. Các shot là video có chuyển động thật, không chèn ảnh tĩnh hoặc slideshow.

Kịch bản gồm 19 shot chia thành cảnh 1 gồm 7 shot, cảnh 2 gồm 5 shot và cảnh 3 gồm 7 shot; mỗi cảnh dài 10 giây, tổng 30 giây, dọc 9:16.

## Box 1 · Ảnh tham chiếu bán hàng

Tạo ảnh dọc 9:16 bằng ảnh nhận diện Mai và ảnh sản phẩm thật. Cô gái trong ảnh đính kèm đứng trong kho cạnh bàn dài, kệ hàng hoặc pallet đầy sản phẩm cùng mẫu. Cô mặc áo sơ mi trắng hoặc áo sáng màu gọn gàng, váy đen hoặc quần dài tối màu, tóc buộc gọn, cầm một sản phẩm hướng mặt trước về camera nếu kích thước phù hợp. Với sản phẩm lớn, nặng hoặc cồng kềnh, đặt sản phẩm cố định trên bàn chắc chắn, pallet hoặc vị trí trưng bày và để cô đứng bên cạnh.

Tiền cảnh là bàn dài hoặc mặt trưng bày chứa nhiều sản phẩm cùng mẫu xếp thành dãy, không che mặt, tay hoặc sản phẩm cô đang cầm. Phía sau và hai bên là kệ hàng, thùng carton, pallet, bàn đóng gói, lối đi và công nhân đang đóng gói, xếp hàng hoặc kiểm hàng. Không có khách hàng đứng giữa camera và cô gái. Không đổ hàng xuống sàn, không làm hàng tràn ra như cảnh xả đồ.

Mỗi sản phẩm mới thay đổi trang phục, kiểu tóc, kiểu kho, bàn hàng, cách xếp hàng, góc máy hoặc ánh sáng. Trong cùng một sản phẩm, giữ nguyên gương mặt Mai, kiểu tóc, trang phục, kho hàng, bàn hàng và sản phẩm ở các shot quay trong kho.

Chép đầy đủ đoạn ràng buộc bố trí sau vào prompt ảnh bán hàng và từng prompt video có shot tại kho, đặt trong phần chỉ dẫn hình ảnh trước VOICE. Chỉ áp dụng đám đông công nhân cho các shot kho, không bắt cảnh demo/cất giữ có công nhân:

"VỊ TRÍ NHÂN VẬT VÀ KHO HÀNG BẮT BUỘC: Cô gái trong ảnh đính kèm đứng cạnh bàn dài, kệ hàng hoặc pallet đầy sản phẩm cùng mẫu, mặt hướng về camera, cầm hoặc giới thiệu sản phẩm rõ ràng. Bàn hàng ở tiền cảnh không che mặt, tay hoặc sản phẩm đang cầm. Không có khách hàng hoặc công nhân đứng giữa camera và cô gái. Kệ hàng, thùng carton, pallet và công nhân chỉ xuất hiện ở phía sau và hai bên, đang đóng gói, xếp hàng hoặc kiểm hàng tự nhiên. Kho hàng có nhiều hàng và đang hoạt động thật, không phải cảnh xả hàng, thanh lý hoặc đổ hàng xuống sàn."

## Phân tích sản phẩm cho Chatbot 4 Kho Đóng Gói – Hook Chính Hãng Yên Tâm

Trước khi viết prompt, xác định từ ảnh và thông tin người dùng cung cấp:

- Tên sản phẩm, thương hiệu, logo, màu sắc, hình dáng, bao bì và kích thước tương đối.
- Đơn vị bán, số lượng trong một đơn vị và thông số chính.
- Nhu cầu sử dụng thường xuyên.
- Hai đặc điểm mở đầu tương ứng “size to, chất dai” trong video mẫu.
- Lợi ích khi dùng, thao tác chính và kết quả của thao tác.
- Chi tiết bao bì cần quay cận và cách mở sản phẩm lấy một đơn vị ra.
- Khả năng chính, kết quả bảo quản hoặc sử dụng, lợi ích phụ.
- Tình huống dùng thường xuyên và nơi để sẵn sản phẩm.

Viết số lượng và thông số bằng chữ trong VOICE, ví dụ “ba trăm cái”, “ba mươi tám xăng ti mét”.

Các ý “chính hãng”, “thương hiệu sản xuất”, “vừa mới mở bán” và “giá ưu đãi” chỉ dùng khi có thông tin xác nhận. Bao bì/logo rõ giúp nhận diện sản phẩm, không tự chứng minh tính chính hãng. Khi thiếu dữ liệu cần cho khung, hỏi bổ sung tối thiểu theo mục 3 của SKILL.md; không bịa nguồn hàng, thông số, số lượng, kết quả bảo quản hoặc ưu đãi để điền chỗ trống. Khi sản phẩm không có bao bì mở/rút được, chọn thao tác lấy một đơn vị hoặc thao tác phù hợp đã xác nhận, không tạo thêm nắp/hộp/bộ phận.

## Box 2 · Cảnh 1 — Hook chính hãng trong kho

Gồm đúng 7 shot, HARD CUT tại 2,5; 4,2; 6,0; 6,9; 7,8 và 9,1 giây.

- **0–2,5:** Mở bằng cảnh quay chuyển động với nhân vật, trang phục, kho và sản phẩm theo các ảnh đính kèm trực tiếp. Với Thành phần, ảnh chung giữ nhận diện và bố cục kho; không ép nó thành khung hình đầu. Với Start Frame, chuyển động bắt đầu từ ảnh mở riêng của cảnh đang được gắn. Cô gái trong ảnh đính kèm đứng cạnh bàn dài đầy hàng trong kho, nhìn camera và bắt đầu nói ngay. Lúc đầu hai tay để tự nhiên, sau đó cầm một sản phẩm lên giới thiệu.
- **HARD CUT 2,5 · 2,5–4,2:** Cận cảnh thao tác sử dụng chính trên mặt bếp hoặc bề mặt phù hợp.
- **HARD CUT 4,2 · 4,2–6,0:** Cận bao bì trong kho, mặt trước hướng về camera, thấy rõ chi tiết nhận diện.
- **HARD CUT 6,0 · 6,0–6,9:** Quay lại cô gái trong kho cầm sản phẩm và nói tiếp.
- **HARD CUT 6,9 · 6,9–7,8:** Demo sử dụng lần hai ở góc ngang hoặc vật thể khác.
- **HARD CUT 7,8 · 7,8–9,1:** Demo góc trên xuống hoặc góc gần khác, hoàn thiện thao tác chính.
- **HARD CUT 9,1 · 9,1–10:** Kết quả sau demo.

**VOICE:** 48–52 từ, bắt đầu ngay giây 0, chạy liên tục qua các cú cắt. Giữ nguyên khung:

"Nhà bác nào hay phải [nhu cầu sử dụng] thì cứ chọn cho em cái loại [đặc điểm 1], [đặc điểm 2] mà hàng chính hãng thương hiệu sản xuất như này mà dùng cho yên tâm ạ. Vừa [lợi ích khi dùng] mà có [thao tác chính] cũng [kết quả của thao tác]."

Không nhắc mở bán, giá ưu đãi hoặc câu chốt mua hàng ở cảnh 1.

## Box 3 · Cảnh 2 — Mở bán, giá ưu đãi và thông số

Gồm đúng 5 shot, HARD CUT tại 2,6; 4,1; 6,1 và 8,0 giây.

- **0–2,6:** Cô gái trong kho ở góc máy mới, giữ đầy đủ trang phục, kho và bàn hàng đã chọn; viết lại các chi tiết này trong prompt hiện tại. Cô cầm hoặc giới thiệu sản phẩm, nhìn camera và bắt đầu nói câu mở bán ngay từ giây 0.
- **HARD CUT 2,6 · 2,6–4,1:** Cận bao bì và chi tiết chính. Một tay giữ sản phẩm, tay còn lại chỉ nhẹ vào nắp, miệng hộp, lỗ treo, nút bấm hoặc chi tiết đang giới thiệu.
- **HARD CUT 4,1 · 4,1–6,1:** Sản phẩm treo trong bếp, đặt trên kệ bếp, treo trong tủ hoặc đặt tại nơi cất giữ phù hợp.
- **HARD CUT 6,1 · 6,1–8,0:** Mở nắp, mở miệng hộp, rút một sản phẩm hoặc lấy một đơn vị ra sử dụng.
- **HARD CUT 8,0 · 8,0–10:** Demo khả năng chính lên vật thể hoặc tình huống đang được VOICE nhắc tới.

**VOICE:** 62–66 từ, bắt đầu ngay giây 0, chạy liên tục qua các cú cắt. Giữ nguyên khung:

"Ngay hôm nay, bên em vừa mới mở bán sản phẩm này trên TikTok nên đang để giá ưu đãi cho các bác dùng thử trải nghiệm. Nguyên cả một [đơn vị bán] to như này là [số lượng hoặc thông số chính], [thông số bổ sung] nên có thể dễ dàng [khả năng chính]."

Được nói “giá ưu đãi”. Không nói giá cụ thể, số tiền, phần trăm giảm, giá gạch hoặc mức giá so sánh. Không thêm “bấm giỏ hàng” hoặc “kiểm tra giá theo tài khoản”.

## Box 4 · Cảnh 3 — Kết quả, bảo quản và câu chốt

Gồm đúng 7 shot, HARD CUT tại 1,4; 2,5; 3,4; 5,0; 6,9 và 8,0 giây.

- **0–1,4:** Cận cảnh thao tác chính với sản phẩm.
- **HARD CUT 1,4 · 1,4–2,5:** Hoàn thiện thao tác, kết quả hiện rõ.
- **HARD CUT 2,5 · 2,5–3,4:** Mang vật thể đã xử lý hoặc sản phẩm đã chuẩn bị xong đến tủ lạnh, tủ bếp, bàn làm việc hoặc nơi bảo quản phù hợp.
- **HARD CUT 3,4 · 3,4–5,0:** Mở tủ hoặc ngăn chứa và đặt vật thể vào trong.
- **HARD CUT 5,0 · 5,0–6,9:** Quay lại cô gái trong kho cạnh bàn dài đầy hàng, cầm hoặc giới thiệu sản phẩm và nói câu chốt.
- **HARD CUT 6,9 · 6,9–8,0:** Cận bao bì lần cuối trong kho.
- **HARD CUT 8,0 · 8,0–10:** Sản phẩm treo trong bếp, đặt trên kệ bếp hoặc để sẵn tại nơi cất giữ phù hợp. Kết thúc đúng lúc VOICE nói “để sẵn trong [nơi cất giữ] mà dùng cho tiện nhé.”

**VOICE:** 54–58 từ, bắt đầu ngay giây 0, chạy liên tục qua các cú cắt. Giữ nguyên khung:

"Giúp [kết quả chính] và [kết quả lâu dài], đồng thời [lợi ích phụ] nữa ạ. Nhà bác nào hay phải [tình huống dùng thường xuyên] thì sắm lấy vài [đơn vị bán] như này để sẵn trong [nơi cất giữ] mà dùng cho tiện nhé."

Không thêm “bấm giỏ hàng”, “kiểm tra giá”, “chốt đơn” hoặc lời kêu gọi khác.

## Quy tắc chung của Chatbot 4 Kho Đóng Gói – Hook Chính Hãng Yên Tâm

- Tổng số shot của ba cảnh là 19 shot: cảnh 1 gồm 7 shot, cảnh 2 gồm 5 shot, cảnh 3 gồm 7 shot.
- Mỗi HARD CUT đổi sang khung hình có bố cục và hành động riêng. Không dùng lia, xoay hoặc zoom liên tục để giả chuyển cảnh.
- VOICE xưng “em”, gọi “các bác”, không xưng “em Mai”. Mô tả giọng đọc theo mục 3.5 của SKILL.md trong từng prompt video, đặt ngoài lời thoại trước nhãn VOICE; đọc rõ chữ, lời thoại liên tục qua các cú cắt.
- Đếm từ theo khoảng trắng, bỏ nhãn VOICE khỏi số đếm. Đặt VOICE ở cuối mỗi box video.
- Hành động phải khớp từng phần VOICE.
- Sản phẩm trong kho, demo, tủ bảo quản và nơi cất giữ phải đúng mẫu, đúng màu, đúng bao bì và đúng kích thước tương đối.
- Không phụ đề, watermark, chữ quảng cáo mới hoặc logo mới.
- Nếu cần dựng riêng các shot rồi ghép, giữ đúng mốc HARD CUT, dùng video chuyển động thật và một VOICE liên tục cho toàn cảnh, tổng 10 giây. Không tự chuyển khỏi chế độ gắn ảnh đã xác định tại mục 1.3 chỉ vì có ảnh tham chiếu chung. Nếu công cụ không đọc hết lời thoại trong 10 giây, giữ khung và số từ của mẫu, ưu tiên thu voice riêng rồi căn với video; không tự bỏ shot hoặc tăng thời lượng.

## Định dạng đầu ra · Chatbot 4 Kho Đóng Gói – Hook Chính Hãng Yên Tâm

Khi tạo trọn bộ, xuất năm khối mã Markdown `text` độc lập có tiêu đề in đậm bên ngoài: **PROMPT SHEET SẢN PHẨM NHIỀU GÓC 16:9** theo mục 2.1 của SKILL.md, **Box 1 — PROMPT ẢNH THAM CHIẾU**, **Box 2 — VIDEO CẢNH 1**, **Box 3 — VIDEO CẢNH 2**, **Box 4 — VIDEO CẢNH 3**. Mỗi prompt tự đủ nghĩa theo mục 1.4; VOICE và lời thoại nằm cuối khối video. Thay mọi chỗ trống của khung bằng thông tin đã xác nhận trước khi xuất; không chép dấu ngoặc kép bao toàn bộ lời thoại mẫu.

Nếu người dùng chỉ yêu cầu một số cảnh, chỉ xuất phần đó và giữ số Box tương ứng. Khi yêu cầu ảnh riêng từng cảnh cùng video, dùng Start Frame và xuất cặp khối ảnh/video cho từng cảnh, theo mục 6 của SKILL.md; ảnh mở Cảnh 3 phải là demo, không phải cảnh người bán tại kho.
