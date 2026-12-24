# Client macro changes

These instructions compare the new scripts with commit `7b9f490`. There are **ten jobs with moved or replaced page commands**. No primary abilities page moved. Job books are unchanged.

## Update the client

1. Install the updated scripts first. In the main job's book, update the **Ctrl** row. Update **Alt** wherever you use that job as a subjob, including copies in other books. Only edit rows you actually use.
2. In the tables below, each command goes in a separate FFXI macro. Copy the whole command, including `/console`. The number is the client slot. **Clear** means remove the old script command if present. Keep any personal commands.
3. Install WSMacros and enter `/console wsmacros` on **Ctrl+2** in every main job book. Alt+2 stays reserved. If you use a custom SUB macro on Ctrl+2, place the WSMacros command in another free client slot instead.
4. Leave old directory-only and “insert weapon” placeholders empty. Existing personal weapon selections can stay where they do not conflict. For RDM slot 5, use just the EnSpikes command, without the old parenthetical comment. Backtick now toggles the two tiers.
5. Reopen the changed page in game to load the new bindings. Press the same modifier with **minus** to display its current keys. Use `//listbinds` to inspect active Windower bindings.

**Example** — For MNK/WHM, move MNK's defensive page to Ctrl+3. Set Alt+4, Alt+5 and Alt+7 to the WHM commands below. If you also play WHM main, change those three Ctrl slots in book 3.

### Exact edits

#### MNK · Book 2

| Slot | Main job (Ctrl) | Subjob (Alt) |
|---|---|---|
| 2 | `/console wsmacros` | **Clear** |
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
| 2 | `/console wsmacros` | **Clear** |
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
| 2 | `/console wsmacros` | **Clear** |
| 3 | `/console exec Macros/RNG/Shot.txt` | `/console exec Macros/RNG/SJShot.txt` |

#### SAM · Book 12

| Slot | Main job (Ctrl) | Subjob (Alt) |
|---|---|---|
| 2 | `/console wsmacros` | **Clear** |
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

WAR, BLM (including Multi), RDM, BST, BRD, DRG, COR, PUP, DNC, SCH and GEO keep their existing functional page commands. BLU uses BLUMacros on slots 3 through 0. The updated `MacroMap.txt` and `SJMacroMap.txt` files are the complete templates for each job.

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

## Weapon skills

Copy the wsmacros folder into Windower/addons and install its matching WeaponSkills scripts. Load with `//lua load wsmacros`. Clear the Ctrl row with Ctrl+=, then press Ctrl+2. Use Ctrl+1 through Ctrl+0 for the displayed skills, Ctrl+backtick to cycle melee and ranged pages, Ctrl+minus for help and Ctrl+= to clear. Reopen after equipment changes. The same skill keeps its page and key even when other skills are unavailable. Existing dedicated weapon pages still work.

## Book index

Main page filenames without `.txt`, or addon commands for WSMacros, SMN and BLU. A dash is an open slot. Use the job's SJMacroMap for actual Alt commands and omissions.

| Book | Job | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 0 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | WAR | WARAbilities | wsmacros | — | — | — | — | — | — | — | — |
| 2 | MNK | MNKOAbilities | wsmacros | MNKDAbilities | — | — | — | — | — | — | — |
| 3 | WHM | WHMAbilities | wsmacros | Healing | Enhance | Na | BarElemental | GaHealing | EnfeebleDOT | Boost | Divine |
| 4 | BLM | BLMAbilities | wsmacros | Stone | Water | Aero | Fire | Blizzard | Thunder | Dark | Enfeeble |
| 5 | RDM | RDMAbilities | wsmacros | Healing | Enhance | EnSpikes | StoneWater | AeroFire | BlizzardThunder | DOT | Enfeeble |
| 6 | THF | THFAbilities | wsmacros | THFAbilities2 | — | — | — | — | — | — | Dagger |
| 7 | PLD | PLDAbilities | wsmacros | HealingSpell | DefensiveSpell | OffensiveSpell | — | — | — | — | — |
| 8 | DRK | DRKAbilities | wsmacros | Elemental | ElementalII | ElementalIII | DOT | — | Absorb | DrainEnSpikes | Enfeeble |
| 9 | BST | BSTAbilities | wsmacros | BSTPetAbilities | — | — | — | — | — | — | — |
| 10 | BRD | BRDAbilities | wsmacros | Carols | Debuffs | Threnodies | Etudes | RecoveryMisc | Stats | Resistance | Sword |
| 11 | RNG | RNGAbilities | wsmacros | Shot | — | — | — | — | — | — | — |
| 12 | SAM | SAMOAbilities | wsmacros | SAMDAbilities | — | — | — | — | — | — | — |
| 13 | NIN | NINAbilities | wsmacros | — | Enhancing | Enfeebling | ElementalIchi | — | — | — | Katana |
| 14 | DRG | DRGAbilities | wsmacros | Jumps | Wyvern | — | — | — | — | — | — |
| 15 | SMN | SMNAbilities | wsmacros | Elemental | avatars | rage | ward | pet | — | — | — |
| 16 | BLU | BLUAbilities | wsmacros | physical | magic | support | enfeeble | ul | chain | combo | burst |
| 17 | COR | CORAbilities | wsmacros | Quickdraw | MageRolls | MeleeRolls | OtherRolls | — | — | Marksmanship | Dagger |
| 18 | PUP | PUPAbilities | wsmacros | PetCommands | PetManeuvers | — | — | — | — | — | — |
| 19 | DNC | DNCAbilities | wsmacros | Sambas | Waltzes | Steps | Jigs | Flourishes | — | — | — |
| 20 | SCH | SCHAbilities | wsmacros | Healing | Enhance | Na | StoneWater | AeroFire | BlizzardThunder | Storm | SpikeFeeble |
| 21 | GEO | GEOAbilities | wsmacros | IndiSupport | IndiDebuffs | IndiStats | StoneWater | AeroFire | BlizzardThunder | Dark | Luopan |
| 22 | RUN | RUNAbilities | wsmacros | Runes | Enhance | Effusions | BarElemental | BarStatus | Recovery | Defense | Spikes |

## Additional pages and SP abilities

These additions use existing client commands. Keep Alt+2 reserved. Clear the active row with Ctrl+= or Alt+= before opening another client macro. After loading a page, keep the same modifier for all keys. Minus shows the current list. The spell pages also have Alt versions. They follow the same full-level layout and do not check server eligibility.

### SP access

Open Ctrl+1. Use Ctrl+0 for SP except on WAR, BLM, PLD, DRK and SMN, where Ctrl+backtick opens SP. On GEO, use Ctrl+backtick for EntrustMenu, then Ctrl+0. Entering the page displays the choices. Ctrl+8 uses the level 1 SP ability and Ctrl+9 the level 96 ability. Ctrl+backtick returns to the primary abilities. Existing direct shortcuts remain active. On PLD and DRK the SP page also has Majesty and Consume Mana respectively on Ctrl+1.

### Spell and pet navigation

Each row begins at a client slot. Follow the keys in order. Backtick cycles through each sequence and returns to its starting page.

| Job | Slot | Keys and destinations |
|---|---|---|
| WHM | 4 | 8–0 for Deodorize, Sneak and Invisible. Backtick cycles through party and individual defense tiers. |
| WHM | 7 | Backtick opens Revive with Raise, Arise, Reraise and Full Cure on 9. |
| WHM | 9 | Backtick opens Teleport and Recall. |
| BLM | 9 | 5 for Aspir III and 6 for Death. Backtick steps through DarkDOT and Travel. |
| RDM | 3 | Backtick opens Recovery with Raise, stealth and Refresh III. |
| RDM | 4 | Backtick steps through Gain, Buffs and Defense. |
| RDM | 0 | Backtick steps through EnfeebleBattle and Debuffs, including Inundation. |
| PLD | 3, 5 | HealingSpell 5 for Raise and OffensiveSpell 3 for Banishga. |
| DRK | 9 | 5 for Drain III and 9 for Tractor. |
| BST | 3 | 9 lists Ready moves. Use 1–7 for the current pet's numbered moves. Backtick returns. |
| BRD | 4, 5, 7, 8 | Backtick opens Requiem, Threnodies II, recovery tiers or Marches respectively. Another press from Marches opens Minne and Minuet. |
| NIN | 4 | Backtick opens Shadows. 3 casts Utsusemi San. |
| COR | 6 | Backtick opens Naturalist's and Runeist's Rolls. |
| SCH | 3 | 5 opens Revive. Backtick continues to Defense and then Healing. |
| SCH | 9 | Backtick cycles through Helix, Storm II and Helix II. Helix II keys 9 and 0 cast Embrava and Kaustra. |

BST uses the game's /bstpet numbering. Only use a listed number for the active pet. Equipment, job points, buffs, spell sets and unlocks still apply. Opening a page does not activate SP abilities or equip instruments.

## Primary ability keys

Open client slot 1, then use the keys below. These are the Ctrl actions. Alt uses the same positions with gaps where an action is omitted. A page name opens a submenu. See the minus-key help in the active layout for availability.

| Job | Backtick | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 0 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| WAR | Open SP | Provoke | Berserk | Defender | Warcry | Aggressor | Retaliation | Warrior's Charge | Tomahawk | Restraint | Blood Rage |
| MNK | Open defensive abilities | Boost | Focus | Chi Blast | Counterstance | Footwork | Formless Strikes | Impetus | — | — | Open SP |
| WHM | — | Divine Seal | Afflatus Solace | Afflatus Misery | Devotion | Martyr | Divine Caress | Sacrosanctity | — | — | Open SP |
| BLM | Open SP | Elemental Seal | Mana Wall | Enmity Douse | Manawell | Subtle Sorcery | Cascade | Blaze Spikes | Ice Spikes | Shock Spikes | Meteor |
| RDM | — | Convert | Composure | Saboteur | Spontaneity | Temper | — | — | — | — | Open SP |
| THF | Open THF Abilities2 | Steal | Flee | Mug | Hide | Assassin's Charge | Feint | Despoil | Conspirator | Bully | Open SP |
| PLD | Open SP | Holy Circle | Shield Bash | Sentinel | Cover | Rampart | Fealty | Chivalry | Divine Emblem | Sepulcher | Palisade |
| DRK | Open SP | Arcane Circle | Weapon Bash | Last Resort | Souleater | Dark Seal | Diabolic Eye | Nether Void | Scarlet Delirium | Arcane Crest | Soul Enslavement |
| BST | Open pet commands | Charm | Gauge | Reward | Call Beast | Bestial Loyalty | Tame | Feral Howl | Killer Instinct | Unleash | Open SP |
| BRD | — | Pianissimo | Nightingale | Troubadour | Tenuto | Marcato | Clarion Call | — | — | — | Open SP |
| RNG | Open Shot | Sharpshot | Scavenge | Camouflage | Barrage | Shadowbind | Hover Shot | — | — | — | Open SP |
| SAM | Open defensive abilities | Hasso | Blade Bash | Sekkanoki | Konzen-ittai | Meditate | Sengikori | Hagakure | — | — | Open SP |
| NIN | — | Yonin | Innin | Sange | Futae | Issekigan | — | — | — | — | Open SP |
| DRG | Open Jumps | Ancient Circle | Spirit Bond | Angon | Call Wyvern | — | — | — | — | Dragon Breaker | Open SP |
| SMN | Open SP | Elemental Siphon | Apogee | Mana Cede | Assault | Release | Retreat | Avatar's Favor | Atomos | Alexander | Odin |
| BLU | — | Burst Affinity | Chain Affinity | Convergence | Diffusion | Efflux | Unbridled Learning | Unbridled Wisdom | Azure Lore | — | Open SP |
| COR | Open Quickdraw | Double-Up | Random Deal | Snake Eye | Fold | Triple Shot | Cutting Cards | Crooked Cards | — | — | Open SP |
| PUP | Open Pet Commands | Activate | Deus Ex Automata | Repair | Maintenance | Role Reversal | Ventriloquy | Tactical Switch | Cooldown | Heady Artifice | Open SP |
| DNC | Open Sambas | Contradance | Saber Dance | Fan Dance | No Foot Rise | Presto | Grand Pas | — | — | — | Open SP |
| SCH | — | Open White Grimoire | Open Black Grimoire | Light Arts | Dark Arts | Sublimation | Modus Veritas | Enlightenment | Libra | — | Open SP |
| GEO | Open EntrustMenu | Collimated Fervor | Theurgic Focus | Entrust | Full Circle | Lasting Emanation | Ecliptic Attrition | Life Cycle | Blaze of Glory | Dematerialize | Concentric Pulse |
| RUN | Open Runes | Vallation | Valiance | Pflug | Swordplay | Battuta | Liement | One for All | Embolden | Vivacious Pulse | Open SP |
