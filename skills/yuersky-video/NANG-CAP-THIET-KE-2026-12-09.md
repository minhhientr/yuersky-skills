# Chuẩn thiết kế mới (cập nhật 2026-12-10, từ video Chủ đề 3 "Vườn cây tầng hầm") – ƯU TIÊN HƠN các mục cũ

Project dùng chung: `D:\Yuerskylight-video\out\Tiem-AIHH`. Mẫu chuẩn hiện tại: `chu-de-3-ban7` (spec sinh bởi `scripts/mk-ban7.mjs` + `scripts/gen-cd3c.mjs`; bản render cuối `out/chu-de-3-ban25.mp4`).

## A. Video MỚI (chủ đề 4 trở đi): mặc định dùng bộ thiết kế này
1. **Nền clip công trình thật = TRỜI XANH tươi** (không còn nền navy ô lưới): `"nen":"troi"` ở scene `clipA/B/C` → `ClipSky` (`Art2.tsx`): gradient xanh trời, tia nắng mềm, mây trôi, **logo YUERSky to 320px**, khung clip viền trắng dày + vầng sáng, không át clip.
2. **Cảnh liên hệ cuối = K2c KHÔNG LOGO**: `"cta":"K2cNL"`, `"dinhCo":1.75`, `"side":"right"`. Thẻ navy "Liên hệ ngay để nhận tư vấn dự án của bạn" + bong bóng trắng "TÔI LÀ / Kiên Định / sẽ cho bạn một giải pháp nhé" (`ArtCtaK2cNL`, art `ctaKNL`). Phần đầu khung để trống (tránh vùng giao diện TikTok). Bản có logo: `"cta":"K2c"` (art `ctaK`).
3. **Anh Định TO hơn**: cảnh liên hệ cuối `dinhCo 1.75`; cảnh minh họa dùng cỡ chuẩn của generator; chỉ thu nhỏ (`dinhCo ~1.0` + `dinhXr:1010`, sát mép phải) khi phải chừa chỗ cho khung video nhỏ. Không để Định che chữ chú thích/khung.
4. **Khung video nhỏ (trám) trong cảnh minh họa** để minh họa đúng lời: khung trắng bo tròn + nhãn vàng (B2, `Mini11`) hoặc thẻ trắng + thanh bước sáng theo lời (V4, `MiniFrame`). Đặt dưới phụ đề, phía Định không đứng; video chạy liền mạch đủ các bước như lời nói (cắt khớp mốc phụ đề bằng `scripts/retime-4sac.mjs`), pop-in từ đúng cụm nhắc tới và **giữ đến hết cảnh** (không biến mất sớm).
5. **Cảnh minh họa / biển nhấn ý kéo dài**: biển lý do (`Reason`: huy hiệu số + cụm chính ngắn, KHÔNG chữ "LÝ DO", chữ tự co không tràn khung) hiện trước khi nói và **giữ đến khi nói hết lý do**; clip trám thật chạy đủ dài, không giật.
6. **Chú thích dưới khung clip** (cảnh clipC): `s.note` (+`noteX/noteY/noteW/noteCo`), kiểu `kieu:"ghi chú"` của `AIHHThe`: thẻ trắng bo góc, chữ navy, tối đa 2 dòng căn đều hai mép (ngắt dòng bằng `|`), đặt ô góc phải dưới, KHÔNG che mặt Định.
7. **Clip công trình thật**: mỗi clip nguồn dùng đúng MỘT lần trong cả video; điểm chuyển clip trùng đầu cụm phụ đề (`capStarts`); chuyển HEVC → H.264 (`-pix_fmt yuv420p -crf 14 -g 10 -r 30 -an`) vào `public/du-an/<slug>/`; clip vuông dùng `"huong":"vuong"`. Env khi sinh: `RMIN=0.6`, `RATE=1.25`.
8. **Giọng**: file ElevenLabs người dùng gửi, tốc độ **1.1** (`silenceremove=stop_periods=-1:stop_duration=0.28:stop_silence=0.17:stop_threshold=-40dB,atempo=1.1`), chèn 1,2 s lặng trước câu mời "Kiên Định sẽ cho bạn…", căn bằng `scripts/can-giong2.mjs <pre> <giọng> <spec-ra>`. Claude không nghe được giọng: luôn báo "chỉ kiểm tra khung hình".
9. **Ảnh bìa**: mẫu `ArtThumbVuon` (`Art4.tsx`, art `thumbV`): giữ bố cục bìa bể bơi (logo, tiêu đề 2 dòng trắng/vàng, mặt trời, nhà + tầng hầm cắt ngang, Định chỉ tay), thay phần tầng hầm bằng minh họa của chủ đề mới (vườn: cây xanh cao, tán dày). Làm demo cho người dùng duyệt.
10. **Quy trình duyệt**: mọi thiết kế mới → gửi 3–5 bản demo cho người dùng chọn TRƯỚC khi áp; render 720p gửi bằng SendUserFile, bản 1080 giữ ở `out/`.

## B. Video CŨ (chủ đề 2 bể bơi, ban10 trở về trước): KHÔNG sửa đè
- Thiết kế mới là THÊM khóa mới (art mới / cờ spec mới); tuyệt đối không sửa nội dung component cũ (`ClipBg`, `ArtCtaC3`, `ARTS1..3`).
- Làm bản mới = copy spec (vd `chu-de-2-ban11.spec.json`) + copy `public/du-an/<bản cũ>`; không ghi đè bản cũ.
- Sau khi sửa `src/aihh/*`, render 1 still video cũ (`--props=.cache/props-old.json`) để chắc cảnh cũ chưa đổi.
- Khi cập nhật video cũ chỉ đổi CẢNH/THIẾT KẾ; giữ nguyên file giọng, tốc độ giọng, thời lượng, mốc phụ đề (không chạy lại can-giong).

## Bảng cờ spec (scene)
| Muốn | Cờ | Art |
|---|---|---|
| Nền trời xanh cho clip thật | `"nen":"troi"` | `clipAT/BT/CT` |
| Cảnh liên hệ không logo | `"cta":"K2cNL"` | `ctaKNL` |
| Cảnh liên hệ có logo | `"cta":"K2c"` | `ctaK` |
| Định sát mép phải | `"dinhXr":1010`, `"side":"right"`, `"dinhCo":~1.0` | – |
| Chú thích dưới khung | `"note":"dòng 1|dòng 2"` | `AIHHThe` kieu `ghi chú` |
| Clip vuông | clip `"huong":"vuong"` | – |
| Nhãn "ĐÃ THỰC HIỆN" (scene clipB) | tự có; Định ở bên phải sẽ che dấu → `"side":"left"` | – |

## PROMPT dán vào chat cũ (video bể bơi, chỉ đổi cảnh/thiết kế)
> Đọc `C:\Users\Admin\.claude\skills\yuersky-video\NANG-CAP-THIET-KE-2026-12-09.md` (mục A và B). Project `D:\Yuerskylight-video\out\Tiem-AIHH`: làm bản mới của video bể bơi (copy `scripts/chu-de-2-ban10.spec.json` → `chu-de-2-ban11.spec.json`, copy `public/du-an/chu-de-2-ban10` → `chu-de-2-ban11`). Trong spec bản 11: thêm `"nen":"troi"` cho scene clip công trình thật (`clipC`, `clipB`); scene `cta` đặt `"cta":"K2cNL"` + `"dinhCo":1.75`. Giữ NGUYÊN giọng, tốc độ, thời lượng, mốc phụ đề của ban10; không sửa component/art cũ, không đụng cảnh khác. Chạy `node scripts/tao-du-an-aihh.mjs scripts/chu-de-2-ban11.spec.json chu-de-2-ban11` (RMIN=0.6), tạo `.cache/props-chu-de-2-ban11.json` = `{"data": <du-an/chu-de-2-ban11/du-lieu.json>}`, render `out/chu-de-2-ban11.mp4`, gửi bản 720p. Kiểm tra bằng ảnh tĩnh: cảnh clip nền trời xanh, cảnh cuối đúng K2cNL, các cảnh còn lại giống ban10.
