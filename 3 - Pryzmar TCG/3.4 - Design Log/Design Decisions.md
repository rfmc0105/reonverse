---
type: log
game: Pryzmar TCG
tags: [pryzmar/design]
source: Pryzmar_Decisions.md
updated: 2026-12-26
---
# Design Decisions
Back to [[Pryzmar TCG Hub]] · [[Open Questions]] · [[Name History]]

> [!info] Mục lục ngắn của [Pryzmar_Decisions.md](file:///C:/Users/Reon/OneDrive/Documents/Personal/Pryzmar_TCG/Pryzmar_Decisions.md) (§1–§54, cập nhật đến 2026-12-10). File gốc ghi đầy đủ lý do và các thay đổi; đây chỉ là bản tra nhanh. Quyết định đã chốt thì không đề xuất đổi lại trừ khi Reon yêu cầu.

## Nền tảng (§1–§13)
| § | Chủ đề | Tóm tắt |
|---|---|---|
| 1 | Thắng và ESS | 30 ESS thắng. ESS từ DMG lên đối thủ và kill (3/2/1). Green, White được gain ESS ngoài combat |
| 2 | Deck, rarity | Main 40–60, trove 20–30, extra ≤ 20. Rarity theo tên lá trên mọi deck |
| 3 | Mở đầu, nhịp lượt | Hand 6, rút 2, người đi trước rút 0 lượt đầu, người khác nhận Artificial Trove, hand tối đa 8 |
| 4 | Queue, Rally, Dequeue | Queue, Dequeue (lấy lá dưới cùng), Rally khi bị breach |
| 5 | Combat | Combat tuần tự, phải đánh entity trước, phản đòn khi ready, vào sân ready nhưng chưa settled |
| 6 | Trigger, zone | Skill nhìn lại (look back) theo MTG 603.6/603.10a |
| 7 | Counter | Counter không phải skill; strength/weakness triệt tiêu; bleed chỉ còn banish lá trên cùng deck |
| 8 | Cách viết | Tag, ⟨ ⟩ cho keyword, ⟪ ⟫ cho STR/DUR, "deploy" thay "play" |
| 9 | Tên đã chốt | Danh sách đổi tên keyword, action mới (Gamble, Distill, Seize...) |
| 10 | Màu | Cân bằng theo vai trò; Colorless trung tính, không vượt trội |
| 11 | Values | Trần sức mạnh = Rate × NRG^Curve (giả thuyết) |
| 12–13 | Việc còn mở | Xem [[Open Questions]] |

## Luật (2026-11-23 đến 12-05)
| § | Ngày | Tóm tắt |
|---|---|---|
| 14 | 11-23 | Làm rõ 24 điểm luật: chọn mục tiêu, Swift/Multistrike, Piercing, Instant, Equipment, Automaton |
| 15 | 11-28 | Bleed mới, combat tuần tự, định nghĩa kill, "any 1 target" |
| 16–18 | 11-29/30 | Gem → **Trove**, extraction → **unearth**, tier Basic/Apex/Special, gem counter 5, Harvest, ESS một tổng, defending player = người nhiều ESS nhất |
| 19 | 11-30 | Basic colors / apex colors; ký hiệu {H} {A} {O} |
| 20 | 11-30 | **Asset** = unit hoặc trove trên sân |
| 21–24 | 12-02 | 43 origin, 39 class, sheet Converted Cards và Creature Cards |
| 25 | 12-02 | Secondary mechanic và **color break** △ |
| 26–28 | 12-02 | Shield counter; **Settled**; relic vào sân ready; Weapon → Turret; bỏ Jewel; luật Reaction mới |
| 29–30 | 12-03/04 | ★Returned → ★Ascended; "any target" |
| 31–33 | 12-04/05 | Freeze, Petrify, Paralyze, Shrink; Bounty, Usurp |
| 34–35 | 12-05 | Type line 3 tầng; Precursor/Evolution; Evolve, Hyperevolve, Transform |
| 36 | 12-05 | Bậc keyword Evergreen / Recurring / Themed / Signature (+ Core). Xem [[Keyword Tiers]] |

## Đổi tên và set (2026-12-06 đến 12-10)
| § | Ngày | Tóm tắt |
|---|---|---|
| 37 | 12-06 | **Đổi tên game Rising Force → Pryzmar**. Xem [[Name History]] |
| 38 | 12-06 | ★Attacked → ★Defend, ★Defeat → ★Slay/★Slain, ★Aim → ★Target |
| 39 | 12-06 | Pearl/onyx không tính vào giới hạn 20 của extra deck |
| 40–44 | 12-06 | Ba set Alpha/Beta/Gamma, sắp xếp sheet, Gamma 35 lá mỗi màu, Cycle ID, Legendary, Form. Xem [[Sets]] |
| 45 | 12-06 | Luật Limited; quy tắc ghi card text. Xem [[Card Text Style]] |
| 46–47 | 12-06 | Color Matrix khớp set; Aerial ở mọi màu; keyword của Alpha (Claude đề xuất, Reon đang duyệt) |
| 48 | 12-07/09 | Tên cột ngắn và thứ tự cột trên sheet set; Value = NRG Value |
| 49 | 12-07 | Quy tắc định giá. Xem [[Rarity & Pricing]] |
| 50–53 | 12-10 | Bộ event sát thương: Strike/Inflict/Wound, Struck/Inflicted/Wounded, **Breach** (thay Hit)/Breached; Slay/Slain mở rộng; ★Banished, ★Draw, ★Discard |
| 54 | 12-10 | Tiền tố event ★, ☆, Allied-, Enemy-; ★Deploy, ★Activate; công thức Blitz mới, Blitz chỉ cho entity; review Alpha Đỏ |

## Phân tích (thư mục Analysis)
Monte_Carlo_Report (2026-12-24), Change_List_2026-11-28 / 11-30 / 12-02, Change_List_ReadyRetaliation, Combat_Families, Mechanics_Research_2026-12-05, Rulebook_Clarity_Review, Design_Issues_Archive, Cards_Conversion_Archive.xlsx.
