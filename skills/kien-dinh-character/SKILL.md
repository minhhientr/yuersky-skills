---
name: kien-dinh-character
description: Nhân vật "Mr. Kiên Định" (anh Định) của series video Yuersky Việt Nam – thư viện ảnh nhân vật đã tách nền, quy ước tên file và luật dùng. Dùng khi làm video, kịch bản, hoạt hình, thumbnail hay prompt có nhân vật Mr. Kiên Định / anh Định / nhân vật chính Yuersky.
---

# Mr. Kiên Định – nhân vật series video Yuersky Việt Nam

Nhân vật dựng từ video thật của anh Định + ảnh thẻ; hình do Gemini tạo (bán thực, mềm, chỉn chu, KHÔNG chibi/trẻ con). Claude không tạo được ảnh AI; chỉ chọn, cắt, ghép, dựng chuyển động bằng ảnh có sẵn.

## Vị trí (không đổi tên/di chuyển thư mục này)
Gốc: `F:\Minh Hiền\dinh-character\`
- `manifest.md` – danh mục ảnh, ghi chú. **Đọc trước khi dùng.**
- `character-bible.md` – đặc điểm mặt, dáng, biểu cảm, trang phục từ video thật.
- `library-trong-nen\` – ảnh PNG tách nền (dùng để ghép video). `library\` – cùng tên nhưng nền kem.
- `library\cat-tu-sheet\`, `library-trong-nen\cat-tu-sheet\` – tư thế cắt từ sheet (độ phân giải thấp) và 6 hình miệng `mieng_1..6`.
- `gemini\goc\` – ảnh gốc Gemini, không sửa. Mẫu chuẩn: `mau-chuan_00.png`.
- `gemini-prompts.md`, `gemini-expressions.md` – prompt cho người dùng tạo thêm ảnh bằng Gemini.

## Tên file
`bieu-cam_NN-ten` (NN theo danh sách trong gemini-expressions.md), `tu-the_NN-ten`, `goc-nhin_NN-ten`, `mieng_N-ten`.
Có sẵn (có KÍNH, 2026-12-04): 01 bình thường (= mẫu chuẩn 00), 01b bình thường 2, 02 cười, 03 ngạc nhiên, 04 nghiêm túc, 07 cười lớn, 09 giải thích, 11 đồng ý, 12 không đồng ý, 13 lo lắng (mới), 14 nghi ngờ, 16 ý tưởng; góc 26, 27; tư thế cắt từ sheet kính ở `cat-tu-sheet` (20 chỉ tay dùng mã 17-chi-tay trong video). 05 suy nghĩ (có kính), 17 chỉ tay toàn thân (có kính). ĐÃ BỎ 06 tự hào; cảnh cần "tự hào" dùng 11 đồng ý.
CHƯA có: 08 tập trung, 10 tiếc nuối, 15 chào đón, 17 trấn an, 18 xin lỗi. Không bịa; cần biểu cảm thiếu thì đưa prompt trong gemini-expressions.md cho người dùng tạo bằng Gemini.

## Luật dùng
- Trang phục chính: blazer xám herringbone + áo cổ lọ đen + quần tây xám than + giày da đen. Mũ bảo hộ chỉ ở cảnh công trình (`tu-the_25-mu-bao-ho`).
- Khán giả là người giàu, kiến trúc sư, chủ thầu, kỹ sư: giữ nhân vật chỉn chu, biểu cảm tiết chế, không biếm hoạ.
- Không đổi khuôn mặt, không vẽ lại bằng code; nếu thiếu ảnh thì nói rõ.
- KÍNH (2026-12-04): người dùng muốn nhân vật ĐEO kính đen gọng dày. Ảnh có kính phải do người dùng tạo bằng Gemini (xem gemini-them-kinh.md trong Tiem-Y4B\out), người dùng sẽ thay thẳng vào `library\` (cùng tên file, nền kem); Claude tách nền bằng `scripts/dua-anh-nhan-vat.mjs` trong Tiem-Y4B ra `public/y4b/dinh/crop` mà không ghi vào F. Claude KHÔNG tự vẽ kính bằng code. Đến khi đủ bộ ảnh kính thì video tạm dùng ảnh cũ không kính; sheet tổng chỉ là bản tóm tắt, video dùng từng ảnh riêng trong library-trong-nen.
- Khi làm video, ưu tiên `library-trong-nen\` (PNG trong suốt), canh cùng chiều cao; hình trong `cat-tu-sheet` thấp độ phân giải, cảnh báo khi phóng to.
- Phong cách chung series: hoạt hình vector nhiều màu nét mảnh (tham chiếu @lilguyinyourphone, Cầu Rồng) – nền/phụ kiện vẽ theo phong cách này, nhân vật giữ nguyên ảnh Gemini.




