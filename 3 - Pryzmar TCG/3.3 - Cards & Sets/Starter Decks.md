---
type: reference
game: Pryzmar TCG
tags: [pryzmar/playtest]
source: Playtest/Starter_Decks_v0.1.md
updated: 2026-12-26
---
# Starter Decks
Back to [[Pryzmar TCG Hub]] · [[Open Questions]]

> [!info] Bản chép của [Starter_Decks_v0.1.md](file:///C:/Users/Reon/OneDrive/Documents/Personal/Pryzmar_TCG/Playtest/Starter_Decks_v0.1.md) ngày 2026-12-26. File gốc trong thư mục Playtest là bản chính. File in proxy A4: [Starter_Decks_v0.1_Proxies.html](file:///C:/Users/Reon/OneDrive/Documents/Personal/Pryzmar_TCG/Playtest/Starter_Decks_v0.1_Proxies.html).

Two mono-color decks for first playtests. Every card is vanilla or has one keyword.
Text only, no art. Written 2026-11-23 (rules notes updated 2026-11-28) against the current rulebook (after the 24 clarity
fixes), Pryzmar_Decisions.md and the reference workbook.

- **Deck A: Red "Ember Vanguard"** — aggro. Fast bodies, attack bonuses, direct DMG.
- **Deck B: Yellow "Stonewall Bastion"** — fortress. Tough defenders, taunt, equipment.

Items marked **(guess)** are my own assumptions, not taken from your files. Change freely.

---

## 1. Deck sizes and structure

| Part | Size | Why |
|---|---|---|
| Main deck | 40 | Minimum in rulebook 1.3.1 (40–60). Smaller = more consistent for first tests. |
| Trove deck | 20 basic troves of the deck's color | Minimum in 1.3.1 (20–30); troves recycle to the bottom of the deck when empty. Mono-color, so no color problems. |
| Extra deck | 0 | Optional (max 20). No White/Black, evolution, pearl or onyx in starters. |

- Every card is **Common (C)**, 4 copies each, so each deck is 10 names × 4 = 40.
  Troves (ruby, topaz) are Abundant (1.3.2).
- No card appears in both decks.

---

## 2. Pricing rule used (guess)

The Values sheet sets ceilings for *effects* (DMG, temporary STR, Strengthen, draw...) but
has no row for an entity's **base STR per NRG**. I used this baseline:

| Rule | Value |
|---|---|
| Vanilla entity | **STR = NRG** (1→1, 2→2, 3→3, 4→4, 5→5), chosen by Reon 2026-11-23 |
| One keyword | −1 STR from vanilla **(guess)** |
| ⟨Berserk⟩ (a drawback) | +1 STR over vanilla **(guess)** |
| ⟨Offensive⟩ / ⟨Defensive⟩ | Always N = 2, so the entity hits/holds 1 harder than vanilla on its "good" side and 1 weaker on the other |

**1-cost entities are always vanilla** (Reon, 2026-11-23): at 1 NRG a keyword would leave 0 STR, so no 1-cost entity has a keyword.

Spells and the equipment did not change when the curve moved from NRG + 1 to NRG.

Spells and the equipment are checked against the Values sheet (Value = Rate × NRG^Curve,
rounded to ½; ceiling, not target):

| NRG | Dealing DMG ceiling | Strengthen (permanent STR) ceiling |
|---|---|---|
| 1 | 1 | 0.5 |
| 2 | 2 | 1 |
| 3 | 3 | 1.5 |
| 4 | 4 | 2.5 |

---

## 3. Deck A — Red "Ember Vanguard" (40 + 20 ruby)

Plan: deploy cheap entities early, clear blockers with direct DMG, attack every turn.

### Entities (28)

| # | Name | Cost | Type line | STR | Text | Price check |
|---|---|---|---|---|---|---|
| 4 | Cinder Imp | {R} | Entity — Goblin Rogue | ⟪1⟫ | — | Vanilla 1 NRG = 1 |
| 4 | Kindle Scout | {R} | Entity — Human Rogue | ⟪1⟫ | — | Vanilla 1 NRG = 1 |
| 4 | Flame Lancer | {1}{R} | Entity — Human Knight | ⟪2⟫ | — | Vanilla 2 NRG = 2 |
| 4 | Ashfang Raider | {1}{R} | Entity — Orc Berserker | ⟪3⟫ | ⟨Berserk⟩ *(This entity attacks during each combat if able.)* | 2 + 1 for drawback = 3 **(guess)** |
| 4 | Storm Courier | {2}{R} | Entity — Elemental | ⟪2⟫ | ⟨Rush⟩ *(This entity can attack and exhaust itself to pay costs during the turn it comes under your control.)* | 3 − 1 = 2 |
| 4 | Pyre Brute | {2}{R} | Entity — Giant Warrior | ⟪2⟫ | ⟨Offensive⟩[2] *(★Attack ⇒ [EoT]; This entity gets ⟪+2⟫.)* | 3 − 1 = 2; attacks as 4 |
| 4 | Thunderhide Drake | {3}{R} | Entity — Dragon | ⟪4⟫ | — | Vanilla 4 NRG = 4 |

### Spells (12)

| # | Name | Cost | Type | Text | Price check |
|---|---|---|---|---|---|
| 4 | Ember Flick | {R} | Spell — Quick | This spell deals 1 direct DMG to any 1 target. | 1 NRG ceiling 1 |
| 4 | Fire Lash | {1}{R} | Spell — Action | This spell deals 2 direct DMG to any 1 target. | 2 NRG ceiling 2 |
| 4 | Thunder Spear | {2}{R} | Spell — Quick | This spell deals 3 direct DMG to any 1 target. | 3 NRG ceiling 3 |

Curve: 1 NRG ×12, 2 NRG ×12, 3 NRG ×12, 4 NRG ×4.

---

## 4. Deck B — Yellow "Stonewall Bastion" (40 + 20 topaz)

Plan: hold the ground with ready defenders (they strike back, and you gain 3 ESS when an
attacker perishes and yours survives), then attack with bigger bodies late.

### Entities (28)

| # | Name | Cost | Type line | STR | Text | Price check |
|---|---|---|---|---|---|---|
| 4 | Pebble Golem | {Y} | Entity — Golem Guardian | ⟪1⟫ | — | Vanilla 1 NRG = 1 |
| 4 | Ironbark Militia | {1}{Y} | Entity — Dwarf Warrior | ⟪2⟫ | — | Vanilla 2 NRG = 2 |
| 4 | Shieldwall Recruit | {1}{Y} | Entity — Human Guardian | ⟪1⟫ | ⟨Provocative⟩ *(Enemy entities cannot attack allied entities without ⟨Provocative⟩.)* | 2 − 1 = 1 |
| 4 | Bronzehide Golem | {2}{Y} | Entity — Golem | ⟪2⟫ | ⟨Fortified⟩[−1] *(This unit takes 1 less DMG.)* | 3 − 1 = 2 |
| 4 | Quarry Giant | {2}{Y} | Entity — Giant Warrior | ⟪3⟫ | — | Vanilla 3 NRG = 3 |
| 4 | Granite Warden | {3}{Y} | Entity — Dwarf Guardian | ⟪3⟫ | ⟨Defensive⟩[2] *(★Defend ⇒ [EoT]; This entity gets ⟪+2⟫.)* | 4 − 1 = 3; defends as 5 |
| 4 | Mountain Colossus | {4}{Y} | Entity — Giant | ⟪5⟫ | — | Vanilla 5 NRG = 5 |

### Spells and relics (12)

| # | Name | Cost | Type | Text | Price check |
|---|---|---|---|---|---|
| 4 | Ironclad Plate | {1}{Y} | Relic — Equipment, DUR ⟪2⟫ | *(★Enter ⇒ Attach this equipment to 1 target allied entity.)* The entity this equipment is attached to gets ⟪+1⟫. {1}: Attach this equipment to 1 target allied entity. | Permanent +1 STR at 2 NRG = ceiling 1. It stays on the field when the entity leaves, so it is slightly above a one-shot Strengthen **(guess: OK because re-attaching costs {1})** |
| 4 | Bedrock Stand | {1}{Y} | Spell — Quick | Neutralize 1 target enemy attack. *(Remove that attacking entity from combat.)* | No Values row. Veil token does this for {2} + making the token, so {1}{Y} on a card **(guess)** |
| 4 | Gravel Storm | {2}{Y} | Spell — Action | Bombard 3. *(Deal 3 direct DMG divided as you choose among any number of target units.)* | 3 NRG ceiling 3.5, and divided DMG is flexible, so 3 |

Curve: 1 NRG ×4, 2 NRG ×16, 3 NRG ×12, 4 NRG ×4, 5 NRG ×4.

---

## 5. Rules these decks will test

Each card is there to exercise one rule people will hit early:

- **Entities enter ready but can't attack or pay Exhaust★ costs this turn** (2.4, 6.3): every entity. ⟨Rush⟩ (Storm Courier) is the only way around it.
- **Ready defenders strike back; exhausted ones don't** (6.4): Red attackers vs Yellow walls; ⟨Berserk⟩ forces Red to attack into bad blocks.
- **One attack at a time** (6.1, 6.3): Red can clear a blocker with one attacker, then send the next one at the player.
- **Must target an entity if the defender has one** (6.3): why Red needs direct DMG, and why ⟨Provocative⟩ matters.
- **ESS from kills and damage** (6.6, rules of 2026-11-28): 3 per enemy entity killed; on a mutual kill only the active player gains, so Yellow needs defenders that survive.
- **Unearthing / queue / rally** (5.3, 5.4): every turn; rally gives cards back.
- **Direct DMG to players** (6.6): now gains Red that much ESS and counts as a breach (so the opponent may rally).
- **Neutralize, Bombard, Equipment** (Yellow's three non-entities).

Not in these decks on purpose: ⟨Aerial⟩, ⟨Swift⟩, counters, tokens, extra deck, multi-color
payment. Good next additions once the basics feel right.

## 6. What to record per game

Starting player and winner; final ESS for both; turn the game ended; mulligans; times
each player rallied; cards left in main deck; any card that felt clearly too strong or useless.
That gives data for the open items in Decisions §12 (first-player edge, game length, hand size).

---

## 7. Kết quả mô phỏng Monte Carlo (2026-12-24)

Chạy 10,500+ ván qua `Tools/simulate_playtest.py` (chi tiết tại [Monte_Carlo_Report.md](file:///C:/Users/Reon/OneDrive/Documents/Personal/Pryzmar_TCG/Analysis/Monte_Carlo_Report.md)):

- **Lợi thế đi trước/sau (Design Issue #3)**: Với luật P1 bỏ rút lượt 1 + P2 có Artificial Trove, **P2 đang lợi hơn P1** (P1 thắng **45.6%** ở Red vs Yellow, **46.4%** Yellow mirror, **29.4%** Red mirror).
- **Cân bằng 2 deck v0.1**: Yellow "Stonewall Bastion" thắng **82.9%** vs Red "Ember Vanguard" **17.1%** (phản đòn khi ready + ⟨Fortified⟩/⟨Defensive⟩/Neutralize/Bombard khắc chế mạnh các entity nhỏ của Red).
- **Cạn deck 40 lá (Design Issue #4)**: **0%** thua vì cạn deck; 100% ván kết thúc bằng 30 ESS sau trung bình **12.5–14.9 lượt tổng** (~6–7.5 lượt/người).
- **5 Gem Counter (§18)**: Trove quay vòng ~**3.8 lần/người/ván**; NRG tăng mượt 2 → 4 → 6 → 8 ở lượt 4.
- **Hand size tối đa 8 & Rally**: Cuối lượt trung bình còn **2.36 lá**, **0.00** lần phải bỏ bài tràn tay, **0.55–1.57** lần Rally/người.
