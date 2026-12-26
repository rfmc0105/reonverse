---
type: log
game: Pryzmar TCG
tags: [pryzmar/design]
source: Pryzmar_Decisions.md §12–§13, Reference: Design Issues
updated: 2026-12-26
---
# Open Questions
Back to [[Pryzmar TCG Hub]] · [[Design Decisions]] · [[Starter Decks]]

> [!warning] Chưa chốt, cần playtest hoặc Reon quyết. Cập nhật ngày 2026-12-26 từ Decisions §12–§13, sheet Design Issues và [Monte_Carlo_Report.md](file:///C:/Users/Reon/OneDrive/Documents/Personal/Pryzmar_TCG/Analysis/Monte_Carlo_Report.md).

## Chờ playtest (§12)
- [ ] Lợi thế người đi trước và độ dài ván mục tiêu (Design Issues #3) — *Mô phỏng Monte Carlo 2026-12-24: với luật P1 bỏ rút lượt 1 + P2 có Artificial Trove, **P2 đang lợi hơn P1** (P1 thắng 45.6% Red vs Yellow, 46.4% Yellow mirror, 29.4% Red mirror); trung bình 12.5–14.9 lượt tổng. Cần thử chỉnh luật mở đầu (vd. P1 rút 1 lá lượt 1 hoặc bỏ Artificial Trove).*
- [ ] Cân bằng Starter Deck v0.1 — *Mô phỏng 2,000 ván: Yellow thắng **82.9%** vs Red **17.1%**. Cần chỉnh lại Red vs Yellow hoặc viết Starter Deck v0.2.*
- [ ] Deck 40 lá rút 2 lá mỗi lượt (Design Issues #4) — *Mô phỏng 2026-12-24: 0% cạn deck ở Starter v0.1 (ván kết thúc bằng 30 ESS sau ~6–7.5 lượt/người); vẫn cần test với Cyan (extra turn) và Bleed.*
- [ ] Số lá trên tay cuối lượt, số lần discard, tỷ lệ mulligan (hand tối đa 8) — *Mô phỏng 2026-12-24: trung bình còn 2.36 lá cuối lượt, 0 lần bỏ bài tràn tay, 0.55–1.57 lần Rally/người.*
- [ ] Các con số trong bảng Values ([[Rarity & Pricing]]).
- [ ] Luật phản đòn khi ready: Tireless, Stun, Riptide, Muster mạnh/yếu ra sao; ở 4 người entity đã tấn công bị bỏ ngỏ suốt 3 lượt đối thủ (Design Issues #7).
- [ ] Gem counter 5 trên mỗi trove (§18) — *Mô phỏng 2026-12-24: quay vòng ~3.8 lần/người/ván, NRG lên mượt 2→4→6→8 ở lượt 4.*

## Việc còn mở trong workbook & công cụ
- [x] Thêm nhóm entity token định sẵn vào sheet Tokens (Design Issues #1) — *Đã thêm bảng `tbl_EntityTokens` (9 token) vào `Pryzmar_Reference.xlsx` ngày 2026-12-24; cần Reon duyệt lại danh sách 9 token.*
- [x] Thêm Exhaust và Ready vào sheet Actions (Design Issues #2) — *Đã thêm (Tier `Core`, dùng từ `asset` theo §20) ngày 2026-12-24.*
- [x] Website (`data.js`, `index.html`) cập nhật theo §51–§52 — *Đã cập nhật ngày 2026-12-24: xuất 125 lá, sửa `hit` → `breach`, thêm 5 tab Keywords & Reference, lọc Set, tích hợp Deck Builder (`#deck`).*
- [ ] Duyệt lại 9 Entity Token định sẵn trong sheet `Tokens` (`Pryzmar_Reference.xlsx`).
- [ ] Đồng bộ lại số lá Trove deck trong `Pryzmar_Decisions.md` §2 (ghi `30–40`) so với Rulebook 1.3.1 & Starter Decks (ghi `20–30`), và sửa chữ `hit` còn sót ở §4 thành `breach`.
- [ ] Atrophy vẫn viết "Change the defending entity's base STR to 1" thay vì dùng Shrink (§33).
- [ ] Harvest và Rally chưa có dòng trong Color Matrix (§33).
- [ ] Evolve: wording lá nhảy cóc, các lá Precursor/Stage mẫu (§34).
- [ ] Màu của Freeze, Paralyze, Petrify, Shrink, Bounty, Usurp, Hyperevolve là đề xuất của Claude, chưa duyệt từng dòng (§33, §35).
- [ ] Keyword của Alpha (§47): Claude đề xuất, Reon đang duyệt.
- [ ] Tên "Artificial Trove" là tên mặc định của Claude, Reon chưa xác nhận (§17).
- [ ] ★Banished và ★Leave chưa có biến thể Enemy (§53). Có thêm ★Killed hay không (§51).
- [ ] ★ và ☆ dễ nhầm khi in nhỏ, cần thử khi làm frame (§54).

## Chưa làm khác
- [ ] Kiểm tra nhãn hiệu và tên miền "Pryzmar" (WIPO, USPTO, J-PlatPat).
- [ ] Đặt tên và viết text cho các lá TBD trong Alpha/Beta/Gamma.
- [ ] Vấn đề draft của Alpha/Beta/Gamma hiện tại được bỏ qua; sẽ xử lý ở các set sau (§45).
