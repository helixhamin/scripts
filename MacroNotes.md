# Client macro changes

These instructions compare the new scripts with commit `7b9f490`. There are **ten jobs with moved or replaced page commands**. No primary abilities page moved. Job books are unchanged.

## Update the client

1. Install the updated scripts first. In the main job's book, update the **Ctrl** row. Update **Alt** wherever you use that job as a subjob, including copies in other books. Only edit rows you actually use.
2. In the tables below, each command goes in a separate FFXI macro. Copy the whole command, including `/console`. The number is the client slot. **Clear** means remove the old script command if present. Keep any personal commands.
3. Slot **2** is reserved on both rows. The old `SUB.txt` was an unconfigured placeholder. If you entered it, clear it on Ctrl+2, or Ctrl+3 on MNK, RNG, SAM and THF. The new slot 3 commands below replace it on those four jobs. A working custom SUB setup can remain in reserved slot 2.
4. Leave old directory-only and “insert weapon” placeholders empty. Existing personal weapon selections can stay where they do not conflict. For RDM slot 5, use just the EnSpikes command, without the old parenthetical comment. Backtick now toggles the two tiers.
5. Reopen the changed page in game to load the new bindings. Press the same modifier with **minus** to display its current keys. Use `//listbinds` to inspect active Windower bindings.

**Example** — For MNK/WHM, move MNK's defensive page to Ctrl+3. Set Alt+4, Alt+5 and Alt+7 to the WHM commands below. If you also play WHM main, change those three Ctrl slots in book 3.

### Exact edits

#### MNK · Book 2

| Slot | Main job (Ctrl) | Subjob (Alt) |
|---|---|---|
| 2 | **Clear** | **Clear** |
| 3 | `/console exec Macros/MNK/MNKDAbilities.txt` | `/console exec Macros/MNK/SJMNKDAbilities.txt` |

#### WHM · Book 3

| Slot | Main job (Ctrl) | Subjob (Alt) |
|---|---|---|
| 4 | `/console exec Macros/WHM/Enhance.txt` | `/console exec Macros/WHM/SJEnhance.txt` |
| 5 | `/console exec Macros/WHM/Na.txt` | `/console exec Macros/WHM/SJNa.txt` |
| 7 | `/console exec Macros/WHM/GaHealing.txt` | `/console exec Macros/WHM/SJGaHealing.txt` |

#### THF · Book 6

| Slot | Main job (Ctrl) | Subjob (Alt) |
|---|---|---|
| 2 | **Clear** | **Clear** |
| 3 | `/console exec Macros/THF/THFAbilities2.txt` | `/console exec Macros/THF/SJTHFAbilities2.txt` |

#### PLD · Book 7

| Slot | Main job (Ctrl) | Subjob (Alt) |
|---|---|---|
| 3 | `/console exec Macros/PLD/HealingSpell.txt` | `/console exec Macros/PLD/SJHealingSpell.txt` |
| 4 | `/console exec Macros/PLD/DefensiveSpell.txt` | `/console exec Macros/PLD/SJDefensiveSpell.txt` |
| 5 | `/console exec Macros/PLD/OffensiveSpell.txt` | `/console exec Macros/PLD/SJOffensiveSpell.txt` |

#### DRK · Book 8

| Slot | Main job (Ctrl) | Subjob (Alt) |
|---|---|---|
| 7 | **Clear** | **Clear** |
| 0 | `/console exec Macros/DRK/Enfeeble.txt` | `/console exec Macros/DRK/SJEnfeeble.txt` |

#### RNG · Book 11

| Slot | Main job (Ctrl) | Subjob (Alt) |
|---|---|---|
| 2 | **Clear** | **Clear** |
| 3 | `/console exec Macros/RNG/Shot.txt` | `/console exec Macros/RNG/SJShot.txt` |

#### SAM · Book 12

| Slot | Main job (Ctrl) | Subjob (Alt) |
|---|---|---|
| 2 | **Clear** | **Clear** |
| 3 | `/console exec Macros/SAM/SAMDAbilities.txt` | `/console exec Macros/SAM/SJSAMDAbilities.txt` |

#### NIN · Book 13

| Slot | Main job (Ctrl) | Subjob (Alt) |
|---|---|---|
| 3 | **Clear** | **Clear** |
| 4 | `/console exec Macros/NIN/Enhancing.txt` | `/console exec Macros/NIN/SJEnhancing.txt` |
| 5 | `/console exec Macros/NIN/Enfeebling.txt` | `/console exec Macros/NIN/SJEnfeebling.txt` |
| 6 | `/console exec Macros/NIN/ElementalIchi.txt` | `/console exec Macros/NIN/SJElementalIchi.txt` |

#### SMN · Book 15

Install the SMNMacros addon and updated SMN action scripts together. Load it with `//lua load smnmacros`. Use the same commands in the main or subjob row. The addon chooses Ctrl or Alt from your job. If you already applied the earlier nine jobs’ changes, only this section is new.

| Slot | Main job (Ctrl) | Subjob (Alt) |
|---|---|---|
| 4 | `/console smnmacros avatars` | `/console smnmacros avatars` |
| 5 | `/console smnmacros rage` | `/console smnmacros rage` |
| 6 | `/console smnmacros ward` | `/console smnmacros ward` |
| 7 | `/console smnmacros pet` | `/console smnmacros pet` |
| 8 | **Clear** | **Clear** |

Use Ctrl+= or Alt+= between pages as usual. Minus shows the loaded keys. On the avatars page, 1–6 follow element order, 7 is Carbuncle, 8 Fenrir, 9 Diabolos, 0 Cait Sith and backtick Siren. Select Rage or Ward after summoning. The addon never reloads a cleared page on its own.

#### RUN · Book 22

| Slot | Main job (Ctrl) | Subjob (Alt) |
|---|---|---|
| 4 | `/console exec Macros/RUN/Enhance.txt` | `/console exec Macros/RUN/SJEnhance.txt` |
| 5 | `/console exec Macros/RUN/Effusions.txt` | `/console exec Macros/RUN/SJEffusions.txt` |

### No other page moves

WAR, BLM (including Multi), RDM, BST, BRD, DRG, COR, PUP, DNC, SCH and GEO keep their existing functional page commands. BLU is unchanged, including its legacy placeholders. The updated `MacroMap.txt` and `SJMacroMap.txt` files are the complete templates for each job.

## Keys after opening a page

These are Windower bindings. Do **not** type them into the client as additional macros. Use Ctrl for main, Alt for sub. An unavailable action leaves a gap so the rest of the keys stay put.

| Page or family | Shared positions |
|---|---|
| Abilities | Client slot 1. Second ability page on slot 3 for MNK, RNG, SAM and THF. Backtick switches between the two. |
| More ability shortcuts | Backtick also pairs abilities with BST pet commands, COR Quick Draw, DNC sambas, DRG jumps, PUP commands or RUN runes. GEO keeps its Entrust menu. |
| Circles and related debuffs | 1 for Circle and 9 for Sepulcher, Arcane Crest, Dragon Breaker or Hamanoha. SAM uses its defensive page for these. |
| Bash | 2 for Shield Bash, Weapon Bash or Blade Bash on the primary page. |
| Healing | Slot 3 for WHM, RDM, SCH and PLD. Keys 1–6 match Cure tier, 7–0 are Regen I–IV where learned. Backtick is the existing Regen V shortcut on SCH and WHM. WHM normally lacks this spell. RUN uses the same Regen keys on Recovery. |
| Enhancing | Slot 4 on WHM, RDM, SCH, RUN and NIN. Protect and Shell families start on 1 and 2 on the mixed mage pages. Aquaveil 3, Blink 4, Phalanx 5, Stoneskin 6, Haste 7 where present. Dedicated Protect/Shell pages keep tier rows. |
| Status removal | WHM and SCH slot 5. Keys 1–7 for Poisona through Stona, 8 for Esuna, 9 for Erase, 0 for Sacrifice. |
| Divine and tank spells | Banish I–III on 1–3, Holy I–II on 4–5, Crusade 7, Foil 8 and Flash 9 where present. |
| Element order | Earth, water, wind, fire, ice, lightning, light, dark on 1–8. Used for runes, shots, maneuvers, spirits, carols, threnodies, storms and helixes. Six-element lists use 1–6. NIN backtick cycles Ichi → Ni → San → Ichi. |
| Paired nukes | RDM, SCH and GEO slots 6–8 use stone/water, aero/fire and blizzard/thunder. Keys 1–5 and 6–0 select tiers. BLM keeps one page per element with backtick for area spells. |
| Attributes | STR, DEX, VIT, AGI, INT, MND, CHR on 1–7 for Boost, Gain, Absorb, Etudes and GEO stats. BRD backtick switches Carol or Etude tiers. |
| Dark and control magic | Drain 1, Aspir I–II on 2–3, Sleep I–II on 5–6, Break 7, Stun 8. Paralyze, Slow, Silence on 1–3 on the WHM and RDM battle-debuff pages. |
| SCH | White and Black grimoire menus toggle with backtick. Cost reduction 1, Addendum 2, speed 3, area effect 4. |

Eight SP abilities formerly copied to Alt are now main-only. BLM Subtle Sorcery, BRD Clarion Call, BST Unleash, COR Cutting Cards, DNC Grand Pas, DRG Fly High, DRK Soul Enslavement and PUP Heady Artifice retain their original main positions. No retail subjob level ceiling was applied. Job-specific actions and pet moves still depend on server rules.

## Book index

Main page filenames without `.txt`, or addon commands for SMN slots 4–7. A dash is an open slot. Use the job's SJMacroMap for actual Alt commands and omissions.

| Book | Job | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 0 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | WAR | WARAbilities | — | — | — | — | — | — | — | — | — |
| 2 | MNK | MNKOAbilities | — | MNKDAbilities | — | — | — | — | — | — | — |
| 3 | WHM | WHMAbilities | — | Healing | Enhance | Na | BarElemental | GaHealing | EnfeebleDOT | Boost | Divine |
| 4 | BLM | BLMAbilities | — | Stone | Water | Aero | Fire | Blizzard | Thunder | Dark | Enfeeble |
| 5 | RDM | RDMAbilities | — | Healing | Enhance | EnSpikes | StoneWater | AeroFire | BlizzardThunder | DOT | Enfeeble |
| 6 | THF | THFAbilities | — | THFAbilities2 | — | — | — | — | — | — | Dagger |
| 7 | PLD | PLDAbilities | — | HealingSpell | DefensiveSpell | OffensiveSpell | — | — | — | — | — |
| 8 | DRK | DRKAbilities | — | Elemental | ElementalII | ElementalIII | DOT | — | Absorb | DrainEnSpikes | Enfeeble |
| 9 | BST | BSTAbilities | — | BSTPetAbilities | — | — | — | — | — | — | — |
| 10 | BRD | BRDAbilities | — | Carols | Debuffs | Threnodies | Etudes | RecoveryMisc | Stats | Resistance | Sword |
| 11 | RNG | RNGAbilities | — | Shot | — | — | — | — | — | — | — |
| 12 | SAM | SAMOAbilities | — | SAMDAbilities | — | — | — | — | — | — | — |
| 13 | NIN | NINAbilities | — | — | Enhancing | Enfeebling | ElementalIchi | — | — | — | Katana |
| 14 | DRG | DRGAbilities | — | Jumps | Wyvern | — | — | — | — | — | — |
| 15 | SMN | SMNAbilities | — | Elemental | avatars | rage | ward | pet | — | — | — |
| 16 | BLU | BLUAbilities | — | — | — | — | — | — | — | — | — |
| 17 | COR | CORAbilities | — | Quickdraw | MageRolls | MeleeRolls | OtherRolls | — | — | Marksmanship | Dagger |
| 18 | PUP | PUPAbilities | — | PetCommands | PetManeuvers | — | — | — | — | — | — |
| 19 | DNC | DNCAbilities | — | Sambas | Waltzes | Steps | Jigs | Flourishes | — | — | — |
| 20 | SCH | SCHAbilities | — | Healing | Enhance | Na | StoneWater | AeroFire | BlizzardThunder | Storm | SpikeFeeble |
| 21 | GEO | GEOAbilities | — | IndiSupport | IndiDebuffs | IndiStats | StoneWater | AeroFire | BlizzardThunder | Dark | Luopan |
| 22 | RUN | RUNAbilities | — | Runes | Enhance | Effusions | BarElemental | BarStatus | Recovery | Defense | Spikes |

## Primary ability keys

Open client slot 1, then use the keys below. These are the Ctrl actions. Alt uses the same positions with gaps where an action is omitted. A page name opens a submenu. See the minus-key help in the active layout for availability.

| Job | Backtick | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 0 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| WAR | — | Provoke | Berserk | Defender | Warcry | Aggressor | Retaliation | Warrior's Charge | Tomahawk | Restraint | Blood Rage |
| MNK | Open defensive abilities | Boost | Focus | Chi Blast | Counterstance | Footwork | Formless Strikes | Impetus | — | — | — |
| WHM | — | Divine Seal | Afflatus Solace | Afflatus Misery | Devotion | Martyr | Divine Caress | Sacrosanctity | — | — | — |
| BLM | — | Elemental Seal | Mana Wall | Enmity Douse | Manawell | Subtle Sorcery | — | Blaze Spikes | Ice Spikes | Shock Spikes | Meteor |
| RDM | — | Convert | Composure | Saboteur | Spontaneity | Temper | — | — | — | — | — |
| THF | Open THF Abilities2 | Steal | Flee | Mug | Hide | Assassin's Charge | Feint | Despoil | Conspirator | Bully | — |
| PLD | — | Holy Circle | Shield Bash | Sentinel | Cover | Rampart | Fealty | Chivalry | Divine Emblem | Sepulcher | Palisade |
| DRK | — | Arcane Circle | Weapon Bash | Last Resort | Souleater | Dark Seal | Diabolic Eye | Nether Void | Scarlet Delirium | Arcane Crest | Soul Enslavement |
| BST | Open pet commands | Charm | Gauge | Reward | Call Beast | Bestial Loyalty | Tame | Feral Howl | Killer Instinct | Unleash | — |
| BRD | — | Pianissimo | Nightingale | Troubadour | Tenuto | Marcato | Clarion Call | — | — | — | — |
| RNG | Open Shot | Sharpshot | Scavenge | Camouflage | Barrage | Shadowbind | — | — | — | — | — |
| SAM | Open defensive abilities | Hasso | Blade Bash | Sekkanoki | Konzen-ittai | Meditate | Sengikori | Hagakure | — | — | — |
| NIN | — | Yonin | Innin | Sange | Futae | Issekigan | — | — | — | — | — |
| DRG | Open Jumps | Ancient Circle | — | Angon | Call Wyvern | — | — | — | — | Dragon Breaker | — |
| SMN | — | Elemental Siphon | Apogee | Mana Cede | Assault | Release | Retreat | Avatar's Favor | Atomos | Alexander | Odin |
| BLU | — | Burst Affinity | Chain Affinity | Convergence | Diffusion | Efflux | Unbridled Learning | Unbridled Wisdom | — | — | — |
| COR | Open Quickdraw | Double-Up | Random Deal | Snake Eye | Fold | Triple Shot | Cutting Cards | — | — | — | — |
| PUP | Open Pet Commands | Activate | Deus Ex Automata | Repair | Maintenance | Role Reversal | Ventriloquy | Tactical Switch | Cooldown | Heady Artifice | — |
| DNC | Open Sambas | Contradance | Saber Dance | Fan Dance | No Foot Rise | Presto | Grand Pas | — | — | — | — |
| SCH | — | Open White Grimoire | Open Black Grimoire | Light Arts | Dark Arts | Sublimation | Modus Veritas | Enlightenment | Libra | — | — |
| GEO | Open EntrustMenu | Collimated Fervor | Theurgic Focus | Entrust | Full Circle | Lasting Emanation | Ecliptic Attrition | Life Cycle | Blaze of Glory | Dematerialize | Concentric Pulse |
| RUN | Open Runes | Vallation | Valiance | Pflug | Swordplay | Battuta | Liement | One for All | Embolden | Vivacious Pulse | — |
