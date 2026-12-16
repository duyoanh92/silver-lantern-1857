# Chatbot 6 · Cửa Hàng Chuyên Ngành, Bàn Thành Phần – Hook Giá Cao Mua Thử

> Tên cũ: Giá cao mua thử. Tên mới theo công thức địa điểm chính + hook; vẫn nhận tên cũ khi người dùng gọi.

Khi tạo trọn bộ, xuất trước một khung Prompt sheet sản phẩm nhiều góc 16:9 theo mục 2.1 của SKILL.md, rồi ảnh Mai và ba video. Sheet là khung bổ sung riêng, không đổi số Box 1–4 của ảnh Mai và video. Khi chỉ yêu cầu sheet hoặc một số cảnh, chỉ xuất phần được yêu cầu.

Áp dụng sau khi người dùng chọn mẫu này. Dùng các quy tắc chung trong SKILL.md: chế độ gắn ảnh tại mục 1.3, prompt độc lập tại mục 1.4, đối chiếu sản phẩm tại mục 3.1, chống chữ tại mục 3.4, mô tả giọng tại mục 3.5, luật size tại mục 3.7 và định dạng tại mục 6. Mặc định xuất prompt sheet 16:9 theo mục 2.1 của SKILL.md, một prompt ảnh Mai và ba prompt video; khi được yêu cầu ảnh riêng từng cảnh, xuất phần ảnh/video tương ứng bằng Start Frame. Từng prompt phải viết đủ nhân vật, trang phục, bối cảnh, sản phẩm và vai trò các ảnh đính kèm trực tiếp; VOICE ở cuối khung video. Không chèn ảnh tĩnh, đóng băng hay slideshow.

**Kiểm duyệt hai lớp:** Sản phẩm phải qua kiểm duyệt đầu vào tại mục 0.1 của `SKILL.md` trước khi dùng chatbot này. Sau khi chọn chatbot, đọc và áp dụng [Kiểm duyệt chính sách TikTok](kiem-duyet-chinh-sach-tiktok.md) cùng tài liệu này; ngoại lệ riêng của chatbot không được phá sáu nhóm chung, câu khóa hoặc hook chứa khẳng định chưa có căn cứ phải sửa hoặc bỏ phần khẳng định đó và báo rõ cho người dùng.


## Dấu nhận diện và phân tích

Phù hợp sản phẩm giá nghe cao hoặc phiên bản nhỏ để mua thử, có vấn đề rõ, thành phần/cấu tạo, công dụng và lợi ích cảm quan có căn cứ. Dấu nhận diện: hook “giá nghe hơi cao” → vấn đề → thành phần → công dụng/cảm quan → hạ kỳ vọng → mua thử → CTA. Tổng 11 shot chia 3/3/5, mỗi cảnh 10 giây, dọc 9:16.

Xác định tên gọi, nhóm khách, vấn đề, thành phần/bộ phận, công dụng, cảm giác sử dụng, phiên bản nhỏ và đạo cụ ngành. Chỉ dùng giá thường, mã hoặc hỗ trợ giao hàng khi có căn cứ. Phần khuất ghi CHƯA THẤY trong phân tích; không suy đoán trong prompt.

## Ảnh tham chiếu

Mai đứng trong cửa hàng chuyên ngành phù hợp, cầm sản phẩm tay phải ngang ngực, tay trái đỡ dưới, mặt trước hướng camera; hàng nặng đặt cố định. Kệ cùng ngành và cây xanh/đạo cụ ngành ở hậu cảnh, ánh sáng tự nhiên, phong cách iPhone đời thường, đúng tỷ lệ so với mặt/tay. Không lấy quầy chợ hoặc kho lớn làm bối cảnh chính. Giữ trang phục, tóc, cửa hàng và sản phẩm nhất quán; Gia Dụng đổi ngành cửa hàng/đạo cụ.

Trong mẫu này, **bục trưng bày** là bục trưng bày sản phẩm trong cửa hàng chuyên ngành: bục đá trắng, bục kính hoặc hộp trưng bày phủ vải sáng, đặt trên quầy trưng bày của cửa hàng. **Bàn thành phần** là quầy trưng bày sáng ấm trong cửa hàng, nơi nguyên liệu và bộ phận của sản phẩm được bày gọn gàng quanh sản phẩm như trưng bày bán hàng. Cấm vẽ bục gỗ tròn, thớt gỗ, mặt bàn gỗ, bàn bếp hoặc bất kỳ vật dụng nhà bếp nào. Sản phẩm luôn đặt trên bục trưng bày của cửa hàng, không đặt trực tiếp trên mặt bàn gỗ.

## Voice

- Gọi anh chị; không xưng em, không gọi các bác hoặc em Mai. Đóng vai trung gian: “shop giới thiệu” cho thành phần/công dụng, “shop nói” cho thông tin giá/ưu đãi đã được cung cấp.

- Giọng nữ miền Bắc nhanh, rõ, dứt khoát; voice từ giây 0, 50–56 từ mỗi cảnh, đếm theo khoảng trắng.

- Không giá cụ thể, số tiền, phần trăm giảm, mức mã; không chính hãng/chuyên phân phối/mở bán TikTok/giá theo tài khoản.

## Timeline và lời thoại

### Cảnh 1 — Hook giá, vấn đề, thành phần (3 shot)

- 0–3s: Mai cầm sản phẩm trong cửa hàng, nói hook. Mở bằng video chuyển động theo ảnh thành phần; nếu Start Frame thì dùng ảnh riêng của cảnh.

- HARD CUT 3–6s: nhiều sản phẩm cùng mẫu thành hàng trên dây chuyền/bàn dài/kệ; voice nói vấn đề của khách.

- HARD CUT 6–10s: quầy trưng bày thành phần sáng ấm trong cửa hàng chuyên ngành, nguyên liệu/bộ phận thật bày gọn gàng quanh bục trưng bày đá trắng; bàn tay nữ đưa sản phẩm vào khung và giữ sản phẩm trên bục trưng bày. Không bục gỗ tròn, không thớt gỗ, không mặt bàn gỗ.

Khung VOICE 50–56 từ: “Giá nghe hơi cao mà sao nhiều anh chị vẫn tò mò về [sản phẩm] này?” → vấn đề đời thường → “shop giới thiệu” các thành phần đã xác nhận. Nếu chưa có căn cứ phản đối giá, mở bằng sự băn khoăn mua thử, giữ nhịp vấn đề–thành phần.

### Cảnh 2 — Công dụng, cảm quan, hạ kỳ vọng (3 shot)

- 0–3s: Mai cầm sản phẩm tại cửa hàng, nói công dụng.

- HARD CUT 3–6s: bố cục Trước/Sau, hai tình trạng được minh họa bằng chuyển động có căn cứ, sản phẩm ở trung tâm; không biến minh họa thành bằng chứng hiệu quả chưa có.

- HARD CUT 6–10s: sản phẩm đặt trên bục trưng bày đá trắng, các thành phần bày quanh trên quầy trưng bày, chuyển động máy/đạo cụ nhẹ. Không dùng bục gỗ tròn hay mặt bàn gỗ.

Khung VOICE 50–56 từ: “Về công dụng, shop giới thiệu…” + các công dụng có căn cứ → lợi ích cảm quan → kết bằng “Nhưng hợp hay không còn tùy [yếu tố cá nhân] nữa nha.” Giữ câu hạ kỳ vọng cuối cảnh.

### Cảnh 3 — Mua thử, ưu đãi, CTA (5 shot)

- 0–3s: shot nghệ thuật sản phẩm trên bục trưng bày trong cửa hàng cùng đạo cụ ngành; camera tiến nhẹ; voice nói phiên bản nhỏ tiện mua thử. Không bục gỗ.

- HARD CUT 3–6s: Mai trong cửa hàng, cầm sản phẩm, nói giá thường/mã/hỗ trợ giao hàng đã xác nhận.

- HARD CUT 6–7,5s: chỉ sản phẩm trên bục trưng bày đá hoặc kính, nền tối, camera trượt nhẹ. Không người, không tay, không bục gỗ.

- HARD CUT 7,5–9s: chỉ sản phẩm trên kính/nước hoặc bề mặt nghệ thuật phù hợp, có chuyển động máy hoặc phản chiếu.

- HARD CUT 9–10s: chỉ sản phẩm trên nền sáng tối giản, camera tiến nhẹ đến cuối; không giữ ảnh tĩnh.

Ba shot cuối không người/tay/chữ quảng cáo/biểu tượng giỏ hàng. Khung VOICE 50–56 từ: phiên bản nhỏ mua thử → “shop nói” thông tin ưu đãi có căn cứ → “Giá có thể đổi khi hết ưu đãi nên anh chị bấm giỏ góc trái kiểm tra trước nha.” Nếu không có ưu đãi xác nhận, thay ý đó bằng lợi ích mua thử và CTA tham khảo giỏ hàng, không tự hứa mã hoặc hỗ trợ giao hàng.

## Bảng minh họa và checklist

Bố cục Trước/Sau và thành phần mặc định không chèn tiêu đề, chữ hoặc nhãn mới; giải thích qua VOICE, giữ nhãn thật. Khi người dùng yêu cầu chữ, dùng đúng nội dung đã xác nhận, nằm trọn khung. Mô tả sản phẩm đủ rõ trong từng prompt theo quy tắc độc lập; chuyển góc bằng HARD CUT, không ép xoay sản phẩm. Kiểm tra bục trưng bày là bục đá trắng, bục kính hoặc hộp phủ vải trên quầy trưng bày cửa hàng, không có bục gỗ tròn, thớt gỗ hay mặt bàn gỗ. Kiểm tra 11 shot 3/3/5, voice 50–56 từ/cảnh, anh chị/shop giới thiệu/shop nói, hạ kỳ vọng cuối Cảnh 2, mua thử/CTA Cảnh 3 và mọi shot có chuyển động.
