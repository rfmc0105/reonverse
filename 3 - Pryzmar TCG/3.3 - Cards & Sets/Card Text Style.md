---
type: reference
game: Pryzmar TCG
tags: [pryzmar/cards]
source: Pryzmar_Reference.xlsx
updated: 2026-12-13
---
# Card Text Style
Back to [[Pryzmar TCG Hub]] · [[Card Types]] · [[Symbols & Notation]]

> [!info] Chép từ sheet **Card Text Style** trong [Pryzmar_Reference.xlsx](file:///C:/Users/Reon/OneDrive/Documents/Personal/Pryzmar_TCG/Pryzmar_Reference.xlsx) ngày 2026-12-13. Cột Source cho biết quy tắc của Reon hay Claude đề xuất (đã duyệt).

| Area | Rule | Details | Source |
|---|---|---|---|
| Layout | Vertical centering | The text box content is centered from top to bottom. | Reon |
| Layout | Font size by length | Less text means a bigger font. Three steps: Large (up to about 25 words), Normal, Small (about 60 words or more). If text does not fit at Small, cut the text instead of shrinking further. | Reon (steps: Claude) |
| Layout | Flavor text | Last in the text box, in italics, below a thin rule that divides it from the rules text. Optional; dropped first when space is short. | Reon |
| Layout | One skill per paragraph | Each non-keyword skill starts a new paragraph. Keyword skills share one line, separated by commas. | Claude, approved by Reon |
| Order | Chronological order | Skills are written in the order they happen when the card is played: deploy costs and conditions, then ★Enter, then skills that work while it is on the field (static, activated, combat), then end-of-turn, then ★Leave and ★Slain. | Reon |
| Order | Keywords apart | Keyword skills are written on their own line above the non-keyword skills, and keep the same chronological order among themselves. | Reon |
| Order | Form lines | On an evolution card, "Evolves from: <name>" is the first line. Evolve and Transform lines are the last rules line, just above flavor text. | Claude, approved by Reon |
| Wording | Keyword actions underlined | Keyword actions are underlined, also when the word changes form (shield, shields, shielded). | Reon |
| Wording | Reminder text | A Themed or Signature keyword gets reminder text in italics and parentheses after it on Common cards and in the set where it first appears. Evergreen keywords never do. | Claude, approved by Reon |
| Wording | Self reference | A card refers to itself with ★ after an action (Exhaust★, Sacrifice★) or as "this <type>" (this entity, this equipment), never by its name. | Claude, approved by Reon (existing rule) |
| Wording | Skill syntax | Activated: [Cost]: effect. Triggered: Event ⇒ effect. Tags in square brackets right after the cost or event, as in the Tags sheet. | Claude, approved by Reon (existing syntax) |
| Wording | Numbers and symbols | Numbers as digits; NRG as symbols ({2}{R}); STR and DUR changes as ⟪+N⟫ / ⟪−N⟫. | Claude, approved by Reon |
| Wording | No obvious text | Do not write consequences the rules already cover. | Reon (2026-11-28) |
| Budget | Words by rarity | Rough limits for rules text: Common 30 words, Uncommon 45, Rare 60, Epic 75. Legendary cards may use the full Epic budget at Rare. | Claude, approved by Reon (guess) |
| Content | Keywords are card text | Keyword skills are part of the card text. The workbook keeps them in their own Keywords column only for lookup and design. | Reon |
| Content | Four kinds of text | A card can have only keyword skills (Text column —), only other text (Keywords column —), both, or neither. A vanilla card has neither (both columns —). | Reon |
| Content | Granted keywords | The Keywords column lists only keyword skills the card has itself. A keyword the card only gives to other units (or mentions in an effect) stays in the Text column; if the card also has that keyword itself, it goes in the Keywords column too. | Reon |
| Wording | Keyword action capitals | A keyword action starts with a capital letter only at the start of a sentence or effect (Burn 1 target entity.); elsewhere it is lowercase (…, then foresee 1). | Reon (2026-12-09) |
| Wording | NRG-only skill cost | When a keyword skill's cost is only NRG, the cost follows the name without square brackets: ⟨Hexguard⟩{2}, ⟨Blitz⟩{1}{R}. Square brackets stay for other parameters and for costs that are not only NRG: ⟨Offensive⟩[2], ⟨Fortified⟩[−1]. | Reon (2026-12-09) |
| Wording | Event scope prefixes | In event names, ★ means this unit and ☆ means a unit other than this one (☆Perish: any other unit; ☆Allied-Perish: another unit you control). ★Allied-X covers every unit you control including this one. Enemy-X has no star because it never refers to this unit. | Reon (2026-12-10) |
| Wording | Gets and gains | A unit gets a stat change (gets ⟪+1⟫) and gains a keyword skill (gains ⟨Swift⟩). | Reon (2026-12-10) |
