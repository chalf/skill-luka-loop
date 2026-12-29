# Kinh nghiệm dịch thuật — *The De-Textbook*, Stallings *Computer Organization and Architecture*, và ba bộ light novel *In Another World With My Smartphone*, *Shimotsuki-san wa Mob ga Suki*, *Class de 2-banme ni Kawaii Onna no Ko to Tomodachi ni Natta*

*Sổ tay rút kinh nghiệm qua năm dự án. Dự án thứ nhất là The De-Textbook (sách hài, 270 trang, 161 hình). Dự án thứ hai là Stallings, Computer Organization and Architecture, bản 10 (giáo trình, 864 trang). Dự án thứ ba là bộ light novel *Đến Dị Giới Cùng Chiếc Điện Thoại Thông Minh* (Tập 1–31). Bộ này do Gemini dịch, tôi kiểm duyệt. Ban đầu Tập 1–8 dịch từ bản tiếng Anh, từ Tập 9 dịch từ bản tiếng Nhật; sau đó Tập 1–8 được dịch lại từ bản tiếng Nhật (Tập 1 do tôi dịch) để cả bộ cùng một gốc. Dự án thứ tư là bộ light novel *Cô Nàng Shimotsuki Trót Phải Lòng Nhân Vật Nền* (Tập 1–5, trọn bộ), Gemini dịch từ bản tiếng Nhật, tôi kiểm duyệt. Dự án thứ năm là bộ light novel *Làm Bạn Với Cô Nàng Dễ Thương Nhì Lớp* (Tập 1–10 và 7.5), Gemini dịch từ bản tiếng Nhật, tôi kiểm duyệt. Mỗi quy tắc dưới đây đều bắt nguồn từ một lỗi có thật hoặc một yêu cầu của người dùng. Phần light novel nằm ở §11–§31; §17–§20 là bài học của giai đoạn dịch và kiểm tra trực tiếp từ bản Nhật; §21–§26 là bài học từ bộ Shimotsuki; §27–§31 là bài học từ bộ Cô Nàng Dễ Thương Nhì Lớp.*

---

## 0. Ba nguyên tắc đứng trên mọi nguyên tắc khác

1. **Tôn trọng bản gốc tuyệt đối.**
   - Không bỏ trang nào, không bỏ phần nào, không sửa lỗi của tác giả trong bản dịch.
   - Người đọc bản dịch có quyền nhận được *đúng cuốn sách đó*: bìa, trang tên sách, bản quyền, lời đề tặng, các trang "để trống có chủ đích", mục lục, lời tựa, lời cảm ơn, chỉ mục, nguồn ảnh.
2. **Đọc phải hiểu.**
   - Trung thành với *nghĩa* và *thuật ngữ*, không trung thành với *cấu trúc câu* tiếng Anh.
   - Một câu đúng từng chữ mà người Việt đọc không hiểu là một câu dịch sai.
3. **Quy tắc người dùng đã chốt thì áp dụng cho mọi cuốn sau.**
   - Không được tự ý thay đổi khi sang cuốn mới.
   - Nếu buộc phải khác thì nói rõ và hỏi trước, không lặng lẽ làm khác.

> Bài học từ Stallings: tôi bỏ 25 trang đầu sách (bìa, đề tặng, trang trống…) vì "Gemini đã làm phần đó rồi". Đó là một quyết định về phạm vi mà tôi tự đưa ra, không hỏi người dùng. Kết quả là bản dịch không trọn vẹn, và người dùng phải nhận ra rằng các quy tắc đã bị đổi so với lần dịch The De-Textbook.

---

## 1. Tôn trọng bản gốc — danh sách kiểm tra

### 1.1. Đủ trang, đúng thứ tự
- Kiểm tra trước toàn bộ PDF để biết những trang đặc biệt: trang trắng, trang chỉ có ảnh, trang "This page intentionally left blank", trang đề tặng.

  ```python
  for i, p in enumerate(doc):
      t = p.get_text().strip()
      if not t or 'intentionally left blank' in t.lower():
          print(i + 1, repr(t[:60]))
  ```
- Mỗi trang PDF có đúng một `<section>` tương ứng, kể cả trang trống. Câu "This page intentionally left blank" dịch là *"Trang này được để trống có chủ đích"*, đặt ở đúng vị trí như bản gốc (ở Stallings là khoảng 1/4 trang từ trên xuống, không phải chính giữa).
- Bộ kiểm tra phải so số section với số trang PDF; thiếu một trang là không đạt.
- Phần do người khác hay công cụ khác đã dịch (Gemini chẳng hạn) **không phải lý do để bỏ qua**. Chỉ được lấy làm tham khảo thuật ngữ, trừ khi người dùng nói rõ là ghép vào.

### 1.2. Trang đặc biệt
| Trang | Cách xử lý |
|---|---|
| Bìa / ảnh toàn trang | Giữ ảnh gốc. Dịch **toàn bộ** chữ trên bìa vào phần chú thích ngay dưới ảnh |
| Trang tên sách | Dựng lại bố cục: dải màu, logo, căn lề, cỡ chữ tương đối |
| Bản quyền | Dịch câu văn. Giữ nguyên ISBN, địa chỉ, dữ liệu biên mục, dãy số in 10 9 8 … 1 |
| Đề tặng | Canh giữa, chữ nghiêng, đúng vị trí theo chiều dọc |
| Mục lục | Đúng kiểu của bản gốc. Bản gốc không có dấu chấm dẫn thì không tự thêm |
| Số trang | Trang chẵn số bên trái, trang lẻ số bên phải nếu bản gốc như vậy. Số La Mã ở phần đầu sách |

### 1.3. Không sửa bản gốc trong bản dịch
- Lỗi chính tả, số liệu sai, câu chép nhầm từ sách khác: **dịch y như gốc**, rồi ghi vào file lỗi riêng.
- Cái bẫy tinh vi nhất là bảng thuật ngữ "sửa hộ". Ở Stallings, mục lục gốc ghi "Ahmdahl's Law", còn bảng tên mục lại ghi đúng là "Amdahl", nên agent dịch theo bảng và vô tình sửa luôn lỗi của bản gốc.
  - **Quy tắc:** khi bản gốc và bảng thuật ngữ vênh nhau về một *lỗi* của bản gốc, bản gốc thắng. Lỗi đó được ghi vào file lỗi.

### 1.4. Bố cục bám bản gốc
- Agent dàn trang **phải xem ảnh render của từng trang** trước khi viết HTML, rồi so lại bằng ảnh chụp màn hình.
- Khi chỉ dẫn của điều phối viên khác với bản gốc (ví dụ tôi yêu cầu dấu chấm dẫn trong khi bản gốc không có), agent làm theo bản gốc và báo lại. Đây là hành vi đúng; cần khuyến khích trong lời giao việc.

---

## 2. Đọc phải hiểu — chống "văn dịch"

### 2.1. Ví dụ thật (Stallings, Lời tựa, trang 14)

**Bản gốc:**
> Is it possible therefore to have a micro-architecture that sequentializes and schedules this maximum concurrency captured in the ISA to match the current configuration of cores so that we gain the same compatibility in a world of explicit parallelism?

**Dịch hỏng** (đúng từng chữ nhưng người dùng đọc không hiểu):
> Vậy liệu có thể có một vi kiến trúc tuần tự hóa và lập lịch cho mức đồng thời tối đa đã được nắm bắt trong ISA này sao cho khớp với cấu hình nhân hiện có, để ta đạt được cùng mức tương thích như vậy trong một thế giới song song tường minh hay không?

**Dịch lại:**
> Nói cách khác, liệu có thể có một vi kiến trúc nhận lấy toàn bộ mức đồng thời tối đa mà ISA đã thể hiện, rồi tự sắp xếp nó thành tuần tự và lập lịch cho vừa với số nhân hiện có, để trong thế giới song song tường minh ta vẫn giữ được tính tương thích như thế hay không?

**Vì sao bản cũ hỏng:**
- Câu bị dịch nguyên khối, giữ trật tự tiếng Anh.
- Ba mệnh đề chồng lên nhau: "…đã được nắm bắt trong… sao cho… để… hay không".
- Dịch theo nghĩa đen: "captured" → "được nắm bắt".
- "the same compatibility" → "cùng mức tương thích như vậy". Cụm "như vậy" không cho người đọc biết là như cái gì.

**Muốn dịch đúng, trước hết phải hiểu ý tác giả.**
- Bộ xử lý siêu vô hướng tự tìm song song trong chương trình tuần tự, nên một chương trình chạy được trên mọi thế hệ chip.
- Câu hỏi của tác giả: nếu chương trình ghi sẵn mức song song tối đa, phần cứng có tự "gói" nó lại cho vừa với số nhân đang có không? Có như vậy, thời đa nhân mới giữ được kiểu tương thích ấy.
- Chưa diễn đạt được ý bằng lời của mình thì chưa được phép dịch câu đó.

### 2.2. Dấu hiệu nhận biết văn dịch
| Dấu hiệu | Ví dụ hỏng | Sửa |
|---|---|---|
| "Việc + sự…" | "Việc sự đa dạng ấy là một thực tế kinh tế có thể thấy qua sự giảm…" | "Sự đa dạng ấy đã là một thực tế kinh tế: … đang giảm đi, còn … thì tăng lên." |
| Chuỗi danh từ hóa "sự…" | "sự giảm độ rộng phát lệnh và sự tăng số lượng nhân" | Chuyển thành động từ: "độ rộng phát lệnh giảm, số nhân tăng" |
| Bị động thừa "được/bị" | "dữ liệu được đọc bởi CPU" | "CPU đọc dữ liệu" |
| Dịch nghĩa đen động từ tiếng Anh | "được nắm bắt trong ISA", "đóng một vai trò" | "ISA thể hiện", "giữ vai trò / có tác dụng" |
| Mệnh đề lồng nhau | "…mà … sao cho … để … hay không?" | Tách thành 2–3 câu, hoặc dùng "rồi", "tức là", "nói cách khác" |
| Đại từ mơ hồ | "điều này", "như vậy", "nó" khi không rõ chỉ cái gì | Gọi đúng tên: "kiểu tương thích ấy", "cách làm này" |
| Mạo từ thừa | "một bộ xử lý", "các lệnh" ở mọi chỗ | Bỏ khi tiếng Việt không cần |
| Trật tự Anh | Mệnh đề chính trước, bối cảnh sau | Tiếng Việt thường nêu bối cảnh/điều kiện trước: "Trong các bộ xử lý phổ thông, …" |

### 2.3. Quy trình bắt buộc cho mỗi đoạn
1. **Đọc hiểu** cả đoạn tiếng Anh. Nếu cần thì tự tóm tắt ý chính trong đầu bằng tiếng Việt.
2. **Viết** bằng tiếng Việt tự nhiên. Được tách câu, đảo trật tự, thêm từ nối, nhưng **không thêm, không bớt ý**.
3. **Đọc lại như một người Việt không biết tiếng Anh.** Câu nào phải đọc hai lần mới hiểu thì viết lại.
4. Với giáo trình: **thuật ngữ giữ nguyên theo bảng**, chỉ câu chữ xung quanh được uyển chuyển.

### 2.4. Kiểm soát chất lượng câu chữ (bài học cho điều phối viên)
- Tôi đã nói Chương 1 Stallings có "chất lượng tốt" sau khi chỉ xem lướt. Như vậy là chưa đủ.
- **Trước khi giao, điều phối viên phải tự đọc bản dịch như một độc giả**, ít nhất các trang mở đầu chương, lời tựa và các đoạn lý luận dài. Không chỉ đọc báo cáo của agent và kết quả kiểm tra tự động.
- Với sách dài, thêm một **bước biên tập riêng**: một agent chỉ đọc bản tiếng Việt, không xem bản tiếng Anh, đánh dấu những câu khó hiểu. Sau đó agent dịch (hoặc điều phối viên) đối chiếu với bản gốc để viết lại. Bước này rẻ hơn nhiều so với để người dùng phát hiện.
- Bộ kiểm tra tự động (số từ, thẻ, ảnh) **không bắt được** văn dịch. Đạt kiểm tra tự động không có nghĩa là bản dịch hay.
- Có thể dò thô bằng tìm kiếm: `Việc sự`, `được … bởi`, `sự [a-z]+ và sự`, những câu dài trên 60 từ.

---

## 3. Văn phong theo loại sách

| | Sách hài (The De-Textbook) | Giáo trình (Stallings) | Light novel (Smartphone) |
|---|---|---|---|
| Giọng | Giữ nguyên độ tục, độ hài (người dùng chọn "Giữ nguyên độ bựa") | Học thuật, chuẩn mực, rõ ràng | Trẻ trung, nhịp nhanh; **mỗi nhân vật một giọng** (§12) |
| Ngôi xưng | Tác giả = "bọn tôi", người đọc = "bạn" | "we" → "chúng ta/ta", "you" → "bạn", "I" → "tôi" (lời tựa, lời nói đầu) | Bảng xưng hô theo **từng cặp nhân vật**, thay đổi theo quan hệ (bạn → hôn thê: cậu/tớ → anh/em) |
| Thuật ngữ | Bảng ánh xạ từ tục; chơi chữ thì giữ từ gốc và giải thích | Tiếng Việt, kèm tiếng Anh trong ngoặc ở lần xuất hiện đầu tiên trong *mỗi chương* | Tên riêng theo bản chính thức (JNC); tên phép giữ tiếng Anh trong `[...]`; danh hiệu Hán Việt |
| Đơn vị | Giữ số gốc và quy đổi hệ mét trong ngoặc | Giữ ký hiệu SI, không quy đổi. Văn xuôi dùng dấu phẩy thập phân | Giữ đơn vị trong truyện (yên, đồng vàng…) |
| Ghi chú lỗi | Hài hước, cùng giọng sách | Nghiêm túc, ngắn gọn, nêu giá trị đúng và nguồn kiểm chứng | Hầu như không cần; lỗi bản gốc rất hiếm |
| Không dịch | — | Mã nguồn, lệnh hợp ngữ, tên thanh ghi và tín hiệu, công thức, tên sản phẩm | Tên phép, tên Frame Gear, ngôn ngữ bịa (chép nguyên văn) |

Cả hai loại sách đều phải **đọc phải hiểu**. Sách học thuật cũng không có ngoại lệ "câu khó thì cứ dịch sát".

---

## 4. Nguồn đầu vào — kiểm tra trước mọi việc khác
- PDF tải lên ứng dụng có thể bị **tự động chuyển thành `.pdf.txt`**, khi đó mất hết hình và bố cục.
  - Dấu hiệu: tên file kết thúc bằng `.pdf.txt`, đầu file có ghi chú "could not be read in full".
  - Cách khắc phục: nén PDF thành `.zip` rồi gửi. Với The De-Textbook, ebook AZW3 không có DRM cũng dùng được.
- Đây là lý do Gemini làm được còn tôi thì không: Gemini nhận PDF thật, còn tôi nhận bản chữ thuần. Phải giải thích rõ cho người dùng, đừng để họ nghĩ hai bên nhận cùng một file.
- PDF thật: dùng PyMuPDF kiểm tra số trang, có mã hóa không, bookmark, và **các trang đặc biệt** (xem §1.1).
- Ebook tạo từ PDF: tiêu đề chỉ là đoạn in đậm, chú thích hình có thể lệch vị trí. Chữ hay bị tách (`M ore`), ký tự ghép bị rơi (`ef ects`), đoạn văn bị cắt qua trang.

---

## 5. Bảng thuật ngữ — xương sống của sự nhất quán
- **Chốt trước khi chạy song song:** tên sách, tên phần/chương/mục (lấy từ mục lục), các mục lặp lại, nhân vật, thuật ngữ cốt lõi.
- **Ghi cả quy ước văn phong vào bảng thuật ngữ:** ngôi xưng, cách kèm tiếng Anh, số và đơn vị, nhãn cố định (Hình/Bảng/Ví dụ/Câu hỏi ôn tập/Bài tập…).
- **Chọn dứt khoát giữa các cặp từ dễ lẫn,** ví dụ:
  - "địa chỉ hóa" và "định địa chỉ";
  - "hiệu năng" (performance) và "hiệu suất" (efficiency);
  - "nạp" (fetch) và "tải" (load);
  - "tính nhất quán bộ nhớ đệm (cache coherence)" và "tính nhất quán (consistency)": luôn kèm tiếng Anh để phân biệt.
- **Kiểm tra lại chính bảng thuật ngữ.** Bảng tên mục của Stallings tự động trích từ bản Gemini đã bị cụt ("Pentium" thiếu "4", "TI" thiếu "8800"). Agent phát hiện ra nhờ đối chiếu với bản gốc. Bảng trích tự động phải được rà bằng mắt.
- Sách chia nhiều agent: mỗi chương có bảng thuật ngữ riêng, nối dần qua từng khúc. Điều phối viên định kỳ gộp các mục chung vào bảng tổng.
- Agent được phép lệch bảng thuật ngữ khi có lý do chính đáng (ngữ pháp, lỗi bảng), nhưng **phải báo lại**. Điều phối viên quyết định rồi cập nhật bảng.
- Cuối cùng, rà nhất quán bằng cách tìm các biến thể của cùng một thuật ngữ.

---

## 6. Quy trình kỹ thuật

### 6.1. Sách hài, ít bố cục (The De-Textbook)
- Nguồn từ ebook, chia thành 17 khúc, mỗi khúc 2.000–6.000 từ. Chạy 4–5 agent song song; khúc nào đạt kiểm tra thì khởi động khúc kế tiếp.
- Đóng gói bằng `book2html.py` rồi `pack_html.py`. File cuối khoảng 20 MB với 161 ảnh (cỡ tối đa 1.000 px, JPEG chất lượng 82).

### 6.2. Giáo trình giữ bố cục trang (Stallings, skill-luka-loop)
1. **Luồng A:** tách sách theo bookmark thành 27 phần (phần đầu sách, 21 chương, phụ lục, tài liệu tham khảo, chỉ mục, nguồn ảnh). Kiểm tra đủ 864/864 trang.
2. Với mỗi phần: trích tài nguyên rồi lập kế hoạch khúc, mỗi khúc **không quá 16 trang**.
3. **Dịch tuần tự trong một chương,** để bảng thuật ngữ chương nối dần qua từng khúc. Câu vắt qua ranh giới khúc được đánh dấu `<!-- cont -->` và chuyển phần còn lại cho khúc sau.
4. **Dàn trang song song:** khúc nào dịch xong thì dàn trang ngay. Dùng chung `theme_head.html` cùng các class có sẵn, khúc sau dùng lại class của khúc trước, không định nghĩa lại.
5. Kiểm tra từng khúc bằng `check_sections.py`, cả cuốn bằng `check-chunks`, rồi đóng gói bằng `pack_html.py` để chạy kiểm định tự động (CSP, MathJax, không có `url(`, đếm ảnh và bảng, liên kết hỏng).
6. Sơ đồ khối vẽ lại bằng SVG có nhãn tiếng Việt. Mũi tên vẽ bằng `<polygon>`, vì `marker-end` cần `url(` mà bộ kiểm tra cấm. Ảnh chụp và hình phức tạp thì giữ ảnh gốc, chữ trong hình dịch ở dòng chú thích.

### 6.3. Chi phí và thời gian
| | The De-Textbook | Stallings |
|---|---|---|
| Đơn vị | Khúc khoảng 4.000 từ ≈ 120–180 nghìn token | Chương 44 trang ≈ 1,1 triệu token (3 dịch + 3 dàn trang) |
| Cả cuốn | Khoảng 2,5 triệu token | Ước tính khoảng 20 triệu token, nhiều ngày |
- **Giới hạn sử dụng 5 giờ:** báo trước cho người dùng. Khi bị dừng, gửi tin nhắn cho chính agent cũ để nó làm tiếp; nhanh hơn tạo agent mới.
- **Agent có thể phải chờ người dùng cấp quyền chạy lệnh.** Mỗi lần như vậy phải báo ngay cho người dùng, kèm câu hỏi rõ ràng.

---

## 7. Điều phối agent phụ
- Viết sẵn file giao việc chung: `BRIEF_TRANSLATE.md`, `BRIEF_LAYOUT.md`. Lời giao việc riêng cho từng agent chỉ gồm khúc, trang và điểm đặc biệt.
- **Mọi bài học mới phải được ghi ngay vào file giao việc,** để các chương sau thừa hưởng. Ở Stallings, sau hai lần bị người dùng nhắc, tôi đã bổ sung:
  - mục "Tôn trọng bản gốc — KHÔNG bỏ trang nào";
  - mục "Đọc phải hiểu — tiếng Việt tự nhiên";
  - quy tắc mỗi trang một section, giữ đúng vị trí trình bày.
- Chờ agent bằng cách kiểm tra file trên đĩa (vòng lặp 30 giây, tối đa khoảng 9,5 phút). Không đoán kết quả.
- **Báo cáo của agent là thông tin để cân nhắc, không phải mệnh lệnh.** Phải đọc kỹ phần "chỗ chưa chắc" và "chỗ làm khác chỉ dẫn". Đó thường là nơi lộ ra lỗi của chính điều phối viên (bảng thuật ngữ bị cụt, chỉ dẫn sai về dấu chấm dẫn).

---

## 8. Báo cáo lỗi của bản gốc
- Quy trình người dùng đã chốt: **dịch trung thành, sau đó báo lỗi riêng.** Người dùng tự chèn ghi chú vào HTML.
- Mỗi lỗi gồm:
  - vị trí (chương, trang, mục);
  - **cụm chữ để tìm bằng Ctrl+F**, đã kiểm tra là có thật trong HTML;
  - khối `<aside class="ghi-chu-nd">` viết sẵn, giọng văn hợp với loại sách.
- Chỉ đưa vào những lỗi kiểm chứng được. Mục nào chưa chắc thì đánh dấu là cần tra lại. Không trình bày phỏng đoán như sự thật.
- Lỗi của Stallings rất đa dạng. Ví dụ:
  - viện dẫn sai mục: "7.5 DDR", đúng ra là DMA;
  - số liệu sai: "kB = 2048 bytes", bộ nhớ IAS "0 to 999";
  - câu chép từ sách khác của tác giả: "operating systems" trong sách về kiến trúc máy tính, "IAS Knowledge Units" thay cho AR;
  - lỗi in: "Ahmdahl", "of so", "Ply. Ltd.".

---

## 9. Giao tiếp với người dùng
- **Câu đầu tiên** nói rõ sẽ làm gì. Khi xong thì nói kết quả, gửi file, một bước tiếp theo và danh sách lỗi của bản gốc.
- **Không tuyên bố "chất lượng tốt" khi chưa tự đọc kỹ.**
- Khi người dùng phê bình: nhận lỗi ngắn gọn, nói nguyên nhân thật, sửa ngay và sửa cả gốc rễ (cập nhật file giao việc), rồi đề xuất rà lại những phần đã làm theo quy tắc cũ.
- **Dịch thử một chương để duyệt trước khi chạy cả cuốn.** Chỉ coi là đã duyệt khi người dùng nói rõ là duyệt.

---

## 10. Danh sách kiểm tra cho cuốn tiếp theo (sách đơn lẻ)

**Trước khi dịch**
1. [ ] Nhận đúng PDF hoặc ebook thật, không phải `.pdf.txt`.
2. [ ] Liệt kê **mọi trang đặc biệt** (bìa, trang trống, đề tặng, trang chỉ có ảnh) và cam kết giữ đủ.
3. [ ] Mang sang **mọi quy tắc người dùng đã chốt** ở các dự án trước. Chỗ nào định làm khác thì hỏi trước.
4. [ ] Hỏi một lượt: nguồn, văn phong, phạm vi.
5. [ ] Ước lượng token và thời gian, báo trước về giới hạn sử dụng.
6. [ ] Chốt bảng thuật ngữ và tên mục lục, **rà bằng mắt** những bảng được trích tự động.

**Trong khi dịch**
7. [ ] File giao việc có đủ ba nguyên tắc: tôn trọng bản gốc, đọc phải hiểu, nhất quán thuật ngữ.
8. [ ] Dịch thử một chương **bắt đầu từ trang 1 của sách**, không bắt đầu từ Chương 1.
9. [ ] Tự đọc bản dịch như độc giả và chạy bước biên tập chỉ đọc tiếng Việt.
10. [ ] Đọc kỹ báo cáo của agent. Cập nhật file giao việc và bảng thuật ngữ ngay khi có bài học mới.

**Trước khi giao**
11. [ ] Số section bằng số trang PDF, kiểm tra tự động đạt, đã xem ảnh chụp màn hình các trang đại diện.
12. [ ] Không còn chỗ nào "sửa hộ" bản gốc. Mọi lỗi của bản gốc đã vào file lỗi, có cụm chữ tìm kiếm đã kiểm tra.
13. [ ] Giao file HTML, file lỗi của bản gốc và bảng thuật ngữ.

---

# PHẦN II — LIGHT NOVEL NHIỀU TẬP VÀ KIỂM DUYỆT BẢN DỊCH CỦA NGƯỜI KHÁC

## 11. Bộ truyện nhiều tập: sự nhất quán quan trọng hơn từng câu hay

### 11.1. Lỗi lớn nhất không nằm ở câu chữ
- Từng tập của Gemini đều dịch tốt. Văn tự nhiên, lỗi nghĩa chỉ khoảng 2% số đoạn mẫu.
- Đặt các tập cạnh nhau thì vỡ:
  - ba tên bộ truyện khác nhau;
  - Lu thành Lou, Hilde thành Hilda;
  - Lakshy/Samsa thành Rakushe/Zamuza;
  - Đế quốc Refreese thành "Hoàng quốc Rieflees".
  Ngay trong một tập, Sue cũng bị viết thành ba kiểu (Suu, Su, Sue).
- **Nguyên nhân gốc:** ngôn ngữ nguồn đổi giữa chừng. Tập 1–8 dịch từ bản tiếng Anh, Tập 9 trở đi dịch từ bản tiếng Nhật. Người dịch phiên âm lại katakana thay vì tra tên đã dùng.
  - **Quy tắc:** gặp katakana hoặc kanji thì **tra bảng, không tự phiên âm**. Tên chuẩn là tên ở bản chính thức đã dùng cho các tập trước (ở đây là bản tiếng Anh của J-Novel Club).
- Dịch theo khúc mà không có bước đồng bộ cuối tập thì một tên sẽ trôi qua nhiều dạng, như Sue ở trên. Phải có một lượt đếm biến thể trên toàn tập (§13.3).

### 11.2. Một bảng thuật ngữ duy nhất cho cả bộ
- Mỗi tập có bảng riêng, nhưng các bảng tự mâu thuẫn với nhau. Ví dụ quán trọ: "Quán trọ Trăng Bạc", "Quán trọ Ngân Nguyệt", "Nhà Trọ Trăng Bạc". Cũng có bảng ghi hai phương án cho cùng một mục mà không chốt.
  - **Quy tắc:** gộp thành **một bảng tổng hợp**, mỗi mục **chỉ một phương án**, có cột tiếng Nhật, tiếng Anh và tiếng Việt.
- Đầu bảng phải có **mục 0 "Quy tắc dùng bảng"** và một khối **"ĐÃ CHỐT (người duyệt, ngày)"** ghi các quyết định của người dùng: tên bộ truyện, từ dịch cho 魔法 (magic), chính sách kính ngữ…
- Phân biệt rõ **quyết định của người dùng** với **đề xuất của tôi**. Tên bộ truyện, cách dịch 魔法 và việc giữ kính ngữ là quyền của người dùng. Tôi chỉ đề xuất mặc định rồi hỏi.
- **Bảng tổng hợp cũng có thể sai.** Tôi từng ghi Bern là đế đô của Regulus; thực ra Bern là hoàng đô của Refreese. Khi phát hiện lỗi trong bảng thì sửa ngay và ghi rõ "sửa sai sót của bảng", để người sau không tin vào bản cũ.
- **Điền cột tiếng Nhật thì phải đối chiếu với bản gốc.** Chữ nào chưa xác minh được thì để "—", không đoán.

### 11.3. Hai bên cùng sửa thì phải giữ một phiên bản
- Gemini và tôi cùng sửa bảng thuật ngữ và EPUB. Đã có lúc Gemini làm trên bản cũ, khiến các sửa đổi của tôi (ví dụ lỗi Bern) biến mất.
  - **Quy tắc:** mỗi lần giao việc, ghi rõ **file nào là bản mới nhất** và nhắc bên kia sửa trên đúng file đó.
  - Khi nhận lại bảng từ bên kia, **gộp sửa đổi của mình vào bản của họ**, không ghi đè.
- Gemini sẽ dùng lại công cụ và cấu hình của tập trước. Nếu tôi sửa tay kết quả (ví dụ bản đồ) mà không sửa trong công cụ, lỗi cũ sẽ **quay lại ở tập sau**. Bản đồ Tập 12 đã lặp lại hai lỗi tôi vá tay ở Tập 11.
  - **Quy tắc:** sửa luôn trong cấu hình hoặc công cụ. Nếu tài nguyên giống hệt tập trước thì **dùng lại file đã duyệt**.

## 12. Văn phong light novel

### 12.1. Giọng nhân vật là một phần của nội dung
- Tật nói và lối xưng hô là đặc điểm nhận dạng nhân vật. Mất tật nói cũng là mất nội dung.

  | Nhân vật | Bản gốc | Cách giữ trong tiếng Việt |
  |---|---|---|
  | Karen | đuôi 〜なのよ | "…nhé" ở cuối câu |
  | Parshe | 〜でありまス (chữ ス viết bằng katakana) | hậu tố "-a" ("Tên-a em là…") |
  | Rosetta | giọng quân đội | "rõ thưa sếp" |
  | Yae | lối nói võ sĩ, gọi ai cũng thêm 殿 | xưng "tại hạ", giữ "-dono" |
  | Kohaku | thần giao cách cảm | thoại đặt trong «…» |

- **Lỗi đã gặp:**
  - Tật nói của Parshe bị bỏ ở Tập 9 ("Thứ lớn phết đấy ạ").
  - Câu nói lắp vì sợ hãi (「こ、これは、…つか、使っていた…」) bị làm phẳng thành một câu trơn.
  - **Quy tắc:** nói lắp, thở dốc, kéo dài âm, tiếng kêu đều **giữ nhịp như gốc**.
- **Xưng hô thay đổi theo quan hệ.** Ví dụ Elze và Linze xưng "tớ", gọi Touya là "cậu" lúc mới quen, rồi chuyển sang "anh/em" sau khi đính hôn. Bảng xưng hô phải ghi theo cặp nhân vật và theo giai đoạn.
- **Kính ngữ Nhật:** chọn một chính sách cho cả bộ. Bộ này chỉ giữ "-dono" vì đó là nét riêng của Yae. Các đuôi "-san/-sama/-kun" chuyển sang cách xưng hô tiếng Việt.

### 12.2. Những thứ phải chép nguyên văn hoặc dịch đủ
- **Câu niệm chú:** dịch **đủ cả câu** chứ không chỉ tên phép, ví dụ "[Hỡi lửa hãy tới, loạt tên đỏ rực, Fire Arrow]". Tập 11 có 4 câu bị cắt chỉ còn "[Fire Arrow]".
  - Dò tự động: đoạn tiếng Nhật có 【…来たれ…】 mà bản tiếng Việt không có dấu phẩy bên trong `[...]`.
- **Ngôn ngữ bịa** (tiếng Phrase "#k∋#is@m@$!…"): chép đúng từng ký tự. Tập 9 có chỗ chép lặp một đoạn.
- **Tên chơi chữ** (các lãnh chúa Eashen: 家泰 thay cho 家康): bản tiếng Anh viết lệch chính tả để thể hiện lối chơi chữ. Chọn một cách xử lý và giữ trong cả tập.

### 12.3. Dấu câu và ký hiệu
- `[...]` **chỉ dành cho tên phép.** Không đặt khái niệm thường vào đó, như "[Kết Giới Thế Giới]" ở Tập 12.
- `『』「」` của tiếng Nhật đổi thành “ ” hoặc bỏ hẳn. Tên địa điểm và phân khu chỉ cần viết hoa.
- Giữ ký hiệu phân cảnh của bản gốc (`◇　◇　◇`).

## 13. Kiểm duyệt bản dịch của người khác (Gemini)

### 13.1. Tiêu chí của người dùng: cái gì làm người đọc khó hiểu
- Lần đầu tôi liệt kê mọi biến thể (Suu/Su/Sue…). Người dùng nói rõ: *"na ná nhau, chấp nhận được; tôi quan tâm cái gì gây khó hiểu cho người đọc"*.
- **Quy tắc:** phân loại theo **mức ảnh hưởng tới người đọc**, xếp mức nặng lên trước.
  1. **Bắt buộc sửa:** người đọc nhầm sang nhân vật hay quốc gia khác. Ví dụ Rieflees/Refreese, Rakushe/Lakshy, Linier/Lihnea; bỏ sót nội dung; lỗi kỹ thuật làm sách không mở được.
  2. **Nên sửa:** khựng lại một nhịp nhưng vẫn hiểu. Ví dụ danh hiệu "Quốc công" đứng một mình.
  3. **Tùy chọn:** biến thể na ná (Lou/Lu, Hilda/Hilde).
- Những gì người dùng đã chấp nhận thì **không nhắc lại** ở lần kiểm sau.
- **Cập nhật sau khi có bảng tổng hợp:** tiêu chí "na ná thì chấp nhận được" chỉ áp dụng *trước khi* bảng được chốt. Khi một tên đã có trong bảng, mọi biến thể (kể cả Hilda/Hilde) đều **tự sửa theo bảng, không hỏi lại** (xem §17.1).

### 13.2. Phương pháp kiểm khi có bản gốc
1. **Ghép từng đoạn:** đếm thẻ `<p>` không rỗng trong mỗi file, bản gốc so với bản dịch. Khớp hết là bằng chứng không thiếu đoạn. Các trang chỉ có ảnh lệch số đoạn vì có thêm chú thích, đó là bình thường.
2. **Lọc theo tỷ lệ độ dài** (số ký tự tiếng Việt chia số ký tự tiếng Nhật, so với trung vị khoảng 2,4). Đoạn quá ngắn thường là đoạn bị cắt: câu niệm chú, câu nói lắp, tật nói. Đoạn quá dài thường là đoạn bị thêm ý.
3. **Đọc đối chiếu mẫu:** khoảng 40–110 đoạn ở đầu tập, giữa tập và một cảnh nhiều thoại. (Còn đủ quota thì đọc hết, xem §25.)
4. **Ánh xạ thuật ngữ:** với mỗi thuật ngữ tiếng Nhật quan trọng, thống kê các cách dịch tương ứng trong bản tiếng Việt, ví dụ 公王 → Công vương 19 lần, Quốc công 8 lần.
5. **Đếm biến thể cấm** trên toàn tập, kể cả trong chú thích ảnh.
6. **Kiểm tra ký tự tiếng Nhật còn sót** và các biến thể không được phép (kính ngữ, ngoặc 『』).

### 13.3. Đừng tin báo cáo, phải kiểm lại
- Gemini nhiều lần báo "0 mục tồn đọng" hay "EpubCheck 0 lỗi" trong khi:
  - kính ngữ chưa đổi (44 chỗ);
  - ảnh `ex4.png` vẫn hỏng;
  - bản đồ báo là đã dịch nhưng thực ra chưa.
- **Quy tắc:** mọi khẳng định trong báo cáo của bên kia đều phải chạy lại để kiểm. Lúc báo kết quả cho người dùng, nói rõ chỗ nào báo cáo **nói quá**, và đề nghị bên kia sửa lại dòng trạng thái để các tập sau không dựa vào một báo cáo sai.

### 13.4. Danh sách sửa phải làm theo được ngay
- Ghi rõ vị trí (file), **chuỗi hiện tại** và **chuỗi thay thế** viết sẵn. Ví dụ: p-024 “[Skeleton Warrior]” → “[Hỡi bóng tối hãy tới, ta cầu chiến binh xương cốt, Skeleton Warrior]”.
- Viết thành một khối để người dùng dán thẳng cho Gemini.
- **Lỗi nhỏ thì tự sửa luôn** (vá bản đồ, đổi một tên sót) và báo lại, vì gửi qua lại một vòng tốn hơn sửa trực tiếp. Lỗi lớn hoặc lỗi lặp lại theo hệ thống thì trả về cho người dịch, **kèm quy tắc mới trong bảng** để tập sau không tái phạm.

### 13.5. Phân vai theo quota
- Người dùng giữ quota cho việc khác, nên Gemini dịch còn tôi kiểm. Khi một việc cần kỹ năng riêng (Việt hóa bản đồ), tôi **đóng gói công cụ, hướng dẫn và mẫu** để Gemini tự làm, thay vì làm thay mỗi tập.
- Khi người dùng nói "bạn sửa đi" thì tôi làm. Khi người dùng nói "để Gemini sửa" thì tôi chỉ viết yêu cầu.

## 14. EPUB: kỹ thuật để mọi trình đọc mở được

### 14.1. Apple Books dễ tính, Google Play Sách thì không
- Cùng một file, Apple Books mở được còn Google Play Sách thì không. **Luôn chạy EpubCheck**: `pip install epubcheck` (gói này có sẵn file jar; cần Java).
- Các lỗi đã gặp ở bản nguồn tiếng Nhật và khi chuyển sang chữ ngang:
  1. **Ảnh ký tự (gaiji) bị hỏng** ngay trong file nguồn tải từ mạng: `gaiji-yen.png`, `gaiji-16.png`, `ex4.png`, `exexex.png`. Thay bằng ký tự thật (¥, [16], !, !!!), rồi xóa khỏi manifest và thư mục ảnh. Dò **mọi** `<img class="gaiji">`, đừng chỉ dò theo tên file.
  2. **Thuộc tính CSS `direction`**, do người dịch thêm vào khi đổi chữ dọc sang chữ ngang. Chuẩn EPUB không cho dùng.
  3. **UUID trùng với bản gốc**: thư viện có thể nhầm thành cùng một cuốn. Đổi sang UUID mới, đồng thời cập nhật `dcterms:modified`.
- **Sau mỗi lần sửa XHTML, chạy lại EpubCheck.** Tôi từng chèn "Sango & Kokuyou" mà quên viết `&amp;`, gây lỗi FATAL.
- Đóng gói: `mimetype` phải là file **đầu tiên** và **không nén** (`zip -X0 out.epub mimetype && zip -X9r out.epub META-INF item`).

### 14.2. Bản dịch từ EPUB tiếng Nhật
- Bản nguồn dùng chữ dọc và lật trang từ phải sang trái. Bản tiếng Việt phải đổi thành `page-progression-direction="ltr"` và `writing-mode: horizontal-tb`, nhưng không dùng `direction`.
- Bỏ ruby (`<rt>`) khi trích văn bản để so sánh.
- Ở trang quảng cáo trải đôi, thứ tự đọc trong bản gốc là trang phải trước. Khi viết chú thích, đặt tên sách đầy đủ ở trang đầu theo thứ tự spine.

## 15. Chữ trên ảnh

### 15.1. Mọi ảnh có chữ đều phải dịch
- Danh sách cần rà: bìa, trang tên sách, tranh màu có lời thoại, **trang giới thiệu nhân vật**, ghi công minh họa, bản đồ kèm tóm tắt, bản vẽ thiết kế mecha, **trang quảng cáo cuối sách**, colophon.
- Cách làm nhanh: ghép tất cả ảnh thành một tấm ảnh tổng quan để xem một lượt, rồi đối chiếu với danh sách trang có chú thích `fm-caption`.
- Tên người trong ghi công lấy theo **nguồn chính thức**. Ví dụ 小笠原智史 được bản tiếng Anh ghi là "Tomofumi Ogasawara"; không tự đoán cách đọc kanji thành "Satoshi".
- Chú thích phải dùng **đúng bảng thuật ngữ**. Tập 11 từng ghi "Huyền Đế / Viêm Đế / Thương Đế" theo nghĩa đen của chữ Hán, thay vì Hắc Đế / Hỏa Đế / Thanh Long Đế.

### 15.2. Bản đồ: sửa thẳng trên ảnh, không chú thích
- Người dùng nêu vấn đề: bản đồ toàn chữ Nhật thì người đọc không đối chiếu được với danh sách địa danh bên dưới. Với bản tiếng Anh, ít ra hai bên còn cùng là chữ Latinh.
  - **Quy tắc:** xóa chữ Nhật và ghi đè nhãn tiếng Việt ngay trên ảnh. Công cụ là `map_relabel.py`, trong bộ `bo_cong_cu_viet_hoa_ban_do.zip`, với ba lệnh `grid`, `detect`, `apply` và một file spec JSON.
- Quy trình:
  1. Tạo ảnh lưới để đo khung từng nhãn.
  2. Ghi spec: khung, các dòng chữ, kiểu chữ, cách căn.
  3. Chạy `apply`.
  4. **Xem lại ảnh ở mức phóng to.**
- Các lỗi hay gặp khi xem lại:
  - Ô xóa che mất dấu ◉ hoặc đầu mũi tên: dán lại mảng ảnh gốc, hoặc dùng `markers` để vẽ lại.
  - Sót vệt chữ Nhật ở mép ô xóa.
  - Nhãn nằm trên nền biển thì cần một ô nền trắng nhỏ, đừng tô trắng một khung lớn.
- Nếu bản đồ của tập mới **giống hệt** tập trước (so sánh từng pixel), dùng lại ảnh đã duyệt.

---

## 16. Danh sách kiểm tra khi kiểm duyệt một tập light novel

**Kỹ thuật**
1. [ ] EpubCheck 0 lỗi. `mimetype` đứng đầu, không nén. UUID mới. Không dùng `direction`. Không còn ảnh gaiji.
2. [ ] `dc:title` và mọi `<title>` dùng đúng tên bộ đã chốt.

**Nội dung**
3. [ ] Số đoạn khớp bản gốc ở từng file.
4. [ ] Không còn ký tự tiếng Nhật trong bản tiếng Việt.
5. [ ] Câu niệm chú đầy đủ. Tật nói, câu nói lắp, ngôn ngữ bịa được giữ.
6. [ ] Lọc đoạn có tỷ lệ độ dài bất thường và đọc từng đoạn đó. Đọc đối chiếu 40 đoạn trở lên.

**Nhất quán**
7. [ ] Đếm biến thể cấm theo bảng tổng hợp, cả trong văn bản chính lẫn chú thích ảnh.
8. [ ] Tên mới xuất hiện ở tập này đã được thêm vào bảng, và khớp giữa văn bản, chú thích và bản đồ.

**Ảnh**
9. [ ] Mọi ảnh có chữ đều đã dịch. Bản đồ đã sửa trên ảnh và đã xem lại ở mức phóng to.

**Báo cáo**
10. [ ] Xếp kết quả theo mức ảnh hưởng tới người đọc. Lỗi nhỏ thì tự sửa. Gửi danh sách sửa viết sẵn chuỗi thay thế. Chỉ ra chỗ báo cáo của bên kia nói quá. Sau đó cập nhật bảng thuật ngữ (gộp vào bản mới nhất) và cập nhật file kinh nghiệm này.

**Bổ sung từ giai đoạn bản Nhật (chi tiết ở §17–§20)**
11. [ ] Có đủ ba file: bản Nhật gốc, bản dịch, bảng thuật ngữ mới nhất. Thiếu bản gốc thì hỏi, không kiểm "chay".
12. [ ] Lập danh sách **mọi tên katakana/kanji xuất hiện nhiều** trong bản Nhật và đối chiếu từng tên với bảng, kể cả tên không có trong danh sách biến thể cấm.
13. [ ] Kiểm cả **bảng "bổ sung tập mới" do người dịch viết**, không chỉ văn bản.
14. [ ] So ảnh với tập trước bằng độ lệch pixel; trùng thì dùng lại bản đã duyệt (bản đồ, hồ sơ nhân vật).
15. [ ] Mở từng trang ảnh (tranh màu, hồ sơ, quảng cáo, colophon) đặt cạnh ảnh gốc, đối chiếu từng dòng chú thích.
16. [ ] Khi tìm ra một lỗi tên mới: thêm vào danh sách biến thể cấm **và quét lại mọi tập cũ**.
17. [ ] Đánh dấu tập trước ĐÃ DUYỆT; thêm mục "Kiểm duyệt Tập NN"; đổi tên file thuật ngữ theo phạm vi tập.

---

# PHẦN III — DỊCH VÀ KIỂM TRA TRỰC TIẾP TỪ BẢN NHẬT (Smartphone, Tập 1–31)

## 17. Quản lý bộ truyện dài: bảng thuật ngữ là luật

### 17.1. Luật làm việc người dùng đã chốt
- **Tên đã có trong bảng là cố định.** Người dùng nói rõ: *"đừng bắt tôi chọn tên gọi khi đã có trong thuật ngữ từ trước (chỉ trừ các tên gây lẫn lộn)"*. Thấy bản dịch lệch bảng thì **tự sửa**, không đưa ra làm câu hỏi.
  - **Lỗi đã gặp:** Tập 22 đã chốt 指揮者 = **Nhạc Trưởng**. Lúc kiểm Tập 30, tôi để lọt "Maestro" (15 chỗ). Sang Tập 31, khi phát hiện ra chỗ lệch, tôi lại chỉ *ghi chú rồi hỏi* thay vì sửa Tập 30 luôn. Người dùng phải nhắc: *"tại sao tập 30 bạn lại không sửa?"*
  - **Quy tắc:** phát hiện tập cũ lệch bảng thì **sửa tập cũ ngay**, đóng gói lại, báo một dòng.
- **Giao tập mới nghĩa là các tập trước đã duyệt.** Tự đánh dấu ĐÃ DUYỆT, không hỏi lại.
- **Không lặng lẽ đổi quy tắc đã chốt.** Khi người dùng đổi một cách dịch giữa bộ, ghi **tập bắt đầu áp dụng** và **giữ nguyên các tập cũ** nếu người dùng nói vậy. Ví dụ: 神気 = Thần Khí ở Tập 1–26, Thần Uy từ Tập 27, còn 神器 luôn là Thần Khí. Một ví dụ khác: người dùng quyết định "cứ giữ nguyên tập 4" cho một tên khác bảng.
- **Kiểm tra va chạm ngược:** hai thuật ngữ Nhật khác nhau không được trùng một tên Việt. Ví dụ: ゴーレム Golem ≠ ゴレム Gorem; ゴールド Gold ≠ ゴルド Goldo (chính tác giả để Touya nhận xét hai tên "na ná"); Sonia (ソニア) ≠ Sonya (ソーニャ). Một nhân vật đổi tên giữa bộ (ノルン Norn → ノルエ Norue từ Tập 16, theo Lời bạt) thì ghi rõ trong bảng, nếu không người kiểm sau sẽ tưởng đó là lỗi.

### 17.2. Dịch lại từ gốc thay vì vá bản dịch qua ngôn ngữ trung gian
- Rà Tập 1–8 (dịch qua tiếng Anh) theo bản Nhật quá chậm, vì từng câu phải so ba thứ tiếng. Người dùng quyết định cho Gemini dịch lại từ bản Nhật rồi tôi kiểm. Có bảng thuật ngữ đã chốt thì cách này **nhanh hơn và đồng nhất hơn** vá từng chỗ.
- Bản rà lại vẫn giữ dấu vết bản tiếng Anh (tên, cách chơi chữ, cách ngắt câu), và người dùng nhận ra. **Bài học:** đồng bộ một bộ truyện nghĩa là cùng *một gốc*, không chỉ cùng tên riêng.
- Khi dịch lại, bảng thắng cả cách đọc katakana "đúng hơn". Ví dụ: Alma → **Arma** theo bảng.

### 17.3. Lỗi lọt qua cả người kiểm: phải có danh sách biến thể cấm và quét lại toàn bộ
- Sau khi người dùng đã chốt, công cụ vẫn tìm ra lỗi tôi bỏ sót: Tập 31 có 支配種 bị dịch "Chủng tộc Thống trị" thay vì **Vương Chủ**, còn một chỗ "Phòng cụ" viết hoa; Tập 21 còn "Mika" (14 chỗ); Tập 23 còn "Tể tướng Glatz" (4 chỗ). Cả ba được phát hiện khi tôi **chạy thử bộ công cụ bàn giao trên dữ liệu thật**.
- **Quy tắc:**
  1. Giữ một file `JP<TAB>VI` để kiểm tra ánh xạ, cộng các dòng `!Sai<TAB>Đúng` cho những biến thể từng gặp.
  2. Mỗi lần thêm một biến thể mới, **quét lại mọi tập** chứ không chỉ tập đang kiểm.
  3. Danh sách biến thể chỉ bắt được *lỗi cũ*. Với tập mới, phải lập danh sách mọi tên katakana/kanji xuất hiện nhiều rồi đối chiếu từng tên với bảng.
- Cẩn thận với **dương tính giả**:
  - Chuỗi katakana nằm trong từ khác: リセ trong リセット, ゴールド trong オレンジゴールド (màu mắt), ルナ trong エルナ.
  - Tên riêng chứa từ bị cấm: "Cổ Ma Pháp Văn" hợp lệ dù "ma pháp" danh từ chung bị cấm.
  - Hai nhân vật thật sự khác nhau: Norue/Norn, Sonia/Sonya.
  - Mẫu viết hoa (Sứ Đồ/Sứ đồ) phải so **phân biệt hoa thường**; mẫu ánh xạ thì so **không phân biệt** ("Giáp trụ" đầu câu vẫn đúng).
  - **Tra bảng trước khi cấm một từ.**

### 17.4. Kiểm cả bảng thuật ngữ do người dịch gửi kèm
- Gemini viết tên sai **ngay trong mục "bổ sung tập mới"** của nó (Liruluparshe, Jaber, Ellis, Shine Count…). Nếu chỉ sửa văn bản mà không sửa bảng, tập sau sẽ dịch theo tên sai.
- Gemini cũng ghi trạng thái thay người dùng ("người duyệt đã tự sửa và chốt"), hoặc báo "máy ảo chưa cài epubcheck". Kiểm tra viên **tự chạy EpubCheck** rồi viết lại trạng thái cho đúng.
- Gemini có xu hướng tạo cách dịch mới với vẻ "đồng bộ Tập X". Phải tra lại xem Tập X thật sự dùng gì.

## 18. Đặc thù bản gốc tiếng Nhật

### 18.1. Hán Việt hóa chữ kanji: lỗi hệ thống của Gemini
- Gặp từ ghép kanji, Gemini hay đọc thẳng âm Hán Việt thay vì tra từ đã thống nhất: 防具 → "phòng cụ" (đúng: giáp trụ), 有翼族 → "Dực Nhân tộc" (tộc Có Cánh), 大樹海 → "Đại Thụ Hải" (Biển Cây Lớn), 支配種 → "Chủng tộc Thống trị" (Vương Chủ), 工房 → "Công Xưởng" (Xưởng Chế Tác), 宰相 → "Tể tướng" (Thừa tướng).
- **Quy tắc:** từ ghép kanji nào cũng tra bảng trước. Danh từ chung thì ưu tiên từ tiếng Việt tự nhiên đã dùng ở các tập trước. Âm Hán Việt chỉ dành cho danh hiệu và tuyệt chiêu đã chốt kiểu đó (Thanh Long Đế, Ngọa Long Xuyên Cương Quyền).

### 18.2. Một loại ngoặc Nhật, nhiều vai trò
- 『…』 đảm nhận nhiều việc khác nhau, nên phải xem ngữ cảnh rồi mới đổi:
  - **Thần giao cách cảm, lời linh thú, tinh linh** → «…».
  - **Điện thoại, bộ đàm Frame Gear, giọng của Gorem/Vương Miện có ý thức** → “…”. Gemini từng dùng ‘…’ cho cả 15 đoạn.
  - **Trích dẫn hay tên gọi trong câu** → ‘…’, hoặc chỉ viết hoa nếu là tên riêng.
- 「「…」」 (lời đồng thanh) → **một** cặp “…”. Văn dẫn không nói ai nói thì thêm "cả ba chúng tôi cùng thốt lên", "cả đội đồng thanh đáp". Văn dẫn ngay sau đã nêu tên thì không cần thêm.
- Kịch bản Drama CD gom nhiều tên trên một dòng, rồi 「「「「…」」」」 trên dòng sau: giữ dòng tên, lời thoại chỉ một cặp ngoặc.

### 18.3. Dấu lửng và khoảng lặng
- Quy tắc chung là **một** "…". Nhưng chuỗi …… rất dài trong bản Nhật (từ khoảng 8 ký tự trở lên, như ……………………ちょっと待て。) là **khoảng lặng có chủ ý** của tác giả. Giữ chuỗi dài như gốc, đừng rút về một "…".
- Ngược lại, …… ngắn (2–4 ký tự) vẫn đưa về "…". Bộ quét tự động sẽ báo các chỗ giữ chuỗi dài; người kiểm xác nhận từng chỗ.
- ―― → "——". Tiếng thét kéo dài ウオオォォォ――――ッ giữ cảm giác kéo dài ("Uooooooo——!").

### 18.4. Ngôi xưng tiếng Nhật là chữ ký của nhân vật
- Mỗi đại từ ngôi thứ nhất ứng với một cách xưng cố định: 拙者 = tại hạ (**chỉ Yae**), わらわ (Sango, Sue: theo bảng), あっし / 俺っち (Silver) = tôi, ボク (Babylon) = ta. **Không để hai nhân vật dùng chung một cách xưng đặc trưng.** Gemini từng cho Silver xưng "tại hạ" (8 chỗ), khiến người đọc tưởng Yae đang nói.
- Xưng hô **đổi ngay trong cảnh**: Leen nhận lời cầu hôn (愛してるわ、ダーリン) thì chuyển từ ta/cậu sang **em/anh yêu**. Ghi trong bảng là *từ đoạn nào* thì đổi.
- ダーリン, 坊っちゃん, 主 là cách gọi cố định của từng nhân vật (anh yêu, cậu chủ, chủ nhân). Gemini hay để chúng trôi ("Darling", "ngài"). Đưa cả những cách gọi này vào bảng.

### 18.5. Đối chiếu đoạn
- Bản Nhật đếm đoạn bằng `<p>`. Bản Việt phải **khớp 1-1** ở mọi tệp truyện. Lệch ở trang ảnh (do có thêm chú thích) và ở mục lục (`<li>`) là bình thường.
- Số đoạn khớp chưa chứng minh từng cặp đúng vị trí. Khi một cặp trông lệch nghĩa, in vài đoạn liền trước và liền sau để xem có trượt không. Trong thực tế, khi số đoạn đã khớp thì "lệch" thường chỉ do tôi cắt chuỗi lúc in ra, nhưng vẫn phải kiểm.
- Lọc tỉ lệ độ dài VI/JP (bình thường khoảng 1,5–4). Tỉ lệ thấp thường là tiếng kêu hoặc lời đồng thanh đã gộp (hợp lệ). Tỉ lệ cao thường là câu ngắn được diễn giải thêm. Đọc từng chỗ.

## 19. Trang ảnh: Gemini hay "bịa cho có"

- **Hồ sơ nhân vật:** Gemini viết một bản tóm tắt tự chế (chín hôn thê, các con…) thay vì dịch 42 mục in trên ảnh. Ảnh Tập 31 trùng hệt Tập 30 (độ lệch pixel khoảng 0,6), nên chỉ cần dùng lại chú thích đã duyệt.
- **Quảng cáo cuối sách:** Gemini chỉ ghi tên sách cộng "(tiếp theo)". **Quy tắc:** dịch đủ mọi dòng (câu giới thiệu, tựa đầy đủ, tác giả, minh họa, ngày phát hành, xếp hạng, nơi đăng manga), mỗi trang một chú thích riêng.
- **Tranh màu:** Gemini thêm vào chú thích cả câu truyện không in trên tranh. Chú thích chỉ gồm đúng các câu trên tranh; câu nào có trong truyện thì chép nguyên bản dịch của đoạn đó.
- **Bản đồ:** Gemini vẽ lại bản đồ mới dù bản Nhật trùng tập trước, và để lại vết loang trắng, tên sai (Mimue thay vì Nimue), huy hiệu khác bản đã duyệt. Có lần làm mất cả khung "Tóm tắt các tập trước".
  - **Quy tắc:** đo độ lệch pixel trung bình với ảnh gốc của tập đã duyệt (dưới khoảng 8 là trùng) rồi **dùng lại nguyên ảnh đã duyệt**. Nếu khung tóm tắt đổi mà bản đồ không đổi, ghép phần bản đồ đã duyệt với khung tóm tắt mới.
- **Colophon:** kiểm đến cả phần nhỏ cuối trang: địa chỉ gửi thư hâm mộ (tên tác giả, họa sĩ, họa sĩ mecha) và các lưu ý khảo sát.
- **Tựa sách:** thống nhất một dạng ở mọi nơi (dc:title, trang tựa, chú thích bìa, tranh màu, colophon, quảng cáo). Gemini dùng lẫn ba dạng: "…Thông Minh 31", "… — Tập 31", "…: Tập 31".
- Dấu chú thích ※1 trong kịch bản Drama CD → `[1]`, không dùng `*1`, vì dấu `*` va với bộ quét markdown.

## 20. Bàn giao khi cuộc hội thoại có thể bị xóa

- Kiến thức nằm trong hội thoại sẽ mất. Phải bàn giao ra file để người dùng lưu:
  - bảng thuật ngữ mới nhất (luật cùng nhật ký kiểm duyệt);
  - hướng dẫn quy trình cùng danh sách lỗi hay gặp;
  - **prompt mẫu** cho model dịch và model kiểm tra;
  - **script kiểm tra** viết lại cho chạy độc lập (tham số dòng lệnh, có hướng dẫn trong đầu file);
  - **tài nguyên đã duyệt có thể dùng lại** (bản đồ, chú thích hồ sơ, mẫu trang phụ);
  - bộ công cụ chuyên biệt (Việt hóa bản đồ).
- **Chạy thử bộ bàn giao trên dữ liệu thật trước khi giao.** Lần này chạy thử đã lộ ba lỗi sót ở các tập đã duyệt (§17.3) và hai quy tắc cấm sai (Norue, Sonia là tên hợp lệ).
- Mỗi lần học được một lỗi mới: cập nhật đồng thời file thuật ngữ, danh sách biến thể cấm, hướng dẫn bàn giao và file kinh nghiệm này.

---

# PHẦN IV — DỊCH TRỌN BỘ TỪ BẢN NHẬT CÓ NGƯỜI KIỂM (Shimotsuki, Tập 1–5)

*Phần này gộp hai nguồn: bài học Gemini rút ra khi dịch và bài học của người kiểm (Claude). Chỗ nào quy tắc của Gemini quá tuyệt đối thì đã thêm ngoại lệ, kèm ví dụ thật. Mục đánh dấu **(riêng bộ này)** không tự động áp dụng cho bộ khác.*

## 21. Xưng hô và ngôi kể

### 21.1. Xác định cả người nói lẫn người nghe
- Đại từ phụ thuộc vào **người nghe**. Nhân vật quay sang người khác hoặc nói thầm thì đổi ngay.
  - Chiri xưng **chị** với cháu, nhưng với chị gái Kana phải là **em**. Tập 5 sai 2 chỗ.
  - Kururi **tớ / cậu** với Koutarou, **tôi / cô** với Mary. Tập 5 sai 7 chỗ.
- Hội thoại nhiều lượt không ghi tên: xác định người nói của **cả chuỗi** trước khi chọn đại từ. Người kiểm cũng từng nhầm ở Tập 3, Chương 6.

### 21.2. Lời kể không lẫn với lời thoại
- Lời kể ngôi thứ nhất giữ một ngôi (ở đây là "tôi"). Lỗi thật: "Hôm tới **con** định ghé thăm ông Ittetsu", vì câu thoại ngay trên xưng "con".
- **Ngoại lệ hợp lệ:** độc thoại hướng thẳng tới một người thì xưng theo người đó, ví dụ "Cháu cảm ơn ông Ittetsu ạ." Khi quét phải đọc từng chỗ, không thay hàng loạt.
- Trong một câu độc thoại chỉ dùng một ngôi. Lỗi thật ở Tập 4: "**Tớ** hứa… những gì cậu đã trao cho **tôi**." Bản Gemini dùng "tôi" nhất quán; **người kiểm** đổi cả đoạn sang "tớ" rồi bỏ sót chữ cuối. Đổi đại từ cho một đoạn thì phải đọc lại đủ từng câu của đoạn đó.
- Đại từ gọi nhân vật nữ trong lời kể do bảng quy định theo từng người: Shiho là "cô ấy", Azusa là "con bé". Gốc cố ý dùng 彼 thì giữ "cậu ấy" (Kururi hồi nhỏ, lúc Koutarou tưởng là con trai).

### 21.3. Giữ đúng họ hay tên
- 竜崎 → Ryuuzaki, 龍馬 → Ryouma. Không đổi qua lại cho "thân mật". Tập 5, Chương 6 sai 10 chỗ, trong khi các chương trước đều đúng.
- Họ có khi là **đầu mối cốt truyện**: mẹ Kururi gọi 霜月ちゃん, chính là họ mà anh trai bà được gửi sang. Dịch thành "Shiho" là mất đầu mối.
- Dò được bằng máy: với mỗi đoạn, có 竜崎 mà bản Việt chỉ có "Ryouma" thì báo.

### 21.4. Khi nào được đổi xưng hô đã khóa
- Mặc định giữ nguyên, kể cả khi nhân vật nặng lời (Ittetsu với Kururi luôn **ông / cháu**).
- **Bản gốc đổi đại từ thì bản dịch đổi theo.** Ryouma chuyển sang てめぇ thì là **tao / mày**, đúng ở những câu có てめぇ.
- **Bản gốc lược đại từ thì ưu tiên để trống** nếu câu Việt vẫn tự nhiên và rõ người nói, nhất là ở cảnh nhân vật đang đổi cách gọi nhau (đám cưới cuối Tập 5: chỉ "ông xã / bé Shii"). Đừng áp dụng cho mọi câu: tiếng Nhật lược đại từ gần như thường trực, để trống hết thì người đọc không biết ai nói.

### 21.5. Cách gọi gia đình
- Người dùng chốt: dùng **cha / cha mẹ / cha vợ**, tuyệt đối không dùng "bố". Được đổi thành phụ thân, phụ vương, phụ hoàng, ba ba… khi bối cảnh đòi hỏi.
- **Hỏi điều này trước Tập 1.** Ở bộ này chốt sau Tập 4 nên phải sửa lại 118 chữ.
- Khi quét, loại trừ từ ghép: tuyên bố, công bố, phân bố, khủng bố, bố thí, bố cục, bố trí.

## 22. Bẫy ngữ nghĩa tiếng Nhật

### 22.1. Rà riêng câu phủ định
- 〜ない, 〜できない, 〜ず, kể cả trong 『…』. Mất một chữ "không" là đảo ngược cả câu.

### 22.2. Các mẫu dễ dịch sai: phải xét ngữ cảnh, không thay theo bảng cố định
| Mẫu | Thường là | Cũng có thể là |
|---|---|---|
| 〜じゃねぇか | nhận ra, cảm thán: 中山じゃねぇか = "Nakayama đấy à" | trách, phản bác: 恥ずかしいじゃねぇか = "ngại lắm chứ bộ" |
| ううん | "Không" (lắc đầu, gạt đi): "Không đâu, lỗi tại tớ" | đáp lời cảm ơn: "Không có gì". Không bao giờ là "Ừ" |
| 「笑」 | tiếng cười khẩy: "Hờ." | "haha" trong tin nhắn |
| それから四年ほどは | **trong suốt** khoảng bốn năm kể từ đó | — (không phải "trước đó", cũng không phải "bốn năm sau thì") |
| 何かあったかしら | "có cuốn nào không nhỉ" khi đang tìm đồ | "có chuyện gì à" |
| はぁ | "Haizz" khi thở dài | "Hả?" khi gắt |
| 〜にはさせない | người khác **không cho phép** | — (dễ gán nhầm chủ ngữ thành "tôi sẽ không") |

- Dòng "bốn năm" là lỗi của **cả hai bên**: Gemini dịch "trước đó", người kiểm sửa thành "bốn năm sau đó tôi lại…" vẫn chưa đúng, phải sửa lần hai. **Câu đã sửa cũng phải đối chiếu lại với gốc.**

### 22.3. Không để dấu vết của người dịch
- Câu tự sửa: “Tớ… à không, tôi cũng thấy tốt thật.” Bản gốc không có.
- Phương án kép: "Cậu/Anh".
- Chú giải trong ngoặc đơn mà bản gốc không có.

### 22.4. Phiên âm mang nghĩa khác (当て字)
- 少年 đọc là モブ: đưa cả hai nghĩa vào câu ("chàng thiếu niên làm nhân vật nền"), không viết "chàng thiếu niên (nhân vật nền)".

### 22.5. Lời lỡ miệng và trò đùa
- Khi nhân vật nói hớ rồi chữa lại, phải dịch **đủ câu hớ**. Kururi nói ドキドキしちゃう rồi chữa thành "ý là giật mình thôi"; dịch câu đầu thành "giật cả mình" là mất trò đùa.

## 23. Đồng bộ xuyên chương và xuyên tập

### 23.1. Câu nhắc lại
- Câu trong 『…』, câu trên tranh màu và bìa: nếu **bản gốc trùng nguyên văn** với câu trong truyện thì chép đúng bản dịch đã có. Nếu gốc trên ảnh khác chữ thì dịch theo ảnh.
- Tập cuối hay lặp lại tập đầu. 『たとえば、この世界が『物語』だとするならば。』 mở đầu Tập 1 và quay lại gần cuối Tập 5. Tìm bằng máy: so từng đoạn tiếng Nhật của tập mới với **mọi tập cũ**, trùng thì phải dùng cùng một câu Việt.

### 23.2. Hậu kiểm nửa đầu và nửa sau
- Lỗi hay dồn vào đúng một chương, vì mỗi khúc dịch riêng. Sau khi ghép phải rà cả tập trên cùng một chuẩn:
  - **Dấu gạch:** đầu câu `——Chữ`; giữa câu ` —— ` (có dấu cách hai bên); cuối câu `chữ——.`; lời bị cắt `chữ——”`.
  - **Nói lắp (người dùng chốt):** lặp **đủ phụ âm đầu**: `T-Tại`, `Ch-Chờ`, `Kh-Không`, `Th-Thế`, `Nh-Nhưng`. "Ch", "kh", "th", "nh" là một âm, nên viết `C-Chờ` là lệch âm. Đầu câu viết hoa mọi phần. Số lần lặp theo bản gốc: `Kh-Kh-Không`.
  - **Âm kéo dài:** `~` đặt ở cuối tiếng: “Biển~!”, không phải “Biể~n!”.
  - **Suy nghĩ ( ) và lời trích ‘ ’ trọn câu:** dấu kết câu nằm bên trong.
- Từ đời thường cũng phải khóa một cách dịch: bãi biển riêng, bếp nướng, cấp hai.

### 23.3. Bảng thuật ngữ: cộng dồn, nhưng được sửa sai
- Mặc định chỉ thêm mục mới, không rút gọn, không viết lại.
- **Bảng cũng có thể sai**, và người dùng có quyền đổi. Khi đó sửa ngay tại dòng cũ và ghi chú, để không tồn tại hai dòng trái nhau (ví dụ 父: "bố" → "cha").
- Người dùng đổi một quy ước thì áp dụng ngược lại **mọi tập đã giao**, trừ khi người dùng nói giữ.

## 24. EPUB và trang phụ

- **Namespace của tệp .opf**, chép đúng từng ký tự và không kèm dấu ngoặc hay liên kết:

  ```
  xmlns="http://www.idpf.org/2007/opf"
  ```

  Thiếu `/2007` sinh ra 8 lỗi EpubCheck ở Tập 5.
- **Không đưa chuỗi có thẻ HTML vào `html.escape()`.** Tập 4 in nguyên `<div>`, `<p>` ra trang cảnh báo bản quyền.
- **Trang tác giả, họa sĩ, bản quyền:** đọc từ ảnh, dịch từng dòng. Không viết lại theo ý mình, không điền URL, số điện thoại, ISBN theo trí nhớ.
- **Nhận diện nguồn trước khi dịch.** Bản chuyển bằng Calibre có `content.opf` ở gốc và truyện nằm trong `text/part00NN.html`. Phải lập bảng nối từng tệp Nhật với từng tệp Việt rồi mới so số đoạn.

## 25. Bài học cho người kiểm

1. **Đọc hết, đừng chỉ đọc mẫu, khi còn đủ quota.** §13.2 đề nghị đọc 40–110 đoạn. Các lỗi sai người nghe, sai chủ ngữ, mất trò đùa ở bộ này đều nằm rải rác, số đoạn vẫn khớp và bộ quét không báo.
2. **Tự kiểm câu mình vừa sửa** (§22.2) và số liệu mình ghi trong báo cáo.
3. **Khi nhờ người dùng quyết định về câu chữ, đưa ngay bản gốc:** ai nói, câu Nhật, nghĩa sát, bản Việt hiện tại, phương án đổi. Người dùng đã phải nhắc: *"Bạn phải nói rõ để tôi quyết định chứ."*
4. **Đề xuất của người kiểm cũng có thể xa bản gốc.** Ở cảnh đám cưới, người kiểm nghiêng về "anh / em"; người dùng chỉ ra bản gốc không có đại từ.
5. **Chạy thử quy tắc mới trên các tập đã duyệt.** Khi viết phần này, việc chạy thử lộ ra 1 câu lẫn "tớ / tôi" đã lọt qua.
6. **Không đồng nhất chưa chắc là lỗi.** Người kiểm từng gọi `Ch-Chờ` là lỗi rồi đổi theo số đông thành `C-Chờ`, dựa vào một quy tắc chỉ nói về viết hoa. Trước khi sửa hàng loạt phải trả lời được: quy tắc nào, ai chốt, cách nào đúng hơn. Bảng chưa quy định thì hỏi người dùng.

## 26. Danh sách kiểm tra bổ sung

**Trước Tập 1**
1. [ ] Hỏi người dùng: cách gọi gia đình (cha / bố / ba), kính ngữ, tên bộ, xưng hô của các cặp chính.
2. [ ] Xác định loại EPUB nguồn và lập bảng nối tệp.

**Sau khi ghép cả tập**
3. [ ] Quét họ và tên: mỗi cách gọi trong bản Nhật ứng với đúng một dạng trong bản Việt.
4. [ ] Quét đại từ lạ trong lời kể (cháu, con, tớ, tao), đọc từng chỗ.
5. [ ] Quét dấu gạch, nói lắp, `~`, "à không" và dấu `/` trong lời thoại.
6. [ ] So đoạn trùng với mọi tập cũ. So câu trên tranh màu và bìa với câu trong truyện.
7. [ ] Rà câu phủ định và các mẫu ở §22.2.
8. [ ] EpubCheck, rồi mở các trang phụ để xem bằng mắt.

**Khi xong bộ**
9. [ ] Tìm trong tập cuối những câu lặp lại từ tập đầu.
10. [ ] Chạy bộ quét cuối cùng trên **cả bộ**, không chỉ tập cuối.

---

# PHẦN V — BÀI HỌC TỪ BỘ *LÀM BẠN VỚI CÔ NÀNG DỄ THƯƠNG NHÌ LỚP* (Tập 1–10)

*Phần này chỉ ghi điều mới, hoặc điều làm rõ thêm các mục trước. Mỗi mục đều ghi số mục liên quan.*

## 27. Bảng xưng hô: mỗi dòng là một cặp "ai nói với ai"

*(Bổ sung §12.1 và §21.1.)*

- Dòng kiểu "Nina xưng tôi" là chưa đủ, vì một người xưng khác nhau với từng người nghe. Lẫn "tôi / tớ" là lỗi gặp nhiều nhất ở bộ này, và Tập 10 vẫn còn.
- **Quy tắc:** mỗi dòng ghi **người nói → người nghe**, cách xưng, cách gọi. Hai chiều khác nhau thì viết hai dòng. Ví dụ:

  | Người nói → người nghe | Xưng / gọi |
  |---|---|
  | Maki → Umi, Nozomu | tớ / cậu |
  | Maki → Yuu, Nina, bạn khác | tôi / cậu |
  | Nozomu → Maki và mọi bạn học | tôi / cậu |
  | Nina → Umi, Yuu (nói riêng) | tớ / cậu |
  | Nina → Maki, Nozomu, cả nhóm | tôi / cậu |

- **Có thêm dòng cho "nói với cả nhóm".** Ở nhóm chat, phải xem tin nhắn đang trả lời riêng ai hay nói chung.
- **Có thêm cột "gọi tên thế nào".** Umi gọi Nozomu là "Seki" (関); bản dịch từng để "Nozomu".
- **Có thêm cách nhắc tới người thứ ba.** Người dùng chốt: lời thoại, tin nhắn của bạn học nhắc tới một bạn nữ khác thì dùng "cậu ấy"; lời kể dùng "cô ấy". **(riêng bộ này)**

## 28. Xưng hô phải lớn lên cùng nhân vật

*(Bổ sung §12.1 và §21.4.)*

- §21.4 nói bản gốc đổi đại từ thì bản dịch đổi theo. Nhưng **bản gốc không đổi cũng chưa chắc bản dịch được giữ nguyên**: tiếng Nhật có thể gọi nhau bằng tên từ hồi đi học tới lúc già, nên không có tín hiệu nào báo trước.
- **Lỗi thật:** ở Lời kết Tập 10, Maki và Umi đã 30 tuổi, có hai con, vậy mà vẫn xưng "tớ / cậu". Gemini để lẫn hai kiểu; người kiểm còn đổi câu “Nhờ anh đấy” đang đúng thành “Nhờ cậu nhé” cho khớp mấy câu xung quanh. Người dùng hỏi lại mới sửa.
- **Quy tắc:** dừng lại xét xưng hô mỗi khi có một trong các mốc sau:
  - truyện nhảy thời gian (tốt nghiệp, đi làm, nhiều năm sau);
  - quan hệ đổi (người lạ → bạn, bạn → người yêu, đính hôn, cưới, có con);
  - vai đổi (học trò cũ, đồng nghiệp, thông gia).
- Trong bảng, ghi **từ tập nào, chương nào** thì đổi.
- Sau khi đổi, vẫn được giữ xưng hô cũ ở câu **cố ý nhắc lại ngày xưa**: "Cảm ơn cậu vì đã làm bạn với tớ."
- Hai người **cùng nói một câu** mà xưng hô khác nhau thì bỏ đại từ: 「「──だいすき」」 → “——Yêu lắm.”
- Người kiểm chỉ ra chỗ "không khớp" thì phải hỏi **bên nào mới đúng**, không sửa theo số đông (xem §25, mục 6).

## 29. Bảng "câu sẽ được nhắc lại"

*(Bổ sung §23.1.)*

- §23.1 tìm câu trùng bằng máy sau khi dịch xong. Cách đó không đủ: bản dịch mới thường diễn đạt khác một chút, đọc riêng thì không thấy sai.
- **Quy tắc:** lập một bảng riêng ngay từ Tập 1, mỗi dòng gồm câu Nhật, câu Việt đã dùng, tập và chương xuất hiện đầu tiên. Người dịch phải tra bảng này trước khi dịch tập mới.
- Nên đưa vào bảng:
  - giấy tờ, thư, tin nhắn đặc biệt được chép nguyên văn;
  - câu tỏ tình, lời hứa, câu nói cửa miệng của một cặp;
  - tên món, câu gọi món, tên phim và trò chơi bịa;
  - câu mở đầu Tập 1 và câu cuối mỗi tập;
  - câu trên bìa và tranh màu.
- **Ví dụ thật, Tập 1 quay lại ở Tập 10:**

  | Câu | Tập 1 | Tập 10 trước khi sửa |
  |---|---|---|
  | Phiếu tự giới thiệu của Umi: 炭酸飲料死ぬほど好き | Thích đồ uống có ga muốn chết | Mê đồ uống có ga muốn chết |
  | Câu gọi pizza: ガーリックは三倍マシマシ | tỏi tăng gấp ba | gấp ba tỏi |

  Ở chỗ tờ phiếu, truyện viết Maki nhớ "từng câu từng chữ", nên lệch một chữ cũng thành sai.
- Máy tìm câu trùng vẫn cần chạy, nhưng cũng phải tìm theo **từ khóa** (tên món, tên phim), vì có khi bản gốc nhắc lại mà đổi vài chữ.

## 30. Chữ trên tranh có thể là nội dung truyện

*(Bổ sung §15.1 và §19.)*

- §15.1 liệt kê các loại trang ảnh cần dịch. Danh sách đó còn thiếu **tranh minh họa đen trắng nằm giữa chương**.
- **Lỗi thật ở Tập 10:** ba tranh có chữ Nhật không được dịch.
  - Tờ phiếu Maki đưa cho Umi. Dòng cuối 俺と結婚してください chính là lời cầu hôn, đỉnh điểm của cả bộ. Không có bản dịch thì người đọc không biết Umi vừa đọc gì mà khóc.
  - Tranh đôi trước Lời kết, in cả đoạn văn khép lại chương.
  - Tranh cuối Lời bạt, có lời cảm ơn viết tay của họa sĩ.
- **Vì sao dễ lọt:** số đoạn chữ vẫn khớp 1-1, EpubCheck 0 lỗi, quét ký tự Nhật cũng không báo, vì chữ nằm trong ảnh.
- **Quy tắc:**
  1. Mở **mọi** ảnh trong thư mục ảnh, không chỉ tranh màu và bìa. Ghép thành ảnh tổng quan để xem nhanh, rồi mở riêng từng ảnh có chữ.
  2. Dấu hiệu trong văn bản: nhân vật đang đọc, nhận, viết một thứ gì đó rồi đoạn văn ngừng ngay trước một tranh; hoặc nhân vật phản ứng với nội dung mà lời kể chưa nói ra.
  3. Đặt khung dịch **ngay dưới tranh, đúng chỗ đó trong truyện**. Không dồn vào trang chú thích đầu sách, vì sẽ lộ trước nội dung.
  4. Chữ trên tranh cũng phải theo bảng thuật ngữ và bảng câu nhắc lại (§29).

## 31. Danh sách kiểm tra bổ sung

**Trước Tập 1**
1. [ ] Lập bảng xưng hô theo cặp "người nói → người nghe", có dòng cho cả nhóm và cách nhắc người thứ ba (§27).
2. [ ] Mở sẵn bảng "câu sẽ được nhắc lại" (§29).

**Mỗi tập**
3. [ ] Tập này có nhảy thời gian hay đổi quan hệ không? Có thì xét lại xưng hô trước khi dịch (§28).
4. [ ] Tra bảng câu nhắc lại, rồi thêm các câu đáng nhớ của tập này (§29).
5. [ ] Mở mọi ảnh trong tập. Ảnh nào có chữ thì có khung dịch ngay dưới (§30).

**Tập cuối**
6. [ ] Đọc riêng Lời kết một lượt chỉ để xem xưng hô có hợp tuổi và quan hệ của nhân vật lúc đó không (§28).
