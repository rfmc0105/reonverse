---
type: card
game: Pryzmar TCG
color: <% await tp.system.suggester(["Red (R)","Green (G)","Blue (B)","Cyan (C)","Magenta (M)","Yellow (Y)","White (W)","Black (K)","Colorless (L)"],["R","G","B","C","M","Y","W","K","L"]) %>
card_type: <% await tp.system.suggester(["Entity","Relic","Spell","Trove"],["Entity","Relic","Spell","Trove"]) %>
subtype: 
class: 
label: 
form: 
cost: 
value: 
stat: 
keywords: 
rarity: 
cycle: 
status: Idea
created: <% tp.date.now("YYYY-MM-DD") %>
---
# <% tp.file.title %>
Back to [[Card Ideas]] · [[Card Text Style]] · [[Rarity & Pricing]]

```
<% tp.file.title %>
{Cost}                                   Value N
Type — Subtype Class · Label     (Form)
────────────────────────────
⟨Keyword⟩, ⟨Keyword⟩
Other text (mỗi skill một đoạn, theo trình tự thời gian)
────────────────────────────
Flavor text
                                          ⟪N⟫
```

## Ý tưởng
- 

## Kiểm tra
- [ ] Đúng màu theo [[Colors & Philosophy]] (● / ○, hay △ color break có trả giá)
- [ ] ⟪N⟫ theo [[Rarity & Pricing]]: bắt đầu bằng NRG, −1 mỗi keyword, +1 mỗi drawback, tối thiểu 1
- [ ] Không vượt trần bảng Values; không cost nào về 0
- [ ] Cách viết theo [[Card Text Style]]
