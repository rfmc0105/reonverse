---
type: rules
game: Pryzmar TCG
tags: [pryzmar/rules]
source: Pryzmar_Rulebook.docx
updated: 2026-12-13
---
# Combat & Damage
Back to [[Pryzmar TCG Hub]] · [[Rules Overview]] · ← [[Resources & Costs]] · [[Stack & Effects]] →

> [!info] Tóm tắt từ [Pryzmar_Rulebook.docx](file:///C:/Users/Reon/OneDrive/Documents/Personal/Pryzmar_TCG/Pryzmar_Rulebook.docx), chương 6. Rulebook là bản gốc; nếu ghi chú này khác rulebook thì theo rulebook.

## Trình tự
1. **Wind-up**: defending player là **đối thủ có nhiều ESS nhất** (hòa thì bạn chọn). Chỉ một defending player mỗi combat phase.
2. **Line-up** (mỗi đòn): chọn 1 entity **ready, settled, chưa tấn công lượt này**, exhaust nó để tấn công.
   - Nếu defending player có entity (ready hay exhausted), attacker **phải** nhắm một entity. Chỉ khi họ không có entity mới được nhắm relic hoặc chính người chơi.
   - Hạn chế không cho nhắm entity (⟨Intimidate⟩, ⟨Coward⟩, ⟨Challenger⟩, ⟨Provocative⟩) **không** mở đường đánh relic hay người chơi. ⟨Aerial⟩ là cách duy nhất để vượt.
   - Kiểm tra hạn chế và yêu cầu tấn công, trả cost tấn công.
3. **Damage**: attacker gây DMG bằng STR. Defending entity chỉ phản đòn nếu nó **ready khi damage step bắt đầu**; entity exhausted vẫn nhận DMG nhưng không gây. Không có bước khai báo, không dùng stack.
   - ⟨Swift⟩: DMG chia thành lượt (pass); Swift đánh trước, kiểm tra state-based action giữa các lượt. ⟨Multistrike⟩ thêm một lượt.
   - Sau đó có thể khai báo đòn tiếp theo hoặc sang Wind-down.
4. **Wind-down**: một lần cuối combat. Hiệu ứng "until end of combat" hết, mọi unit rời combat.

Mỗi entity tấn công tối đa 1 lần mỗi lượt. Entity bị đánh vẫn tính là **defends** dù exhausted (cho ★Fight, ★Survive, ⟨Doom⟩, ⟨Fragile⟩).

## Damage (6.6)
- **Combat DMG** từ combat; **direct DMG** từ force hoặc skill.
- DMG trên entity được đánh dấu đến Clean-up. Tổng DMG ≥ STR thì entity perish (critical damage). DMG trên relic so với DUR và **không** bị xóa ở Clean-up.
- **Lethal DMG** làm unit perish bất kể số lượng (nguồn có ⟨Deadly⟩, hoặc unit có burn counter).
- ⟨Piercing⟩: phần DMG vượt quá mức cần để giết defending entity đi vào người chơi, nên tính là breach và cho ESS.

## ESS từ combat
| Sự kiện | ESS |
|---|---|
| Nguồn allied gây DMG lên đối thủ | Bằng số DMG |
| Kill entity không phải token | 3 |
| Kill relic không phải token | 2 |
| Kill token unit | 1 |
| Kill unit của chính mình | 0 |

Hai entity giết nhau trong cùng một đòn: chỉ active player nhận ESS.

> [!example] Ví dụ (rulebook)
> Entity 3 STR đánh entity ready 2 STR. Con 2 STR perish, attacker sống với 2 DMG đánh dấu, người tấn công nhận 3 ESS. Nếu cả hai đều 3 STR và defender ready thì cả hai perish, chỉ người tấn công nhận 3 ESS.
