---
type: reference
game: Pryzmar TCG
tags: [pryzmar/cards]
source: Pryzmar_Cards.xlsx, Pryzmar_Decisions.md §40–§48
updated: 2026-12-26
---
# Sets
Back to [[Pryzmar TCG Hub]] · [[Card Types]] · [[Rarity & Pricing]]

> [!info] Theo Decisions §40–§48 và [Pryzmar_Cards.xlsx](file:///C:/Users/Reon/OneDrive/Documents/Personal/Pryzmar_TCG/Pryzmar_Cards.xlsx) (cập nhật 2026-12-26). Hầu hết lá còn tên và text là **TBD**: khung set đã có, đang điền keyword và chỉ số.

## Ba set đầu (§40, §42)
| Set | Màu | Số lá | Ghi chú |
|---|---|---|---|
| **Alpha** | R, G, B + 12 vô sắc | 312 | 100 lá mỗi màu. Keyword và STR/DUR của 300 lá R/G/B đã điền thử (§47) |
| **Beta** | C, M, Y + 9 vô sắc | 309 | 100 lá mỗi màu |
| **Gamma** | W, K (45 lá mỗi màu, chỉ Rare/Epic) + 35 lá mỗi màu RGBCMY + 9 vô sắc | 309 | Evolve, Hyperevolve, Transform; Instant chỉ ở W/K |
| **Tổng** | | **930** | C330 / U287 / R235 / E78, chưa tính trove |

Trove nằm ngoài 930 lá: Alpha có Ruby, Emerald, Sapphire, Diamond; Beta có Turquoise, Amethyst, Topaz; Gamma có cả 7 basic, Pearl, Onyx và 7 Special trove (TBD).

## Khung mỗi màu cơ bản (Alpha, Beta)
- **Entity** NRG 2/4/6/8/10 (giá in tối thiểu 2). Epic chỉ ở NRG cao.
- **Relic 32** = Normal 10, Equipment 9, Turret 7, Automaton 6 (NRG 2–6).
- **Spell 35** = Slow 7, Action 8, Reaction 6, Trap 6, Quick 8 (NRG 1–5).
- Mỗi màu (Alpha): 3 vanilla, 15 lá chỉ có keyword, 82 lá có text.

## Gamma
- Mỗi màu RGBCMY: 6 chuỗi tiến hóa (2 tới Stage 3, 2 tới Stage 2, 2 tới Stage 1), 3 lá Transform hai mặt, 1 lá hỗ trợ Hyperevolve, 2 spell hỗ trợ khác, cộng 11 lá thường (§42).
- Chuỗi: Precursor giá 2 hoặc 4 NRG; Evolve {4} lên Stage 1, {5} lên Stage 2, {6} lên Stage 3; Stage không in NRG cost. Mỗi chuỗi dùng chung một cặp Origin + Class.
- W/K: 3 instant mỗi màu (NRG 3 Rare, NRG 4 Rare, NRG 5 Epic).

## Cycle (§43)
- Mỗi lá có bản đối xứng ở từng màu của set (cùng slot, giá, độ hiếm, vai trò; hiệu ứng theo màu của lá).
- Cycle ID có chữ cái loại: **E** entity (E001–E072), **R** relic (R001–R052), **S** spell (S001–S056), **T** trove (T001). Một cycle RGBCMY có 6 lá (R/G/B ở Alpha, C/M/Y ở Beta); W/K đi theo cặp.
- **Legendary** gán theo nguyên cycle: E033, R032, E057, E072 và 1 lá vô sắc Gamma. Tổng 21 lá.

## Cột trên sheet set (§48)
`#, Name, Color, Type, Subtype, Class, Label, Form, Cost, Value, ⟪N⟫, Keywords, Other text, Rarity, Cycle`
- Color: R G B C M Y W K L (vô sắc). Rarity: A C U R E.
- Value = NRG Value; Cost = NRG Cost. ⟪N⟫ = STR (entity) hoặc DUR (relic).
- Lá hai mặt chiếm 2 hàng (Form = Front/Back); chuỗi tiến hóa xếp liền nhau.
- Thứ tự sắp xếp (§41): lá thường trước, trove sau; màu L, R, G, B, C, M, Y, W, K; rồi Entity, Relic, Spell; rồi NRG tăng dần; rồi Common → Epic.

## Sheet khác trong Pryzmar_Cards.xlsx
| Sheet | Nội dung |
|---|---|
| Legend | Giải thích cột, mã màu, mã độ hiếm |
| Set Metadata | Bảng cycle (tbl_Cycles) |
| Converted Cards | 91 lá chuyển từ file lá bài năm 2025 (đã có tên và text, Status "Ready") |
| Creature Cards | 137 entity mang tên sinh vật có thật, mới có tên và origin (Status "Idea") |
| Entity Tokens | 4 token entity định sẵn cũ (bảng 9 Entity Token chính thức nay nằm ở sheet `Tokens` trong `Pryzmar_Reference.xlsx`) |
| Checks | Đếm lá theo màu, NRG, deck |

Xem lá: [Pryzmar_Cards.xlsx](file:///C:/Users/Reon/OneDrive/Documents/Personal/Pryzmar_TCG/Pryzmar_Cards.xlsx) · [Website tĩnh (index.html)](file:///C:/Users/Reon/OneDrive/Documents/Personal/Pryzmar_TCG/Website/site/index.html) (hiển thị **125 lá**: 91 Converted, 25 Alpha đã có text, 9 Troves + Deck Builder).
