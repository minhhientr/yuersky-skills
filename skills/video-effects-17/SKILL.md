---
name: video-effects-17
description: Thư viện 17 hiệu ứng edit video dọc 9:16 kiểu talking-head (orbit, couch wall, ui world, frame break, digital zoom, phone mockup, checklist, headline wall, zoom-through cut, chart grow, pull-back reveal, green screen, paper cut, doodle boil, vertigo, cover story, glass type) làm bằng code với Remotion. Dùng khi user muốn thêm hiệu ứng / motion graphics vào clip người nói, hỏi "hiệu ứng nào cho đoạn này", hoặc nhắc tới "17 video effects", "tenfoldmarc effects".
---

# 17 hiệu ứng edit video (Claude + Remotion)

Nguồn: TikTok @tenfoldmarc "17 video effects Claude can create". Cả 17 hiệu ứng đều dựng bằng code (Remotion, 1080x1920, 30fps), chồng lên một clip người nói đã cắt sạch. Mỗi hiệu ứng ~1–2 giây trong video gốc; trong bài thật, mỗi hiệu ứng nên neo vào MỘT câu/ý cụ thể của người nói, không rải ngẫu nhiên.

Skill này chỉ là "menu + công thức". Khi làm: dùng skill `remotion-best-practices` để dựng project, `remotion-captions` nếu cần chữ theo giọng, `video-edit` nếu cần cả quy trình cắt dead air/chọn take.

## Quy trình chung

1. Có clip talking-head 9:16 (đã cắt) + transcript có timestamp từng từ.
2. Với mỗi câu, chọn tối đa 1 hiệu ứng khớp ý (bảng "Khi nào dùng" bên dưới). Không dùng quá ~1 hiệu ứng / 2–3 giây; để người nói "thở" giữa các hiệu ứng.
3. Tách người khỏi nền (rotoscope/segmentation, xuất alpha) MỘT lần, lưu `person.webm` (alpha) + `person.mp4` (gốc). Nhiều hiệu ứng cần người ở lớp trước chữ/đồ họa (ui world, headline wall, vertigo, glass type, orbit, paper cut, doodle boil, chart grow).
4. Mỗi hiệu ứng = 1 Remotion `<Sequence from durationInFrames>` bọc component riêng, nhận prop `text`/`data`. Dựng sub-agent song song cho từng hiệu ứng khi nhiều.
5. Render thử, kiểm tra khung hình giữa/đầu/cuối từng hiệu ứng, giữ mọi thứ trong vùng an toàn Reels/TikTok (chừa ~14% trên, ~22% dưới, ~8% hai bên).
6. Lớp chữ "tên hiệu ứng" kiểu video gốc (đếm `01/17`, tiêu đề vàng đậm, bold sans, giữa-dưới khung) chỉ dùng khi làm video giới thiệu/demo các hiệu ứng, KHÔNG dùng khi làm reel thật.

## Quy tắc chung về chuyển động

- Easing: `spring({damping: 14–20, stiffness: 120–180})` hoặc `Easing.bezier(0.16,1,0.3,1)` (ease-out mạnh). Tránh linear.
- Vào nhanh (6–10 frame), giữ, ra nhanh. Overshoot nhẹ cho cảm giác "pop".
- Chữ: font sans đậm (Inter/Poppins ExtraBold), vàng `#FFE14D` hoặc trắng + shadow mềm; tối đa 2 dòng, mỗi dòng ≤ 3–4 từ.
- Nền video gốc thường tối/trung tính: đồ họa sáng (kem, vàng) tạo tương phản mạnh.

## 17 hiệu ứng

Mỗi mục: **Cảm giác → cách dựng → khi nào dùng**.

### 01. Orbit
Các ô "mockup" (ảnh/clip nhỏ, card social) bay vòng quanh người nói như quỹ đạo, có chiều sâu.
- Dựng: 3–5 card (khung bo góc 24px + shadow) đặt trên elip: `x = cx + rx·cos(θ)`, `y = cy + ry·sin(θ)`, `θ = θ0 + t·ω`. Card ở nửa sau (`sin θ < 0`) render DƯỚI người (dùng alpha), nửa trước render TRÊN; scale `1 + 0.25·sin θ`, opacity thấp hơn ở phía sau. 1 vòng ≈ 2–3s.
- Dùng khi: nhắc nhiều thứ/nhiều nền tảng/nhiều người xoay quanh một chủ thể.

### 02. Couch wall
Nhân bản người nói thành nhiều bản (3 bản ngồi cạnh nhau trên ghế/tường), bản thật ở giữa.
- Dựng: lấy `person.webm`, lặp 2–4 bản scale 0.8–1, lệch x ±300px, mỗi bản trễ 3–6 frame (delay) và hơi khác tint/độ sáng; nền phía sau giữ nguyên. Có thể thêm các ảnh/poster treo trên tường phía sau (lớp dưới người).
- Dùng khi: "nhiều người cùng nói/cùng làm", "cả team", "ai cũng…".

### 03. UI world
Giao diện phần mềm/ứng dụng (ô chat, ô nhập, thanh công cụ) hiện phía trên đầu người trên nền kem sáng; người ngồi thấp phía dưới.
- Dựng: đổi nền sang kem `#F3EFE6`, người scale ~0.9 neo đáy; dựng UI bằng HTML/CSS (khung bo, shadow, caret nhấp nháy, text gõ từng ký tự bằng `text.slice(0, frame*rate)`). Người ở lớp trên cùng.
- Dùng khi: giải thích một công cụ/lệnh/prompt, "đây là cách tôi gõ vào…".

### 04. Frame break
Video thu nhỏ trong một khung, rồi người "phá" khung: phần đầu/vai tràn ra ngoài viền.
- Dựng: lớp A = clip trong khung chữ nhật bo góc (scale 0.5, nền tối/ảnh phía sau). Lớp B = cùng `person.webm` KHÔNG bị mask, scale đúng như A, đặt trên; dùng `clip-path` chỉ để chặn phần dưới/hai bên, để phần đầu vượt viền trên. Viền khung có thể rung nhẹ khi "vỡ".
- Dùng khi: nhấn mạnh "thoát khỏi khuôn", "vượt giới hạn", đổi cảnh/đổi chủ đề.

### 05. Digital zoom
Punch-in số: phóng to khung hình đột ngột rồi giữ, thường 110–130%.
- Dựng: bọc clip trong `div` với `transform: scale()` đổi theo bước (hold 8–20 frame) hoặc spring cực nhanh (4–6 frame). Nếu nguồn 4K thì crop thật, không mất nét. Có thể kèm rung 1–2 frame và hiệu ứng "whoosh".
- Dùng khi: câu chốt, từ khóa quan trọng, ngắt nhịp để giữ attention. Luân phiên 100% / 115% / 130% giữa các câu.

### 06. Phone mockup
Khung điện thoại hiện cạnh người, phát màn hình app/clip/web.
- Dựng: khung iPhone SVG (viền đen, notch/dynamic island), bên trong `<OffthreadVideo>` hoặc ảnh chụp; nghiêng 3D nhẹ `rotateY(-12deg) rotateZ(4deg)`, trượt vào từ cạnh phải bằng spring, nổi bồng bềnh `translateY(sin)*6px`.
- Dùng khi: "mở app này", "như bạn thấy trên điện thoại", demo mobile.

### 07. Checklist
Hộp danh sách việc (Drop your clips / Trigger the skill / Push it) tích từng mục khi người nói đọc đến.
- Dựng: card tối bo góc, mỗi dòng có ô tròn; tới timestamp của từng ý → vẽ dấu tích (stroke-dashoffset 8–10 frame) + dòng sáng lên. Đặt card ở góc trên trái, đẩy người sang phải/dưới.
- Dùng khi: liệt kê bước, quy trình 3–5 bước.

### 08. Headline wall
Một "bức tường" các tiêu đề báo/tweet/ghi chú dán xung quanh người, hiện nối tiếp.
- Dựng: 5–8 card giấy/tweet (xoay ngẫu nhiên ±6°, shadow) bố trí vòng quanh, mỗi card spring-in trễ 4–6 frame. Người ở lớp giữa-trên. Text mỗi card rút từ chính câu thoại hoặc trích dẫn thật.
- Dùng khi: bằng chứng xã hội, "mọi người đều nói…", điểm báo/tin nóng.

### 09. Zoom-through cut
Chuyển cảnh bằng cách lao vào một chi tiết (ống kính/khe tối/miệng) rồi bung ra cảnh mới.
- Dựng: cảnh A scale 1 → 6–10x về một điểm tối/đặc trưng trong 10–14 frame (ease-in), che bằng vignette đen; cắt tại frame đen; cảnh B từ scale 3x → 1x (ease-out) + motion blur (`@remotion/motion-blur` hoặc `filter: blur`). Thêm âm "whoosh".
- Dùng khi: chuyển phần/chủ đề, "bước vào bên trong…".

### 10. Chart grow
Đường biểu đồ tăng trưởng vẽ dần trên người, đầu đường có chấm phát sáng.
- Dựng: SVG `<path>`, `strokeDasharray = length`, `strokeDashoffset` giảm theo `interpolate`; điểm cuối là circle glow (`filter: drop-shadow` vàng) + vòng ping. Trục tối giản, nhãn số đếm tăng (`Math.round(interpolate)`). Người ở lớp trên path.
- Dùng khi: nói về tăng trưởng, kết quả, số liệu, "từ 0 lên…".

### 11. Pull-back reveal
Camera lùi ra: cảnh đang xem hóa ra là bên trong một cửa sổ/ứng dụng (màn hình editor/timeline) trên nền sáng.
- Dựng: bắt đầu clip full-frame scale 1; spring thu về scale 0.5–0.6 trong khung cửa sổ app (thanh tiêu đề, menu, timeline phía dưới); nền chuyển sang kem. Menu popup/ghi chú hiện sau khi lùi xong.
- Dùng khi: tiết lộ "đằng sau là…", "tôi dựng nó thế này trong…".

### 12. Green screen
Hình người nhỏ trong khung ở trên + người to bên dưới (hai lớp cắt-dán), nền tối, có đèn/glow vàng mờ phía sau khung nhỏ.
- Dựng: nền `#0B1016`; lớp trên: clip trong khung bo nhỏ (scale 0.4) giữa-trên; lớp dưới: `person.webm` scale 1.1 neo đáy; glow bằng radial-gradient vàng blur. Có thể đổi nền phía sau người nhỏ sang ảnh/chủ đề khác để diễn tả "đổi bối cảnh".
- Dùng khi: "tôi có thể ở bất cứ đâu", đổi bối cảnh, nhấn vào ảo ảnh nền.

### 13. Paper cut
Nền giấy cắt dán (chữ kiểu tạp chí bị cắt từng chữ, băng dính, giấy ô ly), người có viền sticker trắng đặt trên.
- Dựng: nền kem + lưới ô ly mờ; chữ tiêu đề dùng từng ô chữ cái với font/màu/nền/xoay khác nhau (tên: `PAPER` rồi `CUT`); băng giấy vàng xé mép (SVG `clip-path` polygon răng cưa); sticker viền trắng quanh người = `person.webm` + `filter: drop-shadow` trắng nhiều lớp; chuyển động stop-motion: cập nhật vị trí/xoay mỗi 2–3 frame (`Math.floor(frame/3)`).
- Dùng khi: giọng điệu vui, thủ công, "scrapbook", mở đầu/chuyển đoạn cá tính.

### 14. Doodle boil
Nét vẽ tay (viền người, trái tim, ngôi sao, vòng) rung nhẹ liên tục kiểu hoạt hình "boiling line".
- Dựng: SVG path nét tay quanh viền người (lấy từ contour alpha, làm mượt) + doodle rời; mỗi 2–3 frame áp `feTurbulence + feDisplacementMap` với `seed` đổi theo `Math.floor(frame/3)`, scale 2–4; stroke trắng 4–6px, `stroke-linecap: round`.
- Dùng khi: nhấn nhá vui, "bạn yêu thích", cảm xúc, làm khung nhân vật nổi.

### 15. Vertigo
Hiệu ứng Hitchcock (dolly zoom): nền co giãn ngược chiều với người, chữ nằm phía trước.
- Dựng: tách người (lớp trước) và nền (lớp sau). Người giữ cỡ cố định; nền scale `1 → 1.3` (hoặc `1.3 → 1`) trong 20–30 frame. Có thể kèm perspective warp nhẹ và text đứng yên. Giữ người cố định là mấu chốt.
- Dùng khi: khoảnh khắc "wow/sốc/nhận ra", twist.

### 16. Cover story
Bố cục bìa tạp chí: tên báo (chữ serif lớn, mảnh) ở trên cùng, đầu người chồng lên chữ; nhãn chữ nhỏ bên trái.
- Dựng: masthead serif kiểu Didot/Playfair cỡ 200px+, màu trắng, đặt ở y≈6–8% ; người ở lớp trên (alpha) để đầu che phần chữ; các "cover lines" nhỏ 2 dòng bên trái. Masthead rơi vào nhẹ hoặc mờ dần.
- Dùng khi: giới thiệu bản thân, tiêu đề "câu chuyện chính", cho cảm giác uy tín/editorial.

### 17. Glass type
Chữ khổng lồ bằng kính mờ (glassmorphism) nằm sau người, đọc được qua viền sáng.
- Dựng: chữ lớn (VD tên thương hiệu) phía sau người: `color: rgba(255,255,255,0.12)`, `backdrop-filter: blur(12px)`, viền `-webkit-text-stroke: 1px rgba(255,255,255,.6)`, highlight gradient trên mép. Người (alpha) ở lớp trên, nên chữ như nằm trong không gian. Chữ có thể trượt chậm theo parallax.
- Dùng khi: giới thiệu tên thương hiệu/chủ đề, outro, chốt "tên".

## Bảng chọn nhanh (ý câu nói → hiệu ứng)

| Ý trong câu | Hiệu ứng |
|---|---|
| Nhiều thứ xoay quanh / nhiều nền tảng | 01 Orbit |
| Nhiều người / cả team | 02 Couch wall |
| Giải thích tool, lệnh, prompt | 03 UI world, 06 Phone mockup |
| Thoát khuôn / bước ngoặt | 04 Frame break |
| Nhấn câu chốt | 05 Digital zoom |
| Các bước / quy trình | 07 Checklist |
| Bằng chứng, tin tức | 08 Headline wall |
| Chuyển phần | 09 Zoom-through cut |
| Tăng trưởng, số liệu | 10 Chart grow |
| Tiết lộ cách làm | 11 Pull-back reveal |
| Đổi bối cảnh | 12 Green screen |
| Vui, thủ công | 13 Paper cut, 14 Doodle boil |
| Twist, shock | 15 Vertigo |
| Giới thiệu, uy tín | 16 Cover story |
| Tên thương hiệu | 17 Glass type |

## Lưu ý

- Danh sách tên + thứ tự lấy từ chính video; phần "cách dựng" là công thức mình suy ra từ hình ảnh từng hiệu ứng (video không cho thấy code), nên cần chỉnh theo từng clip. Có thể nhờ Claude xem lại video để so khớp chi tiết.
- Cuối video gốc nhắc tới thêm "26 video effects" (gói đầy đủ, bán kèm) — phần đó chưa có trong skill này.
- Mỗi hiệu ứng nên có preset riêng (component `Effect01Orbit.tsx` … `Effect17GlassType.tsx`) để tái sử dụng; hỏi user trước khi tạo cả 17 component nếu họ chỉ cần vài cái.
