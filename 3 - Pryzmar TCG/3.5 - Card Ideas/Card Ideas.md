---
type: moc
game: Pryzmar TCG
tags: [pryzmar/cards]
---
# Card Ideas
Back to [[Pryzmar TCG Hub]] · [[Card Text Style]] · [[Rarity & Pricing]]

Tạo note mới trong thư mục này để ghi ý tưởng lá bài; Templater tự điền khung (màu, type, cost, keyword, text). Khi lá đã chốt, chép sang Pryzmar_Cards.xlsx.

```dataview
TABLE color AS "Color", card_type AS "Type", value AS "Value", rarity AS "Rarity", status AS "Status"
FROM "3 - Pryzmar TCG/3.5 - Card Ideas"
WHERE type = "card"
SORT color ASC, value ASC
```
