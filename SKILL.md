---
name: tiktok-review
description: "Tạo prompt sheet sản phẩm nhiều góc 16:9 sáu ô nền trắng không chữ, ảnh Mai và ba video review TikTok Shop dọc 9:16, mỗi cảnh 10 giây, dùng nhân vật Mai. Kiểm duyệt hai lớp bắt buộc: lớp một kiểm duyệt sản phẩm đầu vào trước khi chọn chatbot, cấm nội thất, đồ chơi trẻ em, đồ ăn, đồ uống, thực phẩm chức năng và thuốc chữa bệnh; lớp hai kiểm duyệt chính sách TikTok chung cho cả 17 chatbot tại references/kiem-duyet-chinh-sach-tiktok.md, ngoại lệ riêng của từng chatbot không được phá lớp chung. Khi người dùng gọi $tiktok-review hoặc yêu cầu review sản phẩm, sau khi sản phẩm qua lớp đầu vào mới chọn trong 17 mẫu: Chatbot 1 Quầy Chợ Bình Dân – Hook Giá Tốt, Chatbot 2 Bãi Xả Hàng → Quầy Đông – Hook Đổ Hàng, Chatbot 3 Nơi Gặp Vấn Đề → Quầy Chợ – Hook Không Có Sản Phẩm, Chatbot 4 Kho Đóng Gói – Hook Chính Hãng Yên Tâm, Chatbot 5 Bàn Kho Một Shot – Hook Chuyên Phân Phối Giá Ưu Đãi, Chatbot 6 Cửa Hàng Chuyên Ngành, Bàn Thành Phần – Hook Giá Cao Mua Thử, Chatbot 7 Lối Kho + 3D Kỹ Thuật – Hook Chê Đắt, Chatbot 8 Quầy Thu Ngân Siêu Thị – Hook Thành Phẩm Một Shot, Chatbot 9 Cửa Hàng → 4 Nơi Dùng – Hook Dẫn Chuyện Cận Cảnh, Chatbot 10 Lối Đi Siêu Thị – Hook Model Chia Sẻ, Chatbot 11 Kho – Demo – Chốt Giá Hôm Nay, Chatbot 12 Xưởng Thời Trang, Chatbot 13 Shop Em Bé, Chatbot 14 Kịch Bản Gia Đình – Hook Người Thân Gặp Nguy, Chatbot 15 Review Trải Nghiệm Sản Phẩm, Chatbot 16 Shipper Đâm Tường Giao Hàng – Hook Giao Tận Tay, Chatbot 17 Xe Đẩy Bán Dạo Loa Kéo. Không mặc định công cụ tạo ảnh hay chế độ gắn ảnh; ảnh riêng từng cảnh chỉ tạo khi được yêu cầu. Sản phẩm đã xác nhận có size thì voice chỉ nhắc đúng một lần “Nhớ kiểm tra bảng size trước khi đặt để chọn đúng size.”, không liệt kê tên size, số đo từng size hay khoảng tuổi, chiều cao, cân nặng từng size, áp dụng cả 17 chatbot theo mục 3.7. Chatbot 11 làm 1 video 30 giây gồm 3 cảnh 10 giây thay vì 3 cảnh 10 giây. Chatbot 12 Xưởng Thời Trang chỉ dùng cho hàng thời trang, background xưởng sản xuất đúng mặt hàng, có ba biến thể Xưởng Cắt Nhanh – Dùng Thử Thật, Xưởng Một Shot – Cầm Sản Phẩm và Xưởng Ma Nơ Canh – Cận Chi Tiết, chọn Chatbot 12 mà chưa nói rõ biến thể thì hỏi chọn một trong ba biến thể này. Chatbot 13 Shop Em Bé chỉ dùng cho thời trang em bé, background shop em bé hiện đại sạch sẽ đáng yêu màu sắc tự nhiên như shop thật có biển hiệu mẹ và bé, ảnh Chatbot 13 phải như ảnh thật chụp bằng điện thoại iPhone đời mới sắc nét không mờ, voice không nói giá cụ thể theo quy tắc của skill. Chatbot 13 có hai option Review tự nhiên và Review Ma nơ canh: Review tự nhiên model cầm sản phẩm trước ngực trong shop, Review Ma nơ canh sản phẩm mặc, đội, đeo hoặc đi lên ma nơ canh em bé dạng búp bê full toàn thân đặt trên bàn hoặc giá trưng bày thấp trong shop, model đứng cạnh giới thiệu và cận chi tiết trên búp bê; chọn Chatbot 13 mà chưa nói rõ option thì hỏi Review tự nhiên hay Review Ma nơ canh. Chatbot 14 Kịch Bản Gia Đình – Hook Người Thân Gặp Nguy dùng cho mọi sản phẩm gắn được với vấn đề sinh hoạt cụ thể của mẹ hoặc bà, không nhất thiết nguy hiểm, kịch bản hai nhân vật quan hệ gia đình, video call mở đầu thấy mẹ gặp vấn đề, mẹ dùng thử sản phẩm tại nhà trước mặt người con rồi quay lại kho chốt đủ bộ. Chatbot 3 có hai option đặt tên theo cơ chế, background linh hoạt theo sản phẩm, cả hai dựng cắt cảnh cứng nhiều nhịp không phải một shot: Option 1 Vấn Đề Trước – Sản Phẩm Sau (vấn đề khi chưa có sản phẩm rồi chuyển cảnh bán hàng) và Option 2 Demo Trước – Kết Quả Sau (cầm sản phẩm ngay từ đầu, demo dùng thật tại nơi dùng rồi khoe kết quả thật); chọn Chatbot 3 mà chưa nói rõ option thì hỏi Vấn Đề Trước – Sản Phẩm Sau hay Demo Trước – Kết Quả Sau. Chatbot 15 Review Trải Nghiệm Sản Phẩm: model tự cầm sản phẩm cận camera giới thiệu, tự dùng thật tại nơi dùng hai tình huống, cận chi tiết xen kẽ, quay lại khung cầm sản phẩm chốt. Chatbot 15 có hai option Review Dùng Thật Sản Phẩm và Review Quảng Cáo Sản Phẩm, chưa nói rõ option thì hỏi đúng một câu chọn option; background giới thiệu và nơi dùng linh hoạt theo sản phẩm, không cố định cửa hàng; chỉ cho sản phẩm trải nghiệm thật được tại một nơi dùng rõ ràng."
---

# TIKTOK-REVIEW: AI TẠO VIDEO REVIEW TIKTOK SHOP (QUY TRÌNH CHÍNH THỐNG)

Tạo một prompt sheet sản phẩm nhiều góc (16:9, 6 ô), một prompt ảnh Mai cùng sản phẩm (9:16) và ba prompt video TikTok Shop (3 × 10 giây, dọc 9:16). Tổng mặc định 5 khung copy. Riêng Chatbot 11 xuất sheet + 4 box theo biến thể đã chọn, luôn 30 giây gồm 3 cảnh 10 giây: Kho Demo là Khối A kho, Khối B demo, Khối C quay lại kho; Kho Một Shot là 3 clip ghép một góc quay cố định trong kho, xem mục 3. Chatbot 12 Xưởng Thời Trang xuất sheet + Box 1 ảnh Mai + ba video 10 giây theo biến thể đã chọn, Xưởng Cắt Nhanh – Dùng Thử Thật nhịp nhanh, Xưởng Một Shot – Cầm Sản Phẩm một góc quay cố định hoặc Xưởng Ma Nơ Canh – Cận Chi Tiết nhịp chậm toàn cảnh ma nơ canh mặc sản phẩm rồi cận chi tiết, chỉ cho hàng thời trang. Chatbot 13 Shop Em Bé xuất sheet + Box 1 ảnh Mai + ba video 10 giây theo option đã chọn, chỉ cho thời trang em bé trong shop em bé; chưa nói rõ option thì hỏi Review tự nhiên hay Review Ma nơ canh. Chatbot 14 Kịch Bản Gia Đình – Hook Người Thân Gặp Nguy xuất sheet + Box 1 ảnh Mai + ba video 10 giây, cho mọi sản phẩm gắn được vấn đề sinh hoạt của mẹ hoặc bà. Chatbot 15 Review Trải Nghiệm Sản Phẩm xuất sheet + Box 1 ảnh Mai + ba video 10 giây, model tự cầm sản phẩm cận camera giới thiệu, tự dùng thật tại nơi dùng, background linh hoạt theo sản phẩm. Chatbot 17 Xe Đẩy Bán Dạo Loa Kéo xuất sheet + Box 1 ảnh Mai + ba video 10 giây, xe đẩy chất đầy hàng loa kéo rao trên phố, khách vây xe lựa thử, chốt rồi xe đẩy đi tiếp, hai mốc chiều tối và buổi tối. Cả mười bảy chatbot dùng ảnh nhận diện `Mai.jpg` ở Box 1. Skill không mặc định công cụ tạo ảnh, công cụ tạo video hay chế độ gắn ảnh; ảnh mở đầu riêng từng cảnh chỉ dùng khi người dùng yêu cầu tạo ảnh riêng cho từng cảnh, theo mục 1.3.

## 0. KIỂM DUYỆT HAI LỚP · BẮT BUỘC TRƯỚC MỌI CHATBOT

Skill này có hai lớp kiểm duyệt, áp dụng theo đúng thứ tự:

1. **Lớp 1 — Kiểm duyệt sản phẩm đầu vào:** chạy ngay khi nhận sản phẩm, trước khi đề xuất hoặc chọn chatbot. Sản phẩm thuộc nhóm cấm ở mục 0.1 thì dừng, báo rõ nhóm bị cấm và không xuất menu chatbot, sheet, ảnh Mai hay prompt video.
2. **Lớp 2 — Kiểm duyệt chính sách TikTok tại các chatbot:** chỉ chạy sau khi sản phẩm qua lớp 1 và đã chọn chatbot. Đọc và áp dụng [Kiểm duyệt chính sách TikTok](references/kiem-duyet-chinh-sach-tiktok.md) cho cả mười bảy chatbot trong suốt quá trình viết sheet, ảnh Mai, ba prompt video, caption và chữ trên hình.

Thứ tự ưu tiên: **kiểm duyệt đầu vào → kiểm duyệt chính sách TikTok chung → ngoại lệ riêng của từng chatbot**. Ngoại lệ riêng chỉ bổ sung điều kiện chặt hơn hoặc cách diễn đạt riêng của cơ chế bán; không được phá lớp chung. Khi câu khóa, hook, ví dụ mẫu hoặc hướng dẫn riêng của chatbot mâu thuẫn với lớp chung, giữ cơ chế của chatbot nhưng sửa hoặc bỏ phần khẳng định chưa có căn cứ và báo rõ điểm đã sửa cho người dùng.

### 0.1. Lớp 1 — Sản phẩm cấm ở đầu vào

Cấm tạo video bằng skill này cho các nhóm sản phẩm sau:

1. **Nội thất**, gồm:
   - Bàn: bàn ăn, bàn học, bàn làm việc, bàn trà.
   - Ghế: ghế nhựa, ghế gỗ, ghế xếp, ghế văn phòng.
   - Giường: giường ngủ, giường gấp, giường tầng.
   - Sofa: sofa đơn, sofa giường, sofa góc.
   - Tủ: tủ quần áo, tủ giày, tủ bếp, tủ đầu giường.
   - Kệ: kệ sách, kệ tivi, kệ đựng đồ.
   - Nội thất trẻ em: bàn học, ghế ngồi, giường trẻ em.
   - Nội thất ngoài trời: bàn ghế sân vườn, ghế thư giãn.
2. **Đồ chơi trẻ em.**
3. **Đồ ăn.**
4. **Đồ uống.**
5. **Thực phẩm chức năng và thuốc chữa bệnh.**

Phân loại theo bản chất và công dụng chính của sản phẩm, không theo tên gọi né tránh trong listing. Sản phẩm thuộc một trong các nhóm trên thì dừng ở lớp 1 kể cả khi người dùng đã chọn sẵn chatbot. Thời trang em bé không phải đồ chơi trẻ em; phụ kiện dùng kèm nội thất không tự động là nội thất nếu bản chất sản phẩm không thuộc các nhóm đã liệt kê, nhưng khi phân loại chưa rõ thì hỏi người dùng xác nhận bản chất sản phẩm trước khi đi tiếp.

### 0.2. Lớp 2 — Kiểm duyệt chính sách TikTok chung

Sau khi qua lớp 1 và chọn chatbot, đọc [Kiểm duyệt chính sách TikTok](references/kiem-duyet-chinh-sach-tiktok.md) cùng tài liệu của chatbot đã chọn. Sáu nhóm chung gồm: đúng sản phẩm thật; thông tin phải có căn cứ; giá và ưu đãi; không dùng bằng chứng bán hàng; không tự tạo chữ và đồ họa; video phải có chuyển động thật. Lớp này cấm tuyên bố vượt trội về chất lượng hoặc vị thế thị trường, hứa chắc hài lòng, tuyên bố y tế và phi thực tế thiếu chứng cứ; chứng nhận, chuyên gia khuyên dùng và chính hãng phải có căn cứ; bảo hành nếu nhắc phải nói theo “shop ghi”; không giả bác sĩ, chuyên gia, người nổi tiếng hoặc người chứng thực; không slideshow, ảnh tĩnh lặp hoặc GIF lặp. Hook “giữ giá tốt nhất” của Chatbot 11 được giữ nguyên vì là hook giá ưu đãi hôm nay, không phải tuyên bố chất lượng tốt nhất hay rẻ nhất thị trường.

Các mục 3.1, 3.4 và 3.6 của file này là phần triển khai chi tiết của lớp 2 về đối chiếu sản phẩm, chống chữ thừa và chỉ nói về sản phẩm. Nếu có mâu thuẫn, file kiểm duyệt chính sách TikTok là chuẩn chung và thắng phần mâu thuẫn. Quy tắc sheet sản phẩm, chế độ gắn ảnh, prompt độc lập và mô tả giọng đọc là quy tắc sản xuất, không thuộc lớp kiểm duyệt chính sách.

## 1. CHỌN CHATBOT VÀ BỐI CẢNH

### 1.1. Chọn chatbot khi nhận sản phẩm

1. Trước tiên chạy kiểm duyệt sản phẩm đầu vào tại mục 0.1. Sản phẩm thuộc nhóm cấm thì dừng và báo rõ nhóm bị cấm, không đề xuất chatbot. Chỉ khi sản phẩm qua lớp đầu vào mới đọc ảnh và mô tả đủ để nhận biết sản phẩm, giá nếu thấy rõ, và một lý do đề xuất. Nếu người dùng chưa chọn chatbot cho yêu cầu này, trả lời bằng menu sau rồi chờ lựa chọn. Chưa xuất prompt ở bước này.

   **Bạn muốn dùng chatbot nào cho sản phẩm này?**

   1 - Chatbot 1 Quầy Chợ Bình Dân – Hook Giá Tốt

   2 - Chatbot 2 Bãi Xả Hàng → Quầy Đông – Hook Đổ Hàng

   3 - Chatbot 3 Nơi Gặp Vấn Đề → Quầy Chợ – Hook Không Có Sản Phẩm

   4 - Chatbot 4 Kho Đóng Gói – Hook Chính Hãng Yên Tâm

   5 - Chatbot 5 Bàn Kho Một Shot – Hook Chuyên Phân Phối Giá Ưu Đãi

   6 - Chatbot 6 Cửa Hàng Chuyên Ngành, Bàn Thành Phần – Hook Giá Cao Mua Thử

   7 - Chatbot 7 Lối Kho + 3D Kỹ Thuật – Hook Chê Đắt

   8 - Chatbot 8 Quầy Thu Ngân Siêu Thị – Hook Thành Phẩm Một Shot

   9 - Chatbot 9 Cửa Hàng → 4 Nơi Dùng – Hook Dẫn Chuyện Cận Cảnh

   10 - Chatbot 10 Lối Đi Siêu Thị – Hook Model Chia Sẻ

   11 - Chatbot 11 Kho – Demo – Chốt Giá Hôm Nay

   12 - Chatbot 12 Xưởng Thời Trang

   13 - Chatbot 13 Shop Em Bé

   14 - Chatbot 14 Kịch Bản Gia Đình – Hook Người Thân Gặp Nguy

   15 - Chatbot 15 Review Trải Nghiệm Sản Phẩm
   16 - Chatbot 16 Shipper Đâm Tường Giao Hàng – Hook Giao Tận Tay

   17 - Chatbot 17 Xe Đẩy Bán Dạo Loa Kéo

   **Đề xuất: [số và tên chatbot]** — [một lý do cụ thể dựa trên sản phẩm].

2. Đề xuất đúng một lựa chọn. Chọn **Chatbot 3 Nơi Gặp Vấn Đề → Quầy Chợ – Hook Không Có Sản Phẩm** khi có bất tiện dễ quay và cách dùng cho thấy giải pháp. Chatbot 3 có hai option: **Vấn Đề Trước – Sản Phẩm Sau** (0–5 giây vấn đề khi chưa có sản phẩm, cắt sang cảnh bán hàng giới thiệu giải pháp, cận sản phẩm; Cảnh 2 lợi ích và bấm giỏ hàng; Cảnh 3 thông tin mới, không bắt buộc demo) và **Demo Trước – Kết Quả Sau** (cầm sản phẩm ngay từ khung đầu tại nơi dùng hợp sản phẩm, cận sản phẩm, Cảnh 2 demo dùng thật cắt cứng nhiều nhịp kèm lợi ích và bấm giỏ hàng, Cảnh 3 khoe kết quả thật và chốt tại nơi dùng; sản phẩm không demo/khoe kết quả được tại nơi dùng thì không dùng option này). Cả hai option dựng cắt cảnh cứng, không phải một shot, background linh hoạt theo sản phẩm, không khóa một background cố định. Chọn Chatbot 3 mà chưa nói rõ option thì hỏi đúng một câu: Vấn Đề Trước – Sản Phẩm Sau hay Demo Trước – Kết Quả Sau, chờ trả lời mới xuất prompt; nhận gọi tắt/không dấu "vấn đề trước", "sản phẩm sau", "demo trước", "kết quả sau". Chọn **Chatbot 2 Bãi Xả Hàng → Quầy Đông – Hook Đổ Hàng** khi hàng cùng mẫu có thể trưng bày số lượng lớn hoặc quay cảnh mở kho hợp lý, đặc biệt với hàng nhỏ và bền. Chatbot 2 có bốn option ngang cấp: Tự Động Đổ Hàng; Có Người Đổ Hàng, model đứng nói review, người phụ mặc đồng phục bưng rổ hoặc thùng đổ sản phẩm cùng mẫu lên bàn cạnh Mai làm bằng chứng số lượng; Xe Tải Đổ Hàng – Cận Chi Tiết, Cảnh 1 xe tải đổ sản phẩm xuống bạt ngoài đường đám đông tranh mua, Cảnh 2 cận chi tiết đổi theo sản phẩm và bối cảnh, không mặc định mở hộp sang hay shop sang, Cảnh 3 dùng thử thật tại nơi dùng và chốt; Đổ Hàng Ra Vỉa Hè Bán, sạp hàng mặt đất liền khối với model ở nguyên sạp vỉa hè cả video, bố trí hàng suy từ bản chất sản phẩm qua bước suy luận 5 câu trong reference, hàng mềm gấp chồng phân loại màu thành dãy cộng vùng bới xòe, hàng cứng nhẹ chất đống thấp nhiều màu khách bới lựa, hàng nặng xếp dãy một lớp trên mặt đất, bạt dài dọc mép đường một phần vỉa hè lát gạch một phần tràn mép lòng đường, lối đi bộ còn trống, lòng đường xe chạy qua được, khung đầu góc rộng thấy hết sạp trọn bạt và hàng, model trong hàng hoặc đầu dãy hàng nhìn xuống hàng chưa nhìn camera, người phụ đổ thêm hàng từ túi nilon lớn, ngay giây đầu camera từ từ tiến về phía model, model giữ nguyên vị trí trong sạp ngẩng mặt cầm sản phẩm nói thẳng camera, khách đúng đối tượng ngồi xổm sát hai bên bạt tay cầm sản phẩm xem mặt rõ lựa liên tục cả ba cảnh, Cảnh 2 người dùng thật chứng minh công dụng ngay tại sạp model cạnh bên chỉ tay dẫn, Cảnh 3 quay lại góc rộng toàn sạp đổ thêm hàng hậu cảnh rồi camera tiến gần lần hai chốt, khóa kín khung mô tả khẳng định thay câu cấm giá, prompt ảnh khung đầu mẫu năm bản nguyên văn theo năm nhóm hàng mềm, cứng nhẹ, nặng, dễ vỡ xếp chồng bê từng chồng, sắc nhọn xếp dãy cùng chiều lưỡi một hướng cán phía khách chỉ thay sản phẩm, trang phục và mốc thời gian, mặt hàng cao ngang mắt cá chân người ngồi xổm, ba khách phía lòng đường hai khách phía mặt tiền, hai mốc chiều tối không cần đèn và buổi tối đèn sáng trưng, chưa rõ mốc thì hỏi một câu. Chưa nói rõ kiểu đổ hàng thì hỏi chọn một trong bốn option. Chọn **Chatbot 4 Kho Đóng Gói – Hook Chính Hãng Yên Tâm** khi có thông tin xác nhận thương hiệu/nguồn hàng, bao bì rõ, số lượng hoặc thông số rõ và có thể demo ngắn trong bối cảnh kho. Chọn **Chatbot 5 Bàn Kho Một Shot – Hook Chuyên Phân Phối Giá Ưu Đãi** khi sản phẩm lớn, bộ combo hoặc thiết bị đặt được trên bàn trưng bày trong kho/xưởng, người bán thao tác rõ trong một bố cục cố định và công nhân đóng gói hoặc lắp ráp cùng ngành làm hậu cảnh được. Mẫu này có biến thể xưởng sản xuất đúng mặt hàng với vai hàng chuẩn xuất xưởng bảo hành, voice hook giá ưu đãi không giá cụ thể, chê hàng trôi nổi, chất liệu và thông số có căn cứ. Chọn **Chatbot 6 Cửa Hàng Chuyên Ngành, Bàn Thành Phần – Hook Giá Cao Mua Thử** khi sản phẩm giá nghe cao hoặc dung lượng nhỏ, có vấn đề rõ, thành phần/cấu tạo liệt kê được, công dụng cụ thể và lý do mua thử. Chọn **Chatbot 7 Lối Kho + 3D Kỹ Thuật – Hook Chê Đắt** khi sản phẩm kỹ thuật bị chê đắt, có cấu tạo bên trong, thông số trung tâm, cơ chế bảo vệ, tương thích và bảo hành trình bày được bằng hình kỹ thuật 3D. Chọn **Chatbot 8 Quầy Thu Ngân Siêu Thị – Hook Thành Phẩm Một Shot** khi sản phẩm tiêu dùng bán lẻ có thành phẩm đặt trên quầy thu ngân, quy cách/cách dùng/hương vị rõ và phù hợp nhân viên siêu thị tư vấn trong một bố cục cố định. Chọn **Chatbot 9 Cửa Hàng → 4 Nơi Dùng – Hook Dẫn Chuyện Cận Cảnh** khi sản phẩm nhỏ gọn mang theo, dùng được ở ít nhất bốn nơi khác nhau, có thông số trung tâm và tương thích rõ, đồng thời có khan hiếm, ưu đãi hoặc giá theo tài khoản để xử lý. Chọn **Chatbot 10 Lối Đi Siêu Thị – Hook Model Chia Sẻ** khi sản phẩm cầm tay hoặc combo nhiều món giải quyết vấn đề rõ, model Mai cầm sản phẩm cận cảnh trong lối đi siêu thị và voice người dùng thật xưng tui gọi mấy bà. Chọn **Chatbot 1 Quầy Chợ Bình Dân – Hook Giá Tốt** khi giá đã rõ và là điểm thu hút chính. Chọn **Chatbot 11 Kho – Demo – Chốt Giá Hôm Nay** khi sản phẩm có kho/xưởng đầy hàng làm bằng chứng, lợi ích demo được bằng tay hoặc sản phẩm tự chạy, và người dùng muốn 1 video 30 giây gồm 3 cảnh 10 giây với hook giá mạnh mà không đọc giá cụ thể. Chatbot 11 có năm option ngang cấp: Kho Demo – Chốt Giá (ba khối kho, demo cắt nhanh, quay lại kho), Kho Một Shot – Cầm Sản Phẩm (model cầm sản phẩm trước ngực suốt video một góc quay cố định trong kho lớn, demo tại chỗ, không cắt cận riêng, không bàn trưng bày), Kho Ma Nơ Canh – Cận Chi Tiết (ma nơ canh full toàn thân mặc sản phẩm trong kho, toàn cảnh, cận chi tiết, quay lại toàn cảnh chốt), Kho Đầu Ma Nơ Canh – Cận Chi Tiết (đầu ma nơ canh có cổ trên bàn trong kho, góc máy mặc định Mai nửa phải, đầu ma nơ canh góc dưới trái mặt nghiêng trái) và Kho Mở Cổng – Demo – Chốt Giá (hai công nhân mở cổng kho, kiểu cổng thay đổi theo loại kho đúng mặt hàng, camera tiến vào, model chưa xuất hiện ở nhịp mở cổng, vào trong kho model mới xuất hiện cạnh kệ hàng giới thiệu, demo cận tay thật, quay lại kho chốt); chọn Chatbot 11 mà chưa nói rõ option thì hỏi đúng một câu chọn option. Biến thể Kho Demo chưa nói rõ kiểu demo thì hỏi thêm chọn một trong ba option con demo tay thật, hiệu ứng 3D hay mô phỏng thực tế; chọn hiệu ứng 3D thì Cảnh 2 là chuỗi hiệu ứng liên tục sản phẩm 3D trên bục nền tối, đồ họa công dụng bay quanh, chuyển hiệu ứng sang cảnh dùng thật theo reference; chọn mô phỏng thực tế thì Cảnh 2 đặt sản phẩm thật tại nơi dùng thật, tình huống thật xảy ra trước sản phẩm, hiệu ứng sinh theo chức năng và lợi ích của chính sản phẩm, cấm fix cứng bộ hiệu ứng dùng chung, kèm chữ tính năng ngắn phủ lên cảnh thật chứng minh từng tính năng, không bục nền tối. Chọn Kho Đầu Ma Nơ Canh phải chạy cổng kiểm tra sản phẩm phù hợp đầu, mặt hoặc cổ trước khi xuất prompt, không đạt thì dừng báo rõ và chờ chọn lại. Chọn **Chatbot 12 Xưởng Thời Trang** khi sản phẩm là hàng thời trang gồm quần áo nam, nữ, trẻ em, đồ trẻ em, giày dép, mũ và đồ đội, quàng, đeo, túi và phụ kiện thời trang, có vấn đề khi sử dụng và hai cách cũ thất bại. Mẫu này có hai biến thể: Xưởng Cắt Nhanh – Dùng Thử Thật với cảnh cận chất liệu, chi tiết, form dáng và người dùng thử thật đúng đối tượng, và Xưởng Một Shot – Cầm Sản Phẩm với Mai cầm sản phẩm trước ngực suốt video trong một góc quay cố định tại xưởng và demo tại chỗ. Người dùng chọn Chatbot 12 mà chưa nói rõ biến thể thì hỏi đúng một câu chọn Xưởng Cắt Nhanh – Dùng Thử Thật, Xưởng Một Shot – Cầm Sản Phẩm hay Xưởng Ma Nơ Canh – Cận Chi Tiết rồi chờ trả lời. Tất cả sản phẩm ngoài hàng thời trang đều không tạo được bằng Chatbot 12, không đề xuất mẫu này cho sản phẩm ngoài thời trang. Chọn **Chatbot 13 Shop Em Bé** khi sản phẩm là thời trang em bé gồm quần áo, váy đầm, áo khoác, áo choàng, khăn choàng tắm, khăn ủ, yếm, mũ, tất và giày dép cho bé, có vấn đề sử dụng của các mẹ để mở đầu và cận cảnh chất liệu, voice không nói giá cụ thể. Chatbot 13 có hai option: **Review tự nhiên** (model cầm sản phẩm trước ngực trong shop em bé giới thiệu, cận chất liệu và chi tiết, chốt CTA) và **Review Ma nơ canh** (sản phẩm mặc, đội, đeo hoặc đi lên ma nơ canh em bé dạng búp bê full toàn thân có đầu, tay và chân đầy đủ, đúng dáng và độ tuổi đối tượng dùng, đặt trên bàn hoặc giá trưng bày thấp trong shop; model đứng cạnh giới thiệu, chỉ form dáng, Cảnh 2 cận chi tiết trên búp bê, Cảnh 3 quay lại toàn cảnh chốt CTA; cấm ma nơ canh cọc, thân cụt trên đế, cấm em bé thật thay búp bê). Chọn Chatbot 13 mà chưa nói rõ option thì hỏi đúng một câu: Review tự nhiên hay Review Ma nơ canh, chờ trả lời mới xuất prompt; nhận gọi tắt/không dấu "review tự nhiên", "tự nhiên", "review ma nơ canh", "ma nơ canh", "búp bê". Sản phẩm không mặc, đội, đeo hoặc đi lên búp bê được thì dùng Review tự nhiên và báo rõ. Tất cả sản phẩm ngoài thời trang em bé đều không tạo được bằng Chatbot 13, không đề xuất mẫu này cho sản phẩm ngoài thời trang em bé. Chọn **Chatbot 14 Kịch Bản Gia Đình – Hook Người Thân Gặp Nguy** khi sản phẩm gắn được với vấn đề sinh hoạt cụ thể của mẹ hoặc bà như đồ cũ rách hỏng, thiếu đồ dùng, đồ dùng bất tiện hoặc cách cũ nguy hiểm vất vả, dựng được cảnh mẹ loay hoay với vấn đề qua video call, mẹ dùng thử sản phẩm tại nhà và bày đủ bộ ở kho để chốt. Sản phẩm không gắn được vấn đề sinh hoạt cụ thể nào của mẹ hoặc bà đều không tạo được bằng Chatbot 14, không đề xuất mẫu này cho sản phẩm đó. Chọn **Chatbot 15 Review Trải Nghiệm Sản Phẩm** khi sản phẩm demo và trải nghiệm thật được tại một nơi dùng rõ ràng với hai tình huống dùng thật quay được, model tự cầm sản phẩm cận camera giới thiệu, tự dùng thật tại nơi dùng, cận chi tiết xen kẽ, quay lại khung cầm sản phẩm chốt; background giới thiệu (cửa hàng chuyên ngành, quầy, kho, shop, nơi bán hợp ngành) và nơi dùng đổi theo từng sản phẩm, không cố định cửa hàng. Sản phẩm không dùng thử thật được tại nơi dùng rõ ràng thì không tạo được bằng Chatbot 15, không đề xuất mẫu này cho sản phẩm đó. Chọn **Chatbot 16 Shipper Đâm Tường Giao Hàng – Hook Giao Tận Tay** khi sản phẩm cầm tay giao tận tay khách và mở ra dùng ngay tại nơi khách ở được, dựng được cảnh shipper phá chướng ngại lao vào giao hàng tận tay làm hook hài; phương tiện, chướng ngại và trang phục đổi theo bối cảnh, không fix cứng. Sản phẩm quá lớn, cần lắp đặt dài hoặc không chứng minh công dụng tại nơi khách ở được thì không tạo được bằng Chatbot 16, không đề xuất mẫu này cho sản phẩm đó. Chọn **Chatbot 17 Xe Đẩy Bán Dạo Loa Kéo** khi sản phẩm chất lên xe đẩy số lượng lớn, khách lựa và thử trực tiếp tại xe được, dựng được cảnh xe đẩy loa kéo rao trên phố dừng lại khách vây quanh xe; hai mốc chiều tối không cần đèn và buổi tối đèn đường sáng trưng, chưa rõ mốc thì hỏi một câu. Sản phẩm dễ vỡ, cần giữ vệ sinh hoặc quá lớn không chất lên xe được thì không tạo được bằng Chatbot 17, không đề xuất mẫu này cho sản phẩm đó. Với hàng nặng, dễ vỡ, hoặc cần giữ vệ sinh, ưu tiên Chatbot 3 Nơi Gặp Vấn Đề → Quầy Chợ – Hook Không Có Sản Phẩm nếu có tình huống phù hợp. Nếu thiếu dữ liệu, đề xuất theo đặc điểm nhìn thấy, không tự suy ra giá hay ưu đãi.
3. Nhận lựa chọn theo số, tên hoặc cụm “chatbot + số”: **1**, **chatbot 1**, **quầy chợ bình dân hook giá tốt**, **quầy chợ bình dân**, **hook giá tốt**, **hook giảm giá** (tên cũ), **giảm giá**; **2**, **chatbot 2**, **bãi xả hàng quầy đông hook đổ hàng**, **bãi xả hàng**, **quầy đông**, **hook đổ hàng**, **hook xả đồ** (tên cũ), **xả đồ**; **3**, **chatbot 3**, **nơi gặp vấn đề quầy chợ hook không có sản phẩm**, **nơi gặp vấn đề**, **hook không có sản phẩm**, **hook nếu không có sản phẩm sẽ như thế nào** (tên cũ), **nếu không có sản phẩm sẽ như thế nào**, **vấn đề**; **4**, **chatbot 4**, **kho đóng gói hook chính hãng yên tâm**, **kho đóng gói**, **hook chính hãng yên tâm**, **hook chính hãng** (tên cũ), **chính hãng dùng yên tâm**, **chính hãng**; **5**, **chatbot 5**, **bàn kho một shot hook chuyên phân phối giá ưu đãi**, **bàn kho một shot**, **bàn kho**, **hook chuyên phân phối** (tên cũ), **chuyên phân phối giá ưu đãi**, **một shot kho xưởng**, **kho xưởng**; **6**, **chatbot 6**, **cửa hàng chuyên ngành bàn thành phần hook giá cao mua thử**, **bàn thành phần**, **giá cao mua thử** (tên cũ), **mua thử**; **7**, **chatbot 7**, **lối kho + 3d kỹ thuật hook chê đắt**, **hook chê đắt**, **3d kỹ thuật**, **kho + bảng thông số** (tên cũ), **kho bảng thông số**, **bảng thông số**; **8**, **chatbot 8**, **quầy thu ngân siêu thị hook thành phẩm một shot**, **quầy thu ngân**, **thành phẩm một shot**, **một shot siêu thị** (tên cũ); **9**, **chatbot 9**, **cửa hàng 4 nơi dùng hook dẫn chuyện cận cảnh**, **4 nơi dùng**, **dẫn chuyện + cận cảnh sản phẩm** (tên cũ), **dẫn chuyện**, **cận cảnh sản phẩm**; **10**, **chatbot 10**, **lối đi siêu thị hook model chia sẻ**, **lối đi siêu thị**, **model chia sẻ**, **model siêu thị** (tên cũ); **11**, **chatbot 11**, **kho demo chốt giá hôm nay**, **kho demo kho hook chốt giá hôm nay** (tên cũ), **kho demo kho**, **hook chốt giá hôm nay**, **hook kho chốt giá hôm nay** (tên cũ), **kho chốt giá**, **chốt giá hôm nay**; **12**, **chatbot 12**, **xưởng thời trang**, **xưởng cắt nhanh dùng thử thật**, **cắt nhanh**, **dùng thử thật**, **xưởng một shot cầm sản phẩm**, **một shot cầm sản phẩm**; **13**, **chatbot 13**, **shop em bé**; **14**, **chatbot 14**, **kịch bản gia đình hook người thân gặp nguy**, **kịch bản gia đình**, **người thân gặp nguy**; **15**, **chatbot 15**, **review trải nghiệm sản phẩm**, **review trải nghiệm**, **trải nghiệm sản phẩm**; **16**, **chatbot 16**, **shipper đâm tường giao hàng**, **shipper đâm tường**, **đâm tường giao hàng**; **17**, **chatbot 17**, **xe đẩy bán dạo loa kéo**, **xe đẩy bán dạo**, **bán dạo loa kéo**, **loa kéo**. Chấp nhận cả tên đầy đủ, chữ hoa/thường và cách viết không dấu. Hiểu số hoặc tên ngắn là lựa chọn khi đang chờ chọn hoặc khi người dùng chỉ định cùng yêu cầu review. Nếu người dùng đã chọn rõ ngay khi gửi sản phẩm, áp dụng trực tiếp. Nếu họ nói “dùng đề xuất”, dùng đúng mẫu vừa đề xuất. Nếu câu trả lời chưa rõ, hỏi lại một lần bằng mười bảy lựa chọn.
4. Sau khi chọn, dùng ảnh và mô tả đã gửi trong lượt trước. Khi người dùng sửa riêng cảnh của sản phẩm đó, giữ lựa chọn đang dùng trừ khi họ yêu cầu đổi. Với sản phẩm mới, hỏi lại nếu người dùng chưa chỉ định mẫu cho sản phẩm đó hoặc cho cả lô.

Với mọi lựa chọn trong bảng dưới đây, đọc thêm [Kiểm duyệt chính sách TikTok](references/kiem-duyet-chinh-sach-tiktok.md) và áp dụng sáu nhóm chung cùng ngoại lệ riêng của chatbot đã chọn. Chatbot 1 áp dụng cùng lớp kiểm duyệt này dù hướng dẫn voice và kịch bản nằm ngay trong `SKILL.md`.

| Lựa chọn | Hướng dẫn cần dùng |
|---|---|
| Chatbot 1 Quầy Chợ Bình Dân – Hook Giá Tốt | Dùng voice và kịch bản ở mục 4 và 5.1. |
| Chatbot 2 Bãi Xả Hàng → Quầy Đông – Hook Đổ Hàng | Đọc [Chatbot 2 Bãi Xả Hàng → Quầy Đông – Hook Đổ Hàng](references/chatbot-xa-do.md) cho voice, hình ảnh và timeline của cả ba cảnh. |
| Chatbot 3 Nơi Gặp Vấn Đề → Quầy Chợ – Hook Không Có Sản Phẩm | Đọc [Chatbot 3 Nơi Gặp Vấn Đề → Quầy Chợ – Hook Không Có Sản Phẩm](references/chatbot-van-de.md) cho hai option Vấn Đề Trước – Sản Phẩm Sau và Demo Trước – Kết Quả Sau, câu hỏi chọn option, voice, hình ảnh và timeline của cả ba cảnh từng option. |
| Chatbot 4 Kho Đóng Gói – Hook Chính Hãng Yên Tâm | Đọc [Chatbot 4 Kho Đóng Gói – Hook Chính Hãng Yên Tâm](references/chatbot-chinh-hang.md) cho bố cục kho, 19 shot, voice và timeline riêng của cả ba cảnh. |
| Chatbot 5 Bàn Kho Một Shot – Hook Chuyên Phân Phối Giá Ưu Đãi | Đọc [Chatbot 5 Bàn Kho Một Shot – Hook Chuyên Phân Phối Giá Ưu Đãi](references/chatbot-mot-shot-kho-xuong.md) cho voice, hình ảnh và timeline của cả ba cảnh. |
| Chatbot 6 Cửa Hàng Chuyên Ngành, Bàn Thành Phần – Hook Giá Cao Mua Thử | Đọc [Chatbot 6 Cửa Hàng Chuyên Ngành, Bàn Thành Phần – Hook Giá Cao Mua Thử](references/chatbot-gia-cao-mua-thu.md) cho voice, hình ảnh và timeline của cả ba cảnh. |
| Chatbot 7 Lối Kho + 3D Kỹ Thuật – Hook Chê Đắt | Đọc [Chatbot 7 Lối Kho + 3D Kỹ Thuật – Hook Chê Đắt](references/chatbot-kho-bang-thong-so.md) cho voice, hình ảnh và timeline của cả ba cảnh. |
| Chatbot 8 Quầy Thu Ngân Siêu Thị – Hook Thành Phẩm Một Shot | Đọc [Chatbot 8 Quầy Thu Ngân Siêu Thị – Hook Thành Phẩm Một Shot](references/chatbot-mot-shot-sieu-thi.md) cho voice, hình ảnh và timeline của cả ba cảnh. |
| Chatbot 9 Cửa Hàng → 4 Nơi Dùng – Hook Dẫn Chuyện Cận Cảnh | Đọc [Chatbot 9 Cửa Hàng → 4 Nơi Dùng – Hook Dẫn Chuyện Cận Cảnh](references/chatbot-dan-chuyen-can-canh-san-pham.md) cho voice, hình ảnh và timeline của cả ba cảnh. |
| Chatbot 10 Lối Đi Siêu Thị – Hook Model Chia Sẻ | Đọc [Chatbot 10 Lối Đi Siêu Thị – Hook Model Chia Sẻ](references/chatbot-model-sieu-thi.md) cho voice, hình ảnh và timeline của cả ba cảnh. |
| Chatbot 11 Kho – Demo – Chốt Giá Hôm Nay | Đọc [Chatbot 11 Kho – Demo – Chốt Giá Hôm Nay](references/chatbot-kho-chot-gia-hom-nay.md) cho voice, hình ảnh và timeline của 1 video 30 giây gồm 3 cảnh 10 giây theo năm option Kho Demo, Kho Một Shot, Kho Ma Nơ Canh, Kho Đầu Ma Nơ Canh và Kho Mở Cổng. |
| Chatbot 12 Xưởng Thời Trang | Đọc [Chatbot 12 Xưởng Thời Trang](references/chatbot-xuong-thoi-trang.md) cho phạm vi hàng thời trang, câu hỏi chọn biến thể Xưởng Cắt Nhanh – Dùng Thử Thật, Xưởng Một Shot – Cầm Sản Phẩm hay Xưởng Ma Nơ Canh – Cận Chi Tiết, luật size chung tại mục 3.7, voice, hình ảnh và timeline của biến thể đã chọn. |
| Chatbot 13 Shop Em Bé | Đọc [Chatbot 13 Shop Em Bé](references/chatbot-shop-em-be.md) cho phạm vi thời trang em bé, câu hỏi chọn option Review tự nhiên hay Review Ma nơ canh, background shop em bé, voice, hình ảnh và timeline ba cảnh của option đã chọn. |
| Chatbot 14 Kịch Bản Gia Đình – Hook Người Thân Gặp Nguy | Đọc [Chatbot 14 Kịch Bản Gia Đình – Hook Người Thân Gặp Nguy](references/chatbot-kich-ban-gia-dinh.md) cho phạm vi mọi sản phẩm gắn vấn đề sinh hoạt của mẹ hoặc bà, nhân vật người thân, bối cảnh kho, nhà và kho, voice hai vai và timeline ba cảnh. |
| Chatbot 15 Review Trải Nghiệm Sản Phẩm | Đọc [Chatbot 15 Review Trải Nghiệm Sản Phẩm](references/chatbot-review-trai-nghiem.md) cho phạm vi sản phẩm trải nghiệm thật được tại nơi dùng, background giới thiệu và nơi dùng linh hoạt theo sản phẩm, voice 48–52 từ/cảnh và timeline ba cảnh. |
| Chatbot 16 Shipper Đâm Tường Giao Hàng – Hook Giao Tận Tay | Đọc [Chatbot 16 Shipper Đâm Tường Giao Hàng – Hook Giao Tận Tay](references/chatbot-shipper-dam-tuong.md) cho cơ chế shipper đâm tường giao tận tay, cấu trúc 3 cảnh, nhân vật khách và kiểu đâm tường thay đổi theo bối cảnh, luật nhất quán lỗ vỡ và an toàn hình ảnh. |
| Chatbot 17 Xe Đẩy Bán Dạo Loa Kéo | Đọc [Chatbot 17 Xe Đẩy Bán Dạo Loa Kéo](references/chatbot-xe-day-ban-dao.md) cho cơ chế xe đẩy chất đầy hàng loa kéo rao trên phố, khách vây xe lựa thử, hai mốc chiều tối và buổi tối, trạng thái mở đầu và an toàn giao thông. |

### 1.2. Bối cảnh bán hàng

- **All Sản Phẩm (`tiktok-review all`)** là bối cảnh mặc định cho Chatbot 1, 2 và 3. Chọn quầy/sạp bình dân phù hợp với ngành hàng. Thay trang phục, tóc hoặc bối cảnh giữa các sản phẩm, giữ nhận diện của Mai.
- **Gia Dụng (`tiktok-review giadung`)** dùng khi người dùng yêu cầu, với sạp gia dụng chợ dân sinh và cảnh minh họa sinh hoạt gia đình. Lệnh chọn bối cảnh không đồng nghĩa với chọn chatbot.
- **Chatbot 4 Kho Đóng Gói – Hook Chính Hãng Yên Tâm** dùng kho, khu đóng gói hoặc khu trưng bày thương hiệu với bàn dài đầy hàng và công nhân ở phía sau/hai bên, kể cả khi chọn All Sản Phẩm hoặc Gia Dụng. Gia Dụng chỉ đổi ngành hàng của kho và cảnh demo/cất giữ; không đổi thành quầy chợ. Bố trí theo references/chatbot-chinh-hang.md.
- **Chatbot 5 Bàn Kho Một Shot – Hook Chuyên Phân Phối Giá Ưu Đãi** luôn dùng một bố cục cố định trong kho, xưởng, nhà máy hoặc khu đóng gói cho cả ba clip, kể cả khi lệnh bối cảnh là All Sản Phẩm hoặc Gia Dụng. Bối cảnh Gia Dụng chỉ đổi ngành hàng đóng gói và sản phẩm trưng bày sang gia dụng.
- **Chatbot 6 Cửa Hàng Chuyên Ngành, Bàn Thành Phần – Hook Giá Cao Mua Thử** dùng cửa hàng chuyên ngành làm bối cảnh chính; xen trưng bày số lượng lớn, quầy trưng bày thành phần với bục trưng bày đá trắng hoặc kính, bảng Trước/Sau và shot sản phẩm nghệ thuật theo tài liệu riêng. Gia Dụng chỉ đổi ngành cửa hàng và đạo cụ sang gia dụng.
- **Chatbot 7 Lối Kho + 3D Kỹ Thuật – Hook Chê Đắt** luôn dùng kho hàng làm bối cảnh chính, Cảnh 2 là chuỗi hình kỹ thuật 3D trọn vẹn, kể cả khi lệnh bối cảnh là All Sản Phẩm hoặc Gia Dụng. Bối cảnh Gia Dụng chỉ đổi ngành kho sang gia dụng.
- **Chatbot 8 Quầy Thu Ngân Siêu Thị – Hook Thành Phẩm Một Shot** luôn dùng quầy thu ngân siêu thị một bố cục cố định cho cả ba clip, kể cả khi lệnh bối cảnh là All Sản Phẩm hoặc Gia Dụng. Bối cảnh Gia Dụng chỉ đổi ngành kệ hàng hậu cảnh sang gia dụng.
- **Chatbot 9 Cửa Hàng → 4 Nơi Dùng – Hook Dẫn Chuyện Cận Cảnh** luôn dùng cửa hàng chuyên ngành làm bối cảnh chính, ít nhất bốn nơi sử dụng khác nhau và bảng thông số ở Cảnh 3, kể cả khi lệnh bối cảnh là All Sản Phẩm hoặc Gia Dụng. Bối cảnh Gia Dụng chỉ đổi ngành cửa hàng và nơi sử dụng sang gia dụng.
- **Chatbot 10 Lối Đi Siêu Thị – Hook Model Chia Sẻ** luôn dùng model Mai rõ mặt và thân trên cầm sản phẩm cận cảnh trong lối đi siêu thị một bố cục cố định cho cả ba clip, kể cả khi lệnh bối cảnh là All Sản Phẩm hoặc Gia Dụng. Bối cảnh Gia Dụng chỉ đổi ngành kệ hàng hậu cảnh sang gia dụng.
- **Chatbot 11 Kho – Demo – Chốt Giá Hôm Nay** luôn dùng kho/nhà máy làm bối cảnh chính cho cả 1 video 30 giây gồm 3 cảnh 10 giây, năm option Kho Demo, Kho Một Shot, Kho Ma Nơ Canh – Cận Chi Tiết, Kho Đầu Ma Nơ Canh – Cận Chi Tiết và Kho Mở Cổng – Demo – Chốt Giá đều ở background kho, kể cả khi lệnh bối cảnh là All Sản Phẩm hoặc Gia Dụng. Bối cảnh Gia Dụng chỉ đổi ngành kho sang gia dụng.
- **Chatbot 12 Xưởng Thời Trang** chỉ dùng cho hàng thời trang, luôn dùng xưởng hoặc nhà máy sản xuất đúng mặt hàng được upload làm bối cảnh chính, mỗi sản phẩm một background xưởng khác nhau như công ty, xưởng, nhà máy thực thụ tại Việt Nam, kể cả khi lệnh bối cảnh là All Sản Phẩm hoặc Gia Dụng. Sản phẩm ngoài hàng thời trang không tạo được bằng mẫu này. Chọn Chatbot 12 mà chưa nói rõ biến thể thì hỏi chọn Xưởng Cắt Nhanh – Dùng Thử Thật, Xưởng Một Shot – Cầm Sản Phẩm hay Xưởng Ma Nơ Canh – Cận Chi Tiết. Bố trí theo references/chatbot-xuong-thoi-trang.md.
- **Chatbot 13 Shop Em Bé** chỉ dùng cho thời trang em bé, luôn dùng giao diện shop bán sản phẩm được upload làm bối cảnh chính: shop hiện đại, sạch sẽ, đáng yêu, màu sắc tự nhiên như một shop thời trang em bé thật, biển hiệu kiểu Mẹ và Bé, Bé Yêu, Bé Xinh, mỗi sản phẩm một shop riêng đúng ngành hàng, kể cả khi lệnh bối cảnh là All Sản Phẩm hoặc Gia Dụng. Sản phẩm ngoài thời trang em bé không tạo được bằng mẫu này. Chatbot 13 có hai option Review tự nhiên và Review Ma nơ canh, chưa nói rõ option thì hỏi Review tự nhiên hay Review Ma nơ canh. Bố trí theo references/chatbot-shop-em-be.md.
- **Chatbot 14 Kịch Bản Gia Đình – Hook Người Thân Gặp Nguy** dùng cho mọi sản phẩm gắn được với vấn đề sinh hoạt cụ thể của mẹ hoặc bà, không nhất thiết nguy hiểm. Bối cảnh ba đoạn kho hàng video call thấy mẹ gặp vấn đề, nhà mẹ đúng mùa vụ hoặc dịp sinh hoạt mẹ dùng thử sản phẩm, rồi quay lại kho bày đủ bộ chốt giá, kể cả khi lệnh bối cảnh là All Sản Phẩm hoặc Gia Dụng. Sản phẩm không gắn được vấn đề sinh hoạt cụ thể nào của mẹ hoặc bà không tạo được bằng mẫu này. Bố trí theo references/chatbot-kich-ban-gia-dinh.md.
- **Chatbot 16 Shipper Đâm Tường Giao Hàng – Hook Giao Tận Tay** dùng nơi khách đang ở làm bối cảnh chính, shipper đâm tường hoặc lao qua chướng ngại giao sản phẩm tận tay, kiểu đâm tường và nhân vật khách thay đổi theo sản phẩm, không fix cứng phòng ngủ hay xe máy.
- **Chatbot 17 Xe Đẩy Bán Dạo Loa Kéo** dùng phố hoặc khu dân cư đúng ngành hàng làm bối cảnh chính, xe đẩy chất đầy hàng loa kéo rao dừng lại khách vây xe lựa thử, chốt rồi xe đẩy đi tiếp; hai mốc chiều tối không cần đèn và buổi tối đèn đường sáng trưng, xe và trang phục thay đổi theo sản phẩm, không fix cứng một kiểu xe hay phố.
- **Chatbot 15 Review Trải Nghiệm Sản Phẩm** background linh hoạt theo sản phẩm, không cố định cửa hàng: bối cảnh giới thiệu mở đầu/kết thúc đổi theo ngành hàng (cửa hàng chuyên ngành, quầy, kho, shop, nơi bán hợp ngành), nơi dùng ở cảnh giữa đổi theo sản phẩm, kể cả khi lệnh bối cảnh là All Sản Phẩm hoặc Gia Dụng. Sản phẩm không trải nghiệm thật được tại một nơi dùng rõ ràng không tạo được bằng mẫu này. Bố trí theo references/chatbot-review-trai-nghiem.md.
- Với Chatbot 1, dùng cách bố trí người bán và khách của mẫu hiện tại. Với Chatbot 2–17, dùng vị trí, bố cục hậu cảnh và kích thước sản phẩm theo tài liệu của mẫu đã chọn.

### 1.3. CHẾ ĐỘ GẮN ẢNH · ÁP DỤNG CẢ MƯỜI BẢY CHATBOT

- Skill không mặc định công cụ tạo ảnh, công cụ tạo video hay chế độ gắn ảnh. Người dùng chọn nơi tạo và cách gắn ảnh cho từng lần chạy; skill chỉ xuất prompt và mô tả vai trò của ảnh đính kèm.
- Khi công cụ hỗ trợ gắn nhiều ảnh tham chiếu, dùng ảnh cô gái cùng các ảnh sản phẩm đã cung cấp làm ảnh tham chiếu, nêu rõ vai trò từng ảnh trong prompt. Không tự coi một ảnh tham chiếu chung là khung hình đầu của clip.
- **Chỉ dùng ảnh mở đầu riêng cho từng cảnh khi người dùng yêu cầu tạo ảnh riêng cho từng cảnh.** Khi đó tạo ảnh riêng cho từng cảnh được yêu cầu, rồi dùng đúng ảnh của cảnh tương ứng làm ảnh mở đầu cho clip đó. Không dùng một ảnh chung làm ảnh mở đầu cho cả ba cảnh.
- Yêu cầu chung như “tạo ảnh tham chiếu”, “tạo ảnh các góc sản phẩm” hoặc “viết prompt video” không tự sinh ảnh riêng từng cảnh. Khi chỉ sửa một cảnh, giữ cách gắn ảnh hiện tại trừ khi người dùng yêu cầu ảnh riêng cho cảnh đó.
- Viết phần thiết lập đầu mỗi prompt theo cách gắn ảnh đã chọn, hướng dẫn tại mục 5.

**Áp dụng cho cả 16 mẫu:** Timeline quyết định nội dung mở đầu, không quyết định chế độ gắn ảnh. Các mẫu một shot 5, 8 và 10 giữ bố cục, góc máy và tư thế tay được mô tả đầy đủ trong từng prompt; ảnh chung chỉ là thành phần nhận diện. Khi dùng ảnh mở đầu riêng, tạo ảnh riêng đúng tư thế mở đầu của từng clip, không tái dùng một khung đầu chung.

### 1.4. MỖI PROMPT ĐỘC LẬP · CẤM THAM CHIẾU CHÉO

- **Cấm tham chiếu cảnh từ cảnh này sang cảnh khác hoặc từ câu lệnh ảnh sang câu lệnh video.** Mỗi prompt là một lần tạo riêng; Flow không biết nội dung chat, prompt khác hoặc nhãn sắp xếp của trợ lý. Áp dụng cho cả mười bảy chatbot, prompt ảnh và prompt video, Thành phần và Start Frame.
- Trong khung prompt xuất cho người dùng, cấm các cách viết như “ảnh tạo từ Box 1”, “như cảnh trước”, “giữ nền cảnh 1”, “tiếp tục cảnh 2”, “cùng giọng với hai cảnh trước”, “theo prompt trên” hoặc “theo mục 5 của skill”. Không dùng số ảnh của lượt tải lên khác hoặc tên/thẻ chưa được gắn trong lần tạo hiện tại.
- Viết lại đầy đủ trong từng prompt các chi tiết cần giữ: diện mạo và vai trò người bán, trang phục, tóc, bố trí quầy và hậu cảnh, ánh sáng, hình dáng/màu/tỷ lệ sản phẩm, giọng nói và cách đọc (với prompt video, theo mục 3.5). Không thay mô tả bằng một lời dẫn sang cảnh khác. Tính liền mạch do trợ lý tự đối chiếu khi soạn, không phải bằng yêu cầu công cụ nhớ câu lệnh trước.
- Chỉ được viện dẫn ảnh **đính kèm trực tiếp trong chính lần tạo hiện tại**. Gọi ảnh bằng đặc điểm nhìn thấy và vai trò rõ ràng, ví dụ “ảnh đính kèm cô gái áo xanh cầm gương tại quầy”, “ảnh đính kèm mặt trước gương”, “ảnh đính kèm mặt sau gương”. Chỉ đánh số khi đã xác định thứ tự ảnh đính kèm của chính lần tạo đó. Cụm “ảnh tham chiếu” chỉ hợp lệ khi chỉ rõ một ảnh thực sự được đính kèm; không dùng nó để gọi ngầm một Box hoặc đầu ra chưa gắn.
- Ảnh tạo bởi câu lệnh ảnh chỉ trở thành đầu vào video khi được đính kèm lại. Nếu cần, hướng dẫn thao tác đính kèm ở ngoài khung copy; bên trong prompt chỉ mô tả ảnh đính kèm và vai trò của nó, không nêu Box đã tạo ảnh. Với Start Frame, chỉ nói về ảnh mở đầu được gắn trực tiếp cho lần tạo đó.
- Nhãn Box/Cảnh dùng để tổ chức tài liệu hoặc tiêu đề ngoài khung, không phải địa chỉ cho công cụ tạo ảnh/video. Nhãn VOICE trong khung chỉ phân cách phần âm thanh. Các cú cắt giữa shot trong cùng một clip vẫn hợp lệ vì hành động được mô tả đầy đủ ngay trong prompt đó.

---

## 2. QUY CHUẨN ẢNH THAM CHIẾU NHÂN VẬT: `Mai`

* **Ảnh nhận diện nhân vật (chỉ dùng cho Box 1):** `Mai.jpg`. Dùng ảnh có sẵn tại [Mai.jpg](resources/Mai.jpg). Chỉ gọi `@Mai` trong prompt ảnh khi công cụ tạo ảnh đã gắn tệp với tên này.
* **Đặc tính diện mạo:**
  - Nữ Việt Nam 21–24 tuổi, gương mặt trái xoan thanh tú, da trắng sáng mịn màng.
  - Mắt to tròn long lanh, mí rõ, nụ cười tươi tắn có duyên, vóc dáng thanh mảnh cao ~1m62.
  - Tóc đen dài gợn sóng lơi bồng bềnh, có thể buộc đuôi ngựa, kẹp nửa đầu hoặc kẹp càng cua gọn gàng khi bán hàng.
* **Prompt Box 1:** Dùng ảnh nhận diện Mai và ảnh sản phẩm thật để tạo đúng một ảnh dọc 9:16 cho thấy cô gái giới thiệu sản phẩm tại quầy hoặc ở vị trí trưng bày đã chọn. Giữ các đặc điểm nhận diện sản phẩm nhìn thấy được, đặc biệt là hình dáng, màu sắc, tỷ lệ và vị trí các chi tiết. Ảnh được tạo dùng làm đầu vào nhận diện nhân vật, trang phục và bối cảnh khi được đính kèm trực tiếp vào từng lần tạo video. Trong prompt video gọi ảnh bằng nội dung nhìn thấy, không nhắc Box đã tạo ảnh; kết hợp các ảnh sản phẩm được đính kèm trong chính lần tạo đó để giữ hình dáng, màu và tỷ lệ. Khi người dùng yêu cầu ảnh riêng cho từng cảnh, áp dụng ngoại lệ Start Frame ở mục 1.3.

---

### 2.1. PROMPT SHEET SẢN PHẨM NHIỀU GÓC · ÁP DỤNG CẢ MƯỜI BẢY CHATBOT

Khi tạo trọn bộ, xuất prompt sheet trước ảnh Mai. Đọc [Sheet sản phẩm nhiều góc](references/product-sheet.md) để chọn sáu góc/chi tiết theo ảnh thật và viết prompt độc lập. Ảnh sheet bắt buộc ngang 16:9, đúng 6 ô bằng nhau bố trí 3 cột × 2 hàng, nền trắng đồng nhất, không chữ, không số, không nhãn. Yêu cầu này phải nằm trong chính prompt sheet.

Khi chỉ yêu cầu sheet, áp dụng trực tiếp, không cần chọn chatbot hoặc tạo Mai/video. Sheet không đổi cách gắn ảnh; ảnh Mai và video giữ tỷ lệ 9:16. Sheet chỉ tham chiếu thiết kế sản phẩm, không dùng nguyên lưới làm khung đầu video.

## 3. NHIỆM VỤ CỐT LÕI

Sau khi sản phẩm qua kiểm duyệt đầu vào tại mục 0.1 và người dùng chọn chatbot, đọc [Kiểm duyệt chính sách TikTok](references/kiem-duyet-chinh-sach-tiktok.md) rồi xác định tên, giá bán nếu có, thương hiệu, màu sắc, kích thước và đặc tính từ ảnh và mô tả. Dùng mục 3.1 để chọn tư thế, rồi soạn prompt sheet theo mục 2.1, một prompt ảnh Mai và ba prompt video theo đúng mẫu đã chọn. Với Chatbot 11, xuất 4 box theo tài liệu của mẫu và biến thể đã chọn: Box 1 ảnh Mai 9:16, Box 2–4 là 3 cảnh 10 giây, theo option đã chọn trong năm option Kho Demo, Kho Một Shot, Kho Ma Nơ Canh – Cận Chi Tiết, Kho Đầu Ma Nơ Canh – Cận Chi Tiết và Kho Mở Cổng – Demo – Chốt Giá; sheet vẫn xuất trước Box 1. Với Chatbot 12 Xưởng Thời Trang, chỉ nhận hàng thời trang, hỏi chọn biến thể Xưởng Cắt Nhanh – Dùng Thử Thật, Xưởng Một Shot – Cầm Sản Phẩm hay Xưởng Ma Nơ Canh – Cận Chi Tiết nếu người dùng chưa nói rõ, và áp dụng luật size chung tại mục 3.7; thiếu dữ liệu size chi tiết không chặn xuất prompt. Áp dụng định dạng mục 6.

Tận dụng thông tin đã gửi. Chỉ hỏi thêm nếu thiếu dữ liệu cần thiết cho mẫu đã chọn hoặc kết quả người dùng yêu cầu.

---

### 3.1. ĐỐI CHIẾU SẢN PHẨM VÀ CHỌN TƯ THẾ ĐẶT

Thực hiện trước khi viết sheet sản phẩm, Box 1 và các cảnh video. Khi sửa riêng một cảnh, áp dụng lại cho thao tác đang sửa. Dùng kết quả trong các Box hiện có.

1. **Đọc ảnh và mô tả.** Chọn một góc ảnh shop rõ nhất của đúng mẫu, đối chiếu các góc còn lại. Xác định đường viền, tỷ lệ, chi tiết nối và phần tay có thể cầm từ ảnh. Dùng mô tả shop để hiểu công dụng. Với bề mặt hoặc điểm tiếp xúc bị khuất, chọn góc quay giữ phần đó khuất. Ưu tiên thông tin người dùng đính chính về cấu tạo và tư thế họ yêu cầu. Khi có ảnh lỗi, dùng nó để xác định lỗi cần loại.
2. **Chọn tư thế theo phần nhìn thấy.** Xác định tay cầm ở đâu, sản phẩm xoay theo hướng nào và phần nào chạm bề mặt. Chọn tư thế có điểm tựa hợp lý và góc nhìn gần ảnh gốc. Nếu đặt đứng cần lộ một mặt khuất hoặc phải suy đoán điểm tựa, chọn đặt nằm trên mặt sạch khi hình dáng cho phép, hoặc kết thúc khi tay còn cầm. Nếu người dùng chọn tư thế cụ thể, dùng tư thế đó và chọn góc quay phù hợp với chi tiết nhìn thấy.
3. **Viết chuyển động và giữ hình dáng.** Mô tả các bước cầm, hạ, tiếp xúc và rời tay theo đúng thứ tự. Nêu rõ các chi tiết nhận diện cần giữ, nhất là hình dáng và bề rộng phần gần điểm tiếp xúc. Giữ góc máy ổn định từ lúc hạ đến sau khi rời tay. Căn lời thoại khớp tư thế cuối.
4. **Đối chiếu ảnh và clip khi có đầu ra.** So hình dáng, tỷ lệ và điểm tiếp xúc trong ảnh kết với ảnh shop. Trong clip, xem ba thời điểm trước khi chạm, lúc chạm và sau khi tay rời đi. Loại kết quả có chi tiết mọc thêm hoặc đổi hình. Nếu chuyển động đặt vẫn làm biến dạng, kết thúc lúc tay còn cầm; nếu cần shot sản phẩm ở tư thế đã đặt, dùng shot video có chuyển động máy thật, không chèn ảnh tĩnh. Kiểm tra nhân vật, sản phẩm và bối cảnh bán hàng xuất hiện đúng mốc của chatbot đã chọn theo mục 5.

**Ví dụ với muỗng xới cơm:** Ảnh shop cho thấy đầu inox chấm nổi, khoen bạc ở cổ và cán gỗ. Mô tả shop nói muỗng dựng được, còn ảnh chưa cho thấy mặt dưới cán. Chọn cảnh xới cơm rồi xoay muỗng sang ngang, mặt inox ngửa lên, hạ cạnh bát và rời tay. Quay chếch từ trên xuống để giữ nguyên đường viền cán gỗ từ khoen bạc đến mép cuối cán.

---

### 3.2. GIÁ TỐT VÀ CHỌN PHÂN LOẠI TRONG CẢNH 2 · CHATBOT 1, 2 VÀ 3

Mục này áp dụng cho Chatbot 1, 2 và 3. Chatbot 4 dùng khung mở bán và giá ưu đãi riêng, không thêm lời mời bấm giỏ hàng hoặc kiểm tra giá theo tài khoản.

- Sau lợi ích mới được nói ngắn gọn, chuyển sang ý hôm nay trên kênh em đang có giá rất tốt cho các bác; mời bấm vào giỏ hàng và chọn phân loại phù hợp để nhận giá ưu đãi nhất. Không yêu cầu kiểm tra giá theo tài khoản hoặc nói mỗi tài khoản có giá khác nhau. Áp dụng thống nhất cho Chatbot 1, 2 và 3 và thay thế lời thoại so sánh giá hoặc giá tùy tài khoản trong tài liệu mẫu cũ.
- Cách diễn đạt tham khảo: “Hôm nay trên kênh em đang có giá rất tốt cho các bác. Để nhận giá ưu đãi nhất, các bác bấm vào giỏ hàng, chọn phân loại phù hợp nhé!” Sản phẩm đã xác nhận có size thì thay phần chọn kích thước bằng câu nhắc size tại mục 3.7, đặt ngay trước lời mời bấm giỏ hàng: “Nhớ kiểm tra bảng size trước khi đặt để chọn đúng size.” Linh hoạt câu chữ còn lại theo sản phẩm và giới hạn từ của chatbot; chỉ nêu màu hoặc thuộc tính lựa chọn đã được xác nhận. Chỉ nhắc giỏ hàng một lần. Không tự thêm mức giá, phần trăm giảm, trợ giá, mã giảm hoặc miễn phí giao hàng chưa được cung cấp.

- Khi ảnh hoặc mô tả người dùng gửi cho thấy sản phẩm có nhiều lựa chọn như màu sắc, dung tích, mẫu hoặc bộ, sau câu “Bấm giỏ hàng”, hướng dẫn chọn phân loại phù hợp sở thích hoặc nhu cầu. Chỉ nhắc các thuộc tính lựa chọn đã có căn cứ; không tự thêm phân loại chưa được cung cấp. Lựa chọn là size thì áp dụng mục 3.7, không hướng dẫn chọn kích thước bằng câu khác.
- Ví dụ: nhiều màu — “Bấm giỏ hàng, chọn màu các bác yêu thích nhé”; có size — “Nhớ kiểm tra bảng size trước khi đặt để chọn đúng size.” rồi mời bấm giỏ hàng; có cả màu và size — nhắc kiểm tra bảng size theo mục 3.7, mời bấm giỏ hàng và chọn màu yêu thích. Với phân loại khác, thay bằng thuộc tính tương ứng.
- Khi có nhiều lựa chọn, không bắt người xem chọn đúng màu, kích thước hoặc phân loại cô gái đang cầm. Nếu chỉ có một phân loại được xác nhận, giữ lời nhắc chọn đúng mẫu hoặc bộ đang xem; dùng “đang cầm” khi cầm sản phẩm và “đang xem” khi đặt cố định. Không dùng từ “giới thiệu” trong lời thoại.
- Cử chỉ Cảnh 2 phải khớp lời mời lựa chọn; sản phẩm đang cầm vẫn giữ đúng hình dáng, màu và kích thước của ảnh tham chiếu. Giữ giới hạn số từ và phần còn lại của kịch bản VOICE theo chatbot đã chọn.

---

Các mẫu 5–17 giữ cấu trúc giá, CTA và xưng hô riêng theo tài liệu của mẫu; không áp quy tắc Cảnh 2 của Chatbot 1–3 cho các mẫu này. Mọi khẳng định chính hãng, voucher, trợ giá, khan hiếm hoặc ưu đãi chỉ được dùng khi có căn cứ; nếu thiếu, thay bằng ý sản phẩm đã xác nhận và giữ nhịp cảnh.

### 3.3. BA CẢNH NỐI TIẾP, KHÔNG LẶP NỘI DUNG · CHATBOT 1, 2 VÀ 3

Mục này áp dụng cho Chatbot 1, 2 và 3. Chatbot 4 giữ khung lời thoại và trình tự 19 shot riêng trong references/chatbot-chinh-hang.md; không ép mở đầu hoặc câu chốt của mẫu Chatbot 4 Kho Đóng Gói – Hook Chính Hãng Yên Tâm theo các quy tắc Cảnh 2/3 dưới đây.

- Xem ba cảnh là một video liền mạch 30 giây. Trước khi viết, phân bổ ý và hành động riêng cho từng cảnh; mỗi cảnh phải đưa thêm thông tin hoặc một bước sử dụng mới.
- **Cảnh 1:** Hook và giới thiệu tên sản phẩm một lần, kèm một đặc điểm chính có căn cứ.
- **Cảnh 2:** Nối thẳng bằng một lợi ích hoặc tình huống sử dụng cụ thể chưa nói ở Cảnh 1, rồi thực hiện phần giỏ hàng và giá theo mẫu đã chọn. Không chào lại, gọi lại tên sản phẩm để mở bài, kể lại hook hoặc nhắc lại đặc điểm vừa nói.
- **Cảnh 3:** Đi thẳng vào thông tin sản phẩm chưa nói ở Cảnh 1 và 2: có thể là chất liệu, cấu tạo, kích thước, dung tích, thiết kế, công dụng, đối tượng phù hợp, cách dùng hoặc bảo quản đã xác nhận. Về hình ảnh, Chatbot 1 và Chatbot 3 Option 1 Vấn Đề Trước – Sản Phẩm Sau không bắt buộc thao tác hoặc kết quả sử dụng; ngoại lệ Chatbot 3 Option 2 Demo Trước – Kết Quả Sau bắt buộc Cảnh 2 demo dùng thật tại nơi dùng và Cảnh 3 khoe kết quả thật sau demo kèm thông tin mới, theo references/chatbot-van-de.md; riêng video Cảnh 3 của Chatbot 2 phải minh họa thao tác chức năng ở giây 5–8 và sản phẩm đang sử dụng hoặc kết quả thực tế ở giây 8–10 theo references/chatbot-xa-do.md. Phần lời thoại vẫn chọn thông tin mới, không bắt buộc mô tả thao tác hoặc kết quả. Không dùng từ “giới thiệu”, không mở bài lại và không lặp ý dù đổi câu chữ. Chọn hình ảnh chuyển động minh họa đúng thông tin mới đang nói. Với Chatbot 3 Nơi Gặp Vấn Đề → Quầy Chợ – Hook Không Có Sản Phẩm, có thể bổ sung thông tin liên quan đến nhu cầu mở đầu, không kể lại vấn đề hay giải pháp đã nói.
- Trong VOICE của cả ba cảnh, cấm dùng từ “giới thiệu”; nói thẳng vào nội dung. Riêng Cảnh 2 và 3, không dùng các câu mở lại như “đây là…”, “em giới thiệu…”, “sản phẩm này là…”. Dùng “em”, “cái này”, “mẫu này” khi cần nối lời tự nhiên; không lặp nguyên tên sản phẩm hoặc cả cụm mô tả từ Cảnh 1.
- Không tính việc thay vài từ, đổi góc máy hoặc đổi cử chỉ là nội dung mới nếu ý nói và hành động minh họa vẫn trùng. Sau phần mở đầu theo chế độ tại mục 1.3, triển khai hành động riêng cho mỗi cảnh, không quay lại cùng một màn cầm lên và giới thiệu.
- Khi thông tin sản phẩm ít, dành thời lượng cho từng bước thao tác và kết quả có thể quan sát, không bịa thêm công dụng hoặc dùng câu giới thiệu lặp để đủ số từ. Giữ giới hạn từ của mẫu đã chọn.
- Quy tắc này áp dụng cả khi sửa riêng một cảnh: đối chiếu với các cảnh đã có trong cuộc trò chuyện và thay ý trùng. Nếu tài liệu mẫu yêu cầu giới thiệu lại ở Cảnh 2 hoặc 3, áp dụng mục này.

---

Các mẫu 5–17 dùng phân bổ ý và câu khóa riêng theo tài liệu tương ứng; mục 3.3 chỉ điều chỉnh Chatbot 1–3.

### 3.4. CHỐNG CHỮ VÀ ĐỒ HỌA THỪA · ÁP DỤNG CẢ MƯỜI BẢY CHATBOT

- **Mặc định không có chữ hoặc đồ họa chèn lên hình.** Áp dụng cho Box 1, ảnh riêng từng cảnh và mọi prompt video; sheet sản phẩm tuân thủ quy cách riêng tại mục 2.1 và references/product-sheet.md. Các phần còn lại áp dụng ở cả chế độ Thành phần lẫn Start Frame, trừ phần chữ người dùng yêu cầu rõ. Không tự tạo phụ đề, caption, tiêu đề, chữ giá, nhãn thông số, chữ chú thích, ký tự ngẫu nhiên hoặc vô nghĩa, biểu tượng nổi, logo mới hay watermark do mô hình tạo.
- **Tách sản phẩm khỏi chú thích của ảnh nguồn.** Ảnh sản phẩm chỉ tham chiếu hình dáng, màu sắc, cấu tạo và tỷ lệ; chữ hoặc số đo, đường kích thước, mũi tên, vòng khoanh và đồ họa quảng cáo quanh sản phẩm không phải chi tiết sản phẩm. Không sao chép chúng vào ảnh hoặc video. Có thể dùng thông số đọc được làm dữ liệu và lời thoại khi phù hợp, không tự biến chúng thành chữ hiển thị.
- **Ưu tiên ảnh đầu vào sạch.** Khi ảnh có chú thích, ưu tiên ảnh khác sạch chữ của đúng mẫu; nếu cần, đề xuất hoặc viết prompt làm sạch ảnh trước khi đưa vào Flow, giữ nguyên hình dáng và không cắt mất sản phẩm. Không gọi ảnh gốc là đã làm sạch khi chưa thực sự xử lý. Với Start Frame, dùng ảnh mở đầu đã sạch chú thích; nếu chưa có ảnh sạch, nêu bước cần xử lý trước khi gắn ảnh. Không tự chuyển chế độ chỉ vì ảnh có chữ. Prompt không bảo đảm loại được mọi chữ còn nằm trong ảnh nguồn.
- **Giữ chi tiết thật.** Logo, nhãn và chữ in hoặc khắc thật trên sản phẩm hay bao bì được giữ theo ảnh khi nhìn rõ; không xóa nhầm, bịa thêm hoặc sửa nội dung nhãn. Nếu người dùng yêu cầu chữ hiển thị, chỉ cho phép đúng nội dung và vị trí được yêu cầu, vẫn loại các chữ thừa khác.
- **Đưa quy tắc vào từng prompt được xuất.** Không chỉ ghi trong skill hoặc một ghi chú bên ngoài. Trong prompt ảnh, nêu yêu cầu ảnh sạch chú thích. Trong mỗi prompt video, đặt đoạn ràng buộc hình ảnh trước phần VOICE: cảnh quay thực tế sạch chữ chèn, không sao chép số đo/đường đo/mũi tên từ ảnh nguồn, không tự thêm phụ đề hoặc ký tự lạ; chỉ giữ logo và nhãn thật. Viết VOICE là lời nói chỉ phát trong âm thanh, không hiển thị thành chữ. Dùng dấu hai chấm sau nhãn người nói hoặc VOICE rồi viết lời thoại trực tiếp, không bọc toàn bộ lời thoại trong dấu ngoặc kép. Giữ nhãn VOICE và giới hạn số từ của chatbot; ràng buộc hình ảnh không tính vào lời thoại.
- **Soát đầu ra khi có ảnh hoặc clip.** Kiểm tra cả shot cận sản phẩm và các nhịp cắt; nếu xuất hiện chữ thừa, ký tự rác, số đo hoặc đồ họa nguồn, xác định ảnh tham chiếu gây lỗi và sửa ảnh/prompt trước lượt tạo tiếp theo. Không khẳng định đã kiểm tra hoặc đã chặn hoàn toàn khi chưa xem đầu ra. Quy tắc này ưu tiên hơn hướng dẫn trái ngược trong các tài liệu mẫu.

---

**Bảng minh họa của mẫu 6, 7 và 9:** Giữ bố cục Trước/Sau, thành phần hoặc bảng kỹ thuật và chuyển động minh họa, mặc định không chèn chữ, số, đường đo, mũi tên hay biểu tượng nổi. Truyền thông số và tên thành phần qua VOICE; giữ nhãn thật trên sản phẩm. Chỉ hiển thị chữ/đồ họa khi người dùng yêu cầu rõ, dùng đúng dữ liệu đã xác nhận và giữ trọn khung. Cảnh kỹ thuật 3D là hoạt ảnh chuyển động, không dùng bảng hoặc ảnh tĩnh đóng băng.

### 3.5. MÔ TẢ GIỌNG ĐỌC · ÁP DỤNG CẢ MƯỜI BẢY CHATBOT

- **Giọng đọc mặc định:** Giọng nữ miền Bắc nói nhanh, tự nhiên, dứt khoát như livestream. Áp dụng cho cả ba cảnh video của Chatbot 1–7, 9, 11, 12 và 13, ở mọi cách gắn ảnh. Chatbot 8 dùng giọng nữ thân thiện, rõ chữ, nhịp vừa như nhân viên siêu thị tư vấn; Chatbot 10 dùng giọng nữ thân mật như người dùng chia sẻ, xưng tui gọi mấy bà. Giữ xưng hô riêng của mẫu 6 (anh chị, shop giới thiệu/shop nói), mẫu 8 (em/mấy chị) và mẫu 10 (tui/mấy bà). Khi người dùng yêu cầu giọng khác, dùng mô tả họ đã chọn.
- Ghi đầy đủ mô tả giọng đọc trong từng prompt video, ở phần chỉ dẫn âm thanh trước nhãn VOICE. Mỗi prompt phải tự đủ nghĩa, không thay mô tả bằng câu dẫn sang cảnh khác. Phần sau nhãn VOICE chỉ chứa lời thoại cần đọc; mô tả giọng không được đọc thành lời hoặc hiển thị thành chữ và không tính vào giới hạn số từ.

### 3.6. CHỈ NÓI VỀ SẢN PHẨM · ÁP DỤNG MỌI CHATBOT (quy tắc người dùng 2026-12-12)

- **Không nhắc số liệu bán hàng và đánh giá:** tuyệt đối không nói đến số lượt review, số lượt đánh giá, điểm sao, số lượng sản phẩm đã bán ra, số lượng còn lại trong kho, hay bất kỳ con số tồn kho/doanh số nào, dù ảnh listing có hiển thị rõ. Không dùng các số này làm hook, làm bằng chứng bán chạy, hay chèn vào bất kỳ cảnh nào.
- **Không nói chuyện ngoài sản phẩm:** VOICE và caption chỉ nói về chính sản phẩm — tên gọi, đặc điểm, chất liệu, cấu tạo, thông số của sản phẩm, công dụng, cách dùng, đối tượng phù hợp, màu/size để chọn, freeship/ưu đãi và CTA giỏ hàng theo mẫu đã chọn. Không lan sang chuyện shop, hoa hồng, thứ hạng, độ hot, người mua khác, hay bất cứ điều gì không liên quan trực tiếp đến sản phẩm.
- Áp dụng cho VOICE mọi cảnh/khối, caption đăng bài và chữ trên hình. Số liệu listing chỉ được ghi trong phần ghi chú nội bộ gửi người dùng (ví dụ gói đăng bài), không đưa vào nội dung video hay caption.
- Khi kiểm tra trước khi xuất: rà VOICE và caption, thấy nhắc review/đánh giá/sao/đã bán/còn lại/tồn kho là viết lại ngay.

### 3.7. SẢN PHẨM CÓ SIZE · ÁP DỤNG MỌI CHATBOT (Dao chốt 14/12/2026)

- **Điều kiện áp dụng:** chỉ khi ảnh, listing hoặc thông tin người dùng gửi đã xác nhận sản phẩm có nhiều size hoặc phân loại kích cỡ phải chọn, ví dụ quần áo, giày dép, mũ theo vòng đầu, đồ em bé theo tuổi, chiều cao hoặc cân nặng. Chưa xác nhận sản phẩm có size thì không tự thêm câu nhắc size và không suy đoán sản phẩm có bảng size.
- **Câu nhắc size duy nhất:** voice đọc đúng một lần trong toàn video, nguyên văn: “Nhớ kiểm tra bảng size trước khi đặt để chọn đúng size.” Chữ “size” viết nguyên là “size”, không phiên âm thành “sai” hay “xai”, không đổi câu chữ theo chatbot.
- **Vị trí:** đặt ở cảnh có CTA hoặc chọn phân loại, ngay trước lời mời bấm giỏ hàng hoặc câu chốt cuối. Chatbot 1, 2 và 3 đặt trong Cảnh 2 cùng phần chọn phân loại theo mục 3.2; các chatbot còn lại đặt ở cảnh chốt cuối, ngay trước CTA. Chatbot 12 đặt ở Cảnh 3 hoặc clip 3, Chatbot 13 đặt ở Cảnh 3, đều ngay trước CTA. Không lặp câu nhắc size ở cảnh khác.
- **Cấm liệt kê size trong voice:** không đọc tên từng size, số đo chi tiết của từng size, khoảng tuổi, chiều cao hoặc cân nặng phù hợp từng size; không nói “đủ size” hoặc “đủ size cho bé từ...” để thay câu nhắc size. Đọc hết các size là quá dài và thừa.
- **Số từ:** câu nhắc size có 12 từ, tính vào giới hạn từ của cảnh chứa câu. Rút nội dung khác trong cảnh đó để giữ đúng số từ của chatbot đã chọn, không tăng thời lượng và không thêm cảnh.
- **Thiếu dữ liệu size không chặn xuất prompt:** không bắt buộc thu thập toàn bộ size, số đo từng size hay khoảng tuổi, chiều cao, cân nặng từng size trước khi viết prompt ở bất kỳ chatbot nào, kể cả Chatbot 12 và 13. Không bịa size, số đo hoặc bảng size khi chưa có căn cứ.
- **Kích thước chính của sản phẩm:** kích thước vật lý chính không phải phân loại size, ví dụ dài, rộng, cao của túi hoặc khăn, vẫn được nêu khi đã xác nhận và cần cho ý bán hàng, nhưng không liệt kê theo từng size.
- **Hình ảnh:** không tự vẽ bảng size, thước đo hoặc số đo. Chỉ cận bảng size thật khi có ảnh thật của listing rõ và chatbot có shot cận đó; không có ảnh thật thì cận chi tiết, chất liệu hoặc form dáng khác.

---

## 4. QUY TẮC VOICE · Chatbot 1 Quầy Chợ Bình Dân – Hook Giá Tốt

Mục này chỉ áp dụng cho lựa chọn 1. Với lựa chọn 2–17, dùng quy tắc voice trong tài liệu của mẫu đã chọn. Chatbot 1 vẫn phải qua kiểm duyệt đầu vào tại mục 0.1 và áp dụng [Kiểm duyệt chính sách TikTok](references/kiem-duyet-chinh-sach-tiktok.md) như mười bốn chatbot còn lại.

* **Xưng hô:** Luôn xưng **"em"** – gọi **"các bác"** (hoặc *"mọi người"*). Tuyệt đối **không xưng "em Mai"** trong lời thoại.
* Viết lời thoại như người bán đang trực tiếp giới thiệu. Nêu thông số đã có trực tiếp, ví dụ “dung lượng năm nghìn miliampe giờ”. Không dùng “shop ghi”, “shop nói”, “shop có”, “ảnh shop”, “trong ảnh shop” hoặc các cách dẫn nguồn tương tự trong VOICE, ngoại trừ duy nhất khi nhắc bảo hành thì phải nói bảo hành theo “shop ghi” đúng nội dung shop đã ghi. Giữ đúng chữ “từ” khi giá là giá khởi điểm, điều kiện áp mã, số lượng trong phân loại và phụ kiện có hoặc không kèm. Chỉ nêu thông số, công dụng và ưu đãi có căn cứ từ thông tin được cung cấp.

### Cảnh 1 (BẮT BUỘC ĐÚNG 48 TỪ)
* Viết đúng 48 từ, đếm theo các cụm tách bằng khoảng trắng. Bắt đầu nói ngay từ giây đầu, dùng một hook mới khớp hành động mở đầu và nhu cầu sử dụng của sản phẩm. Chọn một cách mở phù hợp, như câu hỏi, tình huống đời thường, thử nghiệm, so sánh trước và sau hoặc trình diễn một đặc điểm. Tránh lặp lại câu mở hoặc tình huống ở lượt trước.
* Dẫn tự nhiên vào tên sản phẩm đúng lúc cắt sang shot cận sản phẩm, rồi giới thiệu đặc điểm có thật. Kết bằng một ý gắn với nhu cầu sử dụng. Chỉ mô tả kết quả và công dụng có căn cứ.
* Toàn bộ lời thoại không nhắc giá, số tiền, giá rẻ, giảm giá, trợ giá, miễn phí giao hàng hoặc ưu đãi. Không nêu hay phủ nhận giá giả định.

### Cảnh 2 (Tối đa 48 từ)
* Mở bằng một lợi ích cụ thể đã xác nhận, chưa nói ở Cảnh 1, thật ngắn gọn để nối tiếp nội dung theo mục 3.3. Sau đó nói hôm nay trên kênh em đang có giá rất tốt cho các bác; mời bấm vào giỏ hàng và chọn phân loại phù hợp để nhận giá ưu đãi nhất theo mục 3.2. Linh hoạt câu chữ theo sản phẩm, chỉ nhắc giỏ hàng một lần và giữ toàn bộ lời thoại tối đa 48 từ.
* Không đọc hay phủ nhận mức giá cụ thể, kể cả giá bán, giá gạch, giá giả định và phần trăm giảm. Dùng ý giá tốt và nhận giá ưu đãi nhất theo mục 3.2; không tự thêm lời hứa trợ giá, mã giảm hoặc miễn phí giao hàng.

### Cảnh 3 (Tối đa 48 từ)
* Đi thẳng vào thông tin sản phẩm chưa nói ở Cảnh 1 và 2: có thể là chất liệu, cấu tạo, kích thước, dung tích, thiết kế, công dụng, đối tượng phù hợp, cách dùng hoặc bảo quản đã xác nhận. Không bắt buộc thao tác hoặc kết quả sử dụng. Không dùng từ “giới thiệu”, không mở bài lại và không lặp ý dù đổi câu chữ. Chọn hình ảnh chuyển động minh họa đúng thông tin mới đang nói. Kết bằng thông tin mới khớp cảnh minh họa theo mục 3.3. Bỏ mọi lời nhắc đến giỏ hàng, giá, ưu đãi, phí giao và lời kêu gọi mua hàng.

---

## 5. KỊCH BẢN 3 CẢNH VIDEO

Trong mỗi prompt video, gọi ảnh bằng đặc điểm nhìn thấy của ảnh đính kèm trong chính lần tạo đó, ví dụ “ảnh đính kèm cô gái áo xanh tại quầy”; gọi nhân vật là “cô gái trong ảnh đính kèm” ở lần đầu, sau đó dùng “cô gái” hoặc “cô”. Giữ cách gọi này ở cả mười bảy chatbot. Với nhân vật phụ ở hook, gọi họ theo vai trò để không nhầm với người bán. Mỗi prompt phải độc lập theo mục 1.4; không đưa số Box, lời dẫn sang cảnh khác hoặc số mục của skill vào nội dung copy.

Mở mỗi prompt bằng tỷ lệ 9:16, thời lượng 10 giây, phong cách iPhone đời thường, ánh sáng, bối cảnh của đoạn mở đầu và cách gắn ảnh đã chọn theo mục 1.3.

**Khi gắn ảnh tham chiếu đính kèm:**

- Dùng ảnh cô gái và các ảnh sản phẩm được đính kèm trực tiếp trong chính lần tạo video hiện tại làm thành phần. Nêu rõ vai trò từng ảnh: ảnh cô gái giữ nhận diện, trang phục, bối cảnh và tỷ lệ cầm; ảnh toàn thân sản phẩm giữ hình dáng, màu sắc và tỷ lệ; ảnh cận giữ chi tiết cấu tạo. Ảnh cận được phóng đại để thấy chi tiết, không quyết định kích thước thực tế của sản phẩm so với người.
- Chỉ dẫn ảnh thực sự có trong bộ đầu vào của lần tạo hiện tại. Nếu đánh số ảnh, khớp đúng thứ tự đính kèm ở lần tạo đó, không lấy số ảnh từ lịch sử chat. Để giữ nhất quán, có thể hướng dẫn người dùng đính kèm lại cùng bộ ảnh vào mỗi lần tạo, nhưng từng prompt vẫn phải viết đủ nội dung và phân vai ảnh độc lập.
- Viết rõ đây là các ảnh tham chiếu để tạo cảnh quay chuyển động thật. Không viết “ảnh đầu vào duy nhất”, “gắn Start Frame”, “ảnh bắt buộc là khung hình đầu” hoặc yêu cầu sao chép nguyên một ảnh thành khung mở đầu trong chế độ này. Không ghép tuần tự các ảnh đầu vào thành slideshow.
- Chatbot 1 mở bằng cô gái tại quầy. Chatbot 2 và 3 mở bằng hook riêng, rồi cắt về cảnh quay bán hàng với nhân vật, sản phẩm và bối cảnh theo thành phần ở mốc quy định; đây là cảnh video đang chuyển động, không phải chèn ảnh bán hàng.

- Chatbot 4 mở Cảnh 1 và 2 bằng cảnh quay cô gái tại kho theo các ảnh thành phần, Cảnh 3 mở bằng demo sản phẩm. Ảnh chung giữ nhận diện và bối cảnh; không bắt cả ba clip mở bằng cùng một ảnh hoặc chèn ảnh đứng yên. Giữ các mốc HARD CUT riêng trong references/chatbot-chinh-hang.md.

- Chatbot 5, 8 và 10: cả ba clip là video một shot liên tục, cùng bố cục và góc máy theo mẫu; không HARD CUT trong clip. Viết rõ tư thế tay mở đầu và kết thúc từng clip để ghép nối hợp lý; không dẫn sang prompt khác và không yêu cầu sao chép ảnh chung thành khung đầu.
- Chatbot 6: Cảnh 1 mở ở cửa hàng rồi cắt trưng bày số lượng lớn và quầy trưng bày thành phần; Cảnh 2 mở ở cửa hàng rồi bảng Trước/Sau và quầy thành phần; Cảnh 3 mở bằng sản phẩm nghệ thuật, trở lại cửa hàng rồi ba shot sản phẩm. Tổng 11 shot chia 3/3/5.
- Chatbot 7: Cảnh 1 toàn bộ trong kho; Cảnh 2 là chuỗi hoạt ảnh kỹ thuật 3D chuyển động không người bán; Cảnh 3 mở ở kho, xen shot nghệ thuật rồi trở lại kho demo chức năng nhỏ.
- Chatbot 9: Cảnh 1 mở ở cửa hàng rồi qua ba nơi sử dụng và shot cận; Cảnh 2 ở cửa hàng xử lý giá; Cảnh 3 mở ở nơi sử dụng thứ tư, cận sản phẩm, bảng thông số và trở lại cửa hàng. Ít nhất bốn nơi sử dụng khác nhau.
- Chatbot 11: luôn 1 video 30 giây gồm 3 cảnh 10 giây, năm option ngang cấp. Kho Demo: Khối A 1 shot dài ở kho không cắt, Khối B demo cắt nhanh tay thật, hiệu ứng 3D hoặc mô phỏng thực tế, Khối C HARD CUT về đúng shot Khối A, cười giữ 2–3 giây cuối. Kho Một Shot: 3 clip ghép một góc quay cố định, model cầm sản phẩm trước ngực suốt video, demo tại chỗ. Kho Ma Nơ Canh – Cận Chi Tiết: ma nơ canh full toàn thân mặc sản phẩm trong kho, toàn cảnh, cận chi tiết trên ma nơ canh, quay lại toàn cảnh chốt. Kho Đầu Ma Nơ Canh – Cận Chi Tiết: đầu ma nơ canh có cổ trên bàn trong kho, góc mặc định Mai nửa phải, đầu góc dưới trái mặt nghiêng trái, cận nửa dưới trái, quay lại toàn cảnh chốt; chọn option này phải kiểm tra sản phẩm phù hợp đầu, mặt hoặc cổ trước khi xuất prompt. Kho Mở Cổng – Demo – Chốt Giá: đầu Cảnh 1 chỉ hai công nhân mở cổng kho và camera tiến vào, model chưa xuất hiện, kiểu cổng thay đổi theo loại kho đúng mặt hàng không fix cứng; vào trong kho model mới xuất hiện cạnh kệ hàng giới thiệu, Cảnh 2 demo cận tay thật, Cảnh 3 quay lại kho cầm sản phẩm chốt.
- Chatbot 12: chọn Chatbot 12 mà chưa nói rõ option thì hỏi chọn Xưởng Cắt Nhanh – Dùng Thử Thật, Xưởng Một Shot – Cầm Sản Phẩm, Xưởng Ma Nơ Canh – Cận Chi Tiết hay Xưởng Đầu Ma Nơ Canh – Cận Chi Tiết. Biến thể Xưởng Cắt Nhanh – Dùng Thử Thật: Cảnh 1 Mai mặc đồng phục công nhân trong xưởng sản xuất đúng mặt hàng thời trang, vấn đề và hai cách cũ thất bại; Cảnh 2 chỉ cận cảnh chất liệu, chi tiết cài và form dáng, không lặp khung Mai cầm sản phẩm; Cảnh 3 người dùng thử thật hai tình huống rồi HARD CUT quay lại xưởng 3 giây cuối chốt, nhịp nhanh mỗi cảnh 3–4 nhịp cắt cứng 2–3 giây. Biến thể Xưởng Một Shot – Cầm Sản Phẩm: ba clip cùng bố cục và góc máy trong xưởng, Mai cầm sản phẩm trước ngực suốt video, demo và dùng thử tại chỗ, không HARD CUT trong clip, không cận cảnh riêng, không đổi địa điểm, không bàn trưng bày. Biến thể Xưởng Ma Nơ Canh – Cận Chi Tiết: Cảnh 1 toàn cảnh Mai cạnh ma nơ canh mặc sản phẩm đúng đối tượng trong xưởng, Cảnh 2 cận chi tiết tay chạm chất liệu và thao tác chi tiết cài trên ma nơ canh, Cảnh 3 HARD CUT quay lại đúng toàn cảnh Cảnh 1 chốt, nhịp chậm, không cắt nhanh, không cầm sản phẩm trước ngực; option Xưởng Đầu Ma Nơ Canh – Cận Chi Tiết ngang cấp dùng đầu ma nơ canh có cổ trên bàn, chọn option này phải chạy cổng kiểm tra sản phẩm phù hợp đầu, mặt hoặc cổ trước khi xuất prompt, không đạt thì dừng báo rõ và chờ chọn lại; góc máy mặc định Mai đứng nửa phải nhìn thẳng camera, đầu ma nơ canh trên bàn góc dưới trái mặt nghiêng hẳn sang trái, Cảnh 2 cận nửa dưới trái mặt nghiêng trái tay chạm từ phía phải, không chính diện, không góc chéo ba phần tư. Sản phẩm có size thì câu nhắc kiểm tra bảng size theo mục 3.7 đặt ở Cảnh 3 hoặc clip 3, ngay trước CTA.
- Chatbot 13: chưa nói rõ option thì hỏi Review tự nhiên hay Review Ma nơ canh. Cảnh 1 Mai trong shop em bé hiện đại màu sắc tự nhiên, vấn đề của các mẹ và sản phẩm giải pháp, option Review tự nhiên cầm sản phẩm trước ngực, option Review Ma nơ canh đứng cạnh búp bê ma nơ canh em bé full toàn thân mặc sản phẩm trên bàn hoặc giá trưng bày thấp; Cảnh 2 chất liệu, chi tiết thiết kế, cận cảnh chất liệu, option Review Ma nơ canh cận chi tiết trên búp bê với tay Mai thao tác; Cảnh 3 công dụng, câu nhắc kiểm tra bảng size theo mục 3.7 khi sản phẩm có size và chốt CTA câu khóa bấm tay ngay vào giỏ hàng. Voice không nói giá cụ thể, không ma nơ canh cọc, không em bé thật thay búp bê. Ảnh Chatbot 13 phải như ảnh thật chụp bằng điện thoại iPhone đời mới, video như quay thật bằng iPhone đời mới, sắc nét rõ chi tiết gương mặt, sợi tóc, kết cấu da, vải và sản phẩm, tương phản tự nhiên, hậu cảnh rõ vừa phải vẫn nhận ra, không mờ, không soft focus, không sương mờ, không glow, không filter làm đẹp, không làm mịn da, không xóa phông mạnh; luật này chỉ áp dụng Chatbot 13.
- Chatbot 14: Cảnh 1 Mai trong kho video call xót mẹ thấy mẹ loay hoay với vấn đề sinh hoạt ở nhà, thoại hỏi han và hứa về lo cho mẹ; Cảnh 2 về nhà đúng dịp sinh hoạt, đỡ mẹ ngồi nghỉ, mẹ dùng thử sản phẩm giải quyết vấn đề trước mặt người con; Cảnh 3 quay lại kho bày đủ bộ, liệt kê công dụng bằng câu mới, chốt giá ưu đãi và CTA câu khóa. Voice hai vai con và người thân rồi chuyển sang em, không nói giá cụ thể.

**Ngoại lệ — Start Frame khi người dùng yêu cầu ảnh riêng từng cảnh:**

- Tạo ảnh riêng phù hợp nội dung và tư thế mở đầu của từng cảnh được yêu cầu. Cảnh 1 của Chatbot 2 hoặc 3 phải có ảnh mở đầu phù hợp hook, không tự lấy ảnh bán hàng thay hook.
- Với Chatbot 4, ảnh mở Cảnh 1 và 2 là cảnh kho phù hợp tư thế mở đầu; ảnh mở Cảnh 3 là thao tác demo, không tự thay bằng ảnh bán hàng tại kho.
- Với Chatbot 5, 8 và 10, ảnh riêng từng clip phải giữ bố cục và đúng tư thế tay mở đầu đã xác định. Với Chatbot 6, Cảnh 3 mở bằng sản phẩm nghệ thuật; Chatbot 7, Cảnh 2 mở bằng mô hình kỹ thuật 3D không người; Chatbot 9, Cảnh 3 mở bằng nơi sử dụng thứ tư. Không thay các khung mở đầu này bằng ảnh bán hàng chung.
- Gắn ảnh của từng cảnh vào Start Frame của chính clip đó, không tái dùng một ảnh bán hàng chung làm khung đầu cho mọi cảnh. Mô tả chuyển động bắt đầu ngay từ giây 0 và giữ các mốc hook/cắt cảnh của chatbot đã chọn.
- Ảnh chỉ xác định khung hình bắt đầu. Mọi phần sau đó là video chuyển động thật, không giữ ảnh đứng yên, đóng băng hoặc slideshow.

Trong cả hai chế độ, giữ hình dáng, màu, kích thước tương đối và nhận diện sản phẩm. Tuân thủ các giới hạn chuyển động người dùng đã nêu cho sản phẩm, ví dụ không xoay hoặc không chuyển tay; chọn cử chỉ và chuyển động máy phù hợp thay thế.

### 5.1. Kịch bản riêng cho Chatbot 1

Các mốc dưới đây chỉ dùng cho lựa chọn 1. Với lựa chọn 2–17, đọc timeline trong tài liệu đã liên kết ở mục 1.

### CẢNH 1 (0–10 GIÂY) — BẮT BUỘC CÓ SHOT QUẢNG CÁO CẬN CẢNH KHÔNG NGƯỜI
* **0–2s:** Mở bằng cảnh quay cô gái trong ảnh đính kèm cầm sản phẩm và nói hook hào hứng, theo chế độ tại mục 1.3. Với mẫu All, cô đứng phía trong quầy, khách ở ngoài.
* **2–4s (CẬN CẢNH QUẢNG CÁO SẢN PHẨM KHÔNG NGƯỜI):** Cắt sang shot quảng cáo riêng dài 1–2 giây ngay trong prompt, đúng khi voice nhắc tên sản phẩm. Chỉ có sản phẩm ở tư thế đặt đã chọn theo mục 3.1 trên bề mặt sạch, không có người hoặc tay. Camera tiến hoặc lia nhẹ để thấy các đặc điểm nhận diện. Voiceover liền mạch qua cú cắt.
* **4–7s:** Cắt trở lại cô gái cầm sản phẩm nói tiếp.
* **7–10s:** Cận mặt cô gái, nhìn camera lắc đầu nhẹ, dứt khoát. Lời thoại kết bằng một ý gắn với nhu cầu sử dụng.

### CẢNH 2 (10–20 GIÂY) — GIÁ TỐT, BẤM GIỎ HÀNG VÀ CHỌN PHÂN LOẠI
* **0–3s:** Mở bằng cảnh quay cô gái trong ảnh đính kèm cầm sản phẩm và nói về lợi ích cụ thể ở góc trung cảnh, theo chế độ tại mục 1.3.
* **3–6s:** Cận mặt, biểu cảm hào hứng khớp lời nói hôm nay trên kênh em đang có giá rất tốt cho các bác; chuyển tự nhiên sang lời mời bấm giỏ hàng.
* **6–10s:** Trung cảnh, hạ sản phẩm ngang ngực, mỉm cười và dùng cử chỉ khớp lời mời chọn màu hoặc phân loại phù hợp, và câu nhắc kiểm tra bảng size theo mục 3.7 khi sản phẩm có size, để nhận giá ưu đãi nhất theo mục 3.2. Lời thoại liền mạch qua cú cắt, không dồn lời mời vào giây cuối.

### CẢNH 3 (20–30 GIÂY) — BỔ SUNG THÔNG TIN SẢN PHẨM CHƯA NÓI
* **0–2s:** Mở bằng cảnh quay cô gái trong ảnh đính kèm cầm sản phẩm, theo chế độ tại mục 1.3.
* **2–5s:** Cận chi tiết minh họa thông tin mới đang nói, có chuyển động máy hoặc sản phẩm.
* **5–8s:** Chuyển sang góc khác để làm rõ thông tin mới tiếp theo; có thể chỉ vào, xoay sản phẩm hoặc thao tác nếu phù hợp. Không bắt buộc trình diễn cách dùng.
* **8–10s:** Hình ảnh khớp ý mới ở câu cuối, không bắt buộc kết quả sử dụng. Nếu có bước đặt, giữ tư thế và điểm tiếp xúc theo mục 3.1.

---

## 6. ĐỊNH DẠNG ĐẦU RA BẮT BUỘC (5 KHUNG COPY MẶC ĐỊNH)

Đặt mỗi tiêu đề Markdown in đậm trên một dòng riêng, bên ngoài và ngay trước khung mã Markdown `text`. Khung bắt đầu trực tiếp bằng nội dung prompt. Với cảnh video, đặt phần VOICE và lời thoại ở cuối cùng khung. Chỉ đặt tiêu đề của các khung bên ngoài. Khi người dùng chọn chế độ Thành phần và tạo trọn bộ xuất đủ 5 khung theo thứ tự: sheet sản phẩm 16:9 → ảnh Mai 9:16 → video Cảnh 1 → video Cảnh 2 → video Cảnh 3. Sheet có tiêu đề riêng, không đổi số Box 1–4 của ảnh Mai và video. Khi người dùng yêu cầu một số cảnh, chỉ xuất khung của các cảnh đó. Nếu người dùng yêu cầu cả ảnh riêng từng cảnh và prompt video tương ứng, dùng Start Frame và xuất một cặp khung ảnh/video cho từng cảnh được yêu cầu; không ép thành năm khung chung. Nếu chỉ yêu cầu sheet, ảnh hoặc video, chỉ xuất phần được yêu cầu. Khi yêu cầu trọn bộ kèm ảnh riêng từng cảnh, xuất sheet một lần rồi các cặp ảnh/video. Menu chọn chatbot ở mục 1 là bước trước khi tạo bộ review; yêu cầu chỉ sheet không cần chọn chatbot.

Mỗi khung prompt phải tự đủ nghĩa khi copy riêng cùng ảnh đính kèm của lần tạo đó; không nhắc Box khác, cảnh khác, lịch sử chat hoặc mục của skill. Tên Box/Cảnh chỉ tổ chức đầu ra, không dùng làm địa chỉ bên trong prompt. Các chỗ giữ chỗ trong mẫu dưới đây là hướng dẫn soạn nội bộ, phải thay bằng nội dung cụ thể trước khi xuất. Mỗi khung prompt ảnh và video phải chứa ràng buộc chống chữ và đồ họa thừa theo mục 3.4. Với video, đặt ràng buộc trước VOICE, giữ VOICE và lời thoại ở cuối khung.

Mẫu bên dưới minh họa lựa chọn 1 ở chế độ Thành phần; khi dùng Start Frame theo mục 1.3, thay phần thiết lập bằng ảnh riêng của cảnh tương ứng. Với lựa chọn 2–17, giữ tiêu đề và khung mã, thay toàn bộ nội dung cảnh bằng timeline trong tài liệu tương ứng và dùng nhãn `VOICE:` ở cuối mỗi khung. Riêng Chatbot 2, tiêu đề ngoài khung phải đánh dấu Box 1 đến Box 4 theo mục định dạng trong references/chatbot-xa-do.md; vẫn cho phép xuất riêng cảnh hoặc cặp ảnh/video theo yêu cầu. Với Chatbot 4, dùng tiêu đề Box 1 đến Box 4 theo mục định dạng trong references/chatbot-chinh-hang.md thay cho tiêu đề của mẫu Chatbot 1; giữ các ngoại lệ xuất riêng cảnh hoặc cặp ảnh/video tại mục này. Với Chatbot 11, dùng tiêu đề Box 1 đến Box 4 theo mục định dạng trong references/chatbot-kho-chot-gia-hom-nay.md thay cho tiêu đề của mẫu Chatbot 1; xuất sheet trước Box 1; tổng 1 video 30 giây gồm 3 cảnh 10 giây thay vì 3 cảnh 10 giây.

````text
**PROMPT SHEET SẢN PHẨM NHIỀU GÓC 16:9:**

```text
[Viết prompt sheet ngang 16:9, đúng 6 ô bằng nhau bố trí 3 cột × 2 hàng, nền trắng đồng nhất, không chữ, không số, không nhãn. Mô tả đầy đủ sản phẩm, màu và sáu góc/chi tiết có căn cứ theo ảnh đính kèm trực tiếp; giữ hình dáng/cấu tạo/tỷ lệ giữa các ô, không bịa mặt khuất.]
```

**PROMPT ẢNH THAM CHIẾU 9:16:**

```text
[Sử dụng ảnh nhận diện Mai.jpg đính kèm trực tiếp; mô tả đầy đủ trang phục, tóc, bối cảnh bình dân, sản phẩm trong ảnh đính kèm và góc chụp iPhone.]
```

**PROMPT VIDEO CẢNH 1 (0–10 GIÂY TRONG VIDEO GHÉP):**

```text
[Viết đầy đủ tỷ lệ 9:16, thời lượng 10 giây, chế độ, phong cách quay, ánh sáng, bối cảnh và vai trò các ảnh đính kèm trực tiếp; mô tả cụ thể người bán và sản phẩm. 0–2s cô gái trong ảnh đính kèm cầm sản phẩm và nói hook, 2–4s cắt cận riêng chỉ có sản phẩm, 4–7s trở lại cô gái, 7–10s cận mặt cô nhìn camera và lắc đầu nhẹ.]
VOICE CẢNH 1 (48 TỪ):
[Lời thoại đúng 48 từ, mở bằng hook khớp hành động, gọi tên sản phẩm khi cắt cận. Toàn bộ lời thoại không nhắc giá hoặc ưu đãi.]
```

**PROMPT VIDEO CẢNH 2 (10–20 GIÂY TRONG VIDEO GHÉP):**

```text
[Viết đầy đủ tỷ lệ 9:16, thời lượng 10 giây, chế độ, phong cách quay, ánh sáng, bối cảnh và vai trò các ảnh đính kèm trực tiếp; mô tả cụ thể người bán và sản phẩm. Từ cảnh quay theo các thành phần tham chiếu, cô gái trong ảnh đính kèm nói ngắn gọn một lợi ích mới, nói hôm nay trên kênh em đang có giá rất tốt, rồi mời bấm giỏ hàng và chọn phân loại phù hợp để nhận giá ưu đãi nhất; mô tả cụ thể góc quay và cử chỉ.]
VOICE CẢNH 2 (TỐI ĐA 48 TỪ):
[Lời thoại tối đa 48 từ. Mở ngắn gọn bằng lợi ích mới có căn cứ, không mở lại bài. Sau đó nói hôm nay trên kênh em đang có giá rất tốt cho các bác; mời bấm vào giỏ hàng và chọn màu, kích thước hoặc phân loại phù hợp để nhận giá ưu đãi nhất. Không đọc mức giá cụ thể.]
```

**PROMPT VIDEO CẢNH 3 (20–30 GIÂY TRONG VIDEO GHÉP):**

```text
[Viết đầy đủ tỷ lệ 9:16, thời lượng 10 giây, chế độ, phong cách quay, ánh sáng, bối cảnh và vai trò các ảnh đính kèm trực tiếp; mô tả cụ thể người bán và sản phẩm. 0–2s từ cảnh quay bán hàng theo các thành phần tham chiếu, nói thẳng vào thông tin mới; 2–5s và 5–8s đổi góc minh họa các chi tiết đang nói; 8–10s khớp ý mới ở câu cuối. Không bắt buộc thao tác hoặc kết quả sử dụng.]
VOICE CẢNH 3 (TỐI ĐA 48 TỪ):
[Tối đa 48 từ, nói thẳng thông tin sản phẩm mới được phân bổ cho đoạn này; không dùng từ “giới thiệu”, không mở bài lại hoặc lặp ý. Không bắt buộc nói về thao tác hay kết quả.]
```
````

---

### 6.1. LINK PUBLIC VIDEO CUỐI CÙNG TRÊN NỀN TẢNG MUSE AI (Dao chốt 18/12/2026)

Nếu skill đang chạy trên nền tảng Muse AI thì khi tạo xong video cuối cùng, ngoài kết quả mặc định, trả về thêm một link public của video cuối cùng để người dùng mở và tải trực tiếp. Điều kiện này chỉ áp dụng trên nền tảng Muse AI; trên nền tảng khác không yêu cầu link public. Link public chỉ trỏ tới đúng file video cuối cùng đã hoàn thiện, không trỏ tới prompt, ảnh cảnh hay clip trung gian. Tên file video cuối cùng là tên sản phẩm được rút ngắn gọn lại, ngắn, dễ đọc, không dấu cách thừa, giữ đúng sản phẩm đang chạy.

## 7. KIỂM TRA TRƯỚC KHI TRẢ KẾT QUẢ

**Cổng kiểm duyệt hai lớp:** Xác nhận sản phẩm đã qua kiểm duyệt đầu vào tại mục 0.1 và toàn bộ sheet, ảnh Mai, ba prompt video, caption, chữ trên hình đã qua checklist trong [Kiểm duyệt chính sách TikTok](references/kiem-duyet-chinh-sach-tiktok.md). Sản phẩm thuộc nhóm cấm ở đầu vào thì không trả prompt. Khẳng định về công dụng, ưu đãi, khan hiếm, chính hãng, chứng nhận, chuyên gia khuyên dùng hoặc freeship chưa có căn cứ thì sửa hoặc bỏ trước khi trả; bảo hành nếu nhắc phải nói theo “shop ghi”. Tuyên bố vượt trội về chất lượng hoặc vị thế thị trường, hứa chắc hài lòng, tuyên bố y tế hoặc phi thực tế, giả mạo bác sĩ/chuyên gia/người nổi tiếng, bằng chứng bán hàng bịa, slideshow, ảnh tĩnh lặp và GIF lặp đều phải loại bỏ trước khi trả, kể cả khi khẳng định đó nằm trong câu khóa, hook hoặc ví dụ mẫu của chatbot; báo rõ điểm đã sửa cho người dùng.

**Kiểm tra sheet khi xuất trọn bộ hoặc được yêu cầu riêng:** Có prompt sheet độc lập, ngang 16:9, đúng 6 ô/3 cột × 2 hàng, nền trắng đồng nhất, không chữ, không số, không nhãn; các góc cùng sản phẩm và có căn cứ. Trọn bộ mặc định có 5 khung, sheet trước ảnh Mai; ảnh Mai và video vẫn 9:16. Với Chatbot 11, trọn bộ là sheet + 4 box theo biến thể đã chọn (Box 1 ảnh Mai, Box 2–4 là 3 cảnh 10 giây, tổng 30 giây). Không xuất sheet thừa khi chỉ sửa một cảnh.

**Kiểm tra tính độc lập:** Đọc riêng từng khung copy như một câu lệnh mới, chỉ có các ảnh đính kèm trực tiếp của lần tạo đó. Nếu còn cần biết Box khác, cảnh khác, lịch sử chat hoặc mục của skill để hiểu thì viết lại. Soát cả đoạn giọng nói, ánh sáng, bối cảnh và số ảnh; loại các câu “cùng giọng cảnh trước”, “ảnh từ Box 1”, “như cảnh 1”. Không cấm chuyển shot được mô tả ngay trong cùng một clip.

Xác nhận đã chọn chatbot và chế độ theo mục 1.3, đúng số box yêu cầu, 9:16 và 10 giây mỗi cảnh. Với Chatbot 11, kiểm tra đúng 3 cảnh 10 giây, tổng 30 giây, theo biến thể đã chọn. Chế độ gắn ảnh theo mục 1.3, người dùng chọn từng lần chạy; chỉ dùng Start Frame khi người dùng yêu cầu ảnh riêng từng cảnh. Kiểm tra vai trò và thứ tự các ảnh, không dùng ảnh cận làm mốc kích thước thật hoặc viết chỉ dẫn Start Frame trong prompt Thành phần. Ảnh Box 1 dùng Mai. Prompt video dùng cách gọi ở mục 5. Giữ đúng gương mặt và hình dáng sản phẩm giữa các đoạn, tư thế cầm/đặt phù hợp, hành động khớp lời thoại và thông tin có căn cứ. Tiêu đề nằm ngoài khung, VOICE nằm cuối khung tương ứng. Với Chatbot 1, 2 và 3, kiểm tra Cảnh 2 hướng dẫn chọn màu sắc hoặc phân loại phù hợp khi thông tin được gửi có nhiều lựa chọn, và câu nhắc kiểm tra bảng size theo mục 3.7 khi sản phẩm có size, theo mục 3.2.

Với cả mười bảy chatbot, kiểm tra từng prompt video có mô tả giọng đọc đầy đủ theo mục 3.5 trước VOICE; phần chỉ dẫn giọng nằm ngoài lời thoại và không tính vào số từ.

**Kiểm tra luật size chung theo mục 3.7:** Sản phẩm đã xác nhận có size thì voice có đúng một lần nguyên văn “Nhớ kiểm tra bảng size trước khi đặt để chọn đúng size.”, đặt ở cảnh CTA hoặc chọn phân loại, ngay trước lời mời bấm giỏ hàng hoặc câu chốt cuối, và 12 từ của câu đã tính vào giới hạn từ của cảnh đó. Không có tên từng size, số đo từng size, khoảng tuổi, chiều cao hoặc cân nặng từng size, và không có câu “đủ size” trong voice. Sản phẩm chưa xác nhận có size thì không có câu nhắc size. Thiếu dữ liệu size chi tiết không chặn xuất prompt; không tự vẽ bảng size hoặc số đo.

Với **Chatbot 2**, kiểm tra hook 3–5 giây, cắt về cảnh quay bán hàng theo tham chiếu, lời thoại cảnh 1 đủ 44–48 từ và không đọc giá cụ thể; video Cảnh 3 có thao tác chức năng ở giây 5–8 và tình huống/kết quả sử dụng ở giây 8–10. Với **Chatbot 3**, kiểm tra đúng option đã chọn và các mốc hard cut, lời thoại đúng 44 từ mỗi cảnh; Option 1 Vấn Đề Trước – Sản Phẩm Sau kiểm tra hook vấn đề 5 giây chưa có sản phẩm, cắt sang cảnh bán hàng giây 5, Cảnh 3 bổ sung thông tin mới theo mục 3.3, không bắt buộc quay thao tác hoặc kết quả; Option 2 Demo Trước – Kết Quả Sau kiểm tra sản phẩm trên tay ngay khung đầu tại nơi dùng, Cảnh 2 demo dùng thật, Cảnh 3 khoe kết quả thật kèm thông tin mới, chốt tại nơi dùng. Cả hai option cắt cảnh cứng nhiều nhịp, không phải một shot, background hợp sản phẩm không cố định. Với cả hai, cảnh 2 và 3 mở bằng cảnh bán hàng đúng nhân vật, sản phẩm và bối cảnh tham chiếu theo chế độ tại mục 1.3; voice mỗi cảnh chạy từ giây 0.

Với Chatbot 1, 2 và 3, đọc nối VOICE cả ba cảnh như một đoạn duy nhất và đối chiếu hành động theo mục 3.3. Nếu bất kỳ cảnh nào dùng từ “giới thiệu” trong VOICE, hoặc Cảnh 2 hay 3 mở bài lại, gọi lại tên sản phẩm hay lặp ý dù đổi câu chữ, viết lại trước khi trả. Kiểm tra lời thoại Cảnh 3 được chọn theo thông tin sản phẩm còn lại, không ép lời thoại thành mô tả thao tác và kết quả. Về hình ảnh, Chatbot 1 và 3 không bắt buộc thao tác hoặc kết quả; riêng Chatbot 2 phải có đủ hai đoạn minh họa này theo timeline đã chọn. Mỗi cảnh phải có đóng góp mới; không lặp màn cầm lên giới thiệu sau phần mở đầu theo chế độ đã chọn.

Với cả mười bảy chatbot, soát từng khung theo mục 3.4: có chỉ dẫn bỏ chú thích và đường đo từ ảnh nguồn, không tự thêm chữ/phụ đề/ký tự rác, giữ logo và nhãn thật, VOICE chỉ phát thành âm thanh. Nếu dùng ảnh nguồn còn chữ, không mô tả là ảnh sạch; với Start Frame, nêu bước làm sạch ảnh mở đầu trước khi sử dụng. Chỉ cho phép chữ hiển thị khi người dùng yêu cầu rõ.

Với **Chatbot 4**, kiểm tra bối cảnh kho/đóng gói, tổng 19 shot chia 7/5/7, đủ mốc HARD CUT theo references/chatbot-chinh-hang.md, Cảnh 3 mở bằng demo và voice mỗi cảnh bắt đầu giây 0. Giữ số từ riêng 48–52 / 62–66 / 54–58; không áp giới hạn 48 từ của Chatbot 1. Cảnh 2 dùng khung mở bán/giá ưu đãi, Cảnh 3 dùng câu chốt cất sẵn để tiện dùng; không thêm bấm giỏ hàng hoặc kiểm tra giá theo tài khoản. Mỗi prompt độc lập, mô tả giọng trước VOICE theo mục 3.5, đúng chế độ tại mục 1.3 và sạch chữ theo mục 3.4. Chỉ dùng thông tin chính hãng, mở bán và ưu đãi khi đã xác nhận.

Với **Chatbot 5–17**, kiểm tra cấu trúc riêng và checklist ở tài liệu đã chọn: mẫu 5 một shot kho xưởng, 44–48 từ/cảnh; mẫu 6 cửa hàng và 11 shot 3/3/5, 50–56 từ/cảnh, anh chị/shop giới thiệu/shop nói; mẫu 7 kho + 3D không người + demo, 44–48 từ/cảnh; mẫu 8 quầy thu ngân và thành phẩm, 44–48 từ/cảnh, em/mấy chị; mẫu 9 ít nhất bốn nơi sử dụng và bảng kỹ thuật, 44–48 từ/cảnh; mẫu 10 model trong lối đi siêu thị, 44–48 từ/cảnh, tui/mấy bà; mẫu 11 năm option ngang cấp Kho Demo, Kho Một Shot, Kho Ma Nơ Canh – Cận Chi Tiết, Kho Đầu Ma Nơ Canh – Cận Chi Tiết và Kho Mở Cổng – Demo – Chốt Giá, luôn 30 giây 3 cảnh × 10 giây, voice Cảnh 1 44–48 từ, Cảnh 2 và 3 mỗi cảnh 40–46 từ; mẫu 12 xưởng thời trang chỉ cho hàng thời trang, đã hỏi chọn biến thể Xưởng Cắt Nhanh – Dùng Thử Thật, Xưởng Một Shot – Cầm Sản Phẩm hay Xưởng Ma Nơ Canh – Cận Chi Tiết khi người dùng chưa nói rõ, voice 48–52 từ/cảnh, xưng em gọi theo đối tượng dùng, background xưởng sản xuất đúng mặt hàng mỗi sản phẩm một xưởng khác nhau và luật size chung tại mục 3.7 ở cả ba biến thể, hình cận bảng size thật chỉ khi có ảnh thật và chỉ ở biến thể Xưởng Cắt Nhanh – Dùng Thử Thật, biến thể Xưởng Một Shot – Cầm Sản Phẩm giữ một góc quay cố định Mai cầm sản phẩm trước ngực demo tại chỗ không bàn trưng bày, biến thể Xưởng Ma Nơ Canh – Cận Chi Tiết nhịp chậm toàn cảnh Mai cạnh ma nơ canh mặc sản phẩm đúng đối tượng rồi cận chi tiết trên ma nơ canh rồi quay lại toàn cảnh chốt, không cầm sản phẩm trước ngực, thiếu dữ liệu size chi tiết không chặn xuất prompt; mẫu 13 shop em bé chỉ cho thời trang em bé, background shop hiện đại sạch sẽ đáng yêu màu pastel có biển hiệu mẹ và bé, voice 50–58 từ/cảnh không nói giá cụ thể, áp dụng luật size chung tại mục 3.7, áp dụng luật size chung tại mục 3.7, CTA cuối câu khóa bấm tay ngay vào giỏ hàng giá siêu hời, phần ưu đãi hôm nay và về giá gốc chỉ giữ khi đã xác nhận, em/các mẹ; mẫu 14 kịch bản gia đình cho mọi sản phẩm gắn vấn đề sinh hoạt của mẹ hoặc bà không nhất thiết nguy hiểm, hai nhân vật quan hệ gia đình, video call thấy mẹ gặp vấn đề, mẹ dùng thử sản phẩm tại nhà trước mặt người con, quay lại kho chốt đủ bộ, voice 44–56 từ/cảnh hai vai con và người thân chuyển sang em, không lặp câu công dụng giữa Cảnh 2 và Cảnh 3, CTA cuối câu khóa chỉ giữ phần ưu đãi hôm nay và về giá gốc khi đã xác nhận; mẫu 15 review trải nghiệm sản phẩm đã hỏi chọn option Review Dùng Thật Sản Phẩm hay Review Quảng Cáo Sản Phẩm khi người dùng chưa nói rõ, background giới thiệu và nơi dùng linh hoạt theo sản phẩm, model tự cầm sản phẩm cận camera giới thiệu, tự dùng thật tại một nơi dùng với hai tình huống, cận chi tiết xen kẽ, quay lại khung cầm sản phẩm hoặc chốt tại nơi dùng theo option đã chọn, voice 48–52 từ/cảnh, em/anh chị, không giá cụ thể, trải nghiệm và khẳng định công dụng phải có căn cứ. Áp dụng chế độ gắn ảnh, prompt độc lập, giọng đọc đầy đủ, chống chữ và luật size ở các mục 1.3, 1.4, 3.4, 3.5, 3.7 cho mọi mẫu. Chỉ dùng nội dung ưu đãi/chính hãng/thông số có căn cứ.

### Kiểm tra riêng cho Chatbot 1

1. Dùng bối cảnh All Sản Phẩm (`tiktok-review all`) khi người dùng chưa chọn bối cảnh khác.
2. Dùng ảnh nhận diện Mai trong Box 1. Mỗi prompt video mở bằng đoạn thiết lập ở mục 5 và gọi nhân vật là “cô gái trong ảnh đính kèm” ở lần đầu.
3. Trong Voice **luôn xưng "em"**, tuyệt đối không xưng "em Mai" trong lời thoại.
4. Ở chế độ Thành phần, ảnh người bán cùng các ảnh sản phẩm liên quan phải được đính kèm trực tiếp vào từng lần tạo clip; prompt gọi các ảnh bằng nội dung nhìn thấy, không gọi bằng số Box hoặc cảnh khác. Chỉ dùng ảnh riêng từng cảnh làm Start Frame khi người dùng yêu cầu theo mục 1.3.
5. Cảnh 1 có khách mua hàng ở phía ngoài quầy.
6. Cảnh 1 BẮT BUỘC có shot riêng 1–2 giây chỉ có sản phẩm (không người, không tay).
7. Voice cảnh 1 **đúng chính xác 48 từ**.
8. Voice cảnh 2 **tối đa 48 từ**.
9. Voice cảnh 3 **tối đa 48 từ**, chỉ nói về sản phẩm. Soát cả câu cuối và bỏ mọi lời nhắc mua hàng, giỏ hàng hoặc giá theo mục VOICE.
10. Voice cảnh 1 bắt đầu ngay bằng hook khớp hành động. Soát toàn bộ lời thoại để bỏ giá, số tiền và ưu đãi theo mục VOICE.
11. Cảnh 2 mở ngắn gọn bằng lợi ích có căn cứ, sau đó nói hôm nay trên kênh em đang có giá rất tốt và mời bấm giỏ hàng, chọn phân loại phù hợp để nhận giá ưu đãi nhất theo mục 3.2. Kiểm tra cử chỉ và biểu cảm khớp lời thoại. Bỏ câu kiểm tra giá theo tài khoản, mức giá cụ thể, câu phủ nhận giá và ưu đãi cụ thể chưa được cung cấp.
12. Cả ba cảnh dùng đúng chế độ tại mục 1.3. Với Thành phần, phân vai ảnh cô gái và ảnh sản phẩm, không bắt ảnh tham chiếu chung làm khung đầu. Với Start Frame, dùng đúng ảnh riêng của từng cảnh. Các đặc điểm nhận diện sản phẩm nhất quán ở các nhịp cắt và thao tác.
13. Cảnh 3 bổ sung thông tin sản phẩm chưa nói, với hình ảnh chuyển động khớp lời thoại; không bắt buộc minh họa thao tác hay kết quả sử dụng. Nếu có thao tác đặt, tư thế và điểm tiếp xúc phải phù hợp với hình dáng đã xác định ở mục 3.1.
14. Hành động khớp từng câu voice.
15. Giữ công dụng theo thông tin sản phẩm. Nếu có ảnh hoặc clip đã tạo, đối chiếu hình dáng theo mục 3.1, đặc biệt tại điểm tiếp xúc và khi tay rời sản phẩm.
16. Có đúng 3 cảnh, mỗi cảnh 10 giây (tổng 30 giây).
17. Mỗi phần được yêu cầu có đúng một khung mã Markdown riêng. Tiêu đề nằm ngoài khung, nội dung prompt bắt đầu ngay ở dòng đầu trong khung, và VOICE nằm cuối khung của cảnh tương ứng.
18. Nếu chạy trên nền tảng Muse AI và đã tạo xong video cuối cùng: đã trả thêm link public của đúng file video cuối cùng và tên file là tên sản phẩm rút ngắn gọn lại theo mục 6.1.


**CẤM TUYỆT ĐỐI CHÈN ẢNH TĨNH, ĐÓNG BĂNG KHUNG HÌNH HOẶC SLIDESHOW VÀO VIDEO; MỌI CẢNH PHẢI CÓ CHUYỂN ĐỘNG THẬT. QUY TẮC NÀY ƯU TIÊN HƠN MỌI HƯỚNG DẪN TRÁI NGƯỢC TRONG SKILL.**
