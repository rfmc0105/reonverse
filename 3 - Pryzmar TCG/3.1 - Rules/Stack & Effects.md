---
type: rules
game: Pryzmar TCG
tags: [pryzmar/rules]
source: Pryzmar_Rulebook.docx
updated: 2026-12-13
---
# Stack & Effects
Back to [[Pryzmar TCG Hub]] · [[Rules Overview]] · ← [[Combat & Damage]] · [[Symbols & Notation]] →

> [!info] Tóm tắt từ [Pryzmar_Rulebook.docx](file:///C:/Users/Reon/OneDrive/Documents/Personal/Pryzmar_TCG/Pryzmar_Rulebook.docx), chương 5.1, 5.9–5.13 và 7. Rulebook là bản gốc; nếu ghi chú này khác rulebook thì theo rulebook.

## Priority và stack
- Priority là quyền deploy force, kích hoạt skill hay làm special action. Mọi người pass liên tiếp thì object trên cùng stack resolve; stack trống thì sang step/phase sau.
- Resolve theo thứ tự chữ trên lá, làm được bao nhiêu thì làm. Sau mỗi lần resolve: kiểm tra state-based action, đưa trigger lên stack, active player nhận priority.
- Force bị **negate** rời stack không resolve. ⟨Resolute⟩ không thể bị negate.

## Bốn loại skill
| Loại | Dạng | Ghi chú |
|---|---|---|
| Force skill | Chữ trên spell | Xảy ra khi resolve |
| Activated | `[Cost]: [Effect]` | Lên stack khi kích hoạt |
| Triggered | `[Event] ⇒ [Effect]` | Tự trigger; lên stack lần tới có người nhận priority |
| Static | Câu khẳng định | Luôn đúng, không dùng stack |

## Triggered skill (5.10)
- Nhiều trigger cùng lúc: active player đặt của mình trước (thứ tự tùy chọn), rồi lần lượt người khác.
- "Event ⇒ If ..." kiểm tra điều kiện cả lúc trigger lẫn lúc resolve.
- Skill **nhìn lại** object như lúc trước sự kiện: ★Leave, ★Perish, ★Sacrificed, ★Banished, ★Ascended, và khi object công khai vào tay hay deck.
- Delayed trigger ("Next Wrap-up ⇒ ..."), reflexive trigger ("When you do ⇒"). Retrigger = trigger lại như sự kiện vừa xảy ra.

## Effect (7)
- Ba loại: **one-shot**, **continuous**, **replacement/prevention**.
- Chữ trên lá thắng luật trong rulebook; nhưng "không thể" luôn thắng "có thể".
- Nhiều người cùng chọn: active player chọn trước, rồi theo thứ tự lượt, sau đó mọi việc xảy ra cùng lúc.
- Continuous effect từ static skill áp cho mọi object khớp, kể cả object đến sau; từ force/skill đã resolve chỉ áp cho object khớp lúc resolve. Không ghi thời hạn = hết ván.
- Counter tạo continuous effect nhưng **không phải skill**, nên null counter không xóa được.
- Text-changing effect không đổi được tên keyword, ký hiệu, tên lá, tertiary type hay form.

## Thứ tự áp continuous effect (7.5)
1. Copy (Clone★, ⟨Impersonate⟩)
2. Đổi controller
3. Text-changing
4. Đổi card type / unit type (automaton thành entity)
5. Thêm/bớt skill (null counter)
6. STR/DUR: characteristic-defining skill → hiệu ứng đặt base (⟨Atrophy⟩, shrink counter) → mọi modifier (⟪±N⟫, strength/weakness counter)

Cùng bước thì theo timestamp, cũ trước mới sau; phụ thuộc thì áp sau thứ nó phụ thuộc.

## Replacement và prevention (7.6–7.7)
- Viết bằng "instead", "skip", "enters with". Sự kiện gốc không xảy ra, nên trigger theo sự kiện gốc không chạy.
- Prevention: ⟨Aegis⟩, ⟨Fortified⟩[−N], ⟨Safeguard⟩, shield counter. DMG bị ngăn không được đánh dấu và không đổi ESS.
- Nhiều replacement cùng áp: bên bị ảnh hưởng chọn thứ tự; mỗi effect chỉ áp một lần cho một sự kiện.
