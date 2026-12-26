---
type: rules
game: Pryzmar TCG
tags: [pryzmar/rules]
source: Pryzmar_Rulebook.docx
updated: 2026-12-13
---
# Resources & Costs
Back to [[Pryzmar TCG Hub]] · [[Rules Overview]] · ← [[Turn Structure]] · [[Combat & Damage]] →

> [!info] Tóm tắt từ [Pryzmar_Rulebook.docx](file:///C:/Users/Reon/OneDrive/Documents/Personal/Pryzmar_TCG/Pryzmar_Rulebook.docx), chương 2.2.4 và 5. Rulebook là bản gốc; nếu ghi chú này khác rulebook thì theo rulebook.

## NRG và trove
- **NRG** là tài nguyên để deploy force và kích hoạt skill. NRG sinh ra mất đi khi step/phase kết thúc.
- Trove vào sân với **5 gem counter** (basic và apex; special tự ghi). **Harvest** = bỏ 1 gem counter. Trove ready có thể exhaust và harvest để generate NRG màu của nó: basic **1 NRG**, apex **2 NRG**.
- Hết gem counter: state-based action đưa trove về **đáy trove deck** (apex về extra deck).
- Basic trove: Ruby (R), Emerald (G), Sapphire (B), Turquoise (C), Amethyst (M), Topaz (Y), Diamond (vô sắc). Apex: Pearl (W), Onyx (K). Còn lại là Special.

## Unearth (5.3)
Một lần mỗi lượt, trong main phase, khi stack trống (special action):
1. Úp 1 lá từ tay vào queue (cost).
2. Đưa 2 lá trên cùng của trove deck lên sân, ngửa và ready.

## Advanced unearth (5.5)
Dùng chung giới hạn một lần mỗi lượt với unearth thường. Úp **2** lá từ tay vào queue để đưa 1 trove từ extra deck lên sân ready:
- **Pearl**: cần đang điều khiển ruby, emerald và sapphire.
- **Onyx**: cần đang điều khiển turquoise, amethyst và topaz.

## Rally (5.4)
Đầu Wrap-up của một đối thủ, nếu họ đã breach bạn lượt đó và queue của bạn còn lá: lấy lá dưới cùng của queue về tay. Một lần mỗi lượt dù bị breach bao nhiêu lần. Special action, không dùng stack. Nhiều người rally thì theo thứ tự lượt.

> [!tip] Unearth và rally ngược chiều nhau: unearth đưa bài từ tay vào queue để lấy trove; rally lấy bài từ queue về tay khi bạn bị đánh.

## Cost (5.6)
- Cost phải trả đủ hoặc không trả gì. Tổng cost = cost gốc (hoặc alternative cost) + tăng, rồi mới giảm. Khóa tổng cost trước khi trả.
- Chỉ một alternative cost cho mỗi force. "Without paying its NRG cost" = cost bắt đầu từ 0, additional cost bắt buộc vẫn phải trả.
- Không bao giờ giảm cost về 0, kể cả Mischief, Blitz hay giảm cost (quy tắc thiết kế §49).
- **Thanh toán thay thế cho 1 ký hiệu basic color**: trả 2 NRG màu bất kỳ, rồi lộ và banish 1 lá trong queue cùng màu với force (không được là lá đầu hay cuối). Áp dụng riêng cho từng ký hiệu.

## Target (5.7)
- Chỉ tính là target khi lá ghi chữ "target" (hoặc keyword quy định). Gây DMG, destroy hay "choose" không phải target.
- Chọn target khi deploy. Lúc resolve, mọi target đều không hợp lệ thì force **fizzle**; một số không hợp lệ thì phần liên quan không xảy ra.

## Deploy (5.8)
Đưa lá lên stack → khai báo alternative/additional cost và giá trị X → chọn target → chia hiệu ứng (mỗi target ít nhất 1) → khóa tổng cost → kích hoạt NRG skill → trả đủ. Xong thì ★Deployed trigger. Skill đặt unit lên sân **không** phải deploy.

## Thời điểm deploy theo loại lá
- Entity, relic, spell Slow: main phase của mình, stack trống.
- Spell Action: main hoặc combat phase của mình, stack trống.
- Reaction: chỉ khi stack không trống; chỉ có thể đáp lại bằng reaction khác.
- Trap: lượt đối thủ, khi có priority; có thể deploy từ queue.
- Quick: bất cứ khi có priority. Instant: bất cứ khi có priority, không thể bị đáp trả, mỗi người 1 instant mỗi lượt.

## Skill (5.9, 5.12)
- Activated skill `[Cost]: [Effect]`: không có [Quick]/[Combat] thì chỉ dùng ở main phase của mình khi stack trống.
- **NRG skill**: không cần target và có thể generate NRG. Dùng được cả khi không có priority, không dùng stack.
- Ký hiệu NRG: {H} = 1 NRG basic color bất kỳ, {A} = 1 NRG apex (W hoặc K), {L} = vô sắc, {O} = loại bất kỳ.
