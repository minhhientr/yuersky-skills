# Yuersky video – PHONG CÁCH 2 (tranh vector màu, kiểu "Cầu Rồng") – quy tắc đã chốt với người dùng

Áp dụng cho video mới từ 2026-12-02. Phong cách 1 (giấy ô li, kỹ sư vẽ hoạt hình) đã bỏ.
Skill nhân vật: `kien-dinh-character` (đọc `F:\Minh Hiền\dinh-character\manifest.md` trước khi dùng).

## Quy trình
1. Người dùng gửi kịch bản nháp (.md/bảng: #, Lời đọc, Tranh vẽ, Nhân vật; ghi rõ dòng sản phẩm/thư mục footage dùng cho từng cảnh).
2. Claude gửi lại kịch bản chuẩn, người dùng sửa và duyệt.
3. Người dùng tự tạo giọng bằng ElevenLabs (gửi 1 file mp3 cho cả video). Claude KHÔNG nghe được âm thanh, KHÔNG học được cách đọc "Yuersky": dùng giọng ElevenLabs của người dùng cho mọi video; không dùng Google TTS nữa.
4. Claude căn hình và phụ đề theo file giọng (scripts/align.mjs: silencedetect + quy hoạch động khớp câu với quãng nghỉ, rồi gán mốc từng cảnh và từng cụm phụ đề). Đổi lời một cảnh thì cần giọng mới (file đầy đủ), không ghép nửa chừng.
5. Render, gửi video ngay trong chat (SendUserFile), nói rõ chưa nghe/chưa xem hết nếu đúng thế.
6. Không ghi gì lên ổ D và ổ F (chỉ đọc). Project dựng ở thư mục làm việc của phiên; hỏi người dùng nơi lưu lâu dài.

## Hình ảnh
- 1080x1920, 30fps, Remotion. Nền tranh vector phủ kín, nét viền mảnh (3–5px), tông màu sang (be, xanh navy, đồng, ngọc lam), KHÔNG trẻ con: khách là chủ đầu tư, kiến trúc sư, chủ thầu, kỹ sư.
- Minh họa phải sát lời thoại, đúng thứ được nói (biệt thự sang có tầng hầm, không phải nhà đơn giản; phòng bể bơi ốp đá, gỗ, đèn âm trần, gạch lát).
- Chữ nhãn trên tranh: Baloo 2, viền mảnh; từ khóa phụ đề tô vàng (#FFD93B).
- Thẻ địa điểm góc dưới: "Bể bơi tầng hầm" (không có "AI hoạt hình"). Thẻ công trình ở cảnh clip thật: "Công trình <tên>" + dấu "ĐÃ THỰC HIỆN".
- Chuyển cảnh luân phiên mờ, trượt, quét (10 frame).
- Cảnh clip thật: video nguồn thường 16:9, đặt trong khung bo góc 1020x980, quét ngang chậm, logo Yuersky phía trên, nền navy lưới. Dùng clip thật khi lời nhắc Yuerskylight/Yuersky hoặc công trình thật; càng nhiều clip công trình càng tốt nhưng mỗi cảnh một đoạn khác nhau, không lặp.

## Phụ đề
- Cỡ chữ 74px, viền 9px, tối đa 940px rộng, chia dòng cân (`text-wrap: balance`) và ràng hai từ cuối bằng khoảng trắng không ngắt để KHÔNG BAO GIỜ rớt một từ xuống dòng riêng.
- Vị trí khoảng y=1185, mỗi cụm 3–6 từ, thời điểm bám quãng nghỉ trong giọng.

## Nhân vật Mr. Kiên Định
- Dùng ảnh PNG tách nền trong `library-trong-nen` (đã cắt bỏ phần trong suốt thừa), KHÔNG vẽ lại, không đổi mặt, không thêm kính. Trang phục chính: blazer xám, áo cổ lọ đen, quần than; mũ bảo hộ chỉ ở cảnh công trình.
- Hiển thị dạng bán thân ở góc dưới (47% chiều cao thân trên, khoảng 480px cao), đổi trái phải theo cảnh, trượt vào 16 frame, dao động nhẹ ±1°. Đổi biểu cảm một lần ở khoảng 45% cảnh (cắt nhanh 3 frame, không mờ chồng vì ảnh hai tư thế khác nhau sẽ bị bóng ma).
- Biểu cảm: có sẵn 01 bình thường, 02 cười, 03 ngạc nhiên, 04 nghiêm túc, 05 suy nghĩ, 06 tự hào (chưa chắc), 07 cười lớn, 09 giải thích, 11 đồng ý, 12 không đồng ý, 14 nghi ngờ, 16 ý tưởng. Chưa có buồn/lo lắng/chào đón: dùng nghiêm túc hoặc không đồng ý, không bịa.
- Không khớp môi (chưa có hình miệng đủ dùng). Biểu cảm tiết chế, không biếm họa.

## Sound effects (đã người dùng đồng ý)
Thư viện: `C:\Users\Admin\Downloads\BASIC SFX QUẠ HD-20261118T093504Z-1-001\BASIC SFX QUẠ HD\` (đọc `HUONG-DAN-CHON-SFX.md` trong thư mục cha). Ưu tiên `Mister Horse Free SFX` (wav chất lượng cao). Video này dành cho khán giả cao cấp: KHÔNG dùng meme, anime, tiếng hét, hài; đổi số file mỗi lần để không lặp.
Bảng cue đã dùng (file trong `public/sfx`, kế hoạch trong `src/sfx.json`, mỗi cue: frame trong cảnh, tên, âm lượng):
- Chuyển cảnh: Swoosh 02/03/04 (đầu cảnh +2 frame), âm lượng 0.3.
- Nhãn chữ / thẻ hiện: Small Pop, Hollow Pop (âm lượng 0.3), đặt đúng frame nhãn hiện.
- Dấu "?": Deep Doink 02. Đèn bật sáng: Bells 1 Upward 01 hoặc Twinkle. Tiêu đề Yuerskylight: shine ding.
- Sét ở cảnh mưa: Thunder (QUẠ BASIC), cắt 70 frame; cảnh phòng tối: Dark Atmosphere nền rất nhỏ (0.07), cảnh sáng: Bright Atmosphere (0.06).
- Đồng hồ: Single Tap mỗi 12 frame (0.14). Bản vẽ vẽ nét: Hard Slide 02 Short (0.2). Dấu "ĐÃ THỰC HIỆN": Soft Cinematic Boom 17 (0.22). Vén màn cải tạo: Soft Slide Long + Soft Cinematic Boom 16 + Glittering Clink 03. Thẻ liên hệ: Bells 2 Upward 01, các dòng liên hệ: Soft Click.
- Cân bằng: giọng đỉnh khoảng -3 dB; SFX nhỏ hơn giọng khoảng 7–10 dB, nền ambience 0.06–0.07. Đặt SFX trước hình 2–5 frame nếu có thể.

## Kỹ thuật cần nhớ
- Remotion 4.0.548, `@remotion/transitions`, Baloo 2 từ `@remotion/google-fonts` (subset vietnamese). Ảnh nhân vật cắt bằng `sharp` (scripts/crop.mjs).
- Clip nguồn: nén proxy 1080p (ffmpeg, không âm thanh) trong thư mục project; không dùng bản gốc nặng. Ảnh HEIC cần chuyển sang JPG ở thư mục tạm.
- Thư mục `F:\Minh Hiền\Video sản phẩm\E` lẫn project cũ, chỉ lấy từ `E dài`, `E tròn`.
- Clip Crowne Plaza: `F:\Hannah\Yuerskylight\SUỘC\CÔNG TRÌNH - DỰ ÁN\Crowne Plaza\` (đã dùng `crowne plaza(1).mp4`; còn `(2)` và `crowne plaza.mp4`). Đây là bể bơi tầng hầm KHÁCH SẠN, lời thoại phải nhắc đúng (khách sạn, không phải nhà ở).

## Giao diện edit + storyboard (người dùng yêu cầu 2026-12-03)
- SAU MỖI VIDEO TẠM, Claude phải bàn giao: (1) video xem trong chat, (2) giao diện chỉnh sửa, (3) sheet storyboard.
- Giao diện edit = Remotion Studio chạy từ project có `src/project.json` (toàn bộ nội dung nằm trong file này: phụ đề, mốc phụ đề, biểu cảm A/B và bên đứng của anh Định, loại tranh, clip + thẻ, từng SFX, độ dài cảnh, thẻ địa điểm). `Root.tsx` dùng schema zod để Studio hiện bảng Props sửa được; `calculateMetadata` tự tính độ dài.
- Gói bàn giao đặt trong thư mục người dùng chọn (hiện: `D:\Yuerskylight-video\out\phong-cach-2\`): `1-Mo-giao-dien-edit.bat`, `2-Render-video.bat`, `HUONG-DAN.md`, `storyboard.md`, `storyboard.csv`, `video\`. Chỉ ghi vào thư mục người dùng đã chọn, không đụng chỗ khác trên D/F.
- Storyboard xuất bằng `node scripts/storyboard.mjs` (từ project.json) ra `storyboard.md` + `storyboard.csv` (UTF-8 BOM, mở Excel). Cột: # | Lời đọc | Tranh vẽ | Nhân vật (biểu cảm đầu → cuối, bên đứng) | Clip/ảnh thật | SFX | Giây. Là cùng định dạng bảng kịch bản đã thống nhất (#, Lời đọc, Tranh vẽ, Nhân vật) thêm cột clip, SFX, giây. Video sau: xuất sheet này ngay cùng lúc gửi kịch bản chuẩn để người dùng duyệt, và xuất lại khi video xong.
- Giới hạn đã báo: chữ nhãn nằm trong tranh vẽ (Lab trong Art.tsx/Art2.tsx) chưa đưa vào project.json; nên chuyển thành `labels[]` của từng cảnh ở lần sau. Studio có thể không tự ghi props về file, hướng dẫn copy JSON dán vào `src/project.json`.

## CẬP NHẬT 2026-12-03: giao diện edit = Tiệm edit nhỏ bản AI hoạt hình (thay Remotion Studio)
- Người dùng muốn giao diện edit học theo `C:\Users\Admin\Downloads\Tiem-edit-nho` (editor kiểu CapCut chạy trên máy, của Elly). Đã dựng bản riêng: `D:\Yuerskylight-video\out\Tiem-AIHH\` (mở bằng `Mo-tiem.bat`, đọc `HUONG-DAN-AIHH.md` và `skill\tiem-aihh\SKILL.md` trong đó). Gói `phong-cach-2` (Remotion Studio + project.json) là bản cũ, chỉ để tham khảo.
- Mọi thứ phải sửa được trong tiệm: phụ đề, chữ nhãn trên tranh (nhan1..4), thẻ, loại tranh, clip thật (bắt đầu từ giây, quét ngang), biểu cảm/bên đứng anh Định, từng SFX (kéo, âm lượng, thêm từ thư viện 🏛️ lấy từ BASIC SFX QUẠ HD), giọng, độ dài cảnh. Thêm thứ gì mới thì phải thành khối trên timeline hoặc thuộc tính ở bảng phải.
- Mỗi video mới: viết spec (`scripts/<tên>.spec.json`) rồi `node scripts/tao-du-an-aihh.mjs <spec> <slug>`, sau đó mở tiệm để người dùng chỉnh. Mỗi lần bàn giao: video xem trong chat + tiệm đã mở được + storyboard.
- STORYBOARD (nút 📋 hoặc `POST /p/<slug>/storyboard`) xuất `out/<slug>-storyboard.png/.md/.csv`: lưới 4 cột như ảnh mẫu người dùng gửi (giấy be, mỗi ô là khung hình thật giữa cảnh, tiêu đề cảnh, lời đọc) cộng: chữ nhãn, biểu cảm anh Định đầu→cuối, clip/ảnh thật (tên file, từ giây, thẻ), SFX, số giây. Xuất cùng lúc với kịch bản chuẩn để người dùng duyệt (bản nháp), và xuất lại sau khi video xong.
- Còn thiếu: thay hẳn hình vẽ của một cảnh (tranh là code); lời thoại đổi thì phải có giọng mới. Studio có thể không dùng nữa.

## CẬP NHẬT 2026-12-03 (lần 3): nguồn hình, kiểu chữ
- Trúc Khê: chỉ dùng HÌNH, không bao giờ có chữ "Trúc Khê" trên video, thẻ, tên khối/tên file nhìn thấy được, lời đọc, phụ đề (sếp yêu cầu). Gọi là "một dự án khách sạn cao cấp ở Hà Nội"; thẻ chữ ghi "Một dự án khách sạn cao cấp ở Hà Nội". Crowne Plaza được ghi tên. Nguồn Trúc Khê: bản nén ở `D:\Yuerskylight-video\public\proxy\chu-de-1\office-1..4.mp4` (dọc 720x1280); đã chép thành `khach-san-ha-noi-1/2/3.mp4` trong dự án. Video chủ đề 2 đan xen hai nguồn ở các cảnh clip (cảnh 4, 5, 9: nửa đầu Crowne Plaza, nửa sau khách sạn Hà Nội; cảnh 9 thẻ đổi khớp lúc đọc tên từng dự án).
- Hai kiểu chữ phải khác nhau: (1) phụ đề theo tiếng = Baloo 2 trắng viền đậm, từ khóa vàng (giữ nguyên); (2) chữ nhãn nổi bật trên tranh = thẻ kem viền vàng đồng, chữ Mali xanh đậm (`Lab` trong `src/aihh/base.tsx`). Không bao giờ để hai loại chữ trông giống nhau.
- Khi đổi lời thoại, phải gửi lại cho người dùng bản lời đầy đủ (file .txt dán vào ElevenLabs) và căn lại sau khi có giọng mới. Video xem trước với giọng cũ chỉ để duyệt hình.
- Video nguồn có thể ngang hoặc dọc: khối `AIHHClip` có thuộc tính `huong` (ngang / doc).

## CẬP NHẬT 2026-12-03 (lần 4): kịch bản bản 4, câu signature, từ ngữ, logo
- Người dùng sửa kịch bản bằng file Word có nhận xét (comment). Đọc cả nhận xét: giải nén docx, đọc word/comments.xml và vị trí neo trong document.xml (commentRangeStart/End). Gửi lại kịch bản mới (docx cùng bảng #, Lời đọc, Tranh vẽ, Nhân vật + phần "đã sửa") TRƯỚC khi dựng hình hay xuất video, rồi chờ duyệt và giọng mới.
- CÂU SIGNATURE cho mọi video: "Kiên Định sẽ cho bạn một giải pháp nhé." (người dùng đổi "đưa cho" thành "cho" ngày 2026-12-04, cả lời đọc lẫn chữ trên cảnh liên hệ) Đặt sau phần nêu vấn đề, ngay trước phần giải pháp (ở chủ đề bể bơi là đầu cảnh 4, thay câu giới thiệu Yuerskylight). Tên sản phẩm vẫn hiện trên logo/thẻ chữ.
- Từ ngữ: không dùng "dưới tầng hầm" (nghe như dưới lòng đất), dùng "trong" hoặc "ở" tầng hầm. Không dùng "nước có đẹp", dùng "không gian nội thất".
- Cảnh thời tiết: nêu rõ rét buốt giá, mưa bão, và ý bên trong vẫn bơi được, có những phút giây đẹp.
- Lời cuối: "nhận tư vấn cho dự án của bạn" (không "nhận báo giá"); thẻ liên hệ ghi "Nhận tư vấn dự án".
- LOGO Yuersky giữ nguyên bản gốc, KHÔNG thêm nền trắng bên dưới ở bất cứ cảnh nào (kể cả thẻ liên hệ). Logo Crowne Plaza bay vào ở cảnh có clip Crowne Plaza (cần file logo của người dùng).
- Thư mục để người dùng bỏ thêm clip công trình: `D:\Yuerskylight-video\out\Tiem-AIHH\public\du-an\chu-de-2\` (clip Crowne Plaza gốc ở `F:\Hannah\Yuerskylight\SUỘC\CÔNG TRÌNH - DỰ ÁN\Crowne Plaza\`).

## CẬP NHẬT 2026-12-04: logo Crowne, nhân vật chỉ tay, cảnh liên hệ mới
- Logo Crowne Plaza (tím, người dùng gửi) nằm trong `du-an/<slug>/logo-crowne-plaza.png` (vuông) và `logo-crowne-plaza-ngang.png`. Hiện như khối ảnh `AnhDan` bay vào (trượt từ phải) ở góc phải trên khung clip, chỉ trong lúc hình là Crowne Plaza (cảnh 5 và nửa đầu cảnh 9).
- Biểu cảm mới `17-chi-tay` (ảnh Gemini người dùng gửi, đã tách nền bằng flood-fill, KHÔNG xoá vùng bên trong khuôn mặt vì răng cùng màu nền). Dùng cho cảnh liên hệ.
- Cảnh liên hệ (`cta`) thiết kế lại: nền xanh navy có lưới, ô trời tỏa chùm sáng, logo Yuersky bản gốc có hào quang, tiêu đề vàng "NHẬN TƯ VẤN DỰ ÁN" (Be Vietnam Pro), dòng phụ signature, thẻ liên hệ kính mờ viền vàng có biểu tượng, anh Định chỉ tay bên phải dưới. Mọi chữ sửa được (nhan1..nhan6).
- Dấu "ĐÃ THỰC HIỆN" nằm ở góc dưới khung clip (x 600, y 1030) để không đè logo Crowne.
- Lời cảnh 9 (bản 5): nêu hai dự án bằng giọng sang: Crowne Plaza trước, sau đó dự án khách sạn cao cấp ở Hà Nội; đổi lời thì phải có giọng mới.

## 2026-12-04: thẻ liên hệ có 2 showroom
- Showroom Hà Nội: Tầng 4, toà nhà PTLAND, số 45 Chùa Vua, Hai Bà Trưng, HN. Showroom Sài Gòn: Tầng 2, toà nhà C.Space, KCX Tân Thuận, Q7, TP. HCM. Kèm 0928.525.556, info@yuerskylight.vn, Yuerskylight.vn (nhan3..nhan7 trong cảnh cta).
- Kính cho nhân vật: xem skill kien-dinh-character, người dùng tự tạo ảnh kính bằng Gemini.

## 2026-12-04: góp ý kịch bản ngay trong chat
- Người dùng muốn sửa/nhận xét kịch bản ngay trên chat: đưa kịch bản lên Claude Docs (mỗi cảnh một mục có bảng Lời đọc / Tranh vẽ / Nhân vật, chỗ bổ sung đánh dấu [MỚI]), người dùng sửa thẳng hoặc comment; đọc lại doc (read since rev) rồi cập nhật. Doc kịch bản bể bơi bản 7: https://claude.ai/artifact/Tvtekqx7TWyKgAnvn44tzE. Vẫn xuất docx kèm khi cần.

## CẬP NHẬT 2026-12-04 (lần 2): nhân vật có kính, bỏ "tự hào", chỉ dẫn cảnh 4
- Nhân vật ĐEO KÍNH đen gọng dày. Thư viện F:\Minh Hiền\dinh-character đã thay bằng ảnh kính (ảnh cũ không kính cất ở `_cu-khong-kinh`). Ảnh crop cho video ở `public/aihh/dinh/crop` (cao 1100 px): 01,02,03,04,07,09,11,12,13 (lo lắng),14,16,17-chi-tay (cắt từ sheet tư thế, nửa người, hiện cả ảnh, chỉ về bên phải nên đặt anh bên trái). 05 suy nghĩ CHƯA có bản kính. Script tách nền: `scripts/dua-anh-nhan-vat.mjs` (đọc library, không ghi vào F).
- Biểu cảm "tự hào" đã BỎ: cảnh cần tự hào dùng "đồng ý" (cảnh 9). Di trú tiệm bản 6 tự đổi.
- Cảnh 9: nửa sau (dự án khách sạn Hà Nội) dùng clip IMG_5010.MOV người dùng bỏ vào thư mục dự án (quay dọc 1080x1920 có metadata xoay, HEVC; từ giây 3.6, quét lên xuống).
- Chỉ dẫn cảnh 4(a) của người dùng: KHÔNG làm thẻ tiêu đề riêng; thẻ vị trí vẫn là "Bể bơi tầng hầm"; khi đọc "Kiên Định" hiện tag tên "Mr. Kiên Định" ngay cạnh nhân vật; có thể có chữ "giải pháp" và logo Yuersky hiện ra theo kiểu chữ nổi bật (thẻ kem viền vàng), KHÔNG gắn vào thẻ tên. (b)(c) giữ như kịch bản bản 7. Cảnh 6 người dùng đã duyệt ("ok").

- 2026-12-04 (3): đã có ảnh kính cho 05 suy nghĩ và 17 chỉ tay toàn thân (người dùng gửi qua chat, đã lưu vào F library + library-trong-nen). Mọi ảnh được tách nền rồi đưa về cùng chiều cao thân 1100 px nên ảnh gốc nhỏ (lo lắng, chỉ tay) tự phóng cho khớp đầu các biểu cảm khác. Ảnh chỉ tay chỉ lên về bên trái ảnh, nên cảnh liên hệ đặt anh bên phải.

- 2026-12-04 (4): dòng phụ cảnh liên hệ đổi thành 'Kiên Định sẽ cho bạn một giải pháp' (nhan8, sửa được trên video). Lời signature ở cảnh 4 vẫn là 'Kiên Định sẽ đưa cho bạn một giải pháp nhé' (người dùng chỉ sửa chữ ở cảnh liên hệ); hỏi nếu muốn đồng bộ.


## Nhịp và chữ trên hình (2026-12-04, người dùng yêu cầu)
- Giọng đọc tăng tốc 1,15x (atempo) trước khi căn cảnh; clip thật chạy 1,5x (tự lùi điểm bắt đầu nếu clip ngắn). Biến RATE trong scripts/tao-du-an-aihh.mjs.
- Chữ nổi bật trên hình (nhãn kem, thẻ từ khóa, dấu ĐÃ THỰC HIỆN, nhãn vật liệu) mặc định TẮT (hienChu=false, HIEN_CHU=1 để bật). Chỉ giữ phụ đề giọng, thẻ địa điểm/dự án và tag tên Mr. Kiên Định.
- Khung clip thật lớn 1050x1105; scene 10 giữ hình vẽ, ảnh phối cảnh chỉ dùng ở cảnh bản vẽ.

- Chữ giữ lại (bản 8): nhãn kem 'rét buốt, mưa bão', 'nhịp sinh học', hai thẻ từ khóa cảnh 9, dấu ĐÃ THỰC HIỆN, số −5°. Khung clip cao 1215, nhân vật 1.25x. Cảnh 10 giữ hình vẽ.

- Khung an toàn TikTok (1080x1920): nội dung chính trong x 52-1029, y 247-1630; cột nút phải (y>862) chỉ tới x 889. Thẻ 'Bể bơi tầng hầm' ở góc trên trái (56,262). Khung clip x52 y305 976x1115, logo AI hoạt hình trên khung.

