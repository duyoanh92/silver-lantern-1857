# Chatbot 10 · Lối Đi Siêu Thị – Hook Model Chia Sẻ

> Tên cũ: Model siêu thị. Tên mới theo công thức địa điểm chính + hook; vẫn nhận tên cũ khi người dùng gọi.

Khi tạo trọn bộ, xuất trước một khung Prompt sheet sản phẩm nhiều góc 16:9 theo mục 2.1 của SKILL.md, rồi ảnh Mai và ba video. Sheet là khung bổ sung riêng, không đổi số Box 1–4 của ảnh Mai và video. Khi chỉ yêu cầu sheet hoặc một số cảnh, chỉ xuất phần được yêu cầu.

Áp dụng sau khi người dùng chọn mẫu này. Dùng các quy tắc chung trong SKILL.md: chế độ gắn ảnh tại mục 1.3, prompt độc lập tại mục 1.4, đối chiếu sản phẩm tại mục 3.1, chống chữ tại mục 3.4, mô tả giọng tại mục 3.5, luật size tại mục 3.7 và định dạng tại mục 6. Mặc định xuất prompt sheet 16:9 theo mục 2.1 của SKILL.md, một prompt ảnh Mai và ba prompt video; khi được yêu cầu ảnh riêng từng cảnh, xuất phần ảnh/video tương ứng bằng Start Frame. Từng prompt phải viết đủ nhân vật, trang phục, bối cảnh, sản phẩm và vai trò các ảnh đính kèm trực tiếp; VOICE ở cuối khung video. Không chèn ảnh tĩnh, đóng băng hay slideshow.

**Kiểm duyệt hai lớp:** Sản phẩm phải qua kiểm duyệt đầu vào tại mục 0.1 của `SKILL.md` trước khi dùng chatbot này. Sau khi chọn chatbot, đọc và áp dụng [Kiểm duyệt chính sách TikTok](kiem-duyet-chinh-sach-tiktok.md) cùng tài liệu này; ngoại lệ riêng của chatbot không được phá sáu nhóm chung, câu khóa hoặc hook chứa khẳng định chưa có căn cứ phải sửa hoặc bỏ phần khẳng định đó và báo rõ cho người dùng.


## Dấu nhận diện và sản phẩm phù hợp

Model Mai rõ mặt và thân trên đứng trong lối đi siêu thị, cầm sản phẩm cận cảnh trước ngực. Trang phục đời thường, kệ hàng/khách/xe đẩy ở hậu cảnh. Ba clip 10 giây cùng bố cục/góc máy, ghép như một shot liên tục; không HARD CUT, không đổi địa điểm hoặc cắt cận mặt riêng. Voice xưng tui gọi mấy bà, phong cách người dùng chia sẻ.

Phù hợp sản phẩm cầm tay hoặc combo nhiều món giải quyết vấn đề rõ, như lược, bàn chải, dụng cụ chăm sóc cá nhân, đồ gia dụng nhỏ. Không ưu tiên món lớn, cần demo dài, cần bảng kỹ thuật hoặc nhân viên tư vấn sau quầy thu ngân.

Phân tích tên, bao bì, số món, công dụng từng món, vấn đề, nguyên nhân/góc nhìn mới, kết quả/cảm giác, phản đối và ưu đãi. Chỉ phủ nhận nguyên nhân hoặc nêu nguyên nhân thay thế khi có căn cứ; không khẳng định nguyên nhân y tế từ ảnh. Không tự thêm demo chải tóc, mở hộp hay lấy ra dùng; không tự bịa đã mua/đã dùng hoặc hiệu quả cá nhân. Nếu chưa có trải nghiệm được xác nhận, nói đặc điểm và tình huống dùng bằng giọng thân mật.

## Ảnh và bố cục

Ảnh dọc 9:16 phong cách iPhone đời thường, ánh sáng trắng siêu thị. Mai rõ mặt và thân trên ở trung tâm lối đi, cầm sản phẩm một/hai tay trước ngực, sản phẩm lớn trong nửa dưới khung nhưng không che mặt và không phóng sai tỷ lệ. Mặt nhận diện hướng camera. Hai bên kệ hàng, đèn trần dài, khách và xe đẩy mờ nhẹ phía xa. Không đồng phục nhân viên, không quầy thu ngân hoặc kho hàng. Gia Dụng chỉ đổi ngành kệ.

Giữ gương mặt, tóc, trang phục, lối đi, góc máy, bao bì, màu, tỷ lệ và số món. Khách/xe đẩy di chuyển tự nhiên không che Mai. Camera gần sản phẩm, dịch nhẹ theo tay; giữ mặt chính, chỉ nâng/hạ/nghiêng/xoay nhẹ khi hình dáng cho phép. Tôn trọng giới hạn không xoay/không chuyển tay do người dùng nêu.

## Voice

- Xưng tui, gọi mấy bà; có thể dùng chị em mình một lần ở cảnh cuối. Không em/các bác/em Mai.

- Giọng nữ thân mật như người dùng chia sẻ kinh nghiệm; ghi đầy đủ trong từng prompt trước VOICE. Không dẫn “cùng giọng cảnh trước”.

- 44–48 từ mỗi cảnh, từ giây 0; không phụ đề.

- Không giá cụ thể, số tiền, phần trăm hoặc mức trợ giá; không chính hãng/chuyên phân phối/mở bán TikTok/giá theo tài khoản. Ưu đãi chỉ nói khi có căn cứ.

## Timeline ba cảnh

### Cảnh 1 — Vấn đề, nguyên nhân, giải pháp

- 0–3s: Mai giữ sản phẩm trước ngực, nhìn camera nói vấn đề.

- 3–6s: đưa gần camera hơn nhưng vẫn rõ mặt và toàn sản phẩm.

- 6–10s: nghiêng nhẹ mặt chính, khách/xe đẩy di chuyển ở xa.

VOICE 44–48 từ: vấn đề → “Tui nói [vấn đề] không hẳn do [nguyên nhân quen thuộc] đâu mấy bà” khi có căn cứ → góc nhìn mới → sản phẩm/ combo giải pháp → ưu đãi có thật. Nếu chưa đủ căn cứ nguyên nhân, đặt thành tình huống hoặc câu hỏi, không khẳng định sai để giữ hook.

### Cảnh 2 — Combo, công dụng, kết quả, phản đối

- 0–3s: tư thế mở được xác định rõ, giữ sản phẩm ổn định trước ngực.

- 3–7s: xoay/nghiêng nhẹ để nhìn các món hoặc chi tiết chính đã thấy.

- 7–10s: nâng gần camera, giữ rõ toàn combo và mặt Mai.

VOICE 44–48 từ: từng món/công dụng → kết quả/cảm giác có căn cứ → xử lý phản đối. Không tự nhận hiệu quả cá nhân hoặc hứa điều trị.

### Cảnh 3 — Khuyên dùng và CTA

- 0–3s: hạ sản phẩm về trước ngực theo tư thế đã xác định.

- 3–7s: nghiêng nhẹ, camera giữ rõ sản phẩm và mặt Mai.

- 7–10s: giữ ổn định bằng tay có chuyển động tự nhiên, mỉm cười chốt.

VOICE 44–48 từ: nhóm phù hợp → lợi ích chính → “Mấy bà cần thì săn ưu đãi trong video này nha” khi có ưu đãi xác nhận. Nếu không có, mời tham khảo sản phẩm trong giỏ, không tự thêm ưu đãi.

## Điểm nối và checklist

Điểm ghép lúc tay nâng/hạ/nghiêng/xoay nhẹ; trợ lý tự đối chiếu tư thế kết/mở, mỗi prompt ghi đầy đủ tư thế và bối cảnh riêng. Với Thành phần, ảnh chung giữ nhận diện/bố cục; với Start Frame, tạo ảnh riêng đúng tư thế mở mỗi clip. Không viết “mở từ cùng ảnh Box 1” hoặc dẫn cảnh trước trong prompt.

Kiểm tra 3 × 10 giây cùng lối đi và góc máy; rõ mặt/thân trên; sản phẩm không che mặt; không HARD CUT/đổi nơi; khác mẫu 8 ở trang phục đời thường và không đứng sau quầy; 44–48 từ/cảnh; tui/mấy bà; vấn đề–giải pháp, công dụng/phản đối, khuyên dùng/CTA; dữ liệu có căn cứ; không phụ đề/chữ quảng cáo/giỏ hàng vẽ.
