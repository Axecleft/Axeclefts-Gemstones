# Axecleft's Gemstones
3.5 SRD gemstones for the D35E system, plus a Treasure Generator for gems, art objects and jewelry.

Changelog:

v1.14.6.29:

- **Money changers** (Merchant Generator 7.99, shop sheet 1.44; suggested by Seph): a merchant can change coins for the players: any currency it takes, at its own rate, less a fee, set in its sheet's GM settings. The new **Money changer** shop type has no stock and only changes money (5% fee; it never runs out of coins).
- **Shop name** (Merchant Generator 7.99; suggested by Seph): the Merchant tab has a Shop name field beside Name. Leave it blank for a random name that fits the shop; the dice button rolls both.
- Shop sheet 1.43: the Pick a pocket and haggling buttons show the Trading as character's skill bonus (Sleight of Hand, Diplomacy, Intimidate, Bluff).

v1.14.6.27:

- **Gem roll tables tidied.** The Master Tables folder is gone: *Gem Generation by Level* is at the top of the compendium (without its trailing full stop), and the Level 1–20 and SRD Generation tables are in order.
- French: Gilgalad's corrections to the translation file.
- Ships Axecleft's Tools 9.75: no more `InteractionLayer` deprecation warning at Foundry startup. Reported by Gilgalad.

v1.14.6.26:

- **Merchants that take one currency** (Axecleft's Shop 1.40, suggested by Seph): in a merchant's GM shop settings, **Coins it takes** can be any coins, the standard coins only, or one of D35E's custom currencies (such as *Minted Geld*). With a custom currency, prices show and are paid in whole coins of it, and what the merchant buys he pays in it too. See MERCHANT-GENERATOR-CHANGELOG.md.

v1.14.6.25:

- **One link installs the whole suite.** Every Axecleft module now recommends all the others (Gemstones, Armory, Curios, Traps, Adventurers and Minions, Hoard Editor, Printable Sheets, VooDoo and the Tools Suite manager), so installing any one of them offers to install the rest.
- Ships Axecleft's Tools 9.74: **Help on hover**. In a window that has a tour, turn on **Help on hover** in its ⋮ menu and rest the mouse on a part of the window to see that part's tour text.
- Tours reuse the windows' own sentences where they said the same thing (Axecleft's Tools 9.73: a tour step can be built from several texts), so a translator translates each once. Asked by Gilgalad.
- Suggested by Gilgalad: choosing a **premade art object** (Leo's and the like) on the Art Objects or Jewelry tab now locks **Gemstone** and **Workmanship** too, as it already did Material: a premade piece comes as it was made, so neither can be picked. Your earlier choices come back when you pick another object.
- Suggested by Gilgalad: the Art Objects and Jewelry tabs have **list boxes**, like the Gems tab's gem lists: **Axecleft's objects**, **Premade pieces** and **Custom** (your Treasure Lists), and the **constructions** (molded, carved, cloth, book). Random picks, the Object choices and the materials offered follow the ticks, which are remembered in your browser. Only Premade pieces ticked: Generate always gives a premade piece (at a value that has one). Treasure by Level, token loot and merchants keep using every list.
- Ships the Treasure Generator 9.997: **Epic share of the extra items** on its own line; long checkbox labels wrap inside the window; the **chance of each custom curse** (Lists tab); inscription hints for armor and shields and other magic items; *Items with charges can be intelligent* (house rule, off). Ships the Crafting engine 1.98 (the window closes once a request is sent; the end of a craft is announced in chat).
- French: Gilgalad's fifth translation file.

v1.14.6.24:

- Suggested by Gilgalad: a rolled **special purpose** for intelligent items (Armory, Curios) takes the place of a power, as the SRD has it (two percentages in Generation settings: items with greater powers, default 100%, and items with only lesser powers, default 0%; your settings carry over), and shop types can sell **items by Shop tag**, including tags of your own (`Shop: Statue`), and only **gems or art objects named** with your words (a diamond merchant). Treasure Generator 9.996 and Merchant Generator 7.96.
- Ships Axecleft's Tools 9.71: **tours**. Foundry's own guided tours (Configure Settings → **Tour Management**) walk through a window one tab at a time, pointing out what each part of the tab does. Each Axecleft window with tours also has **Tour of this tab** in its ⋮ menu (top right), or a **Tour** button in its title bar on Foundry 11, and the welcome window has **Take a tour**, which opens Tour Management. Foundry 11, 13 and 14.
- Ships the Merchant Generator 7.96 and **Axecleft's Shop** (new): merchants get Axecleft's own sheet. Players need only Limited or Observer on a merchant; every purchase and sale is carried out by the GM's game, coins really change hands (with change), the merchant's purse pays for what it buys, trade goods have their own sell and buy % (a world house rule, SRD 100%, or per shop), and the GM can let players haggle (Diplomacy, Intimidate or Bluff, GM approval). D35E's loot sheet is no longer needed for merchants. Players can also try pickpocketing and shoplifting (Sleight of Hand against the target's Spot; the GM decides each attempt on a card in chat, with a time-out and a shop lock-out); the sheet is on D35E's parchment. A merchant's **Security** (guards, a watchful owner, locked goods, magic wards, or a careless or crowded shop) changes the DCs and its Spot. The same sheet serves **loot piles and party storage** (take, put in, split coins, sneak things out), with **locks** (keys, Open Lock, forcing, breaking, *knock*) and **traps** (simple, or a trap from Axecleft's Traps).
- Ships the Treasure Generator 9.995: tours of the **Treasure by Level**, **Generation settings**, **Token Loot** and **Lists** tabs, and every treasure tab's tour ends with Put items in and Generate.
- Tours of the **Gems**, **Art Objects** and **Jewelry** tabs.
- Ships the Merchant Generator 7.94: tours of the Merchant, Shop Types, People, Item Sources and Shop Tags tabs.
- Axecleft's Shop 1.31–1.34: the merchant's **log** (sales, purchases, haggling, pickpocketing, shoplifting, lock-outs), a **basket** to buy several things at once, item **descriptions** on hover or click (the unidentified one for an unidentified item), and the item list keeps its place when the sheet redraws.
- Ships the Treasure Generator 9.996: in another language a loot card's coins read *40 PO*, not *40 PO (gp)*.
- French: Gilgalad's corrections from the third review file; texts the language files had missed (Craft progress in silver pieces, a merchant's restock note, hiding an item on the shop sheet) and the new ones drafted for review.
- Axecleft's Shop 1.35: **tours** of the shop sheet, for players (**Buying and selling**; **Loot and party storage**) and for the GM (**the merchant**: prices, haggling, security, purse, restock, log, stock; **loot and party storage**: who opens it, coins, lock, container, trap). Start them from the sheet's ⋮ menu (**Tour of this window**) or Tour Management. While a tour runs, the sheet shows an example of the parts it points at that aren't there yet (haggling, a basket, a lock, the log) (Shop 1.36).
- Ships Axecleft's Tools 9.72: searchable lists can have headings that divide them.

v1.14.6.23:

- **Full Resale Price** (D35E) for gems, jewelry and art objects: they are trade goods, so merchants buy and sell them at their full value (reported by Gilgalad). On by default with the new setting **Full resale price for gems, jewelry and art**; it applies to generated pieces and to gems taken from this module's compendiums, whose SRD gems now have it on too. Off: merchants buy them at half price, like other items.
- **Gem and art values** (Configure Settings → Axecleft's Gemstones → Value rolls and base values): your own value roll and base value for each of the 6 gem values and the 12 art values; a blank box keeps the SRD's. A roll can use dice and max(), min(), floor(), ceil() and round(), so max(10, 4d4) is never below 10. **A rolled value is never below the base value** applies that to every gem, art object and piece of jewelry (Gilgalad's rule). The compendium gems roll with the same formulas.
- Ships Axecleft's Tools 9.6: the Discord and Patreon buttons are now in a welcome window at startup (it can be turned off in the new Axecleft's Tool Suite settings), and the Lightning Bolt dice fix.

v1.14.6.22:

- Ships Axecleft's Tools 9.3: **Support on Patreon**. Configure Settings → Axecleft's Gemstones has a new **Open Patreon** button, and the GM's Axecleft's Tools menu has a **Support on Patreon** button; both open [Axecleft's Patreon](https://www.patreon.com/Axecleft) in your web browser. The modules stay free; patrons get new releases two weeks early. The manifest lists the Patreon page as the author's link.
- **Join the Discord**: Configure Settings → Axecleft's Gemstones and the Axecleft's Tools menu (for everyone) have a button that opens [Axecleft's Tool Suite Discord server](https://discord.gg/FRhPPwDWta), for help, news and ideas.
- Translations: the Treasure Generator's gem, art object, jewelry, embellishment gemstone and material lists show the names from the language's word file (lang/fr.words.json) instead of the English ones, sorted by the translated name (reported by Gilgalad).
- New: premade pieces, generated exactly as written. A new setting, Premade pieces in random art (%), sets how often random art is one (5% by default; 0 = never), and the new Custom Premade Art page of the Treasure Lists journal lets you add your own, such as treasure from a book you own (value as dice or a number, optional creator and source).
- 200 premade pieces contributed by Leo, 100 art objects and 100 books. They are generated exactly as he made them (his name, description, picture, weight and value dice; no material, gem or quality), with "Created by Leo." in the description. Random art rolls include them at their own value (SRD rows 1 and 2), and the Art Objects tab lists them in their own "Premade by Leo" group. Their kinds of object and materials are new base entries for random art: Statuette, Plaque, Icon, Triptych, Painted Panel, Signboard, Bookends; the books Chronicle, Bestiary, Herbal, Ledger, Gazetteer, Almanac, Annals, Manual, Concordance and Pattern Book; and Marble, Limestone, Terracotta, Elm, Boxwood, Linden, Birch and Beech wood.

v1.14.6.21:

- Ships the Treasure Generator 9.994 and Merchant Generator 7.93: a new **Your item compendiums** row in Generation settings sets how much treasure (default 0%) and merchant stock (default 50%, as before) comes from your own Item compendiums instead of the SRD tables, and a `Treasure weight: n` item tag makes an item more or less likely (suggested by Gilgalad).

v1.14.6.20:

- Ships the Treasure Generator 9.993: in Generation settings, the Sizes of arms, Poisons and Cursed items rows start with their checkbox at the left like the other rows; the Shared treasure lists library setting no longer says the lists hold weapons.

v1.14.6.19:

- Treasure Lists: the Custom Materials and Custom Embellishment Gems pages (and the Lists tab) explain Min and Max Value Level: the value levels are the 12 rows of the SRD Art Objects table, the same as the Value list on the Art objects and Jewelry tabs, listed with their values and an example (asked by Gilgalad). Ships the Treasure Generator 9.992: on the Lists tab, hovering a column label explains it, and a list's notes show under its fields.

v1.14.6.18:

- Number boxes in the Treasure Generator, Merchant Generator and Crafting windows are right-aligned, so a value sits next to the % or unit after it (suggested by Gilgalad). Axecleft's Treasure Lists journal is written entirely in the world's language and is rewritten when the language changes, keeping your rows; each page lists its columns one per line, warns to keep the column headings as they are, and shows an example row. Ships the Treasure Generator 9.991, the Merchant Generator 7.92. The Custom Gems, Custom Art & Jewelry, Custom Materials and Custom Embellishment Gems pages explain each column and show an example row.

v1.14.6.17:

- Ships the Treasure Generator 9.99 and Merchant Generator 7.91: on the Merchant Generator's Item Sources tab, every source list (Enhancements, Special materials, Spells, Psionic powers…) now shows how many items each compendium it uses supplies, next to the compendium, as the Item compendiums list already did. Each heading reads "n of m used", like the Item compendiums heading. Rescan and Save and Rescan read these lists again too.

v1.14.6.16:

- Ships Axecleft's Tools 9.2: the User Guide button opens the Tool Suite's wiki in Foundry's language: French, Spanish, Brazilian Portuguese or European Portuguese when you play in one of them, English otherwise.

v1.14.6.15:

- Ships Axecleft's Tools 9.1: a User Guide button at the end of the Axecleft's Tools toolbar group (and menu), for GMs and players. It opens the Tool Suite's wiki (https://github.com/Axecleft/Axecleft-s-Tools-Suite/wiki/Home) in your web browser.

v1.14.6.14:

- Ships the Treasure Generator 9.98: a cursed item that sheds light keeps its own light until the curse is active ("Curse Active" ticked); only then does it glow with the curse's eerie light, and unticking it brings its own light back. Before, the eerie light was there from the start and gave the curse away. The eerie lights now use animations from D35E's item sheet, so saving the sheet no longer clears the animation.
- The module description says 443 gem types (it said 505).

v1.14.6.13:

- Ships the Treasure Generator 9.97: custom curses on a "Custom Curses" page of the Treasure Lists journal (your own curses, drawbacks, situations and specific cursed items, with weights, the items they fit and buff penalties); the SRD's curses can be switched off one by one.

v1.14.6.12:

- Ships the Treasure Generator 9.96: cursed items (SRD tables; Generation settings: a flat rate, 1% by default, or by grade, 3% / 2% / 1%). Gems, art and jewelry are never cursed.

v1.14.6.11:

- French words: Gilgalad's corrections to the Words tab are applied (gems, art objects, materials, shop words).
- French clothing names: a material word can go after the object instead of "en …" ("Calot à plumes"), with the word's role marker (role:with).
- The homebrew gem list no longer repeats the 62 SRD gems (Azurite, Amber, Emerald…): they were listed in both, so with both sources on they came up twice as often, and the misspelled "Tiger Eye Turquosie" was one of them. The homebrew list now has 376 gems of its own; the SRD gems are unchanged.

v1.14.6.10:

- Ships Axecleft's Tools 9.0, Treasure Generator 9.95, Merchant Generator 7.9: the same scripts now run on Foundry v11 too (the Foundry v11 build of this module is 1.11 instead of 1.14). On v11, windows and dialogs use Foundry's classic ones; nothing changes on v13/v14.

v1.14.6.9:

- French draft, second pass: Gigalad's terminology corrections are applied (weapon and armor abilities, bane foes, metamagic words, item grades Faible/Puissant, Pierre psionique, Biens précieux, Token, Améliorer, Objet spécial, Grimoire).
- Ships the Merchant Generator 7.8: shop-name words have their own lines in the word files (Shop: Anvil, Shop: Shadow), so a shop word can differ from the same English word in item names. English shop names are unchanged.

v1.14.6.8:

- French draft: lang/fr.json (buttons, menus, hints, messages and name patterns) and lang/fr.words.json (the words in item and shop names, with their genders) are filled in, and languages.json now lists fr, so worlds set to French show this module in French. A first draft for Gigalad to correct; English worlds are unchanged.

v1.14.6.7:

- Axecleft's Tools 8.4: word files. Each module's lang folder has words.template.json, every English word that goes into names (abilities, materials, base items, gems, art objects, item kinds, shop-name words); a translator copies it to <code>.words.json and writes each word with a short notation: "Épée longue (f)" (text and gender), "(f)" (gender only, keeping Babele's name), "acéré/acérée/acérés/acérées" (forms that agree with the noun), "de feu (of)" (a word that moves after the noun). Patterns can also hold agreeing words: {~sculpté/sculptée}. lang/README.md explains it. This module's template has 945 words.
- Ships the Merchant Generator 7.7: shop names ("The Gilded Anvil", "Garrick's Smithy") go through the grammar and the word files, so they can read "L'Enclume dorée" or "Forge de Garrick".
- Gem names, sizes and qualities, art objects, materials, embellishment gems and workmanship come from the word file when it has them, with their genders ("Perle rose grande bonne", "une statue sculptée dans l'ivoire").
- English names and descriptions are unchanged.

v1.14.6.6:

- Axecleft's Tools 8.3: names built from parts ("+1 Flaming Longsword of Speed", "Scroll of Fireball", "Gold Ring set with Ruby") follow the language's grammar: the name patterns are translated in lang/<code>.json like other texts (word order), and a new grammar file per language (lang/<code>.grammar.json) sets the word for "and", articles, agreement ("acérée" with "Épée longue"), elision (de → d'), contractions (de le → du) and capital letters. Drafts for French, Spanish and Portuguese are included (used once the language is listed in languages.json); lang/README.md explains patterns and grammar files.
- Gem, art object and jewelry names ("Large, Fine, Ruby", "Ivory Statuette inlaid with Jade") and the description's "a statuette carved from ivory, inlaid with jade" are built through the grammar, and keep their English names (for matching). Sizes, qualities, materials and objects show their translation once the language file has one.
- English names and descriptions are unchanged.

v1.14.6.5:

- The Gems, Art Objects and Jewelry tabs are translatable: labels, choices, previews, messages, the two world settings and the Lists tab's help for the custom lists. The descriptions and chat-card summaries of generated gems, art objects and jewelry are too ("Appraised value", "It looks to be worth about…"). Prices use the world's number format. lang/template.json now lists 736 texts.
- Kept in English on purpose: the Treasure Lists journal's page names and column headings (the generator reads them back), and gem, object and material names and the names built from them, until the word and grammar files.

v1.14.6.4:

- Axecleft's Tools 8.2: a language loader for Axecleft's modules. Each module has a lang folder (template.json to translate, one file per language, e.g. fr.json); texts not translated yet stay in English, Brazilian and European Portuguese fall back on each other, and setting names are translated too.
- Ships the Treasure Generator 9.94 and Merchant Generator 7.6: their windows, chat cards and messages are translatable.

v1.14.6.3:

- Ships the Treasure Generator 9.93: in worlds in other languages, compendiums are matched by their English labels.

v1.14.6.2:

- Roll Tables: the "SRD base 5000 gp gem" table pointed at the old pack name (gems-5000-gps); its results now link to the 5000 gp gems again.

v1.14.6.1:

- Axecleft's Tools 8.1: works with Babele 2.9 (Foundry 13/14), which keeps its translations in a new place; with it, translated compendium items are found by their English names again.

v1.14.6

- Added module update support.

v1.14.5.5:

- Ships the Treasure Generator 9.92: in worlds with Babele-translated compendiums, items are sorted and priced by their English names.
- Axecleft's Tools 8: in a world not in English, naming or renaming an item asks for its English name (optional; Skip / Don't ask again), and item sheets get an "English name" button, so items made in your language are recognized by the treasure, merchant and crafting tools.

v1.14.5.4:

- Ships the Merchant Generator 7.5: epic stock in Epic campaign settlements of any size (about 1 magic item in 10, past the gp limit).

v1.14.5.3:

- Ships the Treasure Generator 9.91 (epic scrolls among the epic extra items at EL 21+).

v1.14.5.2:

- Ships the Treasure Generator 9.9: encounter levels 21–30 (the EL 20 row plus extra major items, DMG), and a share of epic items among them while Epic items is on (house rule, default 25%).

v1.14.5.1:

- Ships the Treasure Generator 9.8: trap loot (incidental loot for trap tokens, ¼ to 1× by CR) and a fix for rolling loot by hand while Automatic loot is on.

v1.14.5:

Brings Gemstones up to date with Axecleft's shared tools (Treasure Generator 9.7, Merchant Generator 7.4, Axecleft's Tools 7), the same copies Axecleft's Armory and Curios ship. The newest copy of each runs, so every module now runs the same version.

- Your own lists moved to the shared Treasure Generator: the four Gemstones lists (Custom Gems, Custom Art & Jewelry, Custom Materials, Custom Embellishment Gems) keep their page names and columns in the "Axecleft's Treasure Lists" journal and library file, alongside every other Axecleft module's lists. Existing journals and library files are migrated by the GM on first load. The Disabled Entries page is now "Disabled Entries (Axecleft's Gemstones)".
- Macro API: game.modules.get("axecleft-gemstones").api.lists has customList(key), rows(key), disabled(), addRow(key, row) and removeRow(key, name).
- Token Loot tab (and a sack-of-coins button on the token toolbar): each selected NPC token gets its own SRD treasure at its Challenge Rating, scaled by the Treasure setting on its NPC sheet, straight into its inventory and purse. Clear Loot takes it back out. Optional: roll loot automatically when an unlinked NPC token is placed on a scene.
- Merchant Generator (Axecleft's Tools group): shops for any settlement size, stocked by the SRD and by every active Axecleft module. Gem and art goods come from Gemstones.
- Item Sources tab: choose which item compendiums treasure and merchants draw from; price corrections for compendium items with wrong prices.
- Generation settings (Treasure by Level tab): light, intelligence, inscriptions, sizes of arms and poisons for generated items, and the campaign switches Psionics and Epic items shared by every Axecleft module.
- Lists with suggestions (gem names, list names) now scroll and stay on screen.
- Weapons, armor and shields now come from Axecleft's Armory and potions, rings, rods, scrolls, staffs, wands and wondrous items from Axecleft's Curios when those are active.
- scripts/treasure-lists.js is no longer used (the shared script keeps the lists). Delete it, and the backup-v8 folder, from an existing install.
- Full details: TREASURE-GENERATOR-CHANGELOG.md and MERCHANT-GENERATOR-CHANGELOG.md.

v1.14.4:

Added the Treasure Generator (GM only): gems, art objects, jewelry and the full SRD Treasure table by encounter level.

- The Treasure Generator is shared by all of Axecleft's treasure modules (Gemstones now; Armory and Curios to come). Each module ships a copy (scripts/axecleft-treasure.js) and the newest copy runs, so the generator works as long as any one of them is active. Each module adds its own tabs.

- Open it from the "Axecleft's Tools" group (gem icon) on the left toolbar, the "Treasure" button at the top of the Items sidebar, or a macro:
  game.modules.get("axecleft-gemstones").api.open();
- Nothing is stored as finished items. Each piece is built when you generate it from small lists, so the module can offer far more combinations than it could ever hold as compendium items.
- Every choice is a dropdown with a "Random" option. Set the ones you care about and the rest are rolled.
- Generated items work like the compendium gems: they start unidentified at their base value, and the true value is a creation change that D35E rolls when the item is added to a character. Players see the base value until the item is appraised (identified).
- A GM-only chat card always lists what was made, with links.

Put items in (shared by every tab)

- Selected tokens: each selected token gets its own roll, straight into its inventory. Load an encounter with loot, then convert a defeated creature to a D35E loot sheet so the players can loot it. An unlinked token keeps its loot on that one creature.
- A chosen actor or token: pick any actor, or any token on the current scene, from the list, or drag an actor from the Actors sidebar onto the window (a treasure chest, a merchant, a loot pile).
- Items placed on an actor or token have their true (homebrew) value rolled at once, since there is no drag and drop to trigger the creation change. Players still see only the base value until the item is identified.
- Items sidebar: the "Generated Treasure" folder. These keep the creation change, so the value is rolled when the item is dropped on a character.
- Chat card only: a GM chat card with a "Create Item" button for each piece.

Gems tab

- 443 gem types: the 67 SRD gems and the 376 homebrew gems, with the same descriptions and images as the compendiums, plus any gems you add yourself.
- Choose the lists (SRD, Homebrew, Custom), the base value (or Random at SRD odds), the gem, the size (Tiny to Huge) and the quality (Flawed to Exceptional).
- Sizes and qualities use the same multipliers and 5/15/60/15/5 odds as the roll tables. Identified gems show the multiplier table with their own size and quality marked.
- A checkbox (and a module setting) turns the homebrew size and quality variations off for plain SRD-value gems.

Art Objects and Jewelry tabs

- Built from your art object list: 221 objects (186 art objects, 35 jewelry pieces), 120 materials (metals, woods, non-woods, cloth and hide), and 30 embellishment gems.
- Value uses the 12 SRD art object values (1d10 x 10 gp up to 2d6 x 1,000 gp), Random at SRD odds.
- Each object is Molded, Carved, Clothing or Book, which decides its materials: a chalice is cast in metal, a statuette is carved from wood or bone, a cloak is made of cloth or fur, a book is bound in leather or silk.
- Every material has a value range, so random rolls keep lead and pine at low values and mithral, dragon scale and unicorn hide at high ones. You can still pick any material yourself.
- Gem embellishments ("set with ruby", "inlaid with jade") become more likely at higher values and are more common on jewelry.
- New homebrew workmanship qualities: Junk (x0.25), Common (x0.5), Average (x1), Fine (x2.5), Masterpiece (x5), with the same 5/15/60/15/5 odds. A checkbox (and a module setting) turns them off.
- Example: "Fine, Hammered Gold Chalice set with Garnet". Before appraisal it reads "Hammered Gold Chalice set with Garnet" at the SRD base value.

Treasure by Level tab

- Rolls the SRD Treasure table for encounter levels 1 to 20: coins, goods (gems and art) and items (mundane, minor, medium and major), as many times as you like. Tick Coins, Goods and Items to choose which parts to roll.
- Coins go straight into the purse of the selected tokens or chosen actor (or are listed in the chat card otherwise).
- Gems and art come from this module, using the options on the Gems and Art Objects tabs.
- Mundane alchemical items and tools and gear come from the D35E items compendium, with the SRD quantities (for example 1d4 flasks of alchemist's fire).
- Weapons, armor and shields (masterwork and magic) will come from Axecleft's Armory, and potions, rings, rods, scrolls, staffs, wands and wondrous items from Axecleft's Curios. Until those are installed, those results are listed in the chat card in italics (for example "Minor potion, needs Axecleft's Curios") so you can roll or pick them yourself.
- The tab shows which module supplies each part.

Your own lists (Lists tab)

- Add gem types, art and jewelry objects, materials and embellishment gems, or switch off built-in entries you don't want (Disabled Entries).
- They live in a world journal, "Axecleft's Treasure Lists", as plain tables you can edit like any journal page. The Lists tab can also add entries for you.
- Every change is also saved to a shared library file in your Foundry Data folder, Data/axecleft-treasure/treasure-lists.json. Module updates never touch it, and every world on your Foundry server loads it at start-up, so your lists survive updates and follow you from world to world. Loading only adds missing entries; it never deletes anything from a world.
- Export and Import move the lists to a different Foundry server.
- Module settings: turn the automatic library sync off, or change the library folder.

Other changes

- Added the shared "Axecleft's Tools" toolbar group (scripts/axecleft-tools.js), shared with Axecleft's other modules.
- The module now declares that it requires the D35E system.
- Fixed spelling in the art lists: Altar Slab, Choker, Flagon, Salt Cellar, Shawl, Dowsing Rod, Adamantine, Cinnabar Steel, Orichalcum, Mithral, Turquoise, Poplar Wood, Cypress Wood, Rosewood, Ironwood, Cockatrice Feathers, Gorgon Horn, Abyssal Chromium, Woven Frog's Hair, Cuttlebone, Spider Silk.
- Removed the 25 pre-generated homebrew compendiums (10,950 items) and the 335 homebrew roll tables that rolled them. The Treasure Generator builds any of those gems, in any size and quality, on demand. The module download shrinks from about 78 MB to 13 MB. Items already in your worlds are not affected.
- Kept the 6 SRD gem compendiums and the 80 SRD roll tables (SRD Generation, gems by base value, and Goods by encounter level).
- Updated the Documentation journal: a new Treasure Generator page; the generation pages now link only the SRD tables and point to the generator for homebrew gems.
- The size and quality multiplier table in gem descriptions now has the Average and Standard labels the right way round.
- Other Axecleft modules can add their own tabs and buttons to the Treasure Generator, use its "Put items in" choices, and supply items for the Treasure by Level tab. See "For module authors" below.

For module authors (other Axecleft modules)

1. Copy scripts/axecleft-tools.js and scripts/axecleft-treasure.js into your module's scripts folder.
2. In module.json, list them first, in this order:

       "esmodules": [
         "scripts/axecleft-tools.js",
         "scripts/axecleft-treasure.js",
         "scripts/your-module.js"
       ]

3. In your script, register at load time:

       const T = globalThis.AxecleftTreasure;

       // A tab in the generator (shown while your module is active)
       T.registerTab({
         module: "axecleft-armory", name: "weapons", title: "Weapons", icon: "fas fa-khanda",
         order: 40,                                               // Gems 10, Art 20, Jewelry 30, Treasure by Level 500, Token Loot 510, Lists 1000
         prepare: async (app) => {},                              // optional: load data before the tab is drawn
         content: (app) => `<div class="form-group">...</div>`,   // the tab's form fields (HTML)
         wire: (section, app) => {},                              // optional: add listeners
         generate: async (form, { actor }) => ({                  // called once per target actor; leave out for a tab with no Generate button
           entries: [{ name, data, summary }],                    // data = D35E Item data
           note: "",                                              // optional chat text
         }),
       });

       // A button above the tabs
       T.registerButton({ module: "axecleft-armory", name: "forge", title: "Weapon Forge", icon: "fas fa-hammer", hint: "", onClick: () => {} });

       // Items for the Treasure by Level tab
       T.registerProvider({
         module: "axecleft-armory", name: "arms", label: "Axecleft's Armory",
         categories: ["mundane:weapon", "mundane:armor", "magic:weapon", "magic:armor"],
         roll: async ({ category, grade, level, actor, form }) => [{ name, data, summary }],   // grade: "minor" | "medium" | "major" | null
       });

   Categories: gem, art, mundane:alchemical, mundane:armor, mundane:weapon, mundane:gear, magic:armor, magic:weapon, magic:potion, magic:ring, magic:rod, magic:scroll, magic:staff, magic:wand, magic:wondrous. A module's provider replaces the built-in one for the same category.

The generator places the entries where the GM chose. Creation changes in the item data are rolled when the item goes on an actor or token, and left for D35E otherwise. When you change axecleft-treasure.js, raise AXECLEFT_TREASURE_VERSION and ship the new copy in every module; keep the _onInit, _onChat and _onItemDirectory method names, because older copies' hooks call them.

v1.14.3 and earlier:

I have gathered a collection of the gemstones included with the Dungeons and Dragons 3.5 SRD system.

This collection contains the original SRD gemstones in the original form included in the SRD compendiums, separated by their base value.
These gemstones are created to be generic, un-appraised versions in the compendium. When you add them to a character/NPC sheet they will be randomly assigned a appraised value based on the SRD rules with the ID tag turned off. This will display the true value to the GM but leave the base value and description displayed on character sheets until they are appraised.

V1.14.2 provides a major upgrade.
I added a separate, homebrewed system for gemstones. This includes new types, fossil specimines, color variations of most SRD types, metal nuggets, and non-SRD minerals.
Also supported is a homebrew system that creates 5 size categories as well as 5 size variations per type. These variations alter the value of the stone based on size and quality during the generation process. As with the SRD gemstone set, the gems remain un-appraised in the inventory until the players deal with it.

The new homebrew gemstones include AI generated descriptions for the base types and Appraised/IDed specimens. There are also homebrew versions of all the original SRD gems, with size/quality variations and AI descriptions.

With the homebrew rules expanding the base list from 150=/- gemstones to almost 11,0000 types and variations, I included a set of roll tables to help with generating random examples from the compendiums.

*Also of note for anyone not wanting to use the size and quality feature I created a roll table that will only generate using the Standard(size)/Average(quality) specimens, This will allow you to generate from the full list without the value variations, This does still include the AI generated descriptions and the expanded specimens. 
I intentionally removed the the Average and Standard tags from the name of identified gemstones to support the generation of gemstones without the expanded values
