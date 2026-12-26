# EZASPI

A free Planetary Industry template maker for EVE Online.

- Pick a P4, or a blueprint such as Nanite Repair Paste, and copy a ready-made template for every colony and factory behind it.
- Enter your system, wormholes included, to see its planets and what they can and can't make. Templates then use each planet's real size.
- Plan fuel blocks on their own tab: the PI colonies, a shopping list for any number of blocks, and what they're worth at Jita prices.
- Choose which planet types you can use and your command center level, and the plan adjusts.
- Tick off colonies as you set them up. Your ticks are saved in your own browser.
- See Jita prices for every P2 and P4, loaded when the page opens.

## Using a template

1. Copy a template from its card.
2. In EVE, place a command center on the planet type named on the card, then use Open Templates, Import & Export, and Load from clipboard.
3. Place the extractor heads on hot spots and install a program. A template can't store where heads go.

## Running it

The app is `index.html`, with no build step. `systems.json` lists every system's planets by number, type and diameter in km. Host both files together on any static web host, such as GitHub Pages. The system search doesn't work if you open `index.html` straight from disk.

## Credits

Prices are Jita 4-4 orders from [Fuzzwork](https://market.fuzzwork.co.uk/). Item and blueprint data come from CCP's EVE static data export.

EVE Online and all related names, images and data are the property of CCP hf. © CCP hf. All rights reserved. EZASPI is a fan-made tool and is not affiliated with or endorsed by CCP hf.
