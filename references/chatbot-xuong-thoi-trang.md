# Chatbot 12 Xưởng Thời Trang

Khi tạo trọn bộ, xuất trước một khung Prompt sheet sản phẩm nhiều góc 16:9 theo mục 2.1 của SKILL.md, rồi ảnh Mai và ba video. Sheet là khung bổ sung riêng, không đổi số Box 1–4 của ảnh Mai và video. Khi chỉ yêu cầu sheet hoặc một số cảnh, chỉ xuất phần được yêu cầu.

Áp dụng sau khi người dùng chọn mẫu này. Dùng các quy tắc chung trong SKILL.md: chế độ gắn ảnh tại mục 1.3, prompt độc lập tại mục 1.4, đối chiếu sản phẩm tại mục 3.1, chống chữ tại mục 3.4, mô tả giọng tại mục 3.5, luật size tại mục 3.7 và định dạng tại mục 6. Từng prompt phải viết đủ nhân vật, trang phục, bối cảnh, sản phẩm và vai trò các ảnh đính kèm trực tiếp; VOICE ở cuối khung video. Không chèn ảnh tĩnh, đóng băng hay slideshow.

**Kiểm duyệt hai lớp:** Sản phẩm phải qua kiểm duyệt đầu vào tại mục 0.1 của `SKILL.md` trước khi dùng chatbot này. Sau khi chọn chatbot, đọc và áp dụng [Kiểm duyệt chính sách TikTok](kiem-duyet-chinh-sach-tiktok.md) cùng tài liệu này; ngoại lệ riêng của chatbot không được phá sáu nhóm chung, câu khóa hoặc hook chứa khẳng định chưa có căn cứ phải sửa hoặc bỏ phần khẳng định đó và báo rõ cho người dùng.

## Chọn biến thể bắt buộc

Chatbot 12 có bốn option ngang cấp. Khi người dùng chọn Chatbot 12 mà chưa nói rõ option, hỏi đúng một câu rồi chờ trả lời, chưa xuất prompt:

> Chatbot 12 anh chọn option **Xưởng Cắt Nhanh – Dùng Thử Thật**, **Xưởng Một Shot – Cầm Sản Phẩm**, **Xưởng Ma Nơ Canh – Cận Chi Tiết** hay **Xưởng Đầu Ma Nơ Canh – Cận Chi Tiết**?

Nhận gọi tắt và không dấu: **cắt nhanh**, **dùng thử thật** là biến thể Xưởng Cắt Nhanh – Dùng Thử Thật; **một shot**, **cầm sản phẩm**, **xưởng một shot cầm sản phẩm** là biến thể Xưởng Một Shot – Cầm Sản Phẩm; **ma nơ canh**, **xưởng ma nơ canh** là option Xưởng Ma Nơ Canh – Cận Chi Tiết; **đầu ma nơ canh**, **xưởng đầu ma nơ canh**, **option đầu** là option Xưởng Đầu Ma Nơ Canh – Cận Chi Tiết. Người dùng đã gọi rõ option ngay khi chọn thì áp dụng trực tiếp, không hỏi lại.

- **Xưởng Cắt Nhanh – Dùng Thử Thật:** cơ chế hiện tại. Ba cảnh 10 giây nhịp nhanh, Cảnh 2 chỉ cận cảnh chất liệu, chi tiết và form dáng, Cảnh 3 người dùng thử thật trong đời sống rồi quay lại xưởng chốt.
- **Xưởng Một Shot – Cầm Sản Phẩm:** Mai mặc đồng phục công nhân đứng giữa lối xưởng sản xuất đúng mặt hàng, cầm sản phẩm trước ngực suốt video trong một góc quay cố định, demo tại chỗ như kéo khóa, mở ngăn, đội thử, đeo thử, mặc thử tại xưởng hoặc cầm vật so kích thước. Không cắt cận riêng, không chuyển sang cảnh dùng thử ngoài đời, không bàn trưng bày.
- **Xưởng Ma Nơ Canh – Cận Chi Tiết (Dao chốt 15/12/2026, xây từ hai video mẫu xưởng may áo bomber và bộ bảo hộ lao động):** Mai đứng cạnh ma nơ canh mặc sản phẩm ngay trong xưởng, trang phục của Mai theo option con ở dưới sản xuất đúng mặt hàng, giới thiệu form dáng trên ma nơ canh ở khung toàn cảnh, HARD CUT cận chi tiết tay chạm chất liệu và thao tác chi tiết cài ngay trên ma nơ canh, rồi HARD CUT quay lại đúng khung toàn cảnh ban đầu để chốt. Nhịp chậm ba khối, không cắt nhanh 2–3 giây, không cầm sản phẩm trước ngực, không cảnh dùng thử ngoài đời. Chỉ dùng cho sản phẩm mặc, đội hoặc đeo lên ma nơ canh được như áo, quần, váy, bộ đồ, mũ, kính và túi đeo vai; sản phẩm không đưa lên ma nơ canh được như giày dép hoặc túi cầm tay thì chuyển sang một trong các option còn lại.
- **Xưởng Đầu Ma Nơ Canh – Cận Chi Tiết (Dao thêm 15/12/2026 từ video mẫu mũ da lót lông, option ngang cấp với Xưởng Ma Nơ Canh – Cận Chi Tiết):** đầu ma nơ canh có cổ đội, đeo hoặc quàng sản phẩm đặt trên bàn hoặc giá trưng bày thấp trong xưởng đúng mặt hàng, Mai đứng cạnh giới thiệu form đội, đeo, quàng ở khung toàn cảnh, HARD CUT cận chi tiết đầu ma nơ canh và sản phẩm với tay Mai chạm chất liệu và thao tác chi tiết cài thật, rồi HARD CUT quay lại đúng khung toàn cảnh ban đầu để chốt. Nhịp chậm ba khối như Xưởng Ma Nơ Canh – Cận Chi Tiết, không cắt nhanh 2–3 giây, không cầm sản phẩm trước ngực, không cảnh dùng thử ngoài đời. **Góc máy mặc định của option Xưởng Đầu Ma Nơ Canh – Cận Chi Tiết (Dao khóa 15/12/2026 theo video mẫu mũ da lót lông):** Cảnh 1 và Cảnh 3 Mai đứng ở nửa phải khung hình nhìn thẳng camera, đầu ma nơ canh có cổ đặt trên bàn gỗ ở góc dưới trái tiền cảnh, mặt đầu ma nơ canh nghiêng hẳn sang trái thấy rõ mặt nghiêng trái, mặt trước sản phẩm hướng sang trái, camera ngang tầm ngực; Cảnh 2 cận đầu ma nơ canh ở nửa dưới trái khung hình, mặt vẫn nghiêng hẳn sang trái, tay Mai vuốt hoặc chạm chi tiết từ phía phải. Không để đầu ma nơ canh chính diện, không góc chéo ba phần tư, không đổi Mai sang nửa trái và đầu ma nơ canh sang nửa phải, trừ khi người dùng yêu cầu góc khác rõ ràng.

**Cổng kiểm tra sản phẩm cho option Xưởng Đầu Ma Nơ Canh – Cận Chi Tiết, bắt buộc chạy ngay khi người dùng chọn option này, trước khi xuất bất kỳ prompt nào:** chỉ đạt khi sản phẩm đội, đeo hoặc quàng ở đầu, mặt hoặc cổ và đầu ma nơ canh cho thấy đúng form dùng thật, gồm mũ các loại (mũ lưỡi trai, mũ len, mũ bucket, mũ rộng vành, mũ bịt tai, mũ bảo hộ, mũ chống nắng), kính (kính mát, kính chống ánh sáng xanh, kính bảo hộ, kính bơi), khăn trùm đầu, khăn quàng cổ, băng đô, bờm tóc, kẹp tóc lớn, khẩu trang vải, mặt nạ chống nắng, khăn che mặt, tai nghe chụp tai, bịt tai chống ồn, bịt tai giữ ấm; vòng cổ, dây chuyền, khăn lụa quàng cổ, khuyên tai lớn và khuyên kẹp tai chỉ đạt khi đầu ma nơ canh có cổ và tai rõ. Không đạt với áo, quần, váy, bộ đồ, giày dép, tất vớ, găng tay, túi xách, túi cầm tay, túi đeo vai, thắt lưng và mọi sản phẩm cần thân, tay, chân hoặc vai để thấy form dùng thật; sản phẩm em bé chuyển Chatbot 13 dùng búp bê full toàn thân. Không đạt thì dừng, báo rõ sản phẩm không phù hợp option Xưởng Đầu Ma Nơ Canh – Cận Chi Tiết và lý do, đề xuất Xưởng Ma Nơ Canh – Cận Chi Tiết nếu sản phẩm đưa lên ma nơ canh full toàn thân được hoặc một trong hai option còn lại, chờ người dùng chọn lại, không tự xuất prompt đầu ma nơ canh và không tự đổi option khi chưa được chọn lại.

Cả bốn option giữ nguyên phạm vi chỉ hàng thời trang, xưởng sản xuất đúng mặt hàng mỗi sản phẩm một xưởng khác nhau, đồng phục công nhân và luật size chung tại mục 3.7 của SKILL.md.

## Dấu nhận diện và sản phẩm phù hợp

**Chỉ dùng cho hàng thời trang:** quần áo nam, nữ, trẻ em; đồ trẻ em; giày dép; mũ và đồ đội, quàng, đeo; túi và phụ kiện thời trang. **Tất cả sản phẩm khác ngoài các loại trên đều không tạo được bằng Chatbot 12.** Gửi sản phẩm ngoài thời trang vào thì từ chối dùng mẫu này và chuyển sang chatbot khác, không cố ép vào xưởng thời trang.

Model Mai mặc đồng phục công nhân, đứng trong xưởng hoặc nhà máy sản xuất đúng mặt hàng được upload, cầm sản phẩm trước ngực giới thiệu trực tiếp với camera; riêng biến thể Xưởng Ma Nơ Canh – Cận Chi Tiết Mai đứng cạnh ma nơ canh mặc sản phẩm để giới thiệu form dáng. Background thay đổi theo từng sản phẩm, không cố định một background duy nhất: làm áo thì xưởng may áo, làm giày thì xưởng giày, làm túi thì xưởng túi, làm mũ thì xưởng mũ. Hậu cảnh có công nhân đang sản xuất chính mặt hàng đó, máy móc đúng ngành, sản phẩm cùng mẫu đang làm dở và thành phẩm trên bàn hai bên, tổng thể như công ty, xưởng, nhà máy thực thụ tại Việt Nam. Không dùng kho trống dựng sẵn dùng chung cho mọi sản phẩm.

Biến thể **Xưởng Cắt Nhanh – Dùng Thử Thật** đúng **3 cảnh, mỗi cảnh 10 giây, tổng 30 giây**, nhịp nhanh. Không làm 4 cảnh như video mẫu gốc. Loại bỏ đoạn không cần thiết và lặp lại: không lặp khung Mai cầm sản phẩm ở Cảnh 2, không vuốt chất liệu nhiều lần, không vuốt chi tiết chính thành đoạn riêng, không nâng sản phẩm khoe form thành đoạn riêng, không liệt kê tình huống sử dụng chỉ bằng voice mà hình không có, không outro. Mỗi cảnh 3–4 nhịp cắt cứng, mỗi nhịp 2–3 giây, không shot nào giữ quá 3 giây.

Biến thể **Xưởng Một Shot – Cầm Sản Phẩm** gồm ba clip 10 giây cùng một bố cục và góc máy trong xưởng, ghép nối để trông như một shot liên tục tổng 30 giây. Mỗi clip không HARD CUT, không cận cảnh riêng, không đổi địa điểm, không bàn trưng bày. Mai cầm sản phẩm trước ngực từ đầu đến cuối, chỉ thay hành động demo tại chỗ và voice theo từng clip; viết rõ tư thế tay và vị trí sản phẩm ở đầu và cuối mỗi clip để ghép nối hợp lý. Camera đứng yên hoặc push-in, pull-out rất nhẹ, không lia máy, không xoay quanh Mai để giả chuyển cảnh.

Biến thể **Xưởng Ma Nơ Canh – Cận Chi Tiết** đúng **3 cảnh, mỗi cảnh 10 giây, tổng 30 giây**, nhịp chậm ba khối như hai video mẫu đã chuẩn hóa: Cảnh 1 toàn cảnh Mai đứng cạnh ma nơ canh mặc sản phẩm trong xưởng, Cảnh 2 cận chi tiết trên ma nơ canh, Cảnh 3 quay lại đúng bố cục toàn cảnh Cảnh 1 để chốt. Trong từng cảnh camera đứng yên, không cắt nhanh, không lia máy, không zoom giả chuyển cảnh; chuyển khối bằng HARD CUT rõ ràng. Ma nơ canh là trung tâm trưng bày form dáng suốt video, Mai chỉ đứng cạnh giới thiệu, chỉ tay và chạm chi tiết, không cầm sản phẩm trước ngực. Option con trang phục model (Dao chốt 15/12/2026): chọn biến thể này mà chưa nói rõ thì hỏi thêm đúng một câu model mặc đồng phục công nhân hay mặc cùng trang phục sản phẩm như ma nơ canh; chọn đồng phục thì Mai mặc đồng phục công nhân như thường lệ, chọn cùng trang phục thì Mai mặc đúng sản phẩm giống hệt ma nơ canh suốt Cảnh 1 và Cảnh 3, Cảnh 2 cận ma nơ canh với tay Mai trong tay áo sản phẩm, không mặc đồng phục công nhân. Option cùng trang phục chỉ dùng khi sản phẩm hợp với model; đồ nam, đồ ông lão hoặc đồ trẻ em không hợp model thì giữ đồng phục công nhân và báo rõ. Option Xưởng Đầu Ma Nơ Canh – Cận Chi Tiết giữ nguyên nhịp ba khối: Cảnh 1 toàn cảnh Mai đứng cạnh đầu ma nơ canh đội, đeo hoặc quàng sản phẩm trên bàn hoặc giá trưng bày thấp trong xưởng đúng mặt hàng, Cảnh 2 cận đầu ma nơ canh và sản phẩm với tay Mai chạm chất liệu và thao tác chi tiết cài thật, Cảnh 3 quay lại đúng bố cục Cảnh 1 chốt; option cùng trang phục ở dạng đầu nghĩa là Mai đội, đeo hoặc quàng sản phẩm giống hệt trên đầu ma nơ canh khi sản phẩm hợp model, không hợp thì giữ đồng phục công nhân và báo rõ.

## Phân tích sản phẩm và luật size

Phân tích toàn bộ ảnh và mô tả: tên gọi ngắn, loại trang phục, đối tượng dùng, màu sắc, mặt rõ nhất, chất liệu và thành phần có căn cứ, cảm giác trên da, form dáng, chi tiết cài nhìn thấy thật, vấn đề khi sử dụng, hai cách cũ thất bại và tình huống dùng thử thật.

**Luật size chung tại mục 3.7 của SKILL.md thay cho cổng đầy đủ kích thước cũ.** Sản phẩm đã xác nhận có size thì voice chỉ nhắc đúng một lần ở Cảnh 3 hoặc clip 3, ngay trước CTA: “Nhớ kiểm tra bảng size trước khi đặt để chọn đúng size.” Không đọc tên từng size, số đo chi tiết của từng size, khoảng tuổi, chiều cao hoặc cân nặng phù hợp từng size, và không nói “đủ size” trong voice. Thiếu dữ liệu size chi tiết không chặn xuất prompt; không tự bịa size, số đo hoặc bảng size.

Cả bốn option giữ luật size này. Biến thể Xưởng Cắt Nhanh – Dùng Thử Thật chỉ cận bảng size thật ở Cảnh 2 khi có ảnh thật của listing rõ; không có ảnh thật thì cận chi tiết, chất liệu hoặc form dáng khác, không tự vẽ bảng size, thước đo hoặc số đo. Hai option Xưởng Ma Nơ Canh – Cận Chi Tiết và Xưởng Đầu Ma Nơ Canh – Cận Chi Tiết không cận bảng size, Cảnh 2 chỉ cận chất liệu, chi tiết cài và form dáng trên ma nơ canh. Biến thể Xưởng Một Shot – Cầm Sản Phẩm không có hình cận bảng size; được cầm vật thật so kích thước như quả bóng, chai nước hoặc điện thoại khi hợp sản phẩm. Kích thước vật lý chính không phải phân loại size, ví dụ dài, rộng, cao của túi, vẫn được nêu khi đã xác nhận và cần cho ý bán hàng, nhưng không liệt kê theo từng size. Chỉ nêu thông tin có căn cứ. Góc chưa thấy ghi CHƯA THẤY trong phần phân tích gửi người dùng, không ghi lên sheet. Voice gọi đúng tên chi tiết cài nhìn thấy trên sản phẩm thật. Không nói quá như chống nắng tuyệt đối, an toàn cho mọi loại da hoặc giữ ấm mọi thời tiết.

## Ảnh và bố cục

Box 1 dọc 9:16 phong cách iPhone đời thường, ánh sáng trắng nhà xưởng. Mai rõ mặt và thân trên, mặc đồng phục công nhân gọn gàng, tóc buộc gọn, đứng giữa lối đi của xưởng hoặc nhà máy sản xuất đúng mặt hàng được upload tại Việt Nam, tay nữ thon gọn, trắng và đẹp. Biến thể Cắt Nhanh và Một Shot: Mai cầm sản phẩm bằng hai tay trước ngực, sản phẩm nằm trung tâm, chiếm phần lớn nửa dưới khung hình, mặt rõ nhất hướng về camera, đúng tỷ lệ so với mặt và bàn tay. Biến thể Ma Nơ Canh: Mai đứng cạnh ma nơ canh mặc sản phẩm, một tay chỉ vào form dáng trên ma nơ canh. Công nhân hậu cảnh làm việc tự nhiên, không nhìn camera, không che sản phẩm. Biển hiệu và khẩu hiệu chất lượng được phép xuất hiện nếu hợp bối cảnh, không bắt buộc.

Biến thể Xưởng Cắt Nhanh – Dùng Thử Thật: Cảnh 1 ở trong xưởng với khung Mai cầm sản phẩm. Cảnh 2 chỉ cận cảnh chất liệu, chi tiết cài và form dáng, không lặp khung Mai cầm sản phẩm. Cảnh 3 mở bằng người dùng thử thật đúng đối tượng trong đời sống, 3 giây cuối HARD CUT quay lại xưởng đúng bố cục Cảnh 1 để chốt. Biến thể Xưởng Một Shot – Cầm Sản Phẩm: cả ba clip dùng đúng bố cục Box 1, Mai đứng giữa lối xưởng cầm sản phẩm trước ngực, công nhân sản xuất chính mặt hàng đó ở hậu cảnh, sản phẩm cùng mẫu xếp hai bên, không bàn trưng bày tiền cảnh. Biến thể Xưởng Ma Nơ Canh – Cận Chi Tiết: Box 1 là Mai đứng cạnh ma nơ canh mặc sản phẩm trong xưởng, trang phục Mai theo option con đã chọn: đồng phục công nhân hoặc cùng trang phục sản phẩm như ma nơ canh, ma nơ canh chiếm nửa khung còn lại, thấy rõ form dáng sản phẩm từ cổ đến gấu hoặc trọn sản phẩm; Cảnh 1 và Cảnh 3 dùng đúng bố cục Box 1 này, Cảnh 2 cận phần thân ma nơ canh đang mặc sản phẩm với tay Mai chạm chi tiết. Option Xưởng Đầu Ma Nơ Canh – Cận Chi Tiết: Box 1 đúng góc máy mặc định đã khóa, Mai đứng nửa phải khung nhìn thẳng camera, đầu ma nơ canh có cổ đội, đeo hoặc quàng sản phẩm đặt trên bàn gỗ ở góc dưới trái tiền cảnh, mặt nghiêng hẳn sang trái, thấy trọn sản phẩm và form đội, đeo, quàng; Cảnh 1 và Cảnh 3 dùng đúng bố cục này, Cảnh 2 cận đầu ma nơ canh ở nửa dưới trái, mặt nghiêng hẳn sang trái, tay Mai chạm chi tiết từ phía phải. Ma nơ canh trắng FULL TOÀN THÂN đúng dáng đối tượng dùng, có đầu, tay và chân đầy đủ như người thật đứng, cấm tuyệt đối ma nơ canh cọc, ma nơ canh thân cụt, ma nơ canh nửa thân trên đế cọc (Dao chốt 15/12/2026): đồ nam dùng ma nơ canh nam full toàn thân, đồ nữ dùng ma nơ canh nữ full toàn thân, đồ trẻ em dùng búp bê em bé full toàn thân, đồ ông lão hoặc bà lão dùng ma nơ canh tương ứng full toàn thân, mũ và kính đội hoặc đeo trên ma nơ canh full toàn thân đúng đối tượng ở option Xưởng Ma Nơ Canh – Cận Chi Tiết, hoặc trên đầu ma nơ canh có cổ đặt trên bàn hay giá trưng bày thấp ở option Xưởng Đầu Ma Nơ Canh – Cận Chi Tiết khi sản phẩm qua cổng kiểm tra phù hợp, túi đeo vai dùng ma nơ canh full toàn thân đeo vai. Đầu ma nơ canh có cổ của option Xưởng Đầu Ma Nơ Canh – Cận Chi Tiết là ngoại lệ hợp lệ của luật cấm cọc, không tính là ma nơ canh cọc; vẫn cấm thân cụt, nửa thân trên đế cọc và đầu ma nơ canh dùng cho sản phẩm không qua cổng kiểm tra. Không dùng ma nơ canh sai đối tượng, không gắn mặt người thật lên ma nơ canh. Giữ đúng màu sắc, họa tiết, form dáng, tỷ lệ, chi tiết cài và đường may của sản phẩm. Không tả lại sản phẩm trong prompt video, không PRODUCT LOCK. Chữ và số trên sản phẩm đúng tuyệt đối.

Ảnh tham chiếu đính kèm mỗi cảnh: Mai.jpg nguyên file lấy mặt từ ảnh chính góc trái trên, ảnh sản phẩm thật và ảnh Box 1 làm bối cảnh. Cảnh dùng thử của biến thể Xưởng Cắt Nhanh – Dùng Thử Thật dùng thêm ảnh người dùng đúng đối tượng khi cần; biến thể Xưởng Một Shot – Cầm Sản Phẩm và Xưởng Ma Nơ Canh – Cận Chi Tiết không dùng ảnh người dùng thử ngoài đời. Omni 1.1 Flash, 9:16, 720p, 10 giây, x1. Không tạo hoặc sửa ảnh trên Flow. Gửi prompt hình kèm VOICE nguyên văn.

## Voice

- Xưng em. Gọi người xem theo đối tượng dùng: đồ nữ gọi chị em, đồ nam gọi anh em, đồ trẻ em gọi các mẹ, đồ unisex gọi anh chị.
- Giọng nữ miền Bắc nói nhanh, dứt khoát như livestream bán hàng; ghi đầy đủ trong từng prompt trước VOICE, không dẫn “cùng giọng cảnh trước”.
- **48–52 từ mỗi cảnh**, nhịp nhanh, bắt đầu ngay giây 0, mỗi câu gánh một ý, không câu thừa, không lặp ý đã nói ở cảnh trước. Không phụ đề.
- Không đọc giá cụ thể, số tiền, phần trăm giảm hoặc mức trợ giá. Được nói giá hạt dẻ hoặc giá ưu đãi một lần ở cảnh cuối.
- Không nói chính hãng, chuyên phân phối, mở bán TikTok hoặc giá theo tài khoản.

Câu khóa:

- [Tình huống sử dụng] mà [cách cũ thứ nhất] thì [thất bại thứ nhất], [cách cũ thứ hai] thì [thất bại thứ hai].
- [Chị em, anh em hoặc các mẹ] đổi sang [sản phẩm thời trang] này cho [lợi ích cảm giác chính] nhé.
- Chất liệu [chất liệu có căn cứ] [cảm giác trên da], form [form dáng] dùng vào [độ thoải mái khi vận động].
- Nhớ kiểm tra bảng size trước khi đặt để chọn đúng size.
- Giá hạt dẻ, [chị em, anh em hoặc các mẹ] bấm ngay vào giỏ hàng góc trái bên dưới để sắm nhé.

## Timeline biến thể Xưởng Cắt Nhanh – Dùng Thử Thật

### Cảnh 1 — Vấn đề, hai cách cũ thất bại, giải pháp

- 0–3s: Mai mặc đồng phục công nhân đứng trong xưởng sản xuất đúng mặt hàng, cầm sản phẩm trước ngực, nêu vấn đề ngay.
- 3–6s: Mai đưa sản phẩm gần camera hơn, nói hai cách cũ thất bại, công nhân vẫn sản xuất chính mặt hàng đó ở hậu cảnh.
- 6–10s: Mai vuốt nhẹ mặt chính của sản phẩm đúng một lần, giới thiệu sản phẩm giải pháp và lợi ích cảm giác chính.

VOICE 48–52 từ: tình huống sử dụng khó chịu → cách cũ thứ nhất thất bại → cách cũ thứ hai thất bại → sản phẩm giải pháp → lợi ích cảm giác chính.

### Cảnh 2 — Chất liệu, chi tiết, form dáng

Chỉ cận cảnh, không lặp khung Mai cầm sản phẩm:

- 0–3s: cận cảnh tay vuốt và bóp nhẹ chất liệu đúng một lần cho thấy độ mềm và cảm giác trên da.
- 3–6s: cận cảnh chi tiết thiết kế chính, thao tác chi tiết cài đúng như sản phẩm thật và kéo nhẹ cho thấy form dáng.
- 6–10s: cận cảnh form dáng và chi tiết thiết kế còn lại của sản phẩm thật; chỉ cận bảng size thật của listing khi có ảnh thật rõ, số trên bảng size phải đúng tuyệt đối, không để AI tự vẽ bảng size, thước đo hoặc số đo.

VOICE 48–52 từ: chất liệu và cảm giác trên da → chi tiết thiết kế chính → form dáng khi vận động → lợi ích sử dụng cụ thể. Không liệt kê size hoặc số đo từng size ở cảnh này.

### Cảnh 3 — Dùng thử thật và chốt ở xưởng

- 0–4s: người dùng thử thật đúng đối tượng ở tình huống thứ nhất, vận động tự nhiên cho thấy form dáng và độ thoải mái.
- 4–7s: HARD CUT sang tình huống sử dụng thứ hai, vẫn người dùng thử thật, không liệt kê thêm tình huống chỉ bằng voice.
- 7–10s: HARD CUT quay lại xưởng đúng bố cục Cảnh 1, Mai cầm sản phẩm trước ngực, chỉ tay xuống phía dưới khung hình và mỉm cười chốt lời.

VOICE 48–52 từ: hai tình huống sử dụng có hình thật → câu nhắc kiểm tra bảng size theo mục 3.7 khi sản phẩm có size → giá hạt dẻ → bấm giỏ hàng góc trái bên dưới.

## Timeline biến thể Xưởng Một Shot – Cầm Sản Phẩm

Ba clip cùng bố cục Box 1 và một góc máy cố định, ghép như một shot liên tục. Không HARD CUT trong clip, không cận cảnh riêng, không đổi địa điểm, không bàn trưng bày. Mai cầm sản phẩm trước ngực suốt ba clip, công nhân sản xuất chính mặt hàng đó ở hậu cảnh.

### Clip 1 — Vấn đề, hai cách cũ thất bại, giải pháp

- 0–3s: Mai mặc đồng phục công nhân đứng giữa lối xưởng sản xuất đúng mặt hàng, cầm sản phẩm bằng hai tay trước ngực, nêu vấn đề ngay.
- 3–6s: Mai đưa sản phẩm gần camera hơn trong cùng khung, một tay chỉ chi tiết chính, nói hai cách cũ thất bại.
- 6–10s: Mai vuốt nhẹ mặt chính của sản phẩm đúng một lần, giới thiệu sản phẩm giải pháp và lợi ích cảm giác chính, kết clip ở tư thế cầm rõ để nối sang clip 2.

VOICE 48–52 từ: tình huống sử dụng khó chịu → cách cũ thứ nhất thất bại → cách cũ thứ hai thất bại → sản phẩm giải pháp → lợi ích cảm giác chính.

### Clip 2 — Demo tại chỗ, chất liệu, chi tiết, form dáng

- 0–3s: Mai bóp nhẹ hoặc vuốt chất liệu đúng một lần ngay trên sản phẩm đang cầm, cho thấy độ mềm và cảm giác trên da.
- 3–6s: Mai thao tác chi tiết cài thật tại chỗ như kéo khóa, mở ngăn, cài nút, chỉnh quai, kéo dây rút, đúng cấu tạo sản phẩm thật, không tác động vào chỗ chưa thấy rõ trong ảnh thật.
- 6–10s: Mai giữ sản phẩm ổn định trước ngực, một tay chỉ form dáng hoặc cầm vật thật so kích thước khi hợp sản phẩm.

VOICE 48–52 từ: chất liệu và cảm giác trên da → chi tiết thiết kế chính đang demo → form dáng khi vận động → lợi ích sử dụng cụ thể. Không liệt kê size hoặc số đo từng size ở clip này.

### Clip 3 — Dùng thử tại xưởng và chốt cùng khung

- 0–4s: Mai dùng thử sản phẩm ngay tại chỗ trong xưởng đúng cách dùng thật: đeo túi, đội mũ, mặc áo khoác ngoài đồng phục, xỏ giày, đeo kính hoặc bỏ đồ thật vào túi, vận động nhẹ cho thấy form dáng.
- 4–7s: Mai tháo hoặc hạ sản phẩm về trước ngực, demo thêm một thao tác dùng thật khác tại chỗ hoặc cầm vật so sức chứa, không liệt kê tình huống chỉ bằng voice mà hình không có.
- 7–10s: Mai cầm sản phẩm trước ngực đúng bố cục đầu video, chỉ tay xuống phía dưới khung hình và mỉm cười chốt lời, giữ hình đến hết clip.

VOICE 48–52 từ: hai thao tác dùng thật tại xưởng có hình thật → câu nhắc kiểm tra bảng size theo mục 3.7 khi sản phẩm có size → giá hạt dẻ → bấm giỏ hàng góc trái bên dưới.

## Timeline biến thể Xưởng Ma Nơ Canh – Cận Chi Tiết

Ba cảnh nhịp chậm, camera đứng yên trong từng cảnh, chuyển cảnh bằng HARD CUT. Ma nơ canh mặc sản phẩm đứng cạnh Mai trong xưởng sản xuất đúng mặt hàng suốt video, công nhân sản xuất chính mặt hàng đó ở hậu cảnh, sản phẩm cùng mẫu xếp hai bên. Không cắt nhanh, không cầm sản phẩm trước ngực, không dùng thử ngoài đời; option Xưởng Ma Nơ Canh – Cận Chi Tiết không bàn trưng bày, riêng option Xưởng Đầu Ma Nơ Canh – Cận Chi Tiết đầu ma nơ canh đặt trên bàn hoặc giá trưng bày thấp.

### Cảnh 1 — Toàn cảnh xưởng, ma nơ canh mặc sản phẩm, vấn đề và giải pháp

- 0–4s: toàn cảnh Mai mặc đồng phục công nhân đứng cạnh ma nơ canh mặc sản phẩm trong xưởng, chỉ tay giới thiệu sản phẩm trên ma nơ canh, nêu vấn đề ngay.
- 4–7s: Mai chỉ vào form dáng tổng thể trên ma nơ canh, nói hai cách cũ thất bại, công nhân vẫn sản xuất chính mặt hàng đó ở hậu cảnh.
- 7–10s: Mai vuốt nhẹ vai hoặc mặt chính của sản phẩm trên ma nơ canh đúng một lần, giới thiệu sản phẩm giải pháp và lợi ích cảm giác chính.

VOICE 48–52 từ: tình huống sử dụng khó chịu → cách cũ thứ nhất thất bại → cách cũ thứ hai thất bại → sản phẩm giải pháp thấy rõ form trên ma nơ canh → lợi ích cảm giác chính. Không mở đầu bằng hook xả hàng, giá chạm đáy, giá sập sàn, tổng kho hoặc không qua trung gian như video mẫu, trừ khi có căn cứ xác nhận và qua kiểm duyệt chính sách.

### Cảnh 2 — Cận chi tiết trên ma nơ canh

Chỉ cận phần thân ma nơ canh đang mặc sản phẩm, không thấy mặt Mai, chỉ thấy tay nữ thon gọn, trắng và đẹp của Mai chạm chi tiết; option Xưởng Đầu Ma Nơ Canh – Cận Chi Tiết cận đầu ma nơ canh và sản phẩm, tay Mai vuốt chất liệu đúng một lần và thao tác chi tiết cài thật như gập phần bịt tai, chỉnh quai, mở khóa hoặc chỉnh gọng kính đúng cấu tạo sản phẩm thật:

- 0–3s: cận cảnh tay vuốt và bóp nhẹ chất liệu trên ma nơ canh đúng một lần cho thấy độ mềm và cảm giác trên da.
- 3–7s: cận cảnh tay thao tác chi tiết cài thật ngay trên ma nơ canh như kéo khóa, cài nút, mở túi, chỉnh cổ hoặc bo tay, đúng cấu tạo sản phẩm thật, không tác động vào chỗ chưa thấy rõ trong ảnh thật.
- 7–10s: cận cảnh form dáng và đường may còn lại trên ma nơ canh, tay kéo nhẹ gấu hoặc eo cho thấy độ co giãn và form khi vận động. Không cận bảng size, không tự vẽ thước đo hoặc số đo.

VOICE 48–52 từ: chất liệu và cảm giác trên da → chi tiết thiết kế chính đang thao tác trên ma nơ canh → form dáng khi vận động → lợi ích sử dụng cụ thể. Không liệt kê size, khoảng cân nặng hoặc số đo từng size như video mẫu.

### Cảnh 3 — Quay lại toàn cảnh chốt

- 0–4s: HARD CUT quay lại đúng bố cục toàn cảnh Cảnh 1, Mai đứng cạnh ma nơ canh mặc sản phẩm, chỉ tay giới thiệu tình huống phối hoặc sử dụng có căn cứ.
- 4–7s: Mai chỉ vào form dáng trên ma nơ canh lần cuối, nói lợi ích chốt chưa nói ở Cảnh 1 và 2, không lặp lại đặc điểm đã nói.
- 7–10s: Mai chỉ tay xuống phía dưới khung hình và mỉm cười chốt lời, giữ nguyên bố cục Mai cạnh ma nơ canh đến hết cảnh.

VOICE 48–52 từ: tình huống phối hoặc sử dụng → lợi ích chốt → câu nhắc kiểm tra bảng size theo mục 3.7 khi sản phẩm có size → giá hạt dẻ → bấm giỏ hàng góc trái bên dưới. Không nói chọn size chốt đơn thay CTA bấm giỏ hàng, không lặp hook giá xả hàng hoặc chạm đáy như video mẫu.

## Đồng nhất và xoay vòng

Giữ gương mặt Mai, đồng phục công nhân, sản phẩm và bố cục Cảnh 1 nhất quán trong cùng một video. Xoay vòng mặt hàng thời trang, đối tượng dùng, vấn đề mở đầu, hai cách cũ thất bại, chi tiết cận cảnh, bối cảnh dùng thử thật và tình huống sử dụng. Mỗi sản phẩm dựng một xưởng hoặc nhà máy sản xuất riêng đúng mặt hàng đó, không dùng lại background của sản phẩm trước.

Không xoay vòng bằng cách bỏ xưởng sản xuất, bỏ đồng phục công nhân, đổi sang kho hàng đóng gói, quầy chợ, siêu thị hoặc cửa hàng chuyên ngành. Biến thể Xưởng Cắt Nhanh – Dùng Thử Thật không bỏ cảnh dùng thử thật ngoài đời; biến thể Xưởng Một Shot – Cầm Sản Phẩm không có cảnh dùng thử ngoài đời theo đúng biến thể, nhưng không bỏ demo và dùng thử tại chỗ trong xưởng; biến thể Xưởng Ma Nơ Canh – Cận Chi Tiết không bỏ ma nơ canh mặc sản phẩm, không đổi sang cầm sản phẩm trước ngực; model mặc cùng trang phục sản phẩm như ma nơ canh chỉ theo option con đã chọn, không thay thế ma nơ canh. Xoay vòng loại ma nơ canh đúng đối tượng, chi tiết cận cảnh và tình huống phối đồ giữa các video. Không áp dụng cho sản phẩm ngoài thời trang.

## Ví dụ mẫu: áo choàng ếch cho bé

VOICE Cảnh 1, 48 từ: “Đèo con đi dưới trời nắng chang chang mà trùm khăn thì tuột lên tuột xuống. Mặc áo khoác dày cộm thì con ngứa ngáy khóc suốt cả đường. Các mẹ đổi sang ngay chiếc áo choàng ếch xanh này cho bé vừa mát vừa thích thú nhé.”

VOICE Cảnh 2, 52 từ: “Chất vải cotton mềm mịn mát tay thoáng khí an toàn cho làn da non nớt nhạy cảm của bé. Mũ ếch che trọn đầu và gáy, nút cài cổ tiện lợi, form cánh dơi rộng rãi, bé cử động thoải mái, mẹ mặc vào cởi ra cũng nhanh gọn lắm nhé.”

VOICE Cảnh 3, 51 từ: “Bé mặc vào chạy nhảy thoải mái, mẹ dùng che nắng đi xe máy hay giữ ấm phòng máy lạnh đều tiện. Nhớ kiểm tra bảng size trước khi đặt để chọn đúng size. Giá hạt dẻ, các mẹ bấm ngay giỏ hàng góc trái bên dưới sắm cho bé nhé.”

## Checklist riêng

1. Sản phẩm thuộc hàng thời trang. Ngoài thời trang là sai chatbot, chuyển sang chatbot khác.
2. Đúng sheet, Box 1 và ba cảnh hoặc ba clip theo biến thể đã chọn, VOICE cuối khung video.
3. Box 1 có Mai mặc đồng phục công nhân trong xưởng hoặc nhà máy sản xuất đúng mặt hàng được upload, background dựng riêng cho sản phẩm này; biến thể Cắt Nhanh và Một Shot Mai cầm sản phẩm, biến thể Ma Nơ Canh Mai đứng cạnh ma nơ canh mặc sản phẩm đúng đối tượng.
4. Hậu cảnh có công nhân đang sản xuất chính mặt hàng đó, máy móc đúng ngành và sản phẩm cùng mẫu, như công ty, xưởng, nhà máy thực thụ tại Việt Nam.
5. Cảnh 1 hoặc clip 1 mở bằng vấn đề và hai cách cũ thất bại, rồi đưa sản phẩm giải pháp.
6. Biến thể Xưởng Cắt Nhanh – Dùng Thử Thật: Cảnh 2 chỉ cận cảnh chất liệu một lần, chi tiết cài và form dáng, không lặp khung Mai cầm sản phẩm của Cảnh 1. Biến thể Xưởng Một Shot – Cầm Sản Phẩm: clip 2 demo chất liệu và chi tiết cài tại chỗ trong cùng khung cầm sản phẩm, không cận cảnh riêng. Biến thể Xưởng Ma Nơ Canh – Cận Chi Tiết: Cảnh 2 chỉ cận chi tiết trên ma nơ canh, tay Mai chạm chất liệu một lần và thao tác chi tiết cài thật, không thấy mặt Mai, không cận bảng size.
7. Luật size chung tại mục 3.7 ở cả bốn option: sản phẩm có size thì Cảnh 3 hoặc clip 3 có đúng một lần “Nhớ kiểm tra bảng size trước khi đặt để chọn đúng size.” ngay trước CTA; không liệt kê tên size, số đo từng size, khoảng tuổi, chiều cao hoặc cân nặng từng size, không nói “đủ size”. Hình cận bảng size thật chỉ khi có ảnh thật và chỉ ở biến thể Xưởng Cắt Nhanh – Dùng Thử Thật; hai option Ma Nơ Canh và Đầu Ma Nơ Canh không cận bảng size và không đọc khoảng cân nặng theo size như video mẫu. Thiếu dữ liệu size chi tiết không chặn xuất prompt, không bịa số đo.
8. Voice gọi đúng tên chi tiết cài nhìn thấy trên sản phẩm thật.
9. Biến thể Xưởng Cắt Nhanh – Dùng Thử Thật: Cảnh 3 có người dùng thử thật đúng đối tượng ở hai tình huống có hình thật, không liệt kê tình huống chỉ bằng voice. Biến thể Xưởng Một Shot – Cầm Sản Phẩm: clip 3 có hai thao tác dùng thử tại chỗ trong xưởng có hình thật. Biến thể Xưởng Ma Nơ Canh – Cận Chi Tiết: Cảnh 3 quay lại toàn cảnh Mai cạnh ma nơ canh, tình huống phối hoặc sử dụng chỉ nói khi có căn cứ, không bịa cảnh dùng thử ngoài đời.
10. Biến thể Xưởng Cắt Nhanh – Dùng Thử Thật: Cảnh 3 quay lại xưởng đúng bố cục Cảnh 1 trong 3 giây cuối, chỉ tay xuống giỏ hàng. Biến thể Xưởng Một Shot – Cầm Sản Phẩm: chốt ở cùng khung cầm sản phẩm, chỉ tay xuống giỏ hàng. Biến thể Xưởng Ma Nơ Canh – Cận Chi Tiết: Cảnh 3 đúng bố cục toàn cảnh Cảnh 1, Mai cạnh ma nơ canh chỉ tay xuống giỏ hàng ở 3 giây cuối.
11. Biến thể Xưởng Cắt Nhanh – Dùng Thử Thật: đúng 3 cảnh, mỗi cảnh 3–4 nhịp cắt cứng 2–3 giây, không shot nào giữ quá 3 giây. Biến thể Xưởng Một Shot – Cầm Sản Phẩm: đúng ba clip cùng bố cục và góc máy, không HARD CUT trong clip, không cận cảnh riêng, không đổi địa điểm, không bàn trưng bày. Biến thể Xưởng Ma Nơ Canh – Cận Chi Tiết: đúng 3 cảnh nhịp chậm toàn cảnh → cận chi tiết → toàn cảnh, camera đứng yên trong từng cảnh, HARD CUT giữa các cảnh, không cắt nhanh. Cả bốn option không đoạn lặp và không outro.
12. Voice 48–52 từ mỗi cảnh, xưng em, gọi đúng đối tượng dùng.
13. Không giá cụ thể, số tiền, phần trăm giảm hoặc mức trợ giá. Giá hạt dẻ chỉ nói một lần ở cảnh cuối.
14. Chất liệu và công dụng có căn cứ, không bịa thành phần hoặc công dụng.
15. Không chính hãng, chuyên phân phối, mở bán TikTok hoặc giá theo tài khoản.
16. Không kho hàng đóng gói, quầy chợ, siêu thị, cửa hàng chuyên ngành hoặc outro TikTok.
17. Không phụ đề, không watermark ngoài logo hậu kỳ.
18. Prompt video không tả lại sản phẩm, không PRODUCT LOCK.
19. Đã hỏi chọn option Xưởng Cắt Nhanh – Dùng Thử Thật, Xưởng Một Shot – Cầm Sản Phẩm, Xưởng Ma Nơ Canh – Cận Chi Tiết hay Xưởng Đầu Ma Nơ Canh – Cận Chi Tiết khi người dùng chọn Chatbot 12 mà chưa nói rõ option, và áp dụng đúng option đã chọn.
20. Biến thể Xưởng Một Shot – Cầm Sản Phẩm giữ Mai cầm sản phẩm trước ngực suốt ba clip, demo tại chỗ trong xưởng, không bàn trưng bày, không cảnh dùng thử ngoài đời.
21. Biến thể Xưởng Ma Nơ Canh – Cận Chi Tiết giữ ma nơ canh mặc sản phẩm đúng đối tượng suốt ba cảnh, Mai đứng cạnh giới thiệu và chạm chi tiết, không cầm sản phẩm trước ngực, trang phục model đúng option con đã chọn, không hook xả hàng hoặc giá chạm đáy chưa có căn cứ.
22. Option Xưởng Đầu Ma Nơ Canh – Cận Chi Tiết đúng góc máy mặc định đã khóa: Mai nửa phải nhìn thẳng camera, đầu ma nơ canh góc dưới trái mặt nghiêng hẳn sang trái ở Cảnh 1 và 3, cận nửa dưới trái mặt nghiêng trái ở Cảnh 2, không chính diện, không góc chéo ba phần tư. Option này chỉ chạy khi sản phẩm đã qua cổng kiểm tra phù hợp đầu, mặt hoặc cổ; sản phẩm không đạt đã dừng, báo rõ và chờ chọn lại Xưởng Ma Nơ Canh – Cận Chi Tiết hoặc option khác, không xuất prompt đầu ma nơ canh cho sản phẩm không phù hợp.

Thiếu xưởng sản xuất đúng mặt hàng, dùng background cố định chung cho mọi sản phẩm, thiếu hook vấn đề hai cách cũ thất bại, liệt kê size trong voice thay vì nhắc kiểm tra bảng size theo mục 3.7, hoặc sản phẩm không phải hàng thời trang thì không gọi là Chatbot 12 Xưởng Thời Trang. Biến thể Xưởng Cắt Nhanh – Dùng Thử Thật thiếu dùng thử thật ngoài đời, biến thể Xưởng Một Shot – Cầm Sản Phẩm có cắt cận riêng, đổi địa điểm, bàn trưng bày hay cảnh dùng thử ngoài đời, hoặc biến thể Xưởng Ma Nơ Canh – Cận Chi Tiết thiếu ma nơ canh mặc sản phẩm, cắt nhanh, cầm sản phẩm trước ngực hay trang phục model sai option con đã chọn, đều là sai biến thể.
