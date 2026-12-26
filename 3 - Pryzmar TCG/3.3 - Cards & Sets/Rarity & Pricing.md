---
type: reference
game: Pryzmar TCG
tags: [pryzmar/cards]
source: Pryzmar_Reference.xlsx
updated: 2026-12-13
---
# Rarity & Pricing
Back to [[Pryzmar TCG Hub]] · [[Sets]] · [[Card Types]]

> [!info] Chép từ sheet **Rarity** và **Values** trong [Pryzmar_Reference.xlsx](file:///C:/Users/Reon/OneDrive/Documents/Personal/Pryzmar_TCG/Pryzmar_Reference.xlsx) ngày 2026-12-13. Bảng Values là **giả thuyết, chưa playtest**.

## Rarity

Số bản đếm **theo tên lá, trên mọi deck** của một người chơi (rulebook 1.3.2). Limited không giới hạn số bản.

| Rarity | Mã | Số bản tối đa |
|---|---|---|
| Abundant | A | Không giới hạn (basic trove) |
| Common | C | 4 (cả Pearl, Onyx) |
| Uncommon | U | 3 |
| Rare | R | 2 |
| Epic | E | 1 |

Lá **Legendary** luôn Rare hoặc Epic. Epic chỉ có ở NRG cao.

## Pricing rules (Reon, 2026-12-07)

- No cost is ever reduced to 0, including alternative costs (Mischief, Blitz) and cost reductions.
- Entity STR / relic DUR start at NRG, −1 per keyword skill, +1 per drawback, minimum 1.
- Common cards: non-keyword skills (which may refer to keyword skills) lean overpriced or mediocre, not necessarily bad or a drawback.
- Colorless is an advantage: one stat is 1 lower (colorless units: STR/DUR = NRG − 1 before keywords).
- White and black are higher-tier colors and may be slightly stronger, for example STR = NRG while still having a skill.
- Trên các sheet set, lá NRG từ 6 trở lên có 2 ký hiệu màu trong Cost (ví dụ {4}{R}{R}) (§40).
- Blitz = đúng Value của lá, số pip màu = ceil(Value/2), tối thiểu 2; chỉ dùng cho entity (§54).

## Bảng Values (trần sức mạnh)

Mỗi dòng là mức **tối đa** một hiệu ứng được cho với số NRG đó; lá có thể yếu hơn, không được mạnh hơn. Value = Rate × NRG^Curve, làm tròn đến ½. Ba cột chi phí (Paying ESS, Sacrificing Token, Sacrificing Non-Token Unit) đọc ngược: là mức **tối thiểu** lá phải đòi.

| Curve | 1.1 | 1 | 1.1 | 1.1 | 1.2 | 1 | 1 | 1 | 1 |
|---|---|---|---|---|---|---|---|---|---|
| Parameter | Paying ESS | Dealing DMG | [EoT] ⟪+N⟫ (temporary STR) | Strengthen (permanent STR) | Drawing Card | Removing Counter | Sacrificing Token | Sacrificing Non-Token Unit | Gaining ESS |
| Rate | 1.5 | 1 | 1 | 0.5 | 0.75 | 2 | 1 | 0.5 | 1 |
| NRG paid | Paying ESS | Dealing DMG | [EoT] ⟪+N⟫ (temporary STR) | Strengthen (permanent STR) | Drawing Card | Removing Counter | Sacrificing Token | Sacrificing Non-Token Unit | Gaining ESS |
| 1 | 1.5 | 1 | 1 | 0.5 | 1 | 2 | 1 | 0.5 | 1 |
| 2 | 3 | 2 | 2 | 1 | 1.5 | 4 | 2 | 1 | 2 |
| 3 | 5 | 3 | 3.5 | 1.5 | 3 | 6 | 3 | 1.5 | 3 |
| 4 | 7 | 4 | 4.5 | 2.5 | 4 | 8 | 4 | 2 | 4 |
| 5 | 9 | 5 | 6 | 3 | 5 | 10 | 5 | 2.5 | 5 |
| 6 | 11 | 6 | 7 | 3.5 | 6.5 | 12 | 6 | 3 | 6 |
| 7 | 13 | 7 | 8.5 | 4.5 | 7.5 | 14 | 7 | 3.5 | 7 |
| 8 | 15 | 8 | 10 | 5 | 9 | 16 | 8 | 4 | 8 |
| 9 | 17 | 9 | 11 | 5.5 | 10.5 | 18 | 9 | 4.5 | 9 |
