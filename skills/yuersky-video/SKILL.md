---
name: yuersky-video
description: Làm video AI hoạt hình (Yuersky for Basement, nhân vật Mr. Kiên Định, 9:16, Remotion, tiếng Việt) từ kịch bản người dùng gửi. Dùng khi người dùng nói "làm video AI hoạt hình" / "làm video Yuersky" / gửi kịch bản chủ đề mới, hoặc gửi kịch bản kèm clip/giọng. ĐỌC AIHH-QUY-TRINH.md TRƯỚC.
---

# Yuersky video: script in → mp4 out

> **BỔ SUNG 2026-12-10 (đọc mục cuối AIHH-QUY-TRINH.md):** hình minh họa phải luôn chuyển động và kéo đủ dài theo lời; căn giọng phải kiểm tra giây/ký tự mỗi cảnh; cảnh cuối K2cNL; ảnh người dùng để ở public/du-an/chu-de-N.

> **MỚI NHẤT (ưu tiên tuyệt đối):** mọi video dùng quy trình AI hoạt hình trong AIHH-QUY-TRINH.md (cùng thư mục; bản cập nhật cuối 2026-12-07, mẫu chuẩn ban10; người dùng gọi skill + dán kịch bản là làm luôn theo mục "Gọi trong chat mới"): nhân vật Kiên Định, phong cách edit, khung an toàn TikTok, cảnh liên hệ cuối cố định, project ở D:\Yuerskylight-video\out\Tiem-AIHH. Phần phía dưới (giấy ô li, Google TTS, kỹ sư hoạt hình) đã lỗi thời.

Goal: spend as few tokens as possible per video. The project is built ONCE; every later run only writes `script.json`, generates voice, and renders. Do not redesign, re-plan, or re-explain anything below.

> **CHUẨN THIẾT KẾ MỚI NHẤT 2026-12-10 (ưu tiên hơn mọi mục cũ bên dưới):** video mới mặc định dùng nền trời xanh cho clip công trình thật, cảnh liên hệ K2c không logo, anh Định to, khung video trám trong cảnh minh họa, biển lý do giữ đến hết ý, chú thích dưới khung, ảnh bìa mẫu vườn cây, giọng 1.1x. ĐỌC `NANG-CAP-THIET-KE-2026-12-09.md` cùng thư mục trước khi làm. Video cũ: chỉ thêm khóa mới, không sửa đè.

## Fixed project (never ask again)
- Project dir: `D:\Yuerskylight-video` (if the user named another path in memory/chat, use that). Check with one `Test-Path`.
- Remotion, 1080x1920, 30fps, composition id `Yuerskylight`, Vietnamese.
- Style: beige grid paper (tone trầm: be #EADFC8, navy #1F2F46, nâu đồng #A9743F, nét #2B2118), vẽ tay lịch sự, line-draw reveal (stroke-dashoffset).
- Fonts via `@remotion/google-fonts` with `subsets: ['vietnamese']`: Patrick Hand (chữ viết tay, phụ đề, tiêu đề), Be Vietnam Pro (nội dung, 400/700).
- Narrator: male civil engineer, smart-casual (sơ mi, gilê, mũ bảo hộ), polite tone, xưng "tôi".
- Product: đèn Yuerskylight (bầu trời nhân tạo). Only benefits, NEVER numeric specs or invented claims. Allowed themes: ánh sáng như bầu trời thật; tầng hầm/phòng không cửa sổ; sức khỏe, nhịp sinh học; thẩm mỹ, tích hợp kiến trúc.
- Audience: chủ đầu tư, kiến trúc sư, khách cao cấp. CTA: nhận báo giá dự án.
- Contact card (end scene), keep in `src/config.ts`:
  Yuersky Việt Nam · 45 Chùa Vua, Hai Bà Trưng, Hà Nội · info@yuerskylight.vn · 0928.525.556 · Yuerskylight.vn
- Photos are per video: `public/photos/chu-de-N/` (N = video/topic number, folders 1–10 exist; create more if needed). The user uploads photos there. At each run, list the folder for the current topic (one `Get-ChildItem`), and use those files in `photo` fields, spread across fitting scenes. Empty folder → placeholder frame.
- Assets the user drops in `public/`: `logo.png|svg`, optional `music.mp3`, optional `voiceover.mp3`. If missing, use a labelled placeholder and mention it once in the final reply.

## First-ever run only (project does not exist)
Scaffold with `npx create-video@latest` (blank, TS), install `@remotion/google-fonts`, `@remotion/media-utils` or mediabunny for audio duration. Create data-driven pieces: `src/config.ts`, `src/script.json` (loaded in Root), components `PaperBackground, HandDrawnPath, Character, Subtitle, StepCard, PhotoFrame, Logo, ContactCard`, and ONE generic `Scene` that renders from a scene object (below), so new videos need no new code. Use skills remotion-best-practices / remotion-markup only here, not on later runs. Verify with one Studio screenshot per scene type, fix overflow, then continue.

## Every run (the cheap path)
1. Read the user's script. Do NOT ask questions unless the script is empty or asks for a numeric spec. Make reasonable choices.
2. Split into scenes and write `src/script.json`:
```json
{ "title": "...", "scenes": [
  { "id": 1, "label": "BƯỚC 1 / tiêu đề ngắn (optional)",
    "voice": "lời đọc tiếng Việt của cảnh",
    "subtitle": ["cụm 1", "cụm 2"],        // 1–5 words each, auto-timed over the voice
    "visual": "intro|problem|reveal|sky|basement|health|architecture|summary|cta",
    "character": "stand|point|hold-plan|none",
    "photo": "photos/x.jpg",               // optional
    "mark": "none|cross|tick" } ] }
```
   Pick `visual` from the preset list; add a new preset only if no existing one fits.
3. Voice: `edge-tts` (pip install once). Voice `vi-VN-NamMinhNeural`, one mp3 per scene to `public/voice/scene-N.mp3`. Scene duration = voice length + 0.6s. Write durations into `script.json` (`frames`). If the user provided `voiceover.mp3`, use it and time subtitles by even split.
4. Render: `npx remotion render Yuerskylight out/<slug>.mp4 --codec=h264`. Skip Studio screenshots on repeat runs unless the script uses a new visual preset or long text (check for overflow only then, at most 1 frame per new scene).
5. Reply in ≤5 lines: output path, duration, any placeholder assets missing. Do not recap the script.

## Footage (MP4) handling
Source clips live in `public/photos/chu-de-N/<tên mục>/` (folder name = which scene/topic they belong to). Never use originals in render and never overwrite them.
1. Proxy once per clip: 1080x1920-friendly H.264, ~720p, no audio, `-crf 28`, to `public/proxy/chu-de-N/<mục>/<name>.mp4` (use `npx remotion ffmpeg` or system ffmpeg). Skip if proxy exists.
2. Choose segments cheaply: build ONE contact sheet per clip (1 frame every ~3–5s, tiled ≤ 4x4, small) with ffmpeg `fps=1/4,scale=240:-1,tile=4x4`, view the image, and pick segments that are: well-lit/bright, sharp and steady, framing the Yuerskylight lamp/sky ceiling attractively, proper angle (level horizon, no shaky pan, no people blocking the lamp). Pick 3–8s per scene; prefer different clips across scenes.
3. Record picks in `src/clips.json` (`{file, start, end, reason}`) and reuse it; never re-analyse a clip already listed. If the user says "đổi đoạn", re-pick only that one.
4. In `script.json` a scene uses `"clip": {"src":"proxy/...mp4","from":sec,"to":sec}` rendered with `<OffthreadVideo muted>` fitted to 9:16 (crop centre, or blurred-fill if landscape), inside a paper `PhotoFrame`.
5. Landscape drone footage: crop to portrait around the lamp area; if the lamp is not framed well in any crop, say so in the reply and pick the nearest best.

## Draft → approve → render workflow
User sends a draft; reply with the full standard script (table) and save it to `scripts/chu-de-N.md`; WAIT for "duyệt"; only then do voice/clips/render. After approval do not re-show the script.

## Project facts (built 2026-12-01, do not rebuild)
- `D:\Yuerskylight-video`: `src/{config.ts,fonts.ts,Scene.tsx,Root.tsx,script.json,components/*}`; scripts `scripts/proxy.ps1 -N <chủ đề>` (proxy + contact sheets in `public/proxy|sheets/chu-de-N`; NOTE its pool/office label is buggy, treat names as sequential `office-<i>`), `scripts/tts.mjs` (voice → `public/voice`, writes `frames` into script.json).
- Render: `npx remotion render src/index.ts Yuerskylight out/<slug>.mp4 --codec=h264`. Still check: `npx remotion still src/index.ts Yuerskylight out/x.png --frame=N`.
- No Git, no Python on this machine. `create-video` fails (needs Git) → project was hand-scaffolded.
- Edge TTS (edge-tts-universal, msedge-tts) returns HTTP 403 from Microsoft as of 2026-12-01. Do NOT spoof client versions/headers to bypass it. Use whichever voice route the user chose; without voice, sceneFrames() estimates ~0.42s/word.
- Clips for chủ đề 1 are chosen (see `src/script.json` `clip.from`); Scene uses one clip per scene.

## Token rules
- Never re-read components or re-explain the design; edit only `script.json` (and assets).
- Do not browse the web, do not re-invoke other Remotion skills on repeat runs.
- Batch shell steps into one PowerShell call (tts loop → durations → render).
- If render fails, read only the last 30 lines of the error.

## Script hygiene
- Target ~90s unless told otherwise (~150–160 Vietnamese words ≈ 60s of TTS; adjust).
- Keep lines short and polite; no hype, no price, no numbers about the product, no health claims beyond "dễ chịu, hỗ trợ nhịp sinh học".
- Last scene is always `cta` with the contact card and "Nhận báo giá dự án".

## Decisions from user feedback (2026-12-01, v3)
- Voice speed: Google TTS slowed baseline -> use `SPEED=1.5` in `scripts/tts.mjs` (user said x2 too fast). Male Nam Minh (Edge) is the wanted voice but Microsoft returns 403 here; do not bypass. Revisit only if user gives another TTS/key or recordings.
- Pronunciation (mandatory, already in `say()` of tts.mjs): "Yuersky" -> "yu-a ơ sờ kai"; "Yuerskylight" -> "yu-a ơ sờ kai lai". On-screen text keeps the real spelling.
- Real footage (MP4) only when the line names Yuersky/Yuerskylight or a real project (e.g. Trúc Khê). Every other scene gets a hand-drawn illustration that literally matches the sentence, with handwritten labels timed to each phrase (e.g. "để xe", "cất đồ", "không có nắng").
- Style: handwritten text with no boxes, character with moods/acts/walking (`char` in script.json), transitions via @remotion/transitions, wobble filter on drawings. Illustrations live in `src/components/Illus.tsx` (kinds: basement-car, dark-room, pool, office, architecture, summary, cta); add a new kind there for new topics.

## After every render (user request)
Run `node scripts\sheet.mjs` in D:\Yuerskylight-video -> out/<slug>-sheet.png (1 frame/scene, 4 columns; called contact sheet / storyboard). Send it to the user together with the video. Multi-topic: save old script as scripts/chu-de-N.script.json, generate new src/script.json (see scripts/gen-cd2.mjs), then tts, render, sheet.

## Yuersky pronunciation reference (from user, 2026-12-01)
The user's own recording of the correct reading of 'Yuersky' is saved at D:\Yuerskylight-video\public\ref\yuersky-pronunciation.m4a. Any male voice (recorded or synthesized) must pronounce Yuersky/Yuerskylight exactly like this sample. Claude cannot listen to audio: the current text mapping 'yu-a ơ sờ kai' is only an approximation; do not claim it matches the sample. If a TTS voice cannot match it, splice this clip in at each mention.

## PHONG CÁCH 2 (mới nhất, ưu tiên)
Từ 2026-12-02 mọi video dùng phong cách 2: đọc STYLE2.md cùng thư mục trước khi làm. Các mục phía trên về giấy ô li, Google TTS và kỹ sư hoạt hình đã lỗi thời.


