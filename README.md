# The Catalog for AO3

Makes the shop a character buys from, for an AO3 chapter: a shelf of things with prices, one thing up close, or just their balance.

**To use it:** open the builder at https://manomarsqq.github.io/Catalog-Ao3/, or open `index.html` in a browser. Nothing to install.

1. **Once per work:** copy the Work Skin. On AO3, go to Dashboard → Skins → My Work Skins → Create Work Skin, and paste it into the CSS box. Then pick it on the work's Edit page.
2. Pick a box and a look, and fill it in. Click things in the Catalog to put them on the shelf, or write your own.
3. Copy the box and paste it into the chapter with the editor set to **HTML**.

A work can only use one Work Skin. If yours already has one, paste this CSS underneath it. Every class here starts with `tof-`.

## What it makes

- **Boxes:** a shelf, one entry, a balance, and a file (a plain typed record).
- **Looks:** Rental shelf, Glass panel, Terminal, Mail order, Pixel shop, Receipt, Game cartridge, Arcade cabinet, Blueprint, Trading card, Grimoire, Notice board, Black market, Vending machine, Museum label and Phone app. The file has one look of its own.
- **Names:** the shop, both currencies and every entry can be renamed. Leave the second currency empty to use one.

## Good to know

- **Buy** takes the price off the balance and stamps the line Owned. The page remembers what's been bought, so it comes back stamped the next time you add it. **Clear** forgets it.
- The tick at the start of a line shows or hides it.
- To change a box later, paste its code into **Load one you already have**.
- The Catalog starts with 174 settings from games, anime, films, TV and books, with made-up prices. **Edit** changes one, and **Save to the Catalog** adds something you wrote on the shelf. These changes stay in your browser.
- **Use your own Catalog** can empty the list, put the original back, or copy it out and load it in another browser.
- To change the list everyone starts with, edit `settings.json` and run `py build.py`. In it, `cp` is the first currency and `tt` the second.

Readers who hide creator styles, or download the work, get the same text as plain paragraphs.

## Files

- `index.html`: the builder, with the skin and the list copied inside it.
- `catalog-work-skin.css`: the Work Skin. Edit this one, then run `py build.py` in this folder. It checks the CSS against AO3's rules and copies it into `index.html`.
- `settings.json`: the list the Catalog starts with.
