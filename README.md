# Outpost Visitors

Brings visitors to the outpost you own in the **Home & Harbor Expansion** DLC. They spend the evening in your
nightclub and bathhouse, dance when the nightclub's jukebox plays, and pay you when a resident staffs your
Bartender Spot or Bathhouse Attendant Spot.

![Outpost Visitors](docs/images/outpost-visitors.png)

## Get it

Subscribe on the [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3857043225). To install it from this repo instead, copy the `OutpostVisitors` folder into your Barotrauma
`LocalMods` folder, then enable it in **Settings → Mods**.

Requirements:

- Barotrauma **1.15.38.1** with the **Home & Harbor Expansion** DLC. The mod uses the DLC's player outpost, its
  outpost modules, its device catalogue, the Leisure research and the dweller jobs.
- No Lua and no C#: plain XML.

## What it does

1. **Visitors arrive (only at your own outpost).** Every round at your outpost, at least 3 visitors arrive:
   2 aimed at your nightclub or bathhouse and 1 at a crew module. Up to 5 more may come (a 60% chance of 1, a 40%
   chance of 2, a 20% chance of 2). A staffed bar brings 3 more plus a 50% chance of a fourth, and a staffed
   bathhouse 1 more plus a 50% chance of a second. A visitor aimed at a kind of module you have not built yet does
   not come: with no nightclub or bathhouse only the crew-module visitors arrive, with no crew module only the
   others, and with neither nobody comes.
2. **Four kinds of visitor.** Visitor (40.5%), Off-Duty Worker (27%), Submariner on Leave (22.5%) and Wealthy
   Traveller (10%), each in matching clothes, with an ID card and a diving mask. They are passive and have 75% of
   normal health.
3. **Dancing.** When the visitors arrive, the nightclub's jukebox and searchlights are switched on (the bathhouse's
   jukebox is left alone). While the nightclub's jukebox is on with its volume above 0, about 70% of the visitors
   walk to the disco ball and speakers and dance three sets, then wander for a while, and it starts again. The mod
   only sends visitors to dance; the game's own jukebox still makes any bot right next to it dance.
4. **Bartender Spot** (device catalogue, Leisure, 500 mk and 2 plastic, needs Leisure research, one per outpost).
   Place it where you want your bartender to stand; it is invisible once installed. Assign a resident as Bartender.
   The bartender runs a shop with the same goods as a normal outpost's nightclub, and visitors come to the spot one
   at a time. Each visitor who reaches the spot's room pays you **15 mk**, up to 6 sales per round, or 12 when 8 or
   more visitors are in the outpost.
5. **Bathhouse Attendant Spot** (device catalogue, Leisure, 500 mk and 2 aluminium, needs Leisure research, one per
   outpost). Place it where you want your attendant to stand; it is invisible once installed. Assign a resident as
   Bathhouse Attendant. Up to 3 visitors come to the spot in turn. Each who reaches the spot's room pays you
   **40 mk** (up to 3 per round, or 6 with 8 or more visitors) and then:
   - heads to the changing room and changes into a **Bathhouse Robe**, a tinted copy of the station administrator's
     outfit (their own outfit goes in a pocket);
   - sits on a chair in the sauna room until a break of about 55 seconds after the turn's last guest is over;
   - walks to the showers (about 40 seconds, walk included), then sits on a chair in the pool room (about 50
     seconds);
   - takes the robe off and puts their own outfit back on.

   The guests of one turn shower and use the pool together, before the attendant calls the next ones, so about two
   and a half minutes pass between a turn's last guest and the next turn's first. A step is skipped when its room or chair is missing. The robe is
   never sold or found anywhere.
6. **A sauna session for you.** Talk to the attendant: a session costs **75 mk**, clears drunkenness and lowers
   psychosis by 40.
7. A staffed spot adds to the outpost's wealth like the DLC's other workstations, more with a higher hospitality
   skill. The sale counts reset at the end of each round.

## Testing status

- Checked in game (single player): visitors arrive and dance in the nightclub, the Bartender Spot's shop sells the
  normal nightclub goods, and a reload spawns guests mostly in the nightclub with one walking over from the
  bathhouse. These checks were made before the nightclub-only jukebox and the built-module checks were added.
- **Untested:** bar payments, bathhouse payments and sauna seating, the robe, showers and pool chairs, crew-module
  visitors, multiplayer, and removing the mod. Please report what you see.

## Known limits

- The mod overrides nothing. Load order should not matter (not checked in game).
- Visitors who sit in the sauna use the chairs in the room named Sauna in your bathhouse, up to 3. In the pool
  room they use up to 3 of its chairs. The DLC's pool chairs stand near the pool floor, so seated guests may be
  mostly under water (not checked in game).
- The robe swap works for the 21 outfits the visitors arrive in. A guest wearing anything else (another mod's
  clothes, say), or nothing, has the robe taken off at the end and is left with no clothes on; any outfit they had
  stays in a pocket. A guest still in the robe
  when the round ends keeps it; if visitors carry over to the next round (untested), their next bathhouse visit
  swaps it back.
- Removing the mod (untested): the placed Bartender Spot and Bathhouse Attendant Spot disappear when the save
  loads, and the residents who were assigned to them need reassigning.

## Files

| File | What it holds |
|---|---|
| `filelist.xml` | Package "Outpost Visitors" 0.2.0 for game 1.15.38.1 |
| `VisitorNpcs.xml` | The four visitor types and their outfits |
| `VisitorEvents.xml` | Arrivals, dancing, the bar and bathhouse visits (robe, sauna, showers, pool), and the sauna conversation |
| `VisitorItems.xml` | Bartender Spot, Bathhouse Attendant Spot and the Bathhouse Robe |
| `VisitorAfflictions.xml` | An invisible marker so the mod's dance steps reach only visitors |
| `VisitorTexts.xml` | English names and dialogue |
| `stations.png` | Catalogue icons and placement outlines for the two spots |

`VisitorEvents.xml` is maintained by hand.

## License

MIT for the mod, see [LICENSE](LICENSE). The game and DLC content it refers to stays with FakeFish and Undertow
Games.

<sub>🤖 Generated with [Claude Code](https://claude.com/claude-code), built with [Orc-istration](https://github.com/Co0pDawg/Orc-istration) 🧌 in [Orca ADE](https://github.com/stablyai/orca) 🐋</sub>
