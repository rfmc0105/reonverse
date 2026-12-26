---
type: reference
game: Pryzmar TCG
tags: [pryzmar/cards]
source: Pryzmar_Rulebook.docx, Pryzmar_Reference.xlsx
updated: 2026-12-13
---
# Card Types
Back to [[Pryzmar TCG Hub]] · [[Sets]] · [[Card Text Style]]

> [!info] Tóm tắt từ rulebook 2.1–2.2 và sheet **Relic & Spell Types** trong [Pryzmar_Reference.xlsx](file:///C:/Users/Reon/OneDrive/Documents/Personal/Pryzmar_TCG/Pryzmar_Reference.xlsx).

## Các phần của lá
Name · NRG Cost · Illustration · Type line · Text box · STR (entity, góc dưới phải) hoặc DUR (relic) · Color.

## Type line 3 tầng (2.1.4)
| Tầng | Là gì | Ví dụ |
|---|---|---|
| Primary | Card type: Entity, Relic, Spell, Trove | Entity |
| Secondary | Entity: origin + class. Relic/spell: subtype. Trove: tên đá | Insect Warrior |
| Tertiary | Nhãn tùy chọn sau dấu chấm giữa: **Legendary** (mọi lá), **Basic/Apex/Special** (trove) | · Legendary |

Ví dụ: `Entity — Insect Warrior`, `Trove — Ruby · Basic`, `Trove — X · Special · Legendary`.
**Form** in riêng, ngoài type line: Precursor, Stage 1/2/3 (Evolve), Front/Back (lá hai mặt Transform).

## Entity
- Unit chính để tấn công, phòng thủ, kích hoạt skill. Deploy ở main phase của mình khi stack trống.
- Vào sân **ready**, nhưng chỉ entity **settled** mới tấn công hay trả Exhaust★.
- Có tối đa **1 origin**, và ít nhất một origin và/hoặc class. Xem [[Origins & Classes]].

## Relic (4 subtype)
| Subtype | Luật nội tại |
|---|---|
| Normal | Không có skill nội tại |
| Equipment | ★Enter ⇒ Attach this equipment to 1 target allied entity. [Cost]: Attach ... Không có entity thì ở lại sân, không gắn. |
| Turret | Vào sân với 1 ammo counter; Allied Check-up ⇒ thêm 1 ammo counter. Skill của turret tiêu ammo. |
| Automaton | [Cost]: [EoT]; trở thành entity, DUR thành STR. DMG đánh dấu không bị xóa ở Clean-up. |

Relic vào sân ready, luôn settled (khi không phải entity), không tấn công hay phòng thủ được. Kẻ địch chỉ nhắm được relic khi bạn không còn entity.
Đã bỏ: Weapon (nay là Turret, charge counter thành ammo counter) và Jewel (§27–§28).

## Spell (6 tốc độ)
| Tốc độ | Khi nào deploy |
|---|---|
| Slow | Main phase của mình, stack trống |
| Action | Main hoặc combat phase của mình, stack trống |
| Reaction | Chỉ khi stack không trống; chỉ bị đáp lại bằng reaction khác |
| Trap | Lượt đối thủ, khi có priority; deploy được từ queue nếu không phải lá đầu/cuối |
| Quick | Bất cứ khi có priority |
| Instant | Bất cứ khi có priority, không thể bị đáp trả; mỗi người 1 instant mỗi lượt. Chỉ có ở W và K (Gamma) |

## Trove
- Nguồn NRG, lên sân bằng unearth thay vì deploy. Không phải unit.
- Basic (7: ruby, emerald, sapphire, turquoise, amethyst, topaz, diamond; Abundant), Apex (pearl, onyx; Common; 2 NRG mỗi lần harvest), Special (mọi trove khác, tự ghi luật; ví dụ token Artificial Trove).
- Xem [[Resources & Costs]].

## Token
Unit hoặc trove không có lá thật. Xem [[Tokens]].
