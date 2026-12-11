# Bước 2 – Nâng cấp lên 3D: Leonardo da Vinci xin việc ở Silicon Valley

Ý tưởng "nâng cấp thêm 20%": giữ nguyên kịch bản bản 2D (xem `leonardo-silicon-valley-stickman-2d.md`), nhưng chuyển nhân vật sang dạng 3D có khối và đổ bóng, vẫn giữ nét stickman đặc trưng (đầu tròn trắng, mắt chấm, chân mảnh) để khác biệt với các video khác.
Model video: Gemini Omni Flash 1.2, 1080p, 9:16, 15 giây.
Chi phí tham khảo: toàn bộ bước 2 trong video tốn khoảng 290 credits.

## 1. Character sheet 3D (làm lại từ bản 2D)

Cách làm: đính kèm character sheet 2D ở bước 1 làm ảnh tham chiếu, rồi dùng prompt dưới đây để nâng cấp.

**Leonardo 3D**
> Convert the attached 2D stickman character sheet into a 3D character sheet. Keep the stickman identity: smooth white spherical head, two small black dot eyes, thin slender limbs, EXACTLY two arms and two legs. Now with real volume: soft rounded 3D forms, subtle subsurface shading, soft studio lighting, gentle ambient occlusion, matte clay-like material. Costume as Leonardo da Vinci: long brown beard as sculpted 3D hair, red felt Renaissance beret, brown fabric robe with visible texture, rolled parchment resume. Front, side, 3/4 views, and 4 expressions (confident, confused, shocked, proud). Neutral grey studio background.

**Nhà tuyển dụng 3D**
> Same 3D stickman style (white spherical head, dot eyes, thin limbs, exactly two arms), gray hoodie with fabric texture, lanyard badge "HR". Front, side, 3/4 views, expressions: bored, impressed, panicked. Soft studio lighting, neutral grey background.

## 2. Prompt video 3D (dán kèm ảnh character sheet 3D)

> Vertical 9:16, 1080p, 15 seconds. Stylized 3D animated short. A 3D stickman Leonardo da Vinci (use attached character sheet, keep the design identical in every shot: white spherical head, dot eyes, thin limbs, red beret, brown robe) interviews for a job at a realistic Silicon Valley tech campus. Cinematic lighting, soft shadows cast by the characters onto the floor, shallow depth of field, smooth camera moves. Every character has exactly two arms and two legs at all times.
> Shot 1 (0-3s): slow push-in on Leonardo at the glass gate of a huge tech company, sign "SILICON VALLEY", self-driving cars pass behind. On-screen text: "Leonardo da Vinci applies for a job in Silicon Valley".
> Shot 2 (3-6s): glass meeting room, over-the-shoulder shot, HR stickman in hoodie asks "What's your experience?"
> Shot 3 (6-9s): low-angle hero shot, Leonardo unrolls a very long resume that spills across the floor, says proudly "I painted the Mona Lisa and designed helicopters."
> Shot 4 (9-12s): close-up of HR nodding, then turning a laptop toward the camera: "Nice... but do you know Excel?"
> Shot 5 (12-15s): Leonardo panics, then both lean in for a selfie (one arm holds the phone, the other waves), caption "Offer: Intern". Snappy comedic timing, upbeat music.

## 3. Điểm khác so với bản 2D

| | Bản 2D | Bản 3D |
|---|---|---|
| Nhân vật | Phẳng, không bóng | Có khối, đổ bóng nhẹ, chất liệu như đất sét |
| Nền | 3D thật, tương phản với nhân vật phẳng | Cùng một ngôn ngữ 3D, hòa hợp với nhân vật |
| Camera | Cố định hoặc đẩy nhẹ | Push-in, góc thấp, over-the-shoulder, cận cảnh |
| Giữ nét stickman | Có | Có (đầu trắng, mắt chấm, chân mảnh) |

## 4. Kiểm tra trước khi xuất

- Nhân vật phải còn nhận ra là stickman. Nếu bị biến thành người thật, thêm "keep stickman proportions, thin limbs, smooth white sphere head".
- Đúng 2 tay mỗi nhân vật, đặc biệt ở cảnh selfie.
- Bóng đổ nhất quán một hướng ánh sáng giữa các cảnh.
- Hook cảnh 1 phải thấy rõ biển "SILICON VALLEY".

Nếu sai, chỉ cần phản hồi ngắn (ví dụ "cảnh 5 thừa tay, mặt giống người thật quá") rồi tạo lại.
