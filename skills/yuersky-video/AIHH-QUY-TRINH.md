# AI hoạt hình – Quy trình làm video "Kiên Định" (bản tổng hợp chốt, 2026-12-04)

Dùng khi người dùng nói kiểu: "làm video AI hoạt hình", "chủ đề N", gửi kèm KỊCH BẢN (và có thể video/clip/ảnh/giọng). Đọc file này TRƯỚC, rồi làm theo, không hỏi lại những thứ đã cố định bên dưới. Chi tiết lịch sử nằm ở STYLE2.md (cùng thư mục).

## 0. Nơi để mọi thứ (cố định)
- Project dựng sẵn, chạy được: `D:\Yuerskylight-video\out\Tiem-AIHH\` (có node_modules). Làm việc TRONG thư mục này (hoặc chép sang thư mục tạm của phiên rồi đồng bộ lại bằng robocopy: `src`, `tiem`, `scripts`, `public\aihh`, `du-an\<slug>`, `public\du-an\<slug>`, `out`). Không ghi chỗ khác trên D, không đụng ổ F (chỉ đọc).
- Dữ liệu video: `du-an\<slug>\du-lieu.json` (sinh từ spec) + media `public\du-an\<slug>\`. Mỗi video mới = slug mới (vd `chu-de-3-ban1`), KHÔNG ghi đè dự án người dùng đã sửa trong Tiệm.
- Spec nguồn: `scripts\<tên>.spec.json`. Dựng: `node scripts/tao-du-an-aihh.mjs scripts/<spec>.json <slug>`. Mẫu hoàn chỉnh: `scripts\chu-de-2-ban8.spec.json` (Bể bơi bản 8, 12 cảnh).
- Render: viết props `{"data": <du-lieu.json>}` ra `.cache\props-<slug>.json`, rồi `node node_modules\@remotion\cli\remotion-cli.js render src/index.ts Video out/<slug>.mp4 --props=.cache/props-<slug>.json --codec=h264 --crf=18 --audio-bitrate=320k` (~3 phút, chạy nền). Xem nhanh: thêm `--frames=a-b --scale=0.6 --muted`.
- Tiệm edit: `Mo-tiem.bat` (port đổi bằng env PORT, KHONG_MO=1 để không mở trình duyệt). Storyboard: POST `/p/<slug>/storyboard` → `out\<slug>-storyboard.png/.md/.csv`.
- Logo kênh: `D:\Yuerskylight-video\out\logo-kien-dinh-A-avatar.png/.svg` (anh Định trong vòng tròn trời + chữ KIÊN ĐỊNH).

## 1. Những thứ CỐ ĐỊNH mọi video (người dùng đã chốt)
**Nhân vật Mr. Kiên Định**: dùng ảnh thật đã tách nền, KHÔNG vẽ lại. Đeo kính đen gọng dày, blazer xám, áo cổ lọ đen. Thư viện `F:\Minh Hiền\dinh-character` (skill `kien-dinh-character`); ảnh crop sẵn `public\aihh\dinh\crop\bieu-cam_*.png` (01 bình thường, 02 cười, 03 ngạc nhiên, 04 nghiêm túc, 05 suy nghĩ, 07 cười lớn, 09 giải thích, 11 đồng ý, 12 không đồng ý, 13 lo lắng, 14 nghi ngờ, 16 ý tưởng, 17 chỉ tay; KHÔNG có "tự hào", dùng "đồng ý"). Bán thân ở góc dưới, phóng 1,25x (`DINH_CO`), đứng cạnh phải/trái xen kẽ, trượt vào, đổi biểu cảm 1 lần giữa cảnh (cắt nhanh, không mờ chồng), dịch vào trong để không đè cột nút TikTok bên phải. Cảnh liên hệ: anh đứng phải, tư thế chỉ tay (17).

**Câu signature**: "Kiên Định sẽ cho bạn một giải pháp nhé." đặt sau phần nêu vấn đề, ngay trước phần giới thiệu giải pháp (bản người dùng đã sửa, không có chữ "đưa").

**Màn hình liên hệ cuối (cảnh `cta`) – LUÔN GIỐNG NHAU, không thay đổi (bản chốt 2026-12-07)**: art `cta` được ghi đè bằng `ArtCtaC3` (`src/aihh/Art3.tsx`): nền trời xanh nhạt, logo Yuersky nhỏ phía trên (top 262), box navy viền vàng nhạt đổ bóng giữa khung (top 520) chỉ có HAI câu: "Liên hệ ngay / để nhận tư vấn dự án" (chữ trắng đậm to) và "Kiên Định sẽ cho bạn một giải pháp" (vàng nhạt), ngăn bằng đường kẻ vàng. KHÔNG còn địa chỉ/điện thoại/email. Anh Định phóng 1,9x (spec cảnh cuối `"dinhCo": 1.9`, tư thế chỉ tay 17, bên phải) – đầu ở khoảng giữa khung hình.
Lời đọc cuối (KHÔNG nhắc Yuersky): "Liên hệ ngay để nhận tư vấn dự án của bạn. Kiên Định sẽ cho bạn một giải pháp nhé." Phụ đề cảnh cuối chia: "Liên hệ ngay *để nhận tư vấn*" / "cho dự án của bạn." / "*Kiên Định* sẽ cho bạn một *giải pháp* nhé.". Cảnh này dựng từ `art: "cta"` trong spec; chỉ sửa nếu người dùng yêu cầu.

**Giọng**: người dùng tạo bằng ElevenLabs (Claude KHÔNG nghe được, không học được cách đọc "Yuersky", không dùng TTS khác). Giọng sửa lẻ gửi dưới dạng đoạn mp3 riêng → ghép vào file đầy đủ (atrim/concat, khớp âm lượng). Giọng chạy 1,15x (atempo=1.15) trước khi căn cảnh.

**Phong cách edit** (đã chốt, giữ cho mọi video):
- 1080x1920, 30fps, tranh vector màu sang (không trẻ con), nét 3–5px, khách là chủ đầu tư/kiến trúc sư. Minh họa phải sát đúng lời.
- Phụ đề: Baloo 2 trắng viền đậm, từ khóa vàng #FFD93B, không rớt 1 từ xuống dòng, ở y≈960 (cảnh clip) / 1030 (cảnh tranh), tránh đè đầu anh Định.
- Chữ nổi bật trên tranh MẶC ĐỊNH TẮT (nhãn kem Mali viền vàng, thẻ từ khóa, nhãn vật liệu). Chỉ giữ: phụ đề, thẻ địa điểm "Bể bơi tầng hầm" (góc TRÊN trái, 56,262), thẻ công trình ở cảnh clip, dấu "ĐÃ THỰC HIỆN", cùng nhãn người dùng đã yêu cầu giữ (bản 8: "rét buốt, mưa bão", "nhịp sinh học", số −5°, hộp "MẶT CẮT"). Chữ muốn giữ → cấu hình `KEEP` trong tao-du-an-aihh.mjs hoặc `giuNhan`.
- Thẻ công trình đồng bộ: "Công trình Crowne Plaza" và "Dự án Khách sạn cao cấp tại Hà Nội" ở mọi cảnh clip. Logo Crowne bay vào dưới thẻ, góc phải trên khung. Dấu "ĐÃ THỰC HIỆN" nằm góc dưới bên phải, sát viền khung, không che công trình.
- Clip thật dùng khi nhắc Yuerskylight hoặc công trình thật; chạy 1,5x (tự lùi điểm bắt đầu nếu clip ngắn); mỗi cảnh một đoạn khác nhau; khung clip x52 y305 rộng 976 cao 1115, logo AI hoạt hình phía trên khung; quay dọc/ngang chọn bằng `huong`.
- KHUNG AN TOÀN TIKTOK: nội dung chính trong x 52–1029, y 247–1630; cột nút phải (y>862) chỉ tới x 889. Nền tràn viền được; chữ, thẻ, mặt anh Định không được ra ngoài.
- Chuyển cảnh 10 frame luân phiên mờ/trượt/quét.
- Sound effect: gọn, mỗi cảnh 1–2 điểm nhấn, nhỏ (0,16–0,28 so với giọng 1,0), swoosh rất nhẹ mỗi lần chuyển cảnh; thư viện sẵn `public\sfx\aihh` (kế hoạch trong `PLAN`/`SEGSFX` của tao-du-an-aihh.mjs). Không meme/hét/hài. Nhạc nền: chỉ thêm khi người dùng gửi bài (nhạc sang trọng nội thất, nhỏ 8–12%, hạ khi có giọng).

**Quy tắc nội dung/từ ngữ**
- Chỉ nêu lợi ích, KHÔNG số liệu kỹ thuật hay lời hứa tự bịa. Chủ đề được phép: ánh sáng như bầu trời, tầng hầm/phòng không cửa sổ, sức khỏe & nhịp sinh học, thẩm mỹ & tích hợp kiến trúc.
- Nói "trong/ở tầng hầm", KHÔNG "dưới tầng hầm". Tránh các câu người dùng đã loại: "không khoe mình", "hòa vào trần", "đáng sống nhất", "đưa cho bạn".
- Tuyệt đối KHÔNG chữ "Trúc Khê" trên video/thẻ/tên khối nhìn thấy được; gọi là "dự án khách sạn cao cấp ở Hà Nội". Crowne Plaza được ghi tên (là khách sạn, không phải nhà ở).
- Đổi lời thoại → gửi lại bản lời đầy đủ (.txt dán ElevenLabs) và chờ giọng mới; video xem trước bằng giọng cũ chỉ để duyệt hình.

## 2. Quy trình mỗi video
1. Nhận kịch bản (bảng #, Lời đọc, Tranh vẽ, Nhân vật) + clip/ảnh/giọng người dùng gửi. Clip nguồn: thư mục người dùng chỉ (vd Crowne Plaza ở `F:\Hannah\Yuerskylight\SUỘC\CÔNG TRÌNH - DỰ ÁN\`; dòng sản phẩm ở `F:\Minh Hiền\Video sản phẩm`, `F:\Minh Hiền\Ảnh sản phẩm`). Chép (không sửa gốc) vào `public\du-an\<slug>\`.
2. Gửi lại kịch bản chuẩn, ưu tiên lên **Claude Docs** (mỗi cảnh một mục: Lời đọc / Tranh vẽ / Nhân vật, chỗ mới đánh dấu [MỚI]) hoặc docx; người dùng sửa/comment; đọc lại rồi cập nhật. KHÔNG dựng hình trước khi người dùng duyệt lời. Người dùng có thể sửa bằng Word có comment: giải nén docx đọc `comments.xml`.
3. Có giọng ElevenLabs: tăng 1,15x; căn cảnh/phụ đề bằng `node scripts/can-giong.mjs <spec-vào> <giong.mp3> <spec-ra>` (silencedetect −38 dB + quy hoạch động; biến môi trường `BON`, `PINS="cảnh:giây,..."` để ghim ranh giới câu khi căn sai).
4. Viết spec cảnh (art, caps, faceA/faceB, side, clip, pills…) theo mẫu ban8; cảnh mới cần minh họa mới thì thêm vào `src/aihh/Art.tsx`/`Art2.tsx` (+ `labels.json`, `ARTS` ở kit.tsx). Cảnh cuối luôn `cta`.
5. Dựng dự án, render, TỰ KIỂM TRA bằng khung hình (ffmpeg lấy vài khung ghép lại, vẽ khung an toàn nếu cần): chữ đè nhau, phụ đề đè đầu anh Định, thẻ/logo che nhau, chữ ngoài vùng an toàn.
6. Bàn giao mỗi lần: (a) video nhỏ 720p (~10 MB, giới hạn gửi 30 MB) gửi bằng SendUserFile + nói rõ "chưa nghe/chưa xem hết" nếu đúng thế, (b) bản 1080p lưu `D:\Yuerskylight-video\out\Tiem-AIHH\out\<slug>.mp4` và nói đường dẫn, (c) storyboard khi người dùng cần (gửi cùng kịch bản chuẩn để duyệt và sau khi xong), (d) Tiệm edit mở được. Sửa theo góp ý: chỉ sửa đúng điều được nêu, render lại, gửi lại.

## 3. Việc hay gặp
- Người dùng chốt bằng từng đợt ngắn ("bỏ cái này", "kéo ra ngoài viền"): làm đúng nguyên văn, kiểm tra khung hình, rồi báo gọn các thay đổi.
- Nếu ảnh hiện ra sai/trống (clip không đủ dài, cảnh bị cắt) thì sửa chứ không báo là xong.
- Báo cáo trung thực: không nghe được âm thanh nên không xác nhận được cách đọc "Yuersky" hay độ hợp của SFX/nhạc.
- Việc ngoài video (kênh TikTok): logo kênh, tần suất đăng (4 video/tuần T2–T7, xen kẽ hoạt hình và người thật, nghiêng hoạt hình giai đoạn đầu, sau 6–8 tuần ổn thì tăng lên 5) đã tư vấn trong chat; chỉ nhắc lại nếu người dùng hỏi.
- Việc còn tồn: storyboard bản 8 chưa tạo lại sau các thay đổi cuối; làm khi người dùng cần.


## Bổ sung (bản 9–10, 2026-12-07) – tư duy "đèn Yuersky là nhân vật chính"
- Mọi cảnh có vẽ đèn: tấm đèn (`Panel` trong `Art3.tsx`) phải LỚN, là trung tâm. `PoolRoom` (Art.tsx) tự vẽ Panel rộng 940; trần cao 700 → Panel y370–660, h290; trần thấp (clock) dùng skyY/skyH. Cảnh "trước" (phòng tối, bóng đèn) giữ nguyên. Mặt cắt biệt thự (`House`) có dải đèn to ở trần tầng hầm.
- Cảnh mưa bão (`ArtStorm2`): bầu trời bão chỉ ở dải trên (y<340, cắt bằng clipPath), ngăn với phòng bằng mép mái sáng; KHÔNG mây/thanh đen đè lên phòng; nhiệt kế nhỏ góc phải; đèn Yuersky nằm trọn trong phòng.
- Cảnh giải pháp "Kiên Định sẽ cho bạn một giải pháp nhé / Đó là Yuersky": art `wowS3` (Art3.tsx; hằng `B3` = nhịp tối, `REV` = lúc logo bật ra). Cách làm: (1) chèn ~1,3 s lặng vào file giọng đã tăng tốc, tại giữa quãng lặng cuối cảnh 3 (ffmpeg atrim + anullsrc + concat); (2) chạy can-giong; (3) trong spec cảnh 4: `art:"wowS3"`, `hold` = khung nhịp tối (≈30), `capStarts[0]` = khung giọng bắt đầu đọc lại sau lặng (khoảng 33), `capStarts[1]` ≈ +25 sau đó; `segs`: seg0 `wowS3` capTo 3, seg1 solB capFrom 3 với `shift: 22` để GIỮ cảnh logo đến hết câu "Đó là Yuersky, hệ thống bầu trời nhân tạo" (người dùng yêu cầu không cắt sớm); (4) chỉnh `REV` ≈ khung cap "Đó là Yuersky" (≈80), `B3` = `hold`. SFX trong PLAN.wowS3: swoosh3 → boom → bells2. Anh Định và thẻ địa điểm chỉ vào sau `hold`.
- Hỗ trợ trong tao-du-an-aihh.mjs: `hold` (cảnh), `dinhCo` (cảnh, phóng nhân vật), `segs[i].shift` (dời ranh giới seg), art `wowS3`.

## Quy trình giọng ElevenLabs mới (đã chạy ở bản 10)
1. Người dùng gửi mp3 (đường dẫn Downloads). Tăng tốc `ffmpeg -af atempo=1.15 -b:a 192k`; nếu người dùng nói vẫn chậm thì 1.2–1.25.
2. Chạy can-giong thử, so tỉ lệ ranh giới cảnh với bản cũ; nếu một ranh giới lệch (cảnh ngắn) thì xem danh sách quãng lặng (`silencedetect`) rồi ghim bằng `PINS="chỉ-số-câu:giây"` (chỉ số câu 0-based đếm câu kết thúc bằng . ? ! trong caps; bản 10: `12:50.43`).
3. Chèn lặng cho cảnh wow (xem trên) trước khi chạy can-giong chính thức; sau can-giong chỉnh tay capStarts cảnh 4.
4. Cảnh cuối phải khớp caps mới; cập nhật caps trước khi chạy can-giong.
5. Slug mới (`chu-de-N-banM`), copy `public\du-an\<cũ>` sang mới, đặt file giọng vào đó, `tao-du-an-aihh.mjs`, ghi props, XOÁ file still/mp4 cũ trước khi render (Remotion bỏ qua file đã tồn tại, in "○"), render, ffmpeg 720p, SendUserFile, báo đường dẫn 1080p.

## Mẫu chuẩn hiện tại
Spec hoàn chỉnh mới nhất: `scripts\chu-de-2-ban10.spec.json` (12 cảnh, ~85 s, giọng `giong-ban10.mp3`). Khi làm chủ đề mới: sao chép mẫu này, thay lời/art/clip, giữ cảnh wow + cảnh liên hệ cố định. Lời đọc bản 10: `out\loi-doc-ban9.txt` (đoạn cuối đã cập nhật).

## Gọi trong chat mới
Người dùng chỉ cần nói: "làm video AI hoạt hình chủ đề N" + dán kịch bản (+ clip/giọng nếu có). Việc đầu tiên: đọc file này và STYLE2.md; kiểm tra `Test-Path D:\Yuerskylight-video\out\Tiem-AIHH`; làm tiếp quy trình mục 2 mà không hỏi lại các điều đã chốt. Nếu chưa có giọng: gửi kịch bản chuẩn + file lời đọc .txt (mỗi đoạn một cảnh) để người dùng tạo giọng ElevenLabs.


## Prompt tạo kịch bản
File PROMPT-KICH-BAN.md (cùng thư mục skill): người dùng dán prompt + nháp chủ đề vào chat để Claude viết kịch bản 12 cảnh sáng tạo/viral đúng luật. Khi người dùng đưa nháp chủ đề kiểu này, làm theo file đó rồi chờ duyệt.

## Bổ sung 2026-12-07 (chủ đề 2 "Vườn cây tầng hầm"; đã đồng bộ vào CLAUDE.md mục 10 của dự án marketing)
- **Tên gọi: "Yuerskylight"** (chữ trên hình, thẻ, nhãn) và lời đọc "Yu-er-sky-light", thay mọi chỗ trước đây viết "Yuersky" / "Yu-er-sky". Khi dựng video mới phải đổi cả chữ trong art (cta, wow, logo) cho khớp; file logo ghi "YUER Sky light" giữ nguyên là logo.
- Cảnh liên hệ cuối: lời đọc vẫn KHÔNG nhắc tên thương hiệu (giữ như mục 1).
- **Câu "ánh sáng dịu nhẹ hỗ trợ nhịp sinh học, giúp cả cây lẫn con người thư thái"** được Hiền chốt dùng (ngoại lệ duy nhất trong CLAUDE.md mục 5). Các claim sức khoẻ khác vẫn cấm.
- Hiền xác nhận dùng: "ánh sáng tự điều chỉnh theo ngày", "mang cả bầu trời thật vào đây" (câu hỏi mở trước khi giới thiệu hệ thống bầu trời nhân tạo).
- Câu "bước sóng phù hợp giúp cây quang hợp và phát triển khỏe mạnh": đã có ảnh quang phổ (07/12, `content/Y4B/quang-pho-yuerskylight.webp` trong dự án marketing). Hiền chốt dùng câu: "Dưới khoảng trời ấy, lá cây có thứ nó cần. Ánh sáng giàu xanh lam và đỏ, hai màu lá hấp thụ mạnh để quang hợp, giúp cây phát triển khỏe mạnh, chứ không chỉ đẹp trong mắt người." Hiền chịu trách nhiệm căn cứ. KHÔNG nói "giống mặt trời" (phổ khác mặt trời). Khi chèn biểu đồ vào video: chỉ nửa Yuerskylight, tô nổi hai dải xanh lam và đỏ, không hiện số trục, không hiện nửa "Mặt trời".
- Cảnh "đã có mặt tại một số dự án chúng tôi thực hiện": 5 clip thật của 5 dự án, mỗi clip khoảng 2–2,5 giây, dấu "ĐÃ THỰC HIỆN"; không ghi tên dự án trừ khi thuộc danh sách khách sạn đã duyệt; cảnh dài khoảng 14–16 giây. Lời: "Bầu trời Yu-er-sky-light đã có mặt tại một số dự án chúng tôi thực hiện…".
- Kịch bản chuẩn video 2 (V3) ở `content/Y4B/Y4B_02_VUON_CAY_TANG_HAM_KICH_BAN_V3.md`, lời đọc `Y4B_02_LOI_DOC_V3.txt` trong thư mục dự án marketing (`D:\Marketing AI Agent\marketing_ai_agent_team\marketing_ai_agent_team`). Mọi video Y4B tiếp theo: viết lời theo CLAUDE.md mục 10, gửi Hiền duyệt lời trước khi tạo giọng.

### Cập nhật 2026-12-08 (video 2 Vườn cây tầng hầm)
- Biểu đồ quang phổ dùng ảnh 3 ô (LED thông thường - Yuerskylight - Mặt trời, 6000K): che tiêu đề và số trục, nhãn tiếng Việt; bỏ ý đỉnh đỏ riêng. Câu cảnh 8 theo V4 (Hiền duyệt so sánh đèn thông thường, dùng 'gần như ánh nắng trời'). Lời đọc chuẩn: content/Y4B/Y4B_02_LOI_DOC_V4.txt.

> **CẬP NHẬT 2026-12-10 (ưu tiên hơn các mục cũ):** chuẩn thiết kế mới (nền trời xanh clip thật, cảnh liên hệ K2c không logo, Định to, khung video trám trong cảnh minh họa, biển lý do, chú thích, ảnh bìa, giọng 1.1x, clip không trùng) nằm ở **NANG-CAP-THIET-KE-2026-12-09.md** (cùng thư mục): đọc trước khi làm video mới. Video cũ: chỉ thêm khóa mới, KHÔNG sửa đè.


## BỔ SUNG 2026-12-10 (video chủ đề 4 "Ga tàu điện ngầm", Art6) – đọc trước khi làm video mới
**A. Hình minh họa PHẢI LUÔN CHUYỂN ĐỘNG và kéo đủ dài theo lời (người dùng phàn nàn bản đầu quá tĩnh/ngắn):**
- Không để cảnh nào đứng yên khi lời còn đọc: tàu chạy vào ga – mở cửa – đón khách – chạy đi, người đi lại/đứng xem điện thoại/ngẩng nhìn trời, thang cuốn chạy, mây trôi, bụi sáng, đồng hồ quay, số đếm tăng (67 tỷ USD, 1.541 km, 250 nghìn), đường ray cuộn, máy quay đẩy nhẹ (zoom/pan) suốt cảnh. Cảnh nhiều ý (cảnh 5 ba nhà ga) chia đều nhiều ảnh trong cùng cửa sổ thời gian, mỗi ảnh Ken Burns + vệt sáng quét + trượt vào/ra.
- Mỗi cụm phụ đề quan trọng nên có một "nhịp hình" riêng (dùng `sc.moc[i]` = khung bắt đầu cụm i): hiện nhãn, đổi pha, chuyển sắc, highlight trần/đèn… Không dồn mọi thứ vào 1–2 s đầu rồi đứng im.
- Thư viện dùng lại được (file `src/aihh/Art6.tsx`, dự án Tiem-AIHH): `Walker` (người có chân tay đi/đứng/phone/watch/up), `Station` (sân ga phối cảnh 1 điểm tụ: tàu chu kỳ 360 khung, cửa mở, khách lên xuống, thang cuốn, bảng điện tử, đèn trắng chập chờn / tấm trời xanh, chói-tối, bụi sáng), `Section` (mặt cắt ga sâu: xe trên mặt đất, giếng thang, tàu chạy trong hang, tia sáng hạt, dấu ?), `VNMap` (bản đồ VN + tàu chạy tuyến), `Shot` (ảnh trong thẻ: pan/zoom + vệt sáng), `Clock`, `camT` (máy quay). Chủ đề ga/hầm/tàu khác: copy các thành phần này, không vẽ lại từ đầu. Vẽ kiểu vector nét 3–5px, màu sang như cũ.
**B. Giọng / căn cảnh (bài học từ lỗi căn sai khiến video "bị nhanh"):**
- Người dùng có thể gửi giọng dạng .mp4: `ffmpeg -i x.mp4 -vn -c:a libmp3lame -b:a 192k`. Vẫn tăng 1,15x (`atempo=1.15`) nếu chưa nói khác (nói rõ cho người dùng là đã tăng 1,15x).
- Cảnh wow cần ~1,3 s lặng tại quãng lặng giữa câu hỏi mở và "Kiên Định sẽ cho bạn một giải pháp nhé": cắt `atrim` tại thời điểm quãng lặng, chèn `anullsrc`, concat. Nếu câu hỏi mở ("Nhưng chuyện gì sẽ xảy ra… ?") nằm CÙNG cảnh với câu signature thì TÁCH thành 2 cảnh spec (7a câu hỏi, 7b wow) vì cảnh wow phải bắt đầu bằng nhịp tối.
- Sau can-giong LUÔN kiểm tra "giây/ký tự" mỗi cảnh (lời/độ dài cảnh): bình thường 0,04–0,065; cảnh nào lệch hẳn (vd 0,039 hoặc 0,064) nghĩa là ranh giới câu bị gán lệch một câu. Sửa bằng `D1=0.12 PINS="chỉ-số-câu:giây"` (chỉ số 0-based, giây là điểm giữa quãng lặng, nhớ ngưỡng `NOISE=-32 D1 D2=0.1`). can-giong có thể trùng mốc (capStarts lặp) ở cảnh nhiều câu ngắn: tự sửa tay theo danh sách `silencedetect d=0.08`.
- Đổi lời (bỏ một câu) → cắt `caps` của cảnh tương ứng trong spec, chạy lại can-giong với giọng mới; các cảnh trước chỗ bị bỏ giữ mốc cũ.
**C. Dự án/slug:** file giọng và ảnh phải nằm trong `public/du-an/<slug>/` đúng slug dùng để dựng (generator đọc giọng ở đó); art có ảnh dùng hằng `SLUG` trong Art6.tsx. Ảnh người dùng để ở `public/du-an/chu-de-N/` (đánh số = công trình thật; ảnh có tên thành phố = công trình nước ngoài): chép sang thư mục slug với tên ASCII, bỏ file .htm/không phải ảnh, không dùng ảnh bản quyền ngoài khi người dùng chưa cung cấp (người dùng cung cấp thì dùng, ghi nhãn thành phố/ga, "bản thiết kế" nếu là phối cảnh).
**D. Cảnh cuối:** dùng `"cta":"K2cNL"` + `"dinhCo":1.75` (K2c không logo; bản mới nhất 2026-12-10). Cảnh "công trình thật" bằng ảnh: dấu ĐÃ THỰC HIỆN nhưng NÓI với người dùng nếu ảnh trông như phối cảnh 3D.
**E. Kỹ thuật/Windows:** (1) Cảnh báo "Version mismatch" của Remotion chỉ là cảnh báo; lỗi thật nằm ở dòng `ERROR`/`Module build failed` (lọc bằng Select-String). (2) PowerShell: `` `n `` trong chuỗi dấu nháy đơn KHÔNG xuống dòng; khi sửa code bằng Replace nhớ dùng chuỗi nháy kép hoặc here-string. (3) Dựng xem nhanh bằng `render ... --scale=0.4 --muted --crf=30` (~1–2 phút) rồi ghép khung `ffmpeg -ss t -frames:v 1` thành tile để duyệt; chỉ render 1080p khi đã ổn. (4) Giữ bản cũ: đổi tên mp4/du-lieu/spec thành `-ban1` trước khi ghi đè. (5) Thư mục làm việc của phiên có thể đổi; mỗi lệnh PowerShell nên `cd` về Tiem-AIHH.
**F. Spec chủ đề 4 (mẫu cho video có ảnh + hoạt cảnh):** `scripts\chu-de-4-ga-ngam-b2.spec.json`, tạo bởi `scripts\mk-cd4ga.mjs`; art mới đăng ký ở `kit.tsx` (`...ARTS6`), nhạc nền SFX theo art ở `PLAN` trong tao-du-an-aihh.mjs.

**G. (2026-12-10, sau phản hồi bản 7) Cảnh wow / nhịp tối:** trong nhịp `hold` của cảnh `wow*` (và khoảng chuyển cảnh trước đó) KHÔNG được có Kiên Định và KHÔNG có thẻ địa điểm. tao-du-an-aihh.mjs đã xử lý: Định cảnh wow bắt đầu ở `a+hold`; cảnh liền trước bị cắt Định + thẻ sớm (`EC = TR+2`). Khi sửa generator không được làm mất hành vi này; sau khi dựng luôn xem khung hình quanh chỗ chuyển vào cảnh wow.
**H. Quy ước hình đã chốt cho chủ đề ga ngầm:** nền xanh trời thuần (không mặt trời/tia nắng), trừ cảnh "công trình đã thực hiện" dùng nền tia nắng + logo Yuersky (ClipSky, logo.png). Không dùng nhãn "minh họa ý tưởng"; nhãn nguồn dùng thẻ Ghi góc phải trên. Ảnh công trình thật phải thấy rõ khung trời Yuersky và cắt bỏ phần đáy ảnh có nhãn chữ (crop ~88,5% chiều cao). Không ghi "Bản thiết kế" lên ảnh nước ngoài. Khung sân ga phóng to sát mép (scale 1.08).

## I. Khung hình minh họa (2026-12-11)
- Mọi khung minh họa (ga, mặt cắt, ảnh, bản đồ, sảnh/lối đi/thương mại, ký ức) kéo dài từ y≈330 xuống y≈1270 (sát đầu Kiên Định), rộng ~1040. Nội dung quan trọng chỉ đặt trong y 340-1060; vùng y 1090-1270 là nền (sàn, đất, bản đồ) vì phụ đề nằm đè lên đó.
- Station: RH=900, người đặt qua fy(); ảnh trong khung dùng blur-fill (contain) để không cắt mất; chip/chấm báo ảnh đặt ở góc trên khung, không đặt dưới đáy.

