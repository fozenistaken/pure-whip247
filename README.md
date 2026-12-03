<p align="center">
  <a href="https://purefx.dev">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="docs/brand/purefx-whip-dark.svg">
      <img alt="PureFX, works with WHIP" src="docs/brand/purefx-whip-light.svg" width="420">
    </picture>
  </a>
</p>

<h3 align="center">whip-247</h3>
<p align="center"><b>Every 24/7 and LTD store in GTA V, shopped by hand.</b></p>

<p align="center">
  <a href="https://github.com/fozenistaken/pure-whip247/releases/latest"><img alt="Download" src="https://img.shields.io/badge/Download-latest-ff7aa8?style=for-the-badge&labelColor=0a0a0b"></a>
  <a href="https://discord.purefx.dev"><img alt="Discord: help and updates" src="https://img.shields.io/badge/Discord-help-ff7aa8?style=for-the-badge&logo=discord&logoColor=white&labelColor=0a0a0b"></a>
  <a href="https://purefx.dev"><img alt="More scripts: purefx.dev" src="https://img.shields.io/badge/More_scripts-purefx.dev-ff7aa8?style=for-the-badge&labelColor=0a0a0b"></a>
</p>

<p align="center"><sub>Free · CC BY-NC-SA 4.0<br>Not affiliated with <a href="https://whipfx.net">WHIP</a> or WHIPFX; not official.</sub></p>

> Works on **FiveM Legacy** and **GTA V Enhanced**: each release has a download for each. A git clone is the Legacy
> build; on Enhanced use `pure-247-enhanced.zip`.

Take the goods off the game's own racks, carry them in your hands or in a wire basket from the stack by the door, and pay the clerk
in cash or by card. No shop screen: you walk the aisles.

https://github.com/user-attachments/assets/e490c04f-1520-4981-a981-38f74e453cd8

The trailer is rendered in Blender from the resource's own animations, in GTA's own 24/7.
[Download it in 1080p](https://github.com/fozenistaken/pure-whip247/releases/download/v1.0.0/whip-247-trailer.mp4).

| Take a basket off the stack | Pick goods off the racks |
|---|---|
| ![Taking a basket off the stack](docs/take.gif) | ![Taking a can off the rack into the basket](docs/aisle.gif) |
| **Ask the clerk for cigarettes** | **Pay, and the goods go in your pockets** |
| ![The clerk takes a pack off the rack behind the counter and hands it over](docs/clerk.gif) | ![Paying at the till](docs/pay.gif) |

## What it does

> [!NOTE]
> Checked with WHIP's scanner against whip_core 1.6.2. The 1.1 features (shoplifting, the shopper NPC and the police calls) have not been tried in game yet.

- **All 14 stores.** The nine 24/7 Supermarkets and five LTD Gasoline stations of GTA V, each with a clerk behind the
  tills (a WHIP NPC) and a map icon.
- **The game's own racks.** Every product that stands on GTA's 24/7 racks and in its fridges has a WHIP prompt with
  its picture and price. Pick it off the shelf; the reach goes low, middle or high to where the product is.
- **Hands or a basket.** Without a basket you carry two small things (one in each hand) or one big one, and everyone
  sees them in your hands. For more, take a red wire basket off the stack by the door: it is GTA's own 24/7 basket,
  carried in your right hand, and what you put in it lies inside it for everyone to see.
- **Animations made for it.** Taking the basket off the stack, reaching the racks with the free hand while carrying
  it, putting goods in the basket, and the clerk turning to the shelf behind the counter to hand over cigarettes.
  Built on the game skeleton from Rockstar's own clips (see [CREDITS.md](CREDITS.md)).
- **The clerk.** Pay in cash or by card, or put everything back. Ask for cigarettes: the clerk takes the pack from the
  shelf behind the counter and hands it over, and it goes on your bill. A pack opens into cigarettes, smoked with
  WHIP's emote.
- **Paying.** WHIP's `ChargePlayer` takes the money and refunds whatever does not fit in your pockets. After paying,
  the goods go from the basket into your pockets and the basket goes back on the stack.
- **Shoplifting.** Walk out of the door without paying and you keep the goods, but the clerk reacts at random: shouts
  after you, cowers behind the counter, or runs after you and beats you up. Some of the time the clerk calls the
  police: with [pure-whip-police](https://github.com/fozenistaken/pure-whip-police) on the server, on-duty officers
  get a "Shoplifting at a 24/7" call with what was taken. If the clerk knocks you down in the chase, the clerk stops
  and the police get a high-priority "Shoplifter held" call at the spot where you lie. It only works with at least 2
  officers on duty (`minOnDuty`, `jobs`); with fewer, the goods go back on the shelves as you leave. All of it is tuned
  in `Config.Shoplift` (reaction weights, chase distance and time, the call's chance and delay); `enabled = false`
  puts the goods back on the shelves instead.
- **A shopper in every store.** A second NPC walks from rack to rack. When the clerk is attacked or killed, by any
  weapon, knife and fists included, the shopper cowers and calls the police ("Clerk attacked" / "Clerk down", high
  priority). Tuned in `Config.Shopper`.
- **A closed store.** The clerk can only be hurt while reacting. Kill the clerk and that store closes for
  `Config.ClerkDownMinutes` (10) until a new clerk takes over; the shopper leaves. A server restart keeps it closed.
- **About 40 groceries.** Drinks, snacks, food, home goods and cigarettes, each with its picture. What food and drinks
  restore (hunger, thirst) is changed in game in `/whip` → Economy → Items.
- **Safe by design.** Every request is a WHIP `SecureEvent` with rate limits and checked parameters. The client sends
  which product, never a price; the server checks that you are in that store and at that shelf.

## Install

1. Requires `whip_core` 1.6.2 or newer, and `whip_media_props` (installed with WHIP) for the item pictures.
2. Download `pure-247-legacy.zip` (FiveM Legacy) or `pure-247-enhanced.zip` (GTA V Enhanced) from
   [Releases](https://github.com/fozenistaken/pure-whip247/releases/latest). Each unpacks as `pure-247`; keep that
   name (a GitHub source ZIP unpacks as `pure-whip247-main`: rename it).
   Items, events and prompts are named after the folder.
3. Add `ensure pure-247` after WHIP's lines in `server.cfg`, and start the server.

## Configuration

Everything is in `config.lua`, each setting with a comment:

- `Config.Stores`: the stores and where each clerk stands.
- `Config.Items`: the groceries, their prices, category, picture and what they restore.
- `Config.Shelves`: basket limits, how much you carry by hand, how far you can walk before the basket goes back, and
  how the basket sits in the hand. Staff fine-tune the hand hold in game with `/basketedit` (developer mode).

## For other resources

- `exports['pure-247']:GetStores()` lists the stores, their place and their prices.
- The server event `pure-247:purchased` fires after every purchase with the store, the payment method and the items.

## Licence

[CC BY-NC-SA 4.0](LICENSE.md): use it and change it, keep the credit, share changes under the same licence, and do not
sell it. The basket model and the animation clips in `stream/` and `enhanced/` are made from GTA V's own assets and belong to Rockstar
Games; see [CREDITS.md](CREDITS.md).

By fozen ([PureFX](https://purefx.dev)).

---

<p align="center">
  <sub>Free, by <a href="https://purefx.dev">PureFX</a>. Made by fozen. More scripts at <a href="https://purefx.dev">purefx.dev</a> · help at <a href="https://discord.purefx.dev">discord.purefx.dev</a></sub><br>
  <sub>PureFX is not affiliated with, approved, sponsored or endorsed by Rockstar Games or Take-Two Interactive. Grand Theft Auto and GTA V are their trademarks.</sub>
</p>
