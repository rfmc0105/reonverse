---
type: rules
game: Pryzmar TCG
tags: [pryzmar/rules]
source: Pryzmar_Rulebook.docx
updated: 2026-12-13
---
# Symbols & Notation
Back to [[Pryzmar TCG Hub]] · [[Rules Overview]] · ← [[Stack & Effects]]

> [!info] Tóm tắt từ [Pryzmar_Rulebook.docx](file:///C:/Users/Reon/OneDrive/Documents/Personal/Pryzmar_TCG/Pryzmar_Rulebook.docx), chương 8. Rulebook là bản gốc; nếu ghi chú này khác rulebook thì theo rulebook.

## Ký hiệu
| Ký hiệu | Nghĩa | Ví dụ |
|---|---|---|
| ⟨ ⟩ | Tên keyword skill | ⟨Aegis⟩ |
| [N] [Cost] | Tham số của keyword (số hoặc cost) | ⟨Tribute⟩[N], ⟨Augment⟩[Cost] |
| [+N] [−N] [×N] [÷N] | Tham số số học (chia làm tròn xuống) | ⟨Amplified⟩[+N], ⟨Fortified⟩[÷N] |
| X | Biến định nghĩa trong cùng câu | ⟨Aid⟩: gets ⟪+X⟫ |
| [ ] | Tag giới hạn thời điểm/số lần | [Quick] [N/T] [Offset] [Onset] |
| [EoT] | Đến hết lượt | ★Attack ⇒ [EoT]; This entity gets ⟪+1⟫. |
| ; | Ngăn tag hoặc thời hạn với phần còn lại | [Quick]; {2}, Exhaust★, Sacrifice★: Draw 1 card. |
| , | Ngăn các cost | {1}, Exhaust★, Sacrifice★ |
| : | Ngăn cost và hiệu ứng | {1}, Exhaust★: Generate {H}. |
| ★ | "Chính nó": trước event = event của object này; sau action = làm lên object này | ★Attack, Exhaust★ |
| ☆ | Một unit khác (chỉ ở tên event, §54) | ☆Perish |
| ⇒ | Ngăn trigger và hiệu ứng | Allied Wrap-up ⇒ Weaken★. |
| / | "Hoặc" | ★Inflicted/★Struck, STR/DUR |
| {N} | N NRG màu bất kỳ | {2} |
| {R}{G}{B}{C}{M}{Y}{W}{K} | 1 NRG màu đó | {1}{R} |
| {H} | 1 NRG basic color bất kỳ | Generate {H} |
| {A} | 1 NRG apex (W hoặc K) | Generate {A} |
| {L} | 1 NRG vô sắc | Generate {L} |
| {O} | 1 NRG loại bất kỳ, kể cả vô sắc | Generate {O} |
| ⟪ ⟫ | Giá trị STR/DUR | ⟪+1⟫, ⟪−1⟫ |

Dấu trừ dùng "−", không dùng "–".

## Special action (8.2)
Không dùng stack, không thể bị đáp trả: unearth, advanced unearth, rally, evolve, hyperevolve, transform, generate NRG, lật ngửa unit úp.

## State-based action (8.3)
Kiểm tra mỗi khi có người sắp nhận priority; làm cùng lúc, không dùng stack, lặp lại đến khi không còn gì:
- Entity STR ≤ 0 perish. Entity có DMG đánh dấu ≥ STR perish. Relic có DMG ≥ DUR perish.
- Unit nhận lethal DMG perish bất kể STR/DUR.
- Object gắn vào entity đã rời sân (hoặc không còn hợp lệ) bị gỡ ra.
- Token ở ngoài sân biến mất.
- Strength và weakness counter triệt tiêu từng cặp.
- Trove hết gem counter về đáy trove deck (apex về extra deck).
- Người đạt điều kiện thắng thì thắng; người phải rút từ main deck rỗng thì thua.

## Evolve, Hyperevolve, Transform (8.4)
- **Precursor** = lá có thể tiến hóa; **Evolution** (Stage 1–3) nằm trong extra deck, ghi "Evolves from: <tên>".
- **Evolve**: dòng `[Cost]: Evolve★` nằm trên lá sắp tiến hóa. Main phase, stack trống, 1 lần mỗi lượt cho mỗi unit. Đặt lá evolution lên trên; tiến hóa theo **tên**. Unit có skill của mọi lá trong chồng (trừ dòng Evolve của lá không nằm trên cùng). NRG value = của lá dưới cùng.
- **Hyperevolve**: chỉ do hiệu ứng, nhảy thẳng lên Stage N cao hơn, không trả Evolve cost; các stage bị bỏ qua ở lại extra deck.
- **Transform**: lật lá hai mặt sang mặt kia. Cùng object, giữ counter, lá gắn kèm và settled, nhưng xóa DMG đánh dấu. Chỉ xảy ra khi hiệu ứng bảo.
- Unit rời sân: lá evolution quay về extra deck.
- **Revive** = đưa unit card từ graveyard lên sân dưới quyền bạn (object mới, entity không tấn công được lượt đó). **Reclaim** khác: đưa lá không phải trove từ graveyard về tay.
- **Attach**: một object chỉ gắn vào một entity. Entity rời sân thì lá gắn kèm ở lại sân, không gắn vào đâu.

## Tag (8.5)
Chi tiết ở [[Tags]]: [Quick], [N/T], [1/G], [Combat], [Offset], [Onset].
