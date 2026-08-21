#world 

> **The three governments below are design-only names.** None of them exists in the build. The
> faction database (`DA_FactionDatabaseSettings`) authors three live factions — **Azrian Republic**,
> **Blackrose Company** and **Freehands** — and only `Faction.AzrianRepublic` is a registered
> gameplay tag. Everything that reads a faction at runtime (ownership stamps, crime and notoriety,
> vendor pricing, territory control, the danger model in [[Regions]]) resolves against those three.
> Kept as written because it is the record of the intended world, but do not treat these names as
> shippable content until they are reconciled with the live set. See also [[History]].

Each government has a capital city which is safe from monsters. The player's relationship to each government is defined through a Standing system. The player's standing with a government increases by completing quests in that area, and by completing dungeons in their territory.

*Live as of 2026-08-20:* faction standing exists and quests can pay into it — emergent quests carry a
`FactionStandingReward` that pays on completion through `ServerAdjustStanding`. **Dungeons do not.**
`World/Dungeons/` has no faction or standing reference at all, so "completing dungeons raises
standing" is design, not behaviour.

### Kingdom of Aurelia
-   Assassin's name: Valeria Blackthorn, a ruthless killer with a reputation for striking from the shadows.
-   Capital city: Aurelia, a beautiful city with a rich cultural heritage and a tradition of chivalry and honor.
-   Background: The Kingdom of Aurelia is a noble and proud realm, known for its knights and noble houses. The Aurelians are devoted to their traditions and values, but their rulers have been accused of being stubborn and inflexible.

### Vale Alliance
-   Assassin's name: Asher Nightshade, a charismatic rogue with a talent for deception and subterfuge.
-   Capital city: Ardanth, a thriving port city with a diverse population and a reputation for trade and diplomacy.
-   Background: The Vale Alliance is a loose alliance of city-states and trading guilds, united by their shared interest in commerce and innovation. The people of Vale Alliance are known for their ingenuity and adaptability, but their rulers are often accused of being opportunistic and self-serving.

### Tarsis Empire
-   Assassin's name: Marcus Stormblade, a fierce warrior with a legendary sword and an unbreakable will.
-   Capital city: Tarsis, a bustling city with grand architecture and a strong military presence.
-   Background: The Tarsis is a powerful and ancient kingdom, known for its military might and technological prowess. The Aurelians are proud and loyal, led by a strong militaristic general.

For the region model, refer to [[Regions]]. **Note:** that note scrapped the level-banded 15-region
design outright — regions are now defined by identity, ecology and resources, and danger is emergent
from distance-to-capital plus hostile control strength. The 15 named regions are not written down
anywhere yet.

#### Black Rose Legion (Non-Government)
Black Rose Legion is a clandestine organization of highly trained assassins and spies. Their origins are shrouded in mystery, and even their existence is not widely known. They operate outside the law and answer to no one, taking on contracts from powerful individuals and organizations across the land. Black Rose Legion's assassins are hired by Governments for tasks, such as assassinating rivals. Since the Black Rose Legion is not a government, they do not hold any territory and have no Standing system associated with them.

**Superseded 2026-08-20.** This is the one name here that survived into the build, as **Blackrose
Company** (`faction.blackrosecompany`) — and it survived as a *normal faction*, not as an exception.
It sits in `DA_FactionDatabaseSettings` alongside Azrian Republic and Freehands, which means it holds
territory in the grid and carries a standing value exactly like the other two. The "no territory, no
Standing" carve-out above is no longer true.

### Government-Player Relations

##### Wanted
Player becomes wanted when they commit illegal actions in a city. Being wanted places a fine on the player, and if the wanted level is too big, they will start getting attacked by waves of guards. Player can remove the wanted status by getting killed by one of the waves (this will also remove the fine), or by escaping the city.

*Partly live.* The **crime → notoriety → guards dispatched** half is built and switched on
(`bOwnershipCrimeEnabled=True`) — see [[Crime and Reputation]] for the real pipeline, which is
witness-gated and per-faction rather than city-scoped. There is **no wanted level, no fine and no
"escape the city" clear condition** anywhere in the project.

##### Targetted
Player becomes targetted by a government if the standing falls too low. Entering the governments territory will have a chance of the player being attacked by a government hired Hunter from Black Rose Legion at intervals (not during quests). Standing can be increased by completing quests or by completing dungeons in government's territories.

*Partly live.* The closest built thing is the **notoriety → bounty-hunter** system: notoriety tiers
spawn hunter packs near the player, never during the pacing director's Rest phase. It is **off by
default** — `bEnableBountyHunters=False` in `DefaultGame.ini` — and needs
`BountyHunters.HunterNPCType` authored. It keys off notoriety, not off standing falling low, and the
hunters are not attributed to Blackrose. Quests raise standing; dungeons do not (see above).

Note: If targetted, player can only enter the city, by bribing a guard at an entry gate. If fined, player can only enter the city by paying the fine to the guard at an entry gate.

*Not built.* There is no bribe path, no fine, and no city entry gate check.

## Related

[[Regions]] · [[Crime and Reputation]] · [[NPC]] · [[History]] · [[Trading]]
