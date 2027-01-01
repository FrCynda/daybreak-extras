# Daybreak Extras

An optional add-on for **Daybreak 2.1.9 Hotfix-1**, the Elden Ring Nightreign mod: a boss practice arena, boss weapons with their own skills, more Elden Ring weapons, new relics and changes to most Nightfarers.

It sits next to Daybreak with its own launcher and its own save, so you can still play Daybreak without it.

Unofficial: not made or supported by Team Daybreak, so please don't report problems with it to them.

- [Install](#install)
- [Practice: Umbral Wastes and Iron Menial](#practice)
- [Weapons and items](#weapons-and-items)
- [Nightfarers](#nightfarers)
- [Expeditions](#expeditions)
- [Everything else](#everything-else)
- [Not tested yet](#not-tested-yet)

## Install

**You need**
- Elden Ring Nightreign with `nightreign.exe` version 1.3.3.0 (right-click it > Properties > Details)
- Daybreak **2.1.9 Hotfix-1**, installed and working. Other versions won't work.
- The game set to English (only the English text is included)

**Steps**
1. Close the game.
2. Download `Daybreak-Extras.zip` from [Releases](../../releases/latest) and unzip it.
3. Drag `mod-extras`, `dll` and `Daybreak Extras Launcher.me3` into your Daybreak folder, next to Daybreak's own `mod` folder. None of Daybreak's files are replaced.
4. Start the game with **Daybreak Extras Launcher**. Daybreak's own launcher still starts Daybreak without the extras.

**Playing together:** everyone needs the same version and the Extras launcher.

**Your save:** the extras use their own, `NR0000.dbx`. The first start makes it as a copy of your Daybreak save, or of your normal save if you don't have one. From then on they are separate, and your other saves are never changed. Relics beyond what the game can hold are kept next to it in `NR0000.relics1.dat`: back up and move the two together.

**Coming from 1.3 or older:** those versions replaced files in Daybreak's `mod` folder. Install as above and only use the new launcher. If you also want to play Daybreak without the extras, first put your old copy of the Daybreak folder back, or reinstall Daybreak 2.1.9 Hotfix-1.

**Uninstall:** delete `mod-extras`, `dll/daybreak_extras.dll`, `dll/daybreak_extras_codex.bin` and `Daybreak Extras Launcher.me3`.

## Practice

### Umbral Wastes

A boss arena in the Roundtable Hold menu, above the Sparring Grounds. It replaces the Garden and Shore entries.

- Talk to Recluse there (Revenant, if you play Recluse) to fight more than 170 bosses and fights, as often as you like
- Nightlords start as in their real fight, one phase at a time or most of them as a Full Fight. Everdark versions are included, and so are Harmonia's giant worm phase and versions of Gladius that stay whole, stay split, or fight with or without the sword.
- Pick how strong the boss is, from Dim Night to Eternal Night
- You lose no runes or levels when you die
- To leave, pick "Return to the Roundtable" in her list or any other place in the menu

### Iron Menial

He stands in the Umbral Wastes and gives you whatever you want to try. In the Sparring Grounds, Sparring Equipment opens the same menu, with the original one still in it.

- **Weapons:** any weapon, with any skill it can have, its affinity, its level (up to gold, or mutated red) and up to four passives, demerits or griefs
- **Also:** consumables, skills, sorceries and incantations. Revenant can pick from more than 120 enemies to summon.
- **Straight to the slot you choose:** a weapon that was in it moves to a free slot
- **Duplicate Weapon:** copies one you're holding, with everything on it
- **Details:** weapons show their big picture, description, attack, scaling and guard numbers, and skills and passives their text
- **Search and favorites:** F3 (Y on an Xbox controller) searches a list, X marks a favorite so it comes first
- **Presets:** save what you carry, or Revenant's summons, under a name
- **Settings:** Unlock Hexer's Sangraal (a relic vessel for every Nightfarer, any color in every slot), choose Revenant's starting claws, which fallen enemies she can summon, how the Guardian's ghosts attack, how paired weapon icons look, where the near-death bars icon is (under your stamina bar, around your level, or off), and the wider boss cameras, which you can adjust during a test fight. They are also in `dll/daybreak_extras.ini`.

### Sparring Settings

- "Infinite" for HP, FP and Stamina, and for the boss's HP

## Weapons and items

**Boss weapons**

| Weapon | Type | Skill |
|---|---|---|
| Nightlord's Moonblade (Heolstor) | Greatsword | Sundering Moonlight or Nightlord's Comet |
| Harmonia's Spear, Halberd and Mace | Great spear, halberd, great hammer | Bequeathed Ruin, Procession of Spears, Unerring Flurry, Severing Wings or Dance of Harmony |
| Libra's Staff | Colossal weapon | His own attacks, and a golden aura that evens out your HP, FP and stamina bars |

- Put blood on one of Harmonia's weapons and its look and skill change to her blood version (Severing Wings has none). Any other grease ends it.
- Any two of Harmonia's weapons can be paired and then attack like great spears
- Gladius's Greatsword has a new model

**From Elden Ring**
- More than 20 weapons and shields, with their skills, such as the Greatsword of Damnation, Leontiel's Greatsword, Reed Great Katana, Golden Order Flail, Main-gauche, Madding Hand and Lamenting Visage
- Seven pots: Redmane Fire, Giantsflame Fire, Ancient Dragonbolt, Sacred Order, Academy Magic, Frenzied Flame and Eternal Sleep. Scholar's levels make them stronger.
- Rolling Sparks and Wall of Sparks are redone with Elden Ring's own sounds and timing

## Nightfarers

**Wylder**
- With a relic that has "Art activation spreads fire" (or The Wylder's Stake), his ult takes on your weapon's affinity: lightning, blood, holy, rot, ghostflame, fire, black flame, bloodflame, poison, frenzied flame, gravity or death blight
- Greases, weapon buffs and effects your weapon rolled count too, and several can mix
- The holy one also heals and gets a downed ally up at once, however many bars they have

**Guardian**
- Bigger skill and ult, and faster stamina recovery
- Charged guard counter with shields, torches and heavy thrusting swords
- Stronger attacks with halberds: 12% for light, running, rolling and jumping ones, 22% for charged ones
- The shockwave from losing HP is red and has its sound

**Revenant**
- Summon the last three enemies you killed, from the same menu as her family. Killing the same enemy three times gives you three of it.
- To choose which ones, lock on to an enemy, open her skill and close it again. It is marked for two minutes and joins her list if she, her family or her summons kill it. A setting brings back catching every enemy that falls near her.
- Three can be out together, next to her family. A fourth sends the first one home, and the left trigger sends them all home.
- With the relic that fully summons the family, her ult also brings out those enemies
- Her claws use the talon moveset with her ghost claws, and her starting pair has the Shared Order skill. The old pair is still there as "Legacy Revenant's Claws".

**Executor**
- Allies can ride his beast form: hold Y to climb on or off, tap Y to change seat. Two seats.
- Each rider makes his beast form stronger

**Duchess**
- Restage also makes nearby allies invulnerable for a moment

**Scholar**
- Always 8 item slots, and up to 12 with relics and pouches
- The first four never lose a used-up item: graces, bubble parries and his ult give one back

**New relics** (Small Jar Bazaar, 1000 murk each)

| Relic | What it does |
|---|---|
| The Wylder's Stake | Affinity ult, +1 skill use, fire ult |
| Shared Sixth Sense (deep) | Nearby allies also survive a fatal blow, skill causes blood loss, starts with an Uplifting Aromatic |
| The Undertaker's Offering | Undertaker's ult gives nearby allies a free one, and theirs no longer give Undertaker one |
| The Undertaker's Vigil | Nearby allies' ults are kept as extra charges of Undertaker's. Does nothing together with the Offering. |
| The Undertaker's Mercy | Reviving an ally puts both into an empowered Trance |
| The Ironeye's Tempest | His ult can hold two charges; both at once unleash a tornado of poison |
| The Raider's Stela | Hitting a Totem Stela with his skill makes it explode |
| The Guardian's Flock | Hold his ult after landing and four ghosts of his old flock fly through the enemy |

## Expeditions

**When you die**, you slowly rise where you fell, one level lower, and keep your runes. Falling off a cliff or dying in the rain still sends you to a grace.

**When you play solo**, going down turns you into a spirit next to your body.
- Hit your body to revive yourself, like you would a teammate
- You have 15 seconds, or no limit during the night bosses and the Nightlord
- If the spirit dies or time runs out, it's a normal death. Wending Grace is only used up in the night boss and Nightlord fights, as usual.

## Everything else

- No limit on how many relics you can keep, and up to 999 in one purchase
- After a real death near a boss, you rise away from it
- Looking around with the mouse no longer makes the game stutter, and switching back with Alt+Tab no longer freezes it
- The camera moves further back while Tricephalos is split and against the Divine Beast Dancing Lion. You can turn either off in Settings.
- New icons for about 90 skills and 42 weapons
- Seven greases from the Elden Ring DLC, and greases work on almost every weapon
- The 13 "(Invader)" weapons can be used from level 1
- Weapons dropped in death blight ruins also build up death blight
- Steel Guard works with torches
- The Crossed Legs relic builds up madness much faster
- Night of Dregs shows its stacks below the stamina bar
- The rain after the second night boss does normal damage
- In the Roundtable Hold and the Umbral Wastes everyone has 8 item slots, and Scholar 12
- Minecraft stone sounds for Raider's block and the Pickaxe
- "Hero of Zamor" is now "Hero of Zemmour"
- The Roundtable Hold looks like the original game's, without Daybreak's decorations and messages

## Known problem

- Using Guardian's ult with The Guardian's Flock can show four loud "player dying" notifications. They can be ignored.

## Not tested yet

Almost all of this was tested solo. Go to the Umbral Wastes alone, not with friends in your group.

**Needs a try with a friend**
- Riding Executor
- Seeing each other's summons, which are sometimes invisible to others
- Shared Sixth Sense and the two Undertaker relics
- What others see when you rise after dying

**Not fully tested**
- Finding the new weapons as loot in an expedition
- The boss weapons' skills with other players
- The first start on another computer
- The newest weapon sounds in the Iron Menial's menu
- Recluse and the Iron Menial turning their heads to you
- Taking a weapon when all six slots are full

If something breaks, say what you were doing and which character you were playing.

## Credits

- [Daybreak](https://www.nexusmods.com/eldenringnightreign/mods/578) by Team Daybreak, which this is built on
- [NightreignModSource](https://github.com/aa903061825/NightreignModSource) (MIT) and [MinHook](https://github.com/TsudaKageyu/minhook) (BSD), used in the DLL. Their licences are in `LICENSES.txt`.
- Elden Ring and Nightreign belong to FromSoftware and Bandai Namco. Minecraft sounds belong to Mojang.
