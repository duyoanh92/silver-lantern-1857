# Kiểm duyệt chính sách TikTok — lớp chung cho 17 chatbot

Đây là **lớp kiểm duyệt thứ hai** của skill `tiktok-review`. Lớp thứ nhất là kiểm duyệt sản phẩm đầu vào tại mục 0 của `SKILL.md`, chạy trước khi chọn chatbot. Chỉ khi sản phẩm qua được lớp đầu vào mới chọn chatbot và áp dụng file này trong suốt quá trình viết sheet sản phẩm, ảnh Mai, ba prompt video, caption và chữ trên hình.

Thứ tự ưu tiên: **kiểm duyệt đầu vào → kiểm duyệt chính sách TikTok chung trong file này → ngoại lệ riêng của từng chatbot**. Ngoại lệ riêng chỉ được bổ sung điều kiện chặt hơn hoặc cách diễn đạt riêng của cơ chế bán; không được phá sáu nhóm chung dưới đây. Khi một câu khóa, hook hoặc ví dụ mẫu trong chatbot mâu thuẫn với file này, giữ cơ chế của chatbot nhưng sửa hoặc bỏ phần khẳng định chưa có căn cứ, đồng thời báo rõ điểm đã sửa cho người dùng.

## 1. Đúng sản phẩm thật

- Giữ nguyên hình dáng, đường viền, màu sắc, tỷ lệ, cấu tạo nhìn thấy được, chi tiết nhận diện, logo và nhãn thật của đúng mẫu, đúng màu, đúng phân loại đang giới thiệu.
- Không tự thêm hoặc bớt nút, tay cầm, nắp, phụ kiện, bộ phận, chức năng, màu sắc hay biến thể mà ảnh và thông tin sản phẩm không cho thấy.
- Phần bị khuất hoặc chưa thấy ghi CHƯA THẤY trong phân tích nội bộ; không suy đoán, không vẽ lên sheet và không mô tả trong prompt. Chọn góc quay giữ phần chưa biết khuất hoặc hỏi bổ sung ảnh thật.
- Tư thế cầm, đặt và thao tác phải có điểm tựa hợp lý theo hình dáng thật. Không phóng đại hoặc thu nhỏ sản phẩm so với tay, người và vật xung quanh.
- Khi có ảnh hoặc clip đầu ra, đối chiếu hình dáng, màu, tỷ lệ, logo, nhãn và điểm tiếp xúc với ảnh thật. Sản phẩm mọc thêm chi tiết hoặc đổi hình là lỗi phải tạo lại, không giao như bản đúng.

## 2. Thông tin phải có căn cứ

- Chỉ nêu tên gọi, thương hiệu, chất liệu, thành phần, cấu tạo, kích thước, dung tích, thông số, công dụng, cách dùng, đối tượng phù hợp, phụ kiện đi kèm và phân loại đã được ảnh, listing hoặc người dùng xác nhận.
- Không bịa tính năng, hiệu quả, kết quả sử dụng, thời gian đạt kết quả, độ bền, mức an toàn hoặc khả năng tương thích.
- Không biến một khẳng định trong video mẫu, ảnh quảng cáo hoặc câu khóa của chatbot thành sự thật của sản phẩm đang làm. Khẳng định chỉ được giữ khi sản phẩm hiện tại có căn cứ tương ứng.
- Thiếu dữ liệu cần cho một ý bán hàng thì bỏ ý đó, thay bằng thông tin đã xác nhận hoặc hỏi bổ sung. Không lấp chỗ trống bằng suy đoán.
- Số đo và thông số kỹ thuật phải đúng tuyệt đối theo dữ liệu đã xác nhận; không suy ra kích thước thật từ ảnh AI. Sản phẩm đã xác nhận có size thì voice áp dụng luật size chung tại mục 3.7 của `SKILL.md`: chỉ nhắc đúng một lần “Nhớ kiểm tra bảng size trước khi đặt để chọn đúng size.”, không liệt kê tên size, số đo từng size hay khoảng tuổi, chiều cao, cân nặng từng size, và không nói “đủ size”. Chưa xác nhận sản phẩm có size thì không tự thêm câu nhắc size.
- Không tự nhận chất lượng tốt nhất, sản phẩm số 1, duy nhất, tốt gấp nhiều lần hoặc rẻ nhất thị trường nếu thiếu chứng cứ. Quy định này nhắm vào tuyên bố vượt trội về sản phẩm, chất lượng hoặc vị thế thị trường; hook giá ưu đãi hôm nay của Chatbot 11 như “giữ giá tốt nhất” được giữ nguyên vì không tuyên bố chất lượng tốt nhất hay giá thấp nhất toàn thị trường, nhưng không được biến tấu thành “giá thấp nhất thị trường”, “rẻ nhất không đâu bằng” hoặc “chất lượng tốt nhất”.
- Không hứa chắc khách sẽ hài lòng hoặc đạt kết quả nhất định. Không quảng cáo chữa khỏi bệnh, trị dứt điểm, thay thế điều trị, trắng da hoặc giảm cân trong thời gian ngắn, phát tài, đổi vận hay kết quả thần kỳ.
- Rà soát các tuyên bố 100%, tuyệt đối, cam kết, đảm bảo, vĩnh viễn, dứt điểm, thần kỳ và tức thì; chỉ giữ khi có căn cứ phù hợp, không dùng cách nói giảm nhẹ để hợp thức hóa tuyên bố sai.

## 3. Giá và ưu đãi

- Không nói giá cụ thể, số tiền, phần trăm giảm, giá gạch, giá gốc theo con số, mức trợ giá theo con số hoặc thang giá phủ nhận trong VOICE, caption và chữ trên hình.
- Chỉ nói giá tốt, giá ưu đãi, giá hạt dẻ hoặc cách diễn đạt tương đương theo đúng mẫu và số lần của chatbot đã chọn. “Giá ưu đãi” được phép; con số giá thì không.
- Voucher, mã giảm, trợ giá, freeship, quà tặng, mua một tặng một, khan hiếm, còn ít suất, ưu đãi hôm nay, hết ưu đãi, về giá gốc, giá theo tài khoản, chính hãng, chứng nhận, chuyên gia khuyên dùng, chuyên phân phối, hàng chuẩn xuất xưởng và bảo hành chỉ được nhắc khi có căn cứ xác nhận cho đúng sản phẩm và đúng thời điểm làm video.
- Câu khóa hoặc hook có sẵn chứa khẳng định ưu đãi theo thời gian, khan hiếm, chính hãng, freeship hoặc bảo hành cũng phải qua điều kiện trên. Chưa xác nhận thì bỏ phần khẳng định đó hoặc thay bằng CTA giỏ hàng trung tính, giữ nguyên cơ chế và số từ của chatbot càng gần càng tốt, rồi báo rõ cho người dùng.
- Không tự thêm điều kiện mua hàng, chính sách đổi trả, thời hạn ưu đãi hoặc quyền lợi mà thông tin sản phẩm không xác nhận.
- Nếu VOICE nhắc bảo hành thì phải nói bảo hành theo “shop ghi”, đúng nội dung shop đã ghi; không khẳng định bảo hành như điều kiện người bán tự xác minh và không tự thêm thời hạn, phạm vi hay điều kiện bảo hành ngoài thông tin shop ghi.

## 4. Không dùng bằng chứng bán hàng

- Không nhắc số lượt review, số lượt đánh giá, điểm sao, số lượng đã bán, số lượng còn lại, tồn kho, doanh số, thứ hạng, độ hot hoặc mức độ hài lòng trong VOICE, caption và chữ trên hình, kể cả khi listing hiển thị rõ.
- Không dùng người mua khác, đánh giá của khách hoặc trải nghiệm bịa làm bằng chứng bán hàng. Nhân vật trong video không được giả làm khách hàng thật, bác sĩ, chuyên gia, người nổi tiếng hoặc người chứng thực nếu vai trò đó không đúng với kịch bản đã xác nhận.
- Không bịa câu chứng thực kiểu “ai mua cũng khen”.
- Nội dung chỉ nói về chính sản phẩm: đặc điểm, chất liệu, cấu tạo, thông số, công dụng, cách dùng, đối tượng phù hợp, màu hoặc size để chọn, ưu đãi có căn cứ và CTA giỏ hàng theo mẫu đã chọn.

## 5. Không tự tạo chữ và đồ họa

- Mặc định không chèn phụ đề, caption trên hình, tiêu đề, chữ giá, nhãn thông số, chữ chú thích, biểu tượng giỏ hàng, biểu tượng nổi, logo mới, watermark hoặc ký tự ngẫu nhiên vào ảnh và video.
- Không sao chép số đo, đường kích thước, mũi tên, vòng khoanh, bảng quảng cáo và chú thích từ ảnh nguồn vào đầu ra. Thông số đã xác nhận được truyền qua VOICE, không tự biến thành chữ hiển thị.
- Chỉ giữ logo, nhãn và chữ in hoặc khắc thật trên sản phẩm, bao bì khi nhìn rõ; không xóa nhầm, sửa nội dung nhãn hoặc bịa thêm chữ.
- Chỉ hiển thị chữ hoặc đồ họa khi người dùng yêu cầu rõ hoặc chatbot có ngoại lệ đồ họa riêng đã được xác định, với đúng nội dung đã xác nhận và không che sản phẩm, tay hoặc mặt người bán.

## 6. Video phải có chuyển động thật

- Cấm ảnh tĩnh, đóng băng khung hình, slideshow, GIF lặp và cảnh nền không liên quan. Mọi cảnh phải có chuyển động thật của người, tay, sản phẩm hoặc máy quay theo timeline của chatbot.
- Hành động minh họa phải khớp lời thoại và đúng công dụng đã xác nhận. Không dựng thao tác sai, chức năng không có thật hoặc kết quả tức thì gây hiểu lầm.
- Demo, dùng thử và kết quả sau demo chỉ được trình bày khi sản phẩm thật làm được thao tác đó trong điều kiện quay đã mô tả.

## Ngoại lệ riêng của từng chatbot

Các ngoại lệ dưới đây nằm trong tài liệu của từng chatbot và chỉ áp dụng sau khi đã qua sáu nhóm chung:

- **Chatbot 1:** giá tốt và hướng dẫn chọn phân loại ở Cảnh 2 theo mục 3.2 của `SKILL.md`; không giá cụ thể. Cụm “shop ghi” chỉ được dùng khi nhắc bảo hành theo đúng thông tin shop ghi, là ngoại lệ duy nhất cho quy định không dẫn nguồn “shop ghi/shop nói” trong VOICE của chatbot này.
- **Chatbot 2:** hook đổ hàng và các ý rẻ, không ai lấy, đem đổ đi chỉ dùng khi có căn cứ; không bịa tính năng, công dụng hoặc ưu đãi để giữ hook.
- **Chatbot 3:** hai option Vấn Đề Trước – Sản Phẩm Sau và Demo Trước – Kết Quả Sau; option demo phải dùng thật và khoe kết quả thật tại nơi dùng.
- **Chatbot 4:** chính hãng, thương hiệu sản xuất, vừa mở bán và giá ưu đãi chỉ dùng khi đã xác nhận; bao bì hoặc logo rõ không tự chứng minh chính hãng.
- **Chatbot 5:** vai chuyên phân phối hoặc xuất xưởng, freeship, bảo hành theo “shop ghi”, chê hàng trôi nổi và hàng nhái chỉ dùng khi có căn cứ; không giá cụ thể.
- **Chatbot 6:** hook giá cao mua thử và hạ kỳ vọng; ưu đãi chỉ dùng khi có căn cứ; không tự thêm chính hãng, chuyên phân phối hoặc giá theo tài khoản.
- **Chatbot 7:** trợ giá, giá theo tài khoản và tương thích chỉ dùng khi đã xác nhận; bảo hành nói theo “shop ghi”; hình kỹ thuật 3D không được bịa cấu tạo bên trong hoặc thông số.
- **Chatbot 8:** thành phẩm, hương vị và hạ kỳ vọng phải có căn cứ; không tự gán vấn đề sức khỏe. Lớp đầu vào cấm đồ ăn và đồ uống nên không dùng chatbot này cho hai nhóm đó.
- **Chatbot 9:** khan hiếm, còn ít suất, sale trong ngày, giá trước đây và giá theo tài khoản chỉ dùng khi có căn cứ; bảo hành nói theo “shop ghi”; thiếu bằng chứng tồn kho thì bỏ ý khan hiếm.
- **Chatbot 10:** vai người dùng chia sẻ không được tự nhận hiệu quả cá nhân hoặc hứa điều trị khi chưa có căn cứ; ưu đãi chỉ nói khi đã xác nhận.
- **Chatbot 11:** giữ nguyên hook “giữ giá tốt nhất” vì đây là hook giá ưu đãi hôm nay, không phải tuyên bố chất lượng tốt nhất hay rẻ nhất thị trường; không biến tấu thành giá thấp nhất thị trường hoặc rẻ nhất không đâu bằng. Hook chốt giá hôm nay không đọc số tiền; phần khẳng định hết ưu đãi hoặc về giá cũ chỉ dùng khi đã xác nhận. Demo tay thật, hiệu ứng 3D và ma nơ canh không được tạo chức năng hoặc kết quả không có thật.
- **Chatbot 12:** chỉ hàng thời trang; áp dụng luật size chung tại mục 3.7 của `SKILL.md`, thiếu dữ liệu size chi tiết không chặn xuất prompt, không tự vẽ bảng size hoặc số đo.
- **Chatbot 13:** chỉ thời trang em bé; CTA khóa cuối Cảnh 3 chỉ giữ nguyên phần ưu đãi hôm nay và về giá gốc khi điều kiện đó đã được xác nhận.
- **Chatbot 14:** vấn đề sinh hoạt của mẹ hoặc bà và cảnh dùng thử phải gắn với công dụng thật; CTA khóa cuối Cảnh 3 chỉ giữ nguyên phần ưu đãi hôm nay và về giá gốc khi điều kiện đó đã được xác nhận.
- **Chatbot 15:** trải nghiệm dùng thật tại nơi dùng phải quay được và khớp công dụng đã xác nhận; không giả trải nghiệm, không giữ khẳng định của video mẫu khi listing không có căn cứ.

## Checklist trước khi trả kết quả

- Sản phẩm đã qua kiểm duyệt đầu vào tại mục 0 của `SKILL.md`.
- Sheet, ảnh Mai, ba prompt video, caption và chữ trên hình đều đúng mẫu, đúng màu, đúng phân loại và không thêm chi tiết.
- Mọi chất liệu, kích thước, dung lượng, xuất xứ, thành phần, chức năng, thông số, công dụng, kết quả và phụ kiện đều có căn cứ; phần chưa thấy không bị suy đoán. Sản phẩm có size thì voice chỉ có đúng một lần “Nhớ kiểm tra bảng size trước khi đặt để chọn đúng size.”, không liệt kê size hoặc số đo từng size. Không có tuyên bố chất lượng tốt nhất, số 1, duy nhất, tốt gấp nhiều lần, rẻ nhất thị trường, hứa chắc hài lòng, chữa bệnh, trắng da, giảm cân trong thời gian ngắn, phát tài hoặc đổi vận thiếu chứng cứ.
- Không có giá cụ thể, số tiền, phần trăm giảm hoặc giá gạch; mọi ưu đãi, khan hiếm, chính hãng, chứng nhận, chuyên gia khuyên dùng và freeship đều đã xác nhận; bảo hành nếu có được nói theo “shop ghi”.
- Không có review, điểm sao, số đã bán, tồn kho, doanh số, độ hot, mức độ hài lòng bịa hoặc câu “ai mua cũng khen”; nhân vật không giả bác sĩ, chuyên gia, người nổi tiếng hay người chứng thực.
- Không có chữ, phụ đề, đồ họa, logo, watermark hoặc biểu tượng tự tạo; nhãn thật được giữ đúng.
- Mọi cảnh có chuyển động thật, không slideshow, ảnh tĩnh lặp hoặc GIF lặp; hành động khớp VOICE và không dựng chức năng hoặc kết quả không có thật.
- Ngoại lệ riêng của chatbot đã chọn không phá sáu nhóm chung; điểm nào phải sửa câu khóa hoặc hook vì thiếu căn cứ đã được báo rõ cho người dùng.
- Chatbot 16 Shipper Đâm Tường Giao Hàng: chướng ngại và phương tiện đổi theo bối cảnh, hài phi lý, không ai bị thương, không khuyến khích phá hoại hoặc hành vi nguy hiểm thật.
- Chatbot 17 Xe Đẩy Bán Dạo Loa Kéo: cấm bảng giá, biển đồng giá, số tiền và mã QR thanh toán trong khung hình; xe dừng hẳn khi khách bu quanh.
