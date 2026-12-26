---
type: reference
game: Pryzmar TCG
tags: [pryzmar/cards]
source: Pryzmar_Reference.xlsx
updated: 2026-12-26
---
# Tokens
Back to [[Pryzmar TCG Hub]] · [[Card Types]]

> [!info] Chép từ sheet **Tokens** trong [Pryzmar_Reference.xlsx](file:///C:/Users/Reon/OneDrive/Documents/Personal/Pryzmar_TCG/Pryzmar_Reference.xlsx) ngày 2026-12-26 (24 Relic/Trove token + 9 Entity token định sẵn trong `tbl_EntityTokens`).

Token là unit hoặc trove không có lá bài thật, thường không có NRG cost. Token rời sân thì biến mất (state-based action). Token relic cố ý đắt hơn bảng Values khoảng 1 NRG (§10).

| Name | Type | Subtype | DUR | Description |
|---|---|---|---|---|
| Amulet | Relic | Normal | 1 | [Quick]; {1}, Exhaust★, Sacrifice★: Exorcize 1 card. |
| Artificial Trove | Trove | Diamond · Special | — | Exhaust★, Sacrifice★: Generate {L}. |
| Bifocal | Relic | Normal | 1 | [Quick]; {1}, Exhaust★, Sacrifice★: Foresee 2 cards. |
| Bin | Relic | Normal | 1 | [Quick]; Exhaust★, Sacrifice★: Each player discards 1 card. |
| Book | Relic | Normal | 1 | [Quick]; {2}, Exhaust★, Sacrifice★: Draw 1 card. |
| Clock | Relic | Normal | 1 | {7}, Exhaust★, Sacrifice★: Take 1 extra turn after this one. |
| Crown | Relic | Normal | 1 | Exhaust★, Sacrifice★: Generate {H}. |
| Dagger | Relic | Normal | 1 | [Quick]; {3}, Exhaust★, Sacrifice★: Destroy 1 target enemy token. |
| Dart | Relic | Normal | 1 | [Quick]; {1}, Exhaust★, Sacrifice★: This unit deals 1 direct DMG to any 1 target. |
| Hook | Relic | Normal | 1 | {2}, Exhaust★, Sacrifice★: Dequeue 1 card. |
| Jar | Relic | Normal | 1 | [Quick]; {1}, Exhaust★, Sacrifice★: Distill 1. |
| Jug | Relic | Normal | 1 | [Quick]; {1}, Exhaust★, Sacrifice★: Gamble 1. |
| Medal | Relic | Normal | 1 | [Quick]; {1}, Exhaust★, Sacrifice★: Gain 1 ESS. |
| Mirror | Relic | Normal | 1 | Exhaust★, Sacrifice★: Clone 1 target token. |
| Monocle | Relic | Normal | 1 | [Quick]; Exhaust★, Sacrifice★: Foresee 1 card. |
| Pickaxe | Relic | Normal | 1 | {1}, Exhaust★, Sacrifice★: You can perform 1 additional unearthing this turn. |
| Prism | Relic | Normal | 1 | {1}, Exhaust★: Generate {H}. |
| Ring | Relic | Normal | 1 | Exhaust★: Generate {L}. This NRG cannot be spent to deploy forces. |
| Seal | Relic | Normal | 1 | [Quick]; {3}, Exhaust★, Sacrifice★: Negate 1 target enemy activated or triggered skill. |
| Shard | Relic | Normal | 1 | Exhaust★, Sacrifice★: Generate {L}. |
| Spade | Relic | Normal | 1 | [Quick]; {2}, Exhaust★, Sacrifice★: Bury 4 cards. |
| Trifocal | Relic | Normal | 1 | [Quick]; {2}, Exhaust★, Sacrifice★: Foresee 3 cards. |
| Urn | Relic | Normal | 1 | [Quick]; {3}, Exhaust★, Sacrifice★: Reclaim 1 card. |
| Veil | Relic | Normal | 1 | [Quick]; {2}, Exhaust★, Sacrifice★: Neutralize 1 target enemy attack. |

## Predefined Entity Tokens (9)

Bảng `tbl_EntityTokens` trong sheet **Tokens** của `Pryzmar_Reference.xlsx` (mỗi màu + vô sắc có 1 token đại diện; đang chờ Reon duyệt lại):

| Name | Color | Origin & Class | STR | Description |
|---|---|---|---:|---|
| Ember | R | Elemental | 1 | ⟨Rush⟩ |
| Sapling | G | Plant | 1 | — |
| Droplet | B | Elemental | 1 | ⟨Aerial⟩ |
| Wisp | C | Spirit | 1 | ⟨Aerial⟩ |
| Larva | M | Insect | 1 | — |
| Pebble | Y | Golem | 1 | ⟨Provocative⟩ |
| Seraph | W | Divine | 2 | ⟨Aerial⟩ |
| Shade | K | Undead | 2 | ⟨Deadly⟩ |
| Drone | L | Machine | 1 | — |
