# Outpost Visitors

Brings visitors to the outpost you own in the **Home & Harbor Expansion** DLC. They spend the evening in your
nightclub and bathhouse, dance when the jukebox plays, and pay you when a resident is staffing the bar or the
bathhouse counter.

![Outpost Visitors](docs/images/outpost-visitors.png)

## Get it

Steam Workshop link to come. To install it from this repo, copy the `OutpostVisitors` folder into your Barotrauma
`LocalMods` folder, then enable it in **Settings → Mods**.

Requirements:

- Barotrauma **1.15.38.1** with the **Home & Harbor Expansion** DLC. The mod uses the DLC's player outpost, its
  outpost modules, its device catalogue, the Leisure research and the dweller jobs.
- No Lua and no C#: plain XML.

## What it does

1. **Visitors arrive (only at your own outpost).** Every round at your outpost, at least 3 visitors arrive:
   2 aimed at your nightclub or bathhouse and 1 at a crew module. Up to 5 more may come (a 60% chance of 1, a 40%
   chance of 2, a 20% chance of 2). A staffed bar brings 3 more plus a 50% chance of a fourth, and a staffed
   bathhouse 1 more plus a 50% chance of a second.
2. **Four kinds of visitor.** Visitor (40.5%), Off-Duty Worker (27%), Submariner on Leave (22.5%) and Wealthy
   Traveller (10%), each in matching clothes, with an ID card and a diving mask. They are passive and have 75% of
   normal health.
3. **Dancing.** When the visitors arrive, the nightclub's jukebox and searchlights are switched on. While the jukebox is on and
   powered, about 70% of the visitors walk to the disco ball and speakers and dance three sets, then wander for a
   while, and it starts again. Only visitors dance, never residents or your crew.
4. **Bartender Spot** (device catalogue, Leisure, 500 mk and 2 plastic, needs Leisure research, one per outpost).
   Place it over the nightclub's bar; it is invisible once installed. Assign a resident as Bartender. The bartender
   runs a shop with the same goods as a normal outpost's bar, and visitors come to the bar one at a time. Each visitor who reaches the
   bar pays you **15 mk**, up to 6 sales per round, or 12 when 8 or more visitors are in the outpost.
5. **Bathhouse Attendant Spot** (device catalogue, Leisure, 500 mk and 2 aluminium, needs Leisure research, one per
   outpost). Place it over the bathhouse's serving counter; it is invisible once installed. Assign a resident as
   Bathhouse Attendant. Up to 3 visitors come to the counter in turn, then there is a break of about 45 seconds. Each who reaches it pays
   you **40 mk** (up to 3 per round, or 6 with 8 or more visitors), then sits on a chair in the sauna room.
6. **A sauna session for you.** Talk to the attendant: a session costs **75 mk**, clears drunkenness and lowers
   psychosis by 40.
7. A staffed spot adds to the outpost's wealth like the DLC's other workstations, more with a higher hospitality
   skill. The sale counts reset at the end of each round.

## Testing status

- Played in single player: visitors arrive and reach the nightclub.
- **The bathhouse and the other rooms are not tested yet.** Please report what you see.
- Multiplayer is untested.

## Known limits

- The mod overrides nothing. Load order should not matter (not checked in game).
- Visitors who sit in the sauna use the chairs in the room named Sauna in your bathhouse, up to 3.

## Files

| File | What it holds |
|---|---|
| `filelist.xml` | Package "Outpost Visitors" 0.2.0 for game 1.15.38.1 |
| `VisitorNpcs.xml` | The four visitor types and their outfits |
| `VisitorEvents.xml` | Arrivals, dancing, the bar and bathhouse visits, and the sauna conversation |
| `VisitorItems.xml` | Bartender Spot and Bathhouse Attendant Spot |
| `VisitorAfflictions.xml` | An invisible marker so only visitors dance |
| `VisitorTexts.xml` | English names and dialogue |
| `stations.png` | Catalogue icons and placement outlines for the two spots |

## License

MIT for the mod, see [LICENSE](LICENSE). The game and DLC content it refers to stays with FakeFish and Undertow
Games.
