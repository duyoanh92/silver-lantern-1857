# Chatbot 15 Review Trải Nghiệm Sản Phẩm

> Tên do Dao đặt ngày 14/12/2026, xây từ video mẫu kính không độ chống ánh sáng xanh: model cầm kính cận camera giới thiệu, cắt sang nơi dùng đeo kính dùng thật với laptop và điện thoại, cận cảnh gọng kính, rồi quay lại khung cầm kính chốt. Tên nhấn vào cách review trải nghiệm, không khóa background, không khóa nhân vật, không khóa ngách sản phẩm.

Khi tạo trọn bộ, xuất trước một khung Prompt sheet sản phẩm nhiều góc 16:9 theo mục 2.1 của SKILL.md, rồi ảnh Mai và ba video. Sheet là khung bổ sung riêng, không đổi số Box 1–4 của ảnh Mai và video. Khi chỉ yêu cầu sheet hoặc một số cảnh, chỉ xuất phần được yêu cầu.

Áp dụng sau khi người dùng chọn 15. Dùng quy tắc ảnh nhận diện Mai, cách gọi nhân vật, đối chiếu sản phẩm, luật size tại mục 3.7 và định dạng ở SKILL.md. Chế độ gắn ảnh theo mục 1.3 của SKILL.md, người dùng chọn từng lần chạy; chỉ dùng Start Frame khi người dùng yêu cầu ảnh riêng từng cảnh, theo mục 1.3 và 5 của SKILL.md. Các mốc dưới đây mô tả cảnh video chuyển động, không phải chèn ảnh tĩnh.

**Kiểm duyệt hai lớp:** Sản phẩm phải qua kiểm duyệt đầu vào tại mục 0.1 của `SKILL.md` trước khi dùng chatbot này. Sau khi chọn chatbot, đọc và áp dụng [Kiểm duyệt chính sách TikTok](kiem-duyet-chinh-sach-tiktok.md) cùng tài liệu này; ngoại lệ riêng của chatbot không được phá sáu nhóm chung, câu khóa hoặc hook chứa khẳng định chưa có căn cứ phải sửa hoặc bỏ phần khẳng định đó và báo rõ cho người dùng.

Mỗi prompt xuất ra phải độc lập theo mục 1.4 của SKILL.md: viết đủ người, trang phục, bối cảnh, sản phẩm, giọng nói và chỉ viện dẫn ảnh đính kèm trong chính lần tạo. Các nhãn Box/Cảnh và dẫn mục dưới đây chỉ hướng dẫn trợ lý soạn nội dung; không chép chúng thành tham chiếu chéo trong prompt.

Chuẩn hóa mặc định luôn 30 giây, 3 cảnh × 10 giây. Đây là thích ứng từ video gốc dài 20,9 giây gồm 11 shot luân phiên bối cảnh giới thiệu và nơi dùng, không phải bản y nguyên video gốc: nhịp luân phiên nhiều lần của video gốc được gom thành ba khối rõ ràng giới thiệu, trải nghiệm dùng thật, quay lại khung giới thiệu chốt.

## 1. Cơ chế bán hàng cốt lõi

Cơ chế của mẫu này là review trải nghiệm: model tự cầm sản phẩm cận camera giới thiệu, tự dùng thật tại nơi dùng với hai tình huống, cận chi tiết xen kẽ trong lúc kể cảm nhận, rồi quay lại khung cầm sản phẩm chốt.

Người xem tin vì sản phẩm được dùng thật trong đúng hoàn cảnh của họ, không chỉ được cầm khoe tại chỗ bán. Đây là điểm khác các mẫu chỉ đứng một chỗ cầm sản phẩm nói với camera và khác mẫu đi qua nhiều nơi dùng khác nhau.

## 2. Phạm vi sản phẩm

Chatbot 15 làm sản phẩm demo và trải nghiệm thật được tại một nơi dùng rõ ràng, có hai tình huống dùng thật quay được.

Nhóm sản phẩm phù hợp gồm đồ văn phòng và thiết bị cá nhân dùng tại bàn làm việc, đồ gia dụng dùng trong nhà, phụ kiện xe dùng trên xe, đồ tập luyện dùng tại phòng tập hoặc sân tập, đồ chăm sóc cá nhân dùng tại phòng tắm, dụng cụ bếp dùng trong bếp và các sản phẩm tương tự có nơi dùng cố định.

Sản phẩm không có nơi dùng rõ ràng, không dùng thử thật được, hoặc chỉ khoe tính năng trên giấy thì không dùng Chatbot 15; báo người dùng chọn chatbot khác.

## 3. Nhân vật

- Một model duy nhất tự giới thiệu sản phẩm ở Cảnh 1 và Cảnh 3, đồng thời là người dùng thật ở Cảnh 2. Không nhân vật thứ hai có thoại; người khác chỉ làm hậu cảnh mờ nếu có.
- Trang phục gọn gàng hợp bối cảnh giới thiệu và nơi dùng, giữ nguyên trang phục khi chuyển sang nơi dùng thật để khán giả nhận ra cùng một người vừa giới thiệu vừa dùng thử. Chỉ thêm phụ kiện bảo hộ hoặc đồ dùng kèm khi nơi dùng bắt buộc.
- Ở bối cảnh giới thiệu model đứng chính diện nhìn thẳng camera, cầm sản phẩm cận camera và chỉ tay vào chi tiết. Ở nơi dùng thật model dùng sản phẩm đúng thao tác thật, góc máy nghiêng ba phần tư, không nhìn camera nói chuyện trong lúc đang dùng.
- Gương mặt model lấy đúng từ ảnh chính góc trái trên của character sheet nhân vật, dùng nguyên file, không crop chân dung riêng. Tay là tay nữ thon gọn, trắng và đẹp theo luật chung của skill.

## 4. Bối cảnh linh hoạt theo sản phẩm

Background KHÔNG cố định cửa hàng. Bối cảnh mở đầu và kết thúc đổi theo từng sản phẩm: cửa hàng chuyên ngành, quầy bán hàng, kho, shop hoặc nơi bán nào hợp ngành hàng đó. Nơi dùng ở cảnh giữa đổi theo sản phẩm: văn phòng, gian bếp, khoang xe, phòng tắm, phòng tập, sân nhà.

Mỗi sản phẩm chọn một bối cảnh giới thiệu hợp ngành hàng và một nơi dùng hợp sản phẩm, không lặp nguyên một background cho mọi sản phẩm: kính thì cửa hàng kính mắt và văn phòng, đồ bếp thì quầy gia dụng và gian bếp, phụ kiện xe thì shop phụ kiện ô tô và khoang xe. Nơi dùng phải đọc được ngay là nơi sản phẩm được dùng, có đủ đạo cụ của hai tình huống dùng thật.

## 5. Cấu trúc ba cảnh

Mỗi video gồm ba cảnh, mỗi cảnh mười giây, tổng ba mươi giây. Mỗi cảnh dựng cắt cảnh cứng nhiều nhịp 2–3 giây một shot, không phải một shot cố định.

### Box 2 · Cảnh 1 — Giới thiệu cận camera, hook và cận chi tiết một, 0 đến 10 giây

- 0–3 giây: Model đứng ở bối cảnh giới thiệu cầm sản phẩm đưa cận camera, tay còn lại chỉ vào sản phẩm, nhìn thẳng camera. Voice mở hook vấn đề hoặc công dụng chính của sản phẩm.
- 3–7 giây: HARD CUT sang trung cảnh model cầm sản phẩm ngang ngực giới thiệu, hậu cảnh hợp ngành hàng. Voice nêu đặc điểm chính nhìn thấy được của sản phẩm.
- 7–10 giây: HARD CUT cận chi tiết một của sản phẩm cầm sát camera, tay chỉ đúng chi tiết đang nói. Voice nêu chi tiết hoặc chất liệu có căn cứ.

### Box 3 · Cảnh 2 — Trải nghiệm dùng thật, hai tình huống và cận chi tiết hai, 10 đến 20 giây

- 0–4 giây: HARD CUT sang nơi dùng thật, model dùng sản phẩm trong tình huống thứ nhất, thao tác thật rõ ràng, góc máy nghiêng ba phần tư. Voice nói trải nghiệm dùng thật ở tình huống một.
- 4–7 giây: HARD CUT tình huống dùng thật thứ hai tại cùng nơi dùng, đổi đạo cụ hoặc thao tác. Voice nói lợi ích ở tình huống hai, không lặp nguyên văn câu tình huống một.
- 7–10 giây: HARD CUT cận chi tiết hai, tay thao tác hoặc chỉ vào bộ phận quyết định của sản phẩm ngay tại nơi dùng. Voice nêu chi tiết cấu tạo hoặc cảm giác dùng có căn cứ.

### Box 4 · Cảnh 3 — Quay lại khung giới thiệu, cận chi tiết còn lại và chốt, 20 đến 30 giây

- 0–4 giây: HARD CUT quay lại bối cảnh giới thiệu, model cầm sản phẩm hai tay trước ngực. Voice nêu đối tượng phù hợp hoặc lợi ích tổng kết bằng câu mới.
- 4–7 giây: HARD CUT cận chi tiết còn lại của sản phẩm hoặc cận model cầm sản phẩm chỉ tay vào điểm quyết định. Voice bổ sung thông tin chưa nói ở hai cảnh trước.
- 7–10 giây: Model nhìn thẳng camera mỉm cười, cầm sản phẩm trước ngực, chỉ tay xuống dưới khung hình chốt. Voice nói giá ưu đãi một lần kèm CTA bấm giỏ hàng.

## 6. Voice

Voice một vai người tự trải nghiệm rồi kể lại, xưng em, gọi anh chị. Voice mỗi cảnh từ 48 đến 52 từ, suy từ tốc độ voice video gốc khoảng 5,38 từ mỗi giây, tổng ba cảnh từ 144 đến 156 từ.

Cấu trúc voice bắt buộc:

- Cảnh 1: hook vấn đề hoặc công dụng chính, đặc điểm chính nhìn thấy được, chi tiết hoặc chất liệu có căn cứ. Không đọc giá ở Cảnh 1.
- Cảnh 2: trải nghiệm dùng thật tình huống một, lợi ích tình huống hai bằng câu mới, chi tiết cấu tạo hoặc cảm giác dùng. Không kể lại hook Cảnh 1.
- Cảnh 3: đối tượng phù hợp hoặc lợi ích tổng kết, thông tin chưa nói, chốt giá ưu đãi một lần kèm CTA bấm giỏ hàng.

Quy tắc giá áp dụng như skill: không nói giá cụ thể, số tiền, phần trăm giảm, mức trợ giá theo số, giá gốc, phủ nhận mức giá hoặc giá theo tài khoản trong VOICE, caption hay chữ trên hình. Chỉ nói giá ưu đãi một lần ở Cảnh 3 kèm CTA. Video gốc mở đầu bằng giá mấy chục ngàn và nói TikTok trợ giá, bản chuẩn hóa bỏ cả hai theo luật giá của skill.

Không nhắc số lượt review, đánh giá, điểm sao, số đã bán, số còn lại, tồn kho hay doanh số. Khẳng định công dụng chỉ dùng điều có căn cứ từ listing hoặc thông tin sản phẩm được cung cấp; khẳng định kiểu bảo vệ thị lực trong video mẫu là khẳng định của video gốc, khi chạy thật cần căn cứ listing mới được nói.

## 7. Ảnh tham chiếu

Ảnh tham chiếu chính là model ở bối cảnh giới thiệu hợp ngành hàng, cầm sản phẩm cận camera một tay, tay còn lại chỉ vào sản phẩm, hậu cảnh hợp ngành hàng, dọc 9:16.

Ảnh tham chiếu phụ nếu người dùng yêu cầu ảnh riêng từng cảnh: Cảnh 2 là model đang dùng sản phẩm thật tại nơi dùng trong tình huống thứ nhất; Cảnh 3 là model cầm sản phẩm hai tay trước ngực ở bối cảnh giới thiệu, chuẩn bị chỉ tay xuống chốt.

Khi tạo ảnh phải hỏi người dùng tạo bằng Muse hay ChatGPT nếu chưa chỉ định. Cấm tạo hoặc sửa ảnh trên Flow, cấm sửa ảnh, tạo lại luôn là tạo mới hoàn toàn.

## 8. Prompt video

Không mặc định công cụ hay chế độ gắn ảnh cho cả ba cảnh. Chỉ dùng ảnh mở đầu riêng khi người dùng yêu cầu tạo ảnh riêng từng cảnh.

Mỗi prompt độc lập, không tham chiếu chéo Box hoặc cảnh trước, chỉ viện dẫn ảnh đính kèm trực tiếp trong chính lần tạo hiện tại, gọi ảnh bằng đặc điểm nhìn thấy. Prompt không tả lại sản phẩm chi tiết và không PRODUCT LOCK, để mô hình giữ sản phẩm từ ảnh thành phần.

Mỗi prompt gồm đoạn setup bối cảnh, nhân vật, sản phẩm, rồi các mốc thời gian HARD CUT theo cấu trúc ba cảnh ở mục 5, kèm VOICE nguyên văn của cảnh đó. Không phụ đề, không caption, không chữ giá, không nhãn thông số, không logo mới, không watermark, không biểu tượng giỏ hàng do mô hình tạo. Giữ logo và nhãn thật trên sản phẩm; chữ in thật trên sản phẩm phải giữ đúng, không để mô hình vẽ chữ méo hoặc ngược như lỗi càng kính trong video gốc.

Chuyển cảnh bằng HARD CUT giữa các shot, không ép xoay sản phẩm, không zoom vào sản phẩm ở cảnh cuối. Cảnh 2 phải là dùng thật đúng thao tác, không cầm sản phẩm khoe trước camera thay cho dùng thật.

## 9. Ví dụ hoàn chỉnh: kính không độ chống ánh sáng xanh

Sản phẩm ví dụ là kính không độ chống ánh sáng xanh gọng nửa viền đen, bản lề chắc chắn, đệm mũi silicone, hợp cả nam và nữ, theo đúng điều video gốc nói và hình ảnh cho thấy. Bối cảnh giới thiệu là cửa hàng kính mắt, nơi dùng thật là văn phòng với laptop và điện thoại.

Voice Cảnh 1, 50 từ: “Anh chị hay ngồi máy tính điện thoại cả ngày mà mắt mỏi chói thì xem chiếc kính không độ chống ánh sáng xanh này nhé luôn anh chị mình. Gọng nửa viền đen thời trang, cầm nhẹ tay, đeo lên nhìn sang mà không bị nặng mặt đâu ạ.”

Voice Cảnh 2, 48 từ: “Em đeo thử làm việc với laptop rồi chuyển sang xem điện thoại, mắt dễ chịu hơn hẳn khi đọc chữ lâu. Bản lề chắc chắn, đệm mũi silicone êm ái, đeo cả buổi không đau sống mũi, không tuột xuống khi cúi đầu đâu anh chị ạ.”

Voice Cảnh 3, 48 từ: “Kính hợp cho cả nam và nữ, vừa bảo vệ đôi mắt khi dùng thiết bị điện tử vừa làm món đồ thời trang hằng ngày. Hôm nay giá ưu đãi rất tốt, anh chị bấm ngay vào giỏ hàng bên dưới để xem và chốt đơn nhé.”

Hình ảnh Cảnh 1: model trong cửa hàng kính mắt cầm gọng kính đưa cận camera chỉ tay vào kính, cắt trung cảnh cầm kính ngang ngực giữa tủ trưng bày, cận gọng nửa viền và càng kính. Cảnh 2: văn phòng, model đeo kính gõ laptop, cắt sang đeo kính xem điện thoại hai tay, cận tay chỉnh đệm mũi và bản lề. Cảnh 3: quay lại cửa hàng kính mắt, model cầm kính hai tay trước ngực, cận tròng kính phản chiếu ánh sáng, nhìn camera chỉ tay xuống chốt.

Lưu ý căn cứ: cụm bảo vệ đôi mắt trong voice mẫu lấy từ khẳng định của video gốc. Khi chạy sản phẩm thật, chỉ giữ khẳng định này khi listing có căn cứ, không có căn cứ thì thay bằng lợi ích cảm nhận dùng thật đã xác nhận.

## 10. Ba ví dụ voice sản phẩm khác

Ba ví dụ dưới đây chỉ minh họa cơ chế đổi ngành hàng, bối cảnh giới thiệu và nơi dùng, số từ mỗi cảnh vẫn giữ 48 đến 52 từ khi viết prompt thật.

### Ví dụ 1: Đệm lưng ghế văn phòng, quầy nội thất văn phòng, nơi dùng bàn làm việc

Voice Cảnh 1: “Anh chị ngồi làm việc cả ngày mà lưng mỏi, ngồi lâu là ê ẩm thì xem chiếc đệm lưng này nhé. Đệm ôm đúng đường cong thắt lưng, mặt vải thoáng, đặt lên ghế là ngồi khác hẳn luôn anh chị mình ạ.”

Voice Cảnh 2: “Em ngồi thử gõ máy cả buổi sáng rồi ngả lưng họp online buổi chiều, lưng được đỡ đều không bị võng xuống. Dây đai cố định chắc sau ghế, đệm không xô lệch khi em đứng lên ngồi xuống nhiều lần đâu ạ.”

Voice Cảnh 3: “Đệm hợp cho ghế văn phòng, ghế học và cả ghế lái xe đường dài nữa anh chị nhé. Hôm nay giá ưu đãi rất tốt, anh chị bấm ngay vào giỏ hàng bên dưới để xem màu và chốt đơn nhé.”

### Ví dụ 2: Máy xay cầm tay, quầy gia dụng, nơi dùng gian bếp

Voice Cảnh 1: “Anh chị hay xay sinh tố, xay cháo cho bé mà ngại máy to cồng kềnh thì xem chiếc máy xay cầm tay này nhé. Thân máy gọn nhẹ, lưỡi xay sắc, cầm một tay thao tác rất tiện luôn anh chị mình ạ.”

Voice Cảnh 2: “Em xay thử ly sinh tố xoài rồi chuyển sang xay cháo thịt cho bé, máy chạy êm, xay nhuyễn nhanh mà không bắn tung tóe. Đầu xay tháo rời rửa dưới vòi nước một lúc là sạch, cất gọn trong ngăn tủ bếp luôn ạ.”

Voice Cảnh 3: “Máy hợp cho nhà có bé nhỏ, người ăn kiêng và anh chị hay nấu ăn hằng ngày nữa nhé. Hôm nay giá ưu đãi rất tốt, anh chị bấm ngay vào giỏ hàng bên dưới để xem và chốt đơn nhé.”

### Ví dụ 3: Giá đỡ điện thoại ô tô, shop phụ kiện ô tô, nơi dùng khoang xe

Voice Cảnh 1: “Anh chị lái xe hay để điện thoại lung tung, xem bản đồ phải cúi xuống nhìn rất nguy hiểm thì xem chiếc giá đỡ này nhé. Kẹp chắc, xoay được nhiều góc, gắn lên taplo gọn gàng luôn anh chị mình ạ.”

Voice Cảnh 2: “Em gắn thử xem bản đồ chạy phố rồi chuyển sang nghe gọi rảnh tay trên đường dài, điện thoại đứng yên không rung lắc. Kẹp mở một tay lấy máy xuống nhẹ nhàng, mặt đệm silicone không làm xước viền điện thoại đâu ạ.”

Voice Cảnh 3: “Giá đỡ hợp hầu hết điện thoại và nhiều dòng xe, lái xe một mình cũng tiện và an toàn hơn hẳn nhé. Hôm nay giá ưu đãi rất tốt, anh chị bấm ngay vào giỏ hàng bên dưới để xem và chốt đơn nhé.”

## 11. Ranh giới với các chatbot hiện tại

- Chatbot 9 Cửa Hàng → 4 Nơi Dùng – Hook Dẫn Chuyện Cận Cảnh: cửa hàng rồi đi qua bốn nơi dùng khác nhau kèm bảng thông số ở cảnh cuối. Chatbot 15 chỉ một nơi dùng duy nhất với hai tình huống dùng thật, không bảng thông số, background giới thiệu linh hoạt theo sản phẩm.
- Chatbot 6 Cửa Hàng Chuyên Ngành, Bàn Thành Phần – Hook Giá Cao Mua Thử: ở cửa hàng chuyên ngành suốt video, bàn thành phần và bảng Trước Sau, hook giá cao mua thử. Chatbot 15 rời bối cảnh giới thiệu sang nơi dùng thật ở cảnh giữa, không bàn thành phần.
- Chatbot 3 option Demo Trước – Kết Quả Sau: ở nơi dùng suốt video, cầm sản phẩm ngay khung đầu, demo và khoe kết quả tại chỗ, không có khung giới thiệu riêng. Chatbot 15 mở đầu và kết thúc ở khung giới thiệu cận camera, trải nghiệm dùng thật là cảnh giữa.
- Chatbot 10 Lối Đi Siêu Thị – Hook Model Chia Sẻ: một shot cầm sản phẩm trong lối đi siêu thị. Chatbot 15 cắt cảnh nhiều nhịp, hai bối cảnh giới thiệu và nơi dùng thật.
- Chatbot 11 Kho – Demo – Chốt Giá Hôm Nay: khung kho, demo, quay lại kho. Chatbot 15 khung giới thiệu linh hoạt, dùng thật tại nơi dùng, quay lại khung giới thiệu, bằng chứng là trải nghiệm thật chứ không phải kho đầy hàng.

## 12. Checklist trước khi giao prompt

Kiểm tra sản phẩm có một nơi dùng chính rõ ràng và hai tình huống dùng thật quay được, ngoài phạm vi thì dừng và báo không tạo được bằng Chatbot 15. Kiểm tra bối cảnh giới thiệu hợp ngành hàng, nơi dùng hợp sản phẩm, background không lặp nguyên một bối cảnh cho mọi sản phẩm và không cố định cửa hàng. Kiểm tra ba cảnh mười giây, mỗi cảnh ba shot cắt cứng, không một shot cố định. Kiểm tra Cảnh 2 là dùng thật đúng thao tác ở cả hai tình huống, không cầm khoe thay dùng thật. Kiểm tra voice mỗi cảnh 48 đến 52 từ, xưng em gọi anh chị, không lặp nguyên văn câu công dụng giữa các cảnh. Kiểm tra không giá cụ thể, không số tiền, không phần trăm giảm, không trợ giá theo số, giá ưu đãi chỉ một lần ở Cảnh 3 kèm CTA. Kiểm tra khẳng định công dụng có căn cứ listing, khẳng định y tế không căn cứ thì bỏ. Kiểm tra không review, không điểm sao, không số đã bán, không tồn kho. Kiểm tra mỗi prompt độc lập, không tham chiếu chéo, không phụ đề, không biểu tượng giỏ hàng vẽ trong hình, chữ in thật trên sản phẩm không méo ngược.

## Hai option trải nghiệm (Dao chốt 14/12/2026)

Chatbot 15 có hai option. Người dùng chọn Chatbot 15 mà chưa nói rõ option thì hỏi đúng một câu: **Review Dùng Thật Sản Phẩm** hay **Review Quảng Cáo Sản Phẩm**. Nhận gọi tắt và không dấu.

- **Review Dùng Thật Sản Phẩm** là cơ chế hiện tại: model cầm sản phẩm cận camera giới thiệu, tự dùng thật tại một nơi dùng hai tình huống cắt nhanh, cận chi tiết xen kẽ, quay lại khung cầm sản phẩm chốt.
- **Review Quảng Cáo Sản Phẩm** xây từ video bàn trà tre mini: model ở tại nơi dùng hợp sản phẩm với tư thế theo sản phẩm, sản phẩm ở vị trí dùng thật của nó, model tự thao tác dùng thật và kể trải nghiệm, cận chi tiết sản phẩm và cảnh nơi dùng xen kẽ, chốt ngay tại nơi dùng. Nhịp chậm shot dài hơn option Review Dùng Thật Sản Phẩm nhưng vẫn chuẩn 30 giây 3 cảnh × 10 giây. Background nơi dùng tạo theo sản phẩm, không khóa trà thất, tư thế ngồi hay bất kỳ background cố định nào. Voice xưng em gọi anh chị, không giá cụ thể, không phủ nhận mức giá, không giá theo tài khoản, không chữ đồ họa thông số trên hình.
