---
excalidraw-plugin: parsed
tags:
  - excalidraw
---

![[_GameDirector.svg]]

# Text Elements
NPC_Manager ^mU3K07OJ

Rules ^6VYdUkeA

- Ambient NPCs (Random NPCs throughout the world)
- Interface to spawn Special NPCs (No respawn, i.e Shopkeepers, QuestGivers, etc)
- Zone Constraints ^e8May9K6

NPC_Manager ^sv2A7O8y

City ^5S53aibG

City ^xagiBAto

AmbientNPCs[]:
 - ActorToSpawn: BlackRoseWarrior,
 - PopulationCount: 100,
 - ExclusiveToZones[]:
    - zone.village.azrakaan,
    - zone.city.ironglad
    - zone.stronghold.blackguard

SimulationRadius: 200,
SimulationCap: 50,

AmbientNPCRespawnDelay: 15mins,

-------------------------------
State
-------------------------------
GridCells[]:
 - Subcells[4]:
   - SpawnPoints: (Actor, Loc)
NPCsPendingRespawn: [(Actor, Loc), (Actor, Loc)],
 ^QZhHRgzN

TrackedNPC ^CQvHSo30

In BeginPlay, EQS is used to populate 100 black rose mercenary spawn points across 3 zones. ^lJqw5kfX

50 NPCs within 200m of the player will be simulated ^lZx113Z6

Add killed NPCs back to population every 15mins  ^i9uJVEtV

When a player killed enemies at these spawn points, those spawn points were removed from the grid, 
after 15 mins these spawn points will be added back to the grid. ^Ik7xI7bp

Every 15s send loc to NPC_Manager ^8NHn04NW

%%
# Drawing
```json
{
	"type": "excalidraw",
	"version": 2,
	"source": "https://github.com/zsviczian/obsidian-excalidraw-plugin/releases/tag/2.0.20",
	"elements": [
		{
			"type": "rectangle",
			"version": 750,
			"versionNonce": 195961814,
			"isDeleted": false,
			"id": "MGwGBRYt7-mIysYC--aVn",
			"fillStyle": "hachure",
			"strokeWidth": 4,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 30,
			"angle": 0,
			"x": -5166.037311791784,
			"y": -1844.6853399288084,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"width": 290.4639185163687,
			"height": 294.86488697873574,
			"seed": 1247049162,
			"groupIds": [
				"1xfDixuCge-jdh9fjHecG"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840094,
			"link": null,
			"locked": false
		},
		{
			"type": "rectangle",
			"version": 507,
			"versionNonce": 1898395926,
			"isDeleted": false,
			"id": "DPHun4CP_9issFEYqw0Tf",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 20,
			"angle": 0,
			"x": -5165.967464563786,
			"y": -2133.6307242164385,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#1e1e1e",
			"width": 146.1932086047309,
			"height": 146.1932086047309,
			"seed": 1754737802,
			"groupIds": [
				"IpcaKY4UUg1YQrTYTHfW8"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840094,
			"link": null,
			"locked": false
		},
		{
			"type": "rectangle",
			"version": 620,
			"versionNonce": 155952726,
			"isDeleted": false,
			"id": "ikxORqWJNRNqbiJ4g78ZB",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 20,
			"angle": 0,
			"x": -5020.119120317409,
			"y": -2133.6307242164385,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#1e1e1e",
			"width": 146.1932086047309,
			"height": 146.1932086047309,
			"seed": 47516490,
			"groupIds": [
				"IpcaKY4UUg1YQrTYTHfW8"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840094,
			"link": null,
			"locked": false
		},
		{
			"type": "rectangle",
			"version": 589,
			"versionNonce": 351300502,
			"isDeleted": false,
			"id": "oGbtlWAubvXkHJKikB4Q7",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 20,
			"angle": 0,
			"x": -5167.06770667938,
			"y": -1987.907456845589,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#1e1e1e",
			"width": 146.1932086047309,
			"height": 146.1932086047309,
			"seed": 1063850506,
			"groupIds": [
				"IpcaKY4UUg1YQrTYTHfW8"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840094,
			"link": null,
			"locked": false
		},
		{
			"type": "rectangle",
			"version": 703,
			"versionNonce": 1917487318,
			"isDeleted": false,
			"id": "qeZYEVMemk0C_2YCzCC0w",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 20,
			"angle": 0,
			"x": -5020.119120317409,
			"y": -1987.907456845589,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#1e1e1e",
			"width": 146.1932086047309,
			"height": 146.1932086047309,
			"seed": 1095647434,
			"groupIds": [
				"IpcaKY4UUg1YQrTYTHfW8"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840094,
			"link": null,
			"locked": false
		},
		{
			"type": "rectangle",
			"version": 407,
			"versionNonce": 1894710806,
			"isDeleted": false,
			"id": "rH-Ston9dU55zM0tDw2Kr",
			"fillStyle": "hachure",
			"strokeWidth": 4,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 30,
			"angle": 0,
			"x": -5166.037311791784,
			"y": -2136.249500560769,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"width": 290.4639185163687,
			"height": 294.86488697873574,
			"seed": 337614730,
			"groupIds": [
				"IpcaKY4UUg1YQrTYTHfW8"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840094,
			"link": null,
			"locked": false
		},
		{
			"type": "rectangle",
			"version": 319,
			"versionNonce": 634571606,
			"isDeleted": false,
			"id": "Mxf1BC4rDksp2S0SGbYDZ",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 20,
			"angle": 0,
			"x": -5747.99554371211,
			"y": -2134.735639611401,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#1e1e1e",
			"width": 146.1932086047309,
			"height": 146.1932086047309,
			"seed": 404231754,
			"groupIds": [
				"cXWYoTmb-wXhG1WbPzQHU"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840094,
			"link": null,
			"locked": false
		},
		{
			"type": "rectangle",
			"version": 432,
			"versionNonce": 1061875862,
			"isDeleted": false,
			"id": "9oSPPt81NdZ2duG2azd01",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 20,
			"angle": 0,
			"x": -5602.147199465733,
			"y": -2134.735639611401,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#1e1e1e",
			"width": 146.1932086047309,
			"height": 146.1932086047309,
			"seed": 1846721802,
			"groupIds": [
				"cXWYoTmb-wXhG1WbPzQHU"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840094,
			"link": null,
			"locked": false
		},
		{
			"type": "rectangle",
			"version": 401,
			"versionNonce": 1493986774,
			"isDeleted": false,
			"id": "MOLjJOe30MRyvXtbTe-wj",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 20,
			"angle": 0,
			"x": -5749.095785827703,
			"y": -1989.0123722405515,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#1e1e1e",
			"width": 146.1932086047309,
			"height": 146.1932086047309,
			"seed": 1670024138,
			"groupIds": [
				"cXWYoTmb-wXhG1WbPzQHU"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840094,
			"link": null,
			"locked": false
		},
		{
			"type": "rectangle",
			"version": 515,
			"versionNonce": 1345078038,
			"isDeleted": false,
			"id": "XcMlfEw0x7qDB38Ixj6Qc",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 20,
			"angle": 0,
			"x": -5602.147199465733,
			"y": -1989.0123722405515,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#1e1e1e",
			"width": 146.1932086047309,
			"height": 146.1932086047309,
			"seed": 1587184266,
			"groupIds": [
				"cXWYoTmb-wXhG1WbPzQHU"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840094,
			"link": null,
			"locked": false
		},
		{
			"type": "rectangle",
			"version": 219,
			"versionNonce": 387936342,
			"isDeleted": false,
			"id": "Fo9ALLqVM86KdrVSNCZvg",
			"fillStyle": "hachure",
			"strokeWidth": 4,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 30,
			"angle": 0,
			"x": -5748.065390940108,
			"y": -2137.3544159557314,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"width": 290.4639185163687,
			"height": 294.86488697873574,
			"seed": 1241358666,
			"groupIds": [
				"cXWYoTmb-wXhG1WbPzQHU"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840094,
			"link": null,
			"locked": false
		},
		{
			"type": "rectangle",
			"version": 443,
			"versionNonce": 163247510,
			"isDeleted": false,
			"id": "58srWTdK1kRNGtV6yWjBL",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 20,
			"angle": 0,
			"x": -5456.431383080155,
			"y": -2134.735639611401,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#1e1e1e",
			"width": 146.1932086047309,
			"height": 146.1932086047309,
			"seed": 17754122,
			"groupIds": [
				"7gVEyEoNeG-lY4tekLwpp"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840094,
			"link": null,
			"locked": false
		},
		{
			"type": "rectangle",
			"version": 556,
			"versionNonce": 1093915350,
			"isDeleted": false,
			"id": "I_X-qsRSdvkKsPiwDPhu8",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 20,
			"angle": 0,
			"x": -5310.583038833778,
			"y": -2134.735639611401,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#1e1e1e",
			"width": 146.1932086047309,
			"height": 146.1932086047309,
			"seed": 1003050698,
			"groupIds": [
				"7gVEyEoNeG-lY4tekLwpp"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840094,
			"link": null,
			"locked": false
		},
		{
			"type": "rectangle",
			"version": 525,
			"versionNonce": 1746864150,
			"isDeleted": false,
			"id": "2dvbt08mX7GO--21ZhqZs",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 20,
			"angle": 0,
			"x": -5457.531625195748,
			"y": -1989.0123722405515,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#1e1e1e",
			"width": 146.1932086047309,
			"height": 146.1932086047309,
			"seed": 2059922826,
			"groupIds": [
				"7gVEyEoNeG-lY4tekLwpp"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840094,
			"link": null,
			"locked": false
		},
		{
			"type": "rectangle",
			"version": 639,
			"versionNonce": 242324822,
			"isDeleted": false,
			"id": "sbvaYXa-ByyGYxEtbDI5l",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 20,
			"angle": 0,
			"x": -5310.583038833778,
			"y": -1989.0123722405515,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#1e1e1e",
			"width": 146.1932086047309,
			"height": 146.1932086047309,
			"seed": 1933945930,
			"groupIds": [
				"7gVEyEoNeG-lY4tekLwpp"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840094,
			"link": null,
			"locked": false
		},
		{
			"type": "rectangle",
			"version": 343,
			"versionNonce": 2105571990,
			"isDeleted": false,
			"id": "sN-OiRWUlhW9f3Aq-_E8l",
			"fillStyle": "hachure",
			"strokeWidth": 4,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 30,
			"angle": 0,
			"x": -5456.501230308153,
			"y": -2137.3544159557314,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"width": 290.4639185163687,
			"height": 294.86488697873574,
			"seed": 2065535754,
			"groupIds": [
				"7gVEyEoNeG-lY4tekLwpp"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840094,
			"link": null,
			"locked": false
		},
		{
			"type": "rectangle",
			"version": 561,
			"versionNonce": 201373654,
			"isDeleted": false,
			"id": "UGtI8TiHOj0Wiskqwpox2",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 20,
			"angle": 0,
			"x": -4875.503546047417,
			"y": -2133.6307242164385,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#1e1e1e",
			"width": 146.1932086047309,
			"height": 146.1932086047309,
			"seed": 1959436746,
			"groupIds": [
				"dki9L7NYOZ6DwAgLIsJxp"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840094,
			"link": null,
			"locked": false
		},
		{
			"type": "rectangle",
			"version": 674,
			"versionNonce": 1913081110,
			"isDeleted": false,
			"id": "tHPkMl1zQ0qsqieuenVKg",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 20,
			"angle": 0,
			"x": -4729.655201801041,
			"y": -2133.6307242164385,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#1e1e1e",
			"width": 146.1932086047309,
			"height": 146.1932086047309,
			"seed": 996661386,
			"groupIds": [
				"dki9L7NYOZ6DwAgLIsJxp"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840094,
			"link": null,
			"locked": false
		},
		{
			"type": "rectangle",
			"version": 643,
			"versionNonce": 487144022,
			"isDeleted": false,
			"id": "kEOVP_d8KgRXrRd4UBgKq",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 20,
			"angle": 0,
			"x": -4876.603788163011,
			"y": -1987.907456845589,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#1e1e1e",
			"width": 146.1932086047309,
			"height": 146.1932086047309,
			"seed": 246429514,
			"groupIds": [
				"dki9L7NYOZ6DwAgLIsJxp"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840094,
			"link": null,
			"locked": false
		},
		{
			"type": "rectangle",
			"version": 757,
			"versionNonce": 64716694,
			"isDeleted": false,
			"id": "1fshJ134MrbjIkNTsriwQ",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 20,
			"angle": 0,
			"x": -4729.655201801041,
			"y": -1987.907456845589,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#1e1e1e",
			"width": 146.1932086047309,
			"height": 146.1932086047309,
			"seed": 2130624010,
			"groupIds": [
				"dki9L7NYOZ6DwAgLIsJxp"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840094,
			"link": null,
			"locked": false
		},
		{
			"type": "rectangle",
			"version": 461,
			"versionNonce": 2058558678,
			"isDeleted": false,
			"id": "CGlNuuuvCfbQGjJ3fO_Bu",
			"fillStyle": "hachure",
			"strokeWidth": 4,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 30,
			"angle": 0,
			"x": -4875.573393275416,
			"y": -2136.249500560769,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"width": 290.4639185163687,
			"height": 294.86488697873574,
			"seed": 1498311882,
			"groupIds": [
				"dki9L7NYOZ6DwAgLIsJxp"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840094,
			"link": null,
			"locked": false
		},
		{
			"type": "rectangle",
			"version": 674,
			"versionNonce": 119869974,
			"isDeleted": false,
			"id": "xzTF1JB0QRPbwUN9Ci7zY",
			"fillStyle": "hachure",
			"strokeWidth": 4,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 30,
			"angle": 0,
			"x": -4875.573393275416,
			"y": -1844.6853399288084,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"width": 290.4639185163687,
			"height": 294.86488697873574,
			"seed": 322585482,
			"groupIds": [
				"zSP_6gUFf6MPyTusQTIpf"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840094,
			"link": null,
			"locked": false
		},
		{
			"type": "rectangle",
			"version": 941,
			"versionNonce": 874930006,
			"isDeleted": false,
			"id": "GGZrzCNh9YChkJN8zQAII",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 20,
			"angle": 0,
			"x": -5456.431383080155,
			"y": -1843.1714789794405,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#1e1e1e",
			"width": 146.1932086047309,
			"height": 146.1932086047309,
			"seed": 922567242,
			"groupIds": [
				"L6MHd6XD3nsgj2si0EeuZ"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840094,
			"link": null,
			"locked": false
		},
		{
			"type": "rectangle",
			"version": 1054,
			"versionNonce": 1712063638,
			"isDeleted": false,
			"id": "3w3-h3LsCK7cOGaBMF1_m",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 20,
			"angle": 0,
			"x": -5310.583038833778,
			"y": -1843.1714789794405,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#1e1e1e",
			"width": 146.1932086047309,
			"height": 146.1932086047309,
			"seed": 1332898058,
			"groupIds": [
				"L6MHd6XD3nsgj2si0EeuZ"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840094,
			"link": null,
			"locked": false
		},
		{
			"type": "rectangle",
			"version": 1023,
			"versionNonce": 780861910,
			"isDeleted": false,
			"id": "Jt14NiFEgCKmQ98R_hKqE",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 20,
			"angle": 0,
			"x": -5457.531625195748,
			"y": -1697.448211608591,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#1e1e1e",
			"width": 146.1932086047309,
			"height": 146.1932086047309,
			"seed": 1410643914,
			"groupIds": [
				"L6MHd6XD3nsgj2si0EeuZ"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840094,
			"link": null,
			"locked": false
		},
		{
			"type": "rectangle",
			"version": 1137,
			"versionNonce": 548951830,
			"isDeleted": false,
			"id": "kKFL2zgjx4l22k53TgHfW",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 20,
			"angle": 0,
			"x": -5310.583038833778,
			"y": -1697.448211608591,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#1e1e1e",
			"width": 146.1932086047309,
			"height": 146.1932086047309,
			"seed": 352267914,
			"groupIds": [
				"L6MHd6XD3nsgj2si0EeuZ"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840094,
			"link": null,
			"locked": false
		},
		{
			"type": "rectangle",
			"version": 841,
			"versionNonce": 621347926,
			"isDeleted": false,
			"id": "-erK_MQeJNqICL7UAvLJt",
			"fillStyle": "hachure",
			"strokeWidth": 4,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 30,
			"angle": 0,
			"x": -5456.501230308153,
			"y": -1845.790255323771,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"width": 290.4639185163687,
			"height": 294.86488697873574,
			"seed": 653053258,
			"groupIds": [
				"L6MHd6XD3nsgj2si0EeuZ"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840094,
			"link": null,
			"locked": false
		},
		{
			"type": "rectangle",
			"version": 1056,
			"versionNonce": 1297222038,
			"isDeleted": false,
			"id": "wlcWTAWZEnQPf-svhSCxg",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 20,
			"angle": 0,
			"x": -5747.99554371211,
			"y": -1842.066563584478,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#1e1e1e",
			"width": 146.1932086047309,
			"height": 146.1932086047309,
			"seed": 1329107978,
			"groupIds": [
				"aEQVMifG4tLcz7yfKpUIJ"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840094,
			"link": null,
			"locked": false
		},
		{
			"type": "rectangle",
			"version": 1169,
			"versionNonce": 684222166,
			"isDeleted": false,
			"id": "hZq38k39Nku2ds6stthm0",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 20,
			"angle": 0,
			"x": -5602.147199465733,
			"y": -1842.066563584478,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#1e1e1e",
			"width": 146.1932086047309,
			"height": 146.1932086047309,
			"seed": 1876787914,
			"groupIds": [
				"aEQVMifG4tLcz7yfKpUIJ"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840094,
			"link": null,
			"locked": false
		},
		{
			"type": "rectangle",
			"version": 1138,
			"versionNonce": 402725910,
			"isDeleted": false,
			"id": "cZpW6OoeNZCEe8nkarsN3",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 20,
			"angle": 0,
			"x": -5749.095785827703,
			"y": -1696.3432962136285,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#1e1e1e",
			"width": 146.1932086047309,
			"height": 146.1932086047309,
			"seed": 1937152394,
			"groupIds": [
				"aEQVMifG4tLcz7yfKpUIJ"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840094,
			"link": null,
			"locked": false
		},
		{
			"type": "rectangle",
			"version": 1252,
			"versionNonce": 552675670,
			"isDeleted": false,
			"id": "_D-P4E7Ajy9sd9hltPH5B",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 20,
			"angle": 0,
			"x": -5602.147199465733,
			"y": -1696.3432962136285,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#1e1e1e",
			"width": 146.1932086047309,
			"height": 146.1932086047309,
			"seed": 960419914,
			"groupIds": [
				"aEQVMifG4tLcz7yfKpUIJ"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840094,
			"link": null,
			"locked": false
		},
		{
			"type": "rectangle",
			"version": 956,
			"versionNonce": 1122864790,
			"isDeleted": false,
			"id": "p_fRXjj6McQEJLVe3KNUQ",
			"fillStyle": "hachure",
			"strokeWidth": 4,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 30,
			"angle": 0,
			"x": -5748.065390940108,
			"y": -1844.6853399288084,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"width": 290.4639185163687,
			"height": 294.86488697873574,
			"seed": 17907466,
			"groupIds": [
				"aEQVMifG4tLcz7yfKpUIJ"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840094,
			"link": null,
			"locked": false
		},
		{
			"type": "rectangle",
			"version": 849,
			"versionNonce": 1252740054,
			"isDeleted": false,
			"id": "o9OchvGV8Mj1OgFAuQPPK",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 20,
			"angle": 0,
			"x": -5165.967464563786,
			"y": -1842.066563584478,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#1e1e1e",
			"width": 146.1932086047309,
			"height": 146.1932086047309,
			"seed": 1466486218,
			"groupIds": [
				"1xfDixuCge-jdh9fjHecG"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840094,
			"link": null,
			"locked": false
		},
		{
			"type": "rectangle",
			"version": 962,
			"versionNonce": 641687830,
			"isDeleted": false,
			"id": "hWOhcgc8EjV0FA_pUX5YE",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 20,
			"angle": 0,
			"x": -5020.119120317409,
			"y": -1842.066563584478,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#1e1e1e",
			"width": 146.1932086047309,
			"height": 146.1932086047309,
			"seed": 23102602,
			"groupIds": [
				"1xfDixuCge-jdh9fjHecG"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840094,
			"link": null,
			"locked": false
		},
		{
			"type": "rectangle",
			"version": 931,
			"versionNonce": 958320214,
			"isDeleted": false,
			"id": "o46xFlYgVGQDmOqMwhCn5",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 20,
			"angle": 0,
			"x": -5167.06770667938,
			"y": -1696.3432962136285,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#1e1e1e",
			"width": 146.1932086047309,
			"height": 146.1932086047309,
			"seed": 1756586826,
			"groupIds": [
				"1xfDixuCge-jdh9fjHecG"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840094,
			"link": null,
			"locked": false
		},
		{
			"type": "rectangle",
			"version": 1045,
			"versionNonce": 807310230,
			"isDeleted": false,
			"id": "hBxFpLz-Qf1Qj0UX20edC",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 20,
			"angle": 0,
			"x": -5020.119120317409,
			"y": -1696.3432962136285,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#1e1e1e",
			"width": 146.1932086047309,
			"height": 146.1932086047309,
			"seed": 129788426,
			"groupIds": [
				"1xfDixuCge-jdh9fjHecG"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840094,
			"link": null,
			"locked": false
		},
		{
			"type": "text",
			"version": 379,
			"versionNonce": 503981345,
			"isDeleted": false,
			"id": "mU3K07OJ",
			"fillStyle": "hachure",
			"strokeWidth": 4,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 90,
			"angle": 0,
			"x": -5749.363461898683,
			"y": -2913.9838625261127,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"width": 232.03125,
			"height": 43.199999999999996,
			"seed": 1433835722,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717272345042,
			"link": null,
			"locked": false,
			"fontSize": 36,
			"fontFamily": 3,
			"text": "NPC_Manager",
			"rawText": "NPC_Manager",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "NPC_Manager",
			"lineHeight": 1.2,
			"baseline": 35
		},
		{
			"type": "text",
			"version": 410,
			"versionNonce": 988739951,
			"isDeleted": false,
			"id": "6VYdUkeA",
			"fillStyle": "hachure",
			"strokeWidth": 4,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 90,
			"angle": 0,
			"x": -5749.363461898683,
			"y": -2866.144746953154,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"width": 82.03125,
			"height": 33.6,
			"seed": 830271370,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717272345043,
			"link": null,
			"locked": false,
			"fontSize": 28,
			"fontFamily": 3,
			"text": "Rules",
			"rawText": "Rules",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Rules",
			"lineHeight": 1.2,
			"baseline": 26
		},
		{
			"type": "text",
			"version": 782,
			"versionNonce": 1789581569,
			"isDeleted": false,
			"id": "e8May9K6",
			"fillStyle": "hachure",
			"strokeWidth": 4,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 90,
			"angle": 0,
			"x": -5746.04871571379,
			"y": -2827.0182909900414,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"width": 949.21875,
			"height": 72,
			"seed": 1342860874,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717272345044,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 3,
			"text": "- Ambient NPCs (Random NPCs throughout the world)\n- Interface to spawn Special NPCs (No respawn, i.e Shopkeepers, QuestGivers, etc)\n- Zone Constraints",
			"rawText": "- Ambient NPCs (Random NPCs throughout the world)\n- Interface to spawn Special NPCs (No respawn, i.e Shopkeepers, QuestGivers, etc)\n- Zone Constraints",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "- Ambient NPCs (Random NPCs throughout the world)\n- Interface to spawn Special NPCs (No respawn, i.e Shopkeepers, QuestGivers, etc)\n- Zone Constraints",
			"lineHeight": 1.2,
			"baseline": 67
		},
		{
			"type": "rectangle",
			"version": 475,
			"versionNonce": 1579489430,
			"isDeleted": false,
			"id": "YXv3DKLj00ji7Z_D8yiam",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 40,
			"angle": 0,
			"x": -5750.531933014849,
			"y": -2136.5272655375484,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"width": 1413.64730378702,
			"height": 585.4751665241819,
			"seed": 637146378,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840094,
			"link": null,
			"locked": false
		},
		{
			"type": "freedraw",
			"version": 267,
			"versionNonce": 1784780246,
			"isDeleted": false,
			"id": "W1kF0zqq-YUFVYJBx-TF8",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 40,
			"angle": 0,
			"x": -4581.720668559967,
			"y": -1986.6486752661876,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"width": 211.52220401199884,
			"height": 285.25280083904,
			"seed": 1422320586,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840094,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					2.4173966172784276
				],
				[
					0,
					4.834793234558674
				],
				[
					0,
					7.252189851838921
				],
				[
					-1.2086983086410328,
					9.669586469119167
				],
				[
					-2.4173966172820656,
					9.669586469119167
				],
				[
					-2.4173966172820656,
					10.878284777758381
				],
				[
					-3.6260949259230983,
					12.086983086399414
				],
				[
					-4.834793234564131,
					12.086983086399414
				],
				[
					-6.043491543205164,
					12.086983086399414
				],
				[
					-7.252189851838921,
					13.295681395038628
				],
				[
					-8.460888160479954,
					14.50437970367966
				],
				[
					-10.878284777762019,
					14.50437970367966
				],
				[
					-12.086983086403052,
					14.50437970367966
				],
				[
					-15.713078012318874,
					15.713078012318874
				],
				[
					-18.13047462960094,
					15.713078012318874
				],
				[
					-20.547871246883005,
					16.921776320959907
				],
				[
					-24.173966172798828,
					16.921776320959907
				],
				[
					-27.800061098721926,
					16.921776320959907
				],
				[
					-31.426156024645024,
					18.13047462959912
				],
				[
					-33.843552641919814,
					18.13047462959912
				],
				[
					-37.46964756784291,
					18.13047462959912
				],
				[
					-38.678345876483945,
					19.339172938240154
				],
				[
					-39.88704418512498,
					19.339172938240154
				],
				[
					-41.095742493758735,
					19.339172938240154
				],
				[
					-41.095742493758735,
					20.547871246879367
				],
				[
					-42.30444080239977,
					21.75656955551858
				],
				[
					-42.30444080239977,
					22.965267864159614
				],
				[
					-43.5131391110408,
					25.38266448143986
				],
				[
					-44.72183741968183,
					27.800061098720107
				],
				[
					-47.1392340369639,
					30.217457715998535
				],
				[
					-48.34793234560493,
					33.843552641919814
				],
				[
					-51.974027271520754,
					36.26094925920006
				],
				[
					-54.39142388880282,
					38.67834587647849
				],
				[
					-56.808820506084885,
					41.095742493758735
				],
				[
					-59.226217123359675,
					43.51313911103898
				],
				[
					-61.64361374064174,
					45.93053572831923
				],
				[
					-62.85231204928277,
					49.55663065423869
				],
				[
					-64.0610103579238,
					51.974027271518935
				],
				[
					-64.0610103579238,
					56.80882050607943
				],
				[
					-64.0610103579238,
					61.64361374063992
				],
				[
					-64.0610103579238,
					67.68710528383963
				],
				[
					-64.0610103579238,
					72.5218985183983
				],
				[
					-65.26970866656484,
					77.3566917529588
				],
				[
					-66.4784069751986,
					82.19148498751929
				],
				[
					-66.4784069751986,
					87.02627822207978
				],
				[
					-66.4784069751986,
					90.65237314799924
				],
				[
					-67.68710528383963,
					93.06976976527949
				],
				[
					-67.68710528383963,
					95.48716638255974
				],
				[
					-67.68710528383963,
					96.69586469119895
				],
				[
					-67.68710528383963,
					97.90456299983998
				],
				[
					-68.89580359248066,
					97.90456299983998
				],
				[
					-70.1045019011217,
					97.90456299983998
				],
				[
					-71.31320020976273,
					97.90456299983998
				],
				[
					-72.52189851840376,
					99.1132613084792
				],
				[
					-76.14799344431958,
					99.1132613084792
				],
				[
					-78.56539006160165,
					101.53065792575944
				],
				[
					-82.19148498752475,
					103.94805454303969
				],
				[
					-85.81757991344057,
					106.36545116031994
				],
				[
					-89.44367483936367,
					108.78284777760018
				],
				[
					-90.6523731480047,
					111.20024439487861
				],
				[
					-93.06976976527949,
					113.61764101215886
				],
				[
					-95.48716638256155,
					116.0350376294391
				],
				[
					-95.48716638256155,
					117.24373593808014
				],
				[
					-96.69586469120259,
					118.45243424671935
				],
				[
					-96.69586469120259,
					120.8698308639996
				],
				[
					-97.90456299984362,
					122.07852917263881
				],
				[
					-97.90456299984362,
					123.28722748127984
				],
				[
					-99.11326130848465,
					123.28722748127984
				],
				[
					-99.11326130848465,
					125.70462409856009
				],
				[
					-99.11326130848465,
					129.33071902447955
				],
				[
					-99.11326130848465,
					132.956813950399
				],
				[
					-97.90456299984362,
					139.00030549359872
				],
				[
					-96.69586469120259,
					143.8350987281592
				],
				[
					-95.48716638256155,
					148.6698919627197
				],
				[
					-94.27846807392052,
					154.7133835059194
				],
				[
					-93.06976976527949,
					159.5481767404799
				],
				[
					-91.86107145664573,
					164.38296997503858
				],
				[
					-89.44367483936367,
					170.4264615182401
				],
				[
					-88.23497653072263,
					175.26125475279878
				],
				[
					-87.0262782220816,
					180.09604798735927
				],
				[
					-84.60888160479954,
					184.93084122191976
				],
				[
					-84.60888160479954,
					189.76563445648026
				],
				[
					-82.19148498752475,
					195.80912599967996
				],
				[
					-80.98278667888371,
					200.64391923423864
				],
				[
					-78.56539006160165,
					205.47871246879913
				],
				[
					-77.35669175296061,
					210.31350570335962
				],
				[
					-76.14799344431958,
					213.93960062927908
				],
				[
					-73.73059682704479,
					217.56569555519854
				],
				[
					-72.52189851840376,
					221.19179048111982
				],
				[
					-71.31320020976273,
					223.60918709840007
				],
				[
					-70.1045019011217,
					226.0265837156785
				],
				[
					-68.89580359248066,
					228.44398033295874
				],
				[
					-67.68710528383963,
					230.861376950239
				],
				[
					-66.4784069751986,
					233.27877356751924
				],
				[
					-64.0610103579238,
					234.48747187615845
				],
				[
					-61.64361374064174,
					238.11356680207973
				],
				[
					-59.226217123359675,
					240.53096341935998
				],
				[
					-56.808820506084885,
					242.9483600366384
				],
				[
					-53.18272558016179,
					245.36575665391865
				],
				[
					-49.55663065423869,
					248.99185157983993
				],
				[
					-45.930535728322866,
					252.6179465057594
				],
				[
					-43.5131391110408,
					255.03534312303964
				],
				[
					-39.88704418512498,
					258.6614380489591
				],
				[
					-38.678345876483945,
					259.87013635760013
				],
				[
					-37.46964756784291,
					262.28753297487856
				],
				[
					-35.05225095056085,
					263.4962312835196
				],
				[
					-33.843552641919814,
					264.7049295921588
				],
				[
					-30.21745771600399,
					265.91362790079984
				],
				[
					-27.800061098721926,
					267.12232620943905
				],
				[
					-21.756569555524038,
					270.7484211353585
				],
				[
					-15.713078012318874,
					271.95711944399955
				],
				[
					-9.669586469120986,
					271.95711944399955
				],
				[
					-3.6260949259230983,
					274.3745160612798
				],
				[
					4.834793234556855,
					275.583214369919
				],
				[
					12.086983086395776,
					276.79191267856004
				],
				[
					19.339172938234697,
					278.00061098719925
				],
				[
					25.38266448143986,
					278.00061098719925
				],
				[
					31.42615602463775,
					280.4180076044795
				],
				[
					36.260949259194604,
					280.4180076044795
				],
				[
					39.8870441851177,
					281.6267059131187
				],
				[
					43.5131391110408,
					281.6267059131187
				],
				[
					44.72183741967456,
					281.6267059131187
				],
				[
					48.347932345597656,
					281.6267059131187
				],
				[
					49.55663065423869,
					281.6267059131187
				],
				[
					50.76532896287972,
					281.6267059131187
				],
				[
					51.974027271520754,
					279.2093092958403
				],
				[
					53.18272558015451,
					276.79191267856004
				],
				[
					54.39142388879554,
					273.16581775263876
				],
				[
					55.600122197436576,
					269.5397228267193
				],
				[
					58.01751881471864,
					267.12232620943905
				],
				[
					60.43491543200071,
					263.4962312835196
				],
				[
					62.8523120492755,
					259.87013635760013
				],
				[
					64.06101035791653,
					257.4527397403199
				],
				[
					67.68710528383963,
					253.8266448143986
				],
				[
					70.10450190111442,
					250.20054988847915
				],
				[
					71.31320020975545,
					247.7831532711989
				],
				[
					72.52189851839648,
					244.15705834527944
				],
				[
					72.52189851839648,
					240.53096341935998
				],
				[
					72.52189851839648,
					235.69617018479948
				],
				[
					72.52189851839648,
					230.861376950239
				],
				[
					72.52189851839648,
					226.0265837156785
				],
				[
					71.31320020975545,
					222.40048878975904
				],
				[
					70.10450190111442,
					216.35699724655933
				],
				[
					67.68710528383963,
					211.52220401199884
				],
				[
					66.4784069751986,
					206.68741077744016
				],
				[
					66.4784069751986,
					201.85261754287967
				],
				[
					65.26970866655756,
					200.64391923423864
				],
				[
					65.26970866655756,
					197.01782430831918
				],
				[
					65.26970866655756,
					195.80912599967996
				],
				[
					65.26970866655756,
					193.39172938239972
				],
				[
					65.26970866655756,
					190.97433276511947
				],
				[
					65.26970866655756,
					188.55693614783922
				],
				[
					65.26970866655756,
					186.13953953055898
				],
				[
					65.26970866655756,
					182.51344460463952
				],
				[
					65.26970866655756,
					180.09604798735927
				],
				[
					65.26970866655756,
					177.67865137007902
				],
				[
					65.26970866655756,
					175.26125475279878
				],
				[
					66.4784069751986,
					172.84385813551853
				],
				[
					66.4784069751986,
					171.63515982687932
				],
				[
					68.89580359248066,
					169.21776320959907
				],
				[
					71.31320020975545,
					166.80036659231882
				],
				[
					74.93929513567855,
					164.38296997503858
				],
				[
					79.7740883702354,
					161.96557335775833
				],
				[
					83.4001832961585,
					159.5481767404799
				],
				[
					88.23497653071536,
					157.13078012319966
				],
				[
					94.27846807392052,
					154.7133835059194
				],
				[
					97.90456299983634,
					152.29598688863916
				],
				[
					102.73935623440047,
					151.08728857999995
				],
				[
					106.3654511603163,
					149.87859027135892
				],
				[
					107.57414946895733,
					147.46119365407867
				],
				[
					109.9915460862394,
					145.04379703679842
				],
				[
					111.20024439488043,
					143.8350987281592
				],
				[
					111.20024439488043,
					141.41770211087896
				],
				[
					112.40894270351419,
					140.20900380223975
				],
				[
					112.40894270351419,
					137.7916071849595
				],
				[
					112.40894270351419,
					136.58290887631847
				],
				[
					112.40894270351419,
					135.37421056767926
				],
				[
					112.40894270351419,
					132.956813950399
				],
				[
					112.40894270351419,
					130.53941733311876
				],
				[
					112.40894270351419,
					126.9133224071993
				],
				[
					111.20024439488043,
					123.28722748127984
				],
				[
					109.9915460862394,
					119.66113255535856
				],
				[
					109.9915460862394,
					114.82633932079989
				],
				[
					108.78284777759836,
					109.9915460862394
				],
				[
					107.57414946895733,
					106.36545116031994
				],
				[
					106.3654511603163,
					100.32195961712023
				],
				[
					105.15675285167526,
					95.48716638255974
				],
				[
					103.94805454303423,
					89.44367483936003
				],
				[
					101.53065792575944,
					84.60888160479954
				],
				[
					99.11326130847738,
					79.77408837023904
				],
				[
					96.69586469119531,
					76.14799344431958
				],
				[
					95.48716638255428,
					71.31320020975909
				],
				[
					93.06976976527949,
					67.68710528383963
				],
				[
					90.65237314799742,
					64.06101035791835
				],
				[
					87.02627822207432,
					60.43491543199889
				],
				[
					85.81757991344057,
					56.80882050607943
				],
				[
					83.4001832961585,
					51.974027271518935
				],
				[
					80.98278667887644,
					49.55663065423869
				],
				[
					79.7740883702354,
					44.721837419680014
				],
				[
					77.35669175296061,
					42.30444080239977
				],
				[
					76.14799344431958,
					38.67834587647849
				],
				[
					73.73059682703752,
					35.05225095055903
				],
				[
					71.31320020975545,
					32.63485433327878
				],
				[
					70.10450190111442,
					30.217457715998535
				],
				[
					66.4784069751986,
					26.591362790079074
				],
				[
					65.26970866655756,
					24.173966172798828
				],
				[
					61.643613740634464,
					20.547871246879367
				],
				[
					60.43491543200071,
					19.339172938240154
				],
				[
					58.01751881471864,
					15.713078012318874
				],
				[
					55.600122197436576,
					14.50437970367966
				],
				[
					54.39142388879554,
					13.295681395038628
				],
				[
					51.974027271520754,
					12.086983086399414
				],
				[
					51.974027271520754,
					10.878284777758381
				],
				[
					49.55663065423869,
					9.669586469119167
				],
				[
					48.347932345597656,
					8.460888160479954
				],
				[
					47.13923403695662,
					7.252189851838921
				],
				[
					45.93053572831559,
					7.252189851838921
				],
				[
					44.72183741967456,
					6.043491543199707
				],
				[
					43.5131391110408,
					6.043491543199707
				],
				[
					42.30444080239977,
					6.043491543199707
				],
				[
					41.095742493758735,
					4.834793234558674
				],
				[
					39.8870441851177,
					4.834793234558674
				],
				[
					39.8870441851177,
					3.6260949259194604
				],
				[
					38.67834587647667,
					3.6260949259194604
				],
				[
					38.67834587647667,
					2.4173966172784276
				],
				[
					37.469647567835636,
					2.4173966172784276
				],
				[
					37.469647567835636,
					1.2086983086392138
				],
				[
					36.260949259194604,
					1.2086983086392138
				],
				[
					35.05225095056085,
					1.2086983086392138
				],
				[
					35.05225095056085,
					0
				],
				[
					33.843552641919814,
					0
				],
				[
					32.63485433327878,
					0
				],
				[
					31.42615602463775,
					-1.2086983086410328
				],
				[
					30.217457715996716,
					-1.2086983086410328
				],
				[
					30.217457715996716,
					-2.4173966172802466
				],
				[
					29.008759407355683,
					-2.4173966172802466
				],
				[
					27.80006109871465,
					-2.4173966172802466
				],
				[
					26.591362790080893,
					-2.4173966172802466
				],
				[
					25.38266448143986,
					-2.4173966172802466
				],
				[
					25.38266448143986,
					-3.6260949259212794
				],
				[
					24.173966172798828,
					-3.6260949259212794
				],
				[
					21.756569555516762,
					-3.6260949259212794
				],
				[
					20.54787124687573,
					-3.6260949259212794
				],
				[
					19.339172938234697,
					-3.6260949259212794
				],
				[
					16.921776320959907,
					-3.6260949259212794
				],
				[
					15.713078012318874,
					-3.6260949259212794
				],
				[
					14.504379703677841,
					-3.6260949259212794
				],
				[
					13.295681395036809,
					-3.6260949259212794
				],
				[
					12.086983086395776,
					-3.6260949259212794
				],
				[
					10.878284777754743,
					-3.6260949259212794
				],
				[
					9.669586469120986,
					-3.6260949259212794
				],
				[
					8.460888160479954,
					-3.6260949259212794
				],
				[
					7.252189851838921,
					-3.6260949259212794
				],
				[
					6.043491543197888,
					-3.6260949259212794
				],
				[
					4.834793234556855,
					-3.6260949259212794
				],
				[
					3.6260949259158224,
					-3.6260949259212794
				],
				[
					2.4173966172747896,
					-3.6260949259212794
				],
				[
					1.2086983086410328,
					-3.6260949259212794
				],
				[
					0,
					-3.6260949259212794
				],
				[
					-1.2086983086410328,
					-3.6260949259212794
				],
				[
					0,
					0
				]
			],
			"lastCommittedPoint": null,
			"simulatePressure": true,
			"pressures": []
		},
		{
			"type": "freedraw",
			"version": 393,
			"versionNonce": 1285319446,
			"isDeleted": false,
			"id": "BrW-tuKk81Yvmvn2Y8wRn",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 40,
			"angle": 0,
			"x": -5106.295734509731,
			"y": -2028.9531160685892,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"width": 275.58321436991537,
			"height": 340.8529230364802,
			"seed": 378264202,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840094,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					-1.2086983086410328,
					0
				],
				[
					-2.4173966172747896,
					0
				],
				[
					-3.6260949259158224,
					0
				],
				[
					-4.834793234556855,
					2.4173966172802466
				],
				[
					-7.252189851838921,
					3.6260949259212794
				],
				[
					-9.669586469120986,
					4.834793234560493
				],
				[
					-12.086983086395776,
					6.043491543201526
				],
				[
					-14.504379703677841,
					8.460888160479954
				],
				[
					-16.921776320959907,
					9.669586469120986
				],
				[
					-20.54787124687573,
					13.295681395040447
				],
				[
					-22.965267864157795,
					14.50437970368148
				],
				[
					-26.591362790080893,
					16.921776320959907
				],
				[
					-29.008759407355683,
					18.13047462960094
				],
				[
					-32.63485433327878,
					19.339172938240154
				],
				[
					-35.05225095056085,
					20.547871246881186
				],
				[
					-38.67834587647667,
					22.965267864161433
				],
				[
					-41.095742493758735,
					22.965267864161433
				],
				[
					-43.5131391110408,
					24.173966172800647
				],
				[
					-44.72183741967456,
					24.173966172800647
				],
				[
					-47.13923403695662,
					24.173966172800647
				],
				[
					-49.55663065423869,
					24.173966172800647
				],
				[
					-50.76532896287972,
					25.38266448144168
				],
				[
					-53.18272558015451,
					25.38266448144168
				],
				[
					-54.39142388879554,
					25.38266448144168
				],
				[
					-56.80882050607761,
					27.800061098720107
				],
				[
					-59.226217123359675,
					29.00875940736114
				],
				[
					-61.64361374064174,
					30.217457716000354
				],
				[
					-64.06101035791653,
					32.6348543332806
				],
				[
					-66.4784069751986,
					35.05225095056085
				],
				[
					-68.89580359248066,
					37.46964756784109
				],
				[
					-71.31320020975545,
					39.88704418512134
				],
				[
					-73.73059682703752,
					42.30444080240159
				],
				[
					-73.73059682703752,
					44.721837419680014
				],
				[
					-76.14799344431958,
					48.34793234560129
				],
				[
					-76.14799344431958,
					53.18272558015997
				],
				[
					-76.14799344431958,
					58.01751881472046
				],
				[
					-76.14799344431958,
					64.06101035792017
				],
				[
					-76.14799344431958,
					70.1045019011217
				],
				[
					-76.14799344431958,
					74.93929513568037
				],
				[
					-76.14799344431958,
					78.56539006160165
				],
				[
					-76.14799344431958,
					82.19148498752111
				],
				[
					-76.14799344431958,
					85.81757991344057
				],
				[
					-76.14799344431958,
					87.0262782220816
				],
				[
					-76.14799344431958,
					88.23497653072081
				],
				[
					-76.14799344431958,
					89.44367483936003
				],
				[
					-76.14799344431958,
					90.65237314800106
				],
				[
					-77.35669175296061,
					90.65237314800106
				],
				[
					-77.35669175296061,
					91.86107145664027
				],
				[
					-78.56539006160165,
					93.06976976528131
				],
				[
					-79.7740883702354,
					95.48716638256155
				],
				[
					-80.98278667887644,
					96.69586469120077
				],
				[
					-83.4001832961585,
					99.11326130848101
				],
				[
					-85.81757991344057,
					102.73935623440047
				],
				[
					-87.0262782220816,
					105.15675285168072
				],
				[
					-90.65237314799742,
					107.57414946896097
				],
				[
					-91.86107145663846,
					111.20024439488043
				],
				[
					-94.27846807392052,
					114.82633932079989
				],
				[
					-96.69586469119531,
					117.24373593808014
				],
				[
					-97.90456299983634,
					119.66113255536038
				],
				[
					-100.32195961711841,
					120.86983086400141
				],
				[
					-102.73935623440047,
					122.07852917264063
				],
				[
					-102.73935623440047,
					124.49592578992088
				],
				[
					-103.94805454304151,
					124.49592578992088
				],
				[
					-103.94805454304151,
					125.70462409856009
				],
				[
					-105.15675285167526,
					125.70462409856009
				],
				[
					-106.3654511603163,
					126.91332240720112
				],
				[
					-106.3654511603163,
					129.33071902448137
				],
				[
					-107.57414946895733,
					130.53941733312058
				],
				[
					-107.57414946895733,
					132.95681395040083
				],
				[
					-109.9915460862394,
					135.37421056768108
				],
				[
					-111.20024439488043,
					139.00030549360054
				],
				[
					-113.61764101215522,
					141.41770211088078
				],
				[
					-116.03503762943728,
					143.83509872816103
				],
				[
					-117.24373593807832,
					146.25249534544128
				],
				[
					-118.45243424671935,
					149.87859027136074
				],
				[
					-119.66113255536038,
					151.08728858000177
				],
				[
					-120.86983086400141,
					152.29598688864098
				],
				[
					-122.07852917263517,
					154.71338350592123
				],
				[
					-122.07852917263517,
					155.92208181456044
				],
				[
					-123.2872274812762,
					155.92208181456044
				],
				[
					-123.2872274812762,
					159.54817674048172
				],
				[
					-124.49592578991724,
					161.96557335776015
				],
				[
					-125.70462409855827,
					165.59166828368143
				],
				[
					-126.9133224071993,
					170.4264615182401
				],
				[
					-129.33071902448137,
					175.2612547528006
				],
				[
					-131.74811564175616,
					178.88734967872006
				],
				[
					-136.5829088763203,
					184.93084122192158
				],
				[
					-139.00030549359508,
					189.76563445648026
				],
				[
					-142.62640041951818,
					194.60042769104075
				],
				[
					-146.25249534544128,
					199.43522092560124
				],
				[
					-148.66989196271606,
					203.0613158515207
				],
				[
					-151.08728857999813,
					206.68741077744016
				],
				[
					-152.29598688863916,
					209.1048073947204
				],
				[
					-154.71338350592123,
					212.7309023206417
				],
				[
					-154.71338350592123,
					215.14829893792012
				],
				[
					-155.92208181455499,
					217.56569555520036
				],
				[
					-155.92208181455499,
					218.7743938638414
				],
				[
					-155.92208181455499,
					221.19179048112164
				],
				[
					-155.92208181455499,
					223.60918709840007
				],
				[
					-155.92208181455499,
					226.02658371568032
				],
				[
					-155.92208181455499,
					227.23528202432135
				],
				[
					-155.92208181455499,
					228.44398033296056
				],
				[
					-155.92208181455499,
					229.6526786416016
				],
				[
					-155.92208181455499,
					230.8613769502408
				],
				[
					-155.92208181455499,
					233.27877356752106
				],
				[
					-155.92208181455499,
					234.48747187616027
				],
				[
					-155.92208181455499,
					235.6961701848013
				],
				[
					-155.92208181455499,
					236.90486849344052
				],
				[
					-155.92208181455499,
					238.11356680208155
				],
				[
					-157.13078012319602,
					240.5309634193618
				],
				[
					-157.13078012319602,
					242.94836003664022
				],
				[
					-157.13078012319602,
					244.15705834528126
				],
				[
					-157.13078012319602,
					245.36575665392047
				],
				[
					-157.13078012319602,
					247.78315327120072
				],
				[
					-157.13078012319602,
					250.20054988848096
				],
				[
					-157.13078012319602,
					252.6179465057612
				],
				[
					-157.13078012319602,
					255.03534312304146
				],
				[
					-155.92208181455499,
					257.4527397403217
				],
				[
					-155.92208181455499,
					259.87013635760013
				],
				[
					-155.92208181455499,
					262.2875329748804
				],
				[
					-155.92208181455499,
					263.4962312835214
				],
				[
					-155.92208181455499,
					264.7049295921606
				],
				[
					-155.92208181455499,
					267.12232620944087
				],
				[
					-155.92208181455499,
					268.3310245180801
				],
				[
					-155.92208181455499,
					270.74842113536033
				],
				[
					-155.92208181455499,
					273.1658177526406
				],
				[
					-154.71338350592123,
					274.3745160612816
				],
				[
					-153.5046851972802,
					276.79191267856004
				],
				[
					-152.29598688863916,
					280.4180076044813
				],
				[
					-149.8785902713571,
					284.0441025304008
				],
				[
					-147.46119365407503,
					287.67019745632024
				],
				[
					-145.04379703680024,
					291.2962923822415
				],
				[
					-141.41770211087714,
					294.922387308161
				],
				[
					-140.2090038022361,
					297.3397839254412
				],
				[
					-136.5829088763203,
					298.54848223408044
				],
				[
					-134.16551225903822,
					299.75718054272147
				],
				[
					-132.9568139503972,
					299.75718054272147
				],
				[
					-131.74811564175616,
					299.75718054272147
				],
				[
					-130.53941733311513,
					299.75718054272147
				],
				[
					-129.33071902448137,
					299.75718054272147
				],
				[
					-126.9133224071993,
					299.75718054272147
				],
				[
					-125.70462409855827,
					299.75718054272147
				],
				[
					-122.07852917263517,
					300.9658788513607
				],
				[
					-120.86983086400141,
					300.9658788513607
				],
				[
					-117.24373593807832,
					302.1745771600017
				],
				[
					-114.82633932079625,
					303.38327546864093
				],
				[
					-111.20024439488043,
					304.59197377728015
				],
				[
					-107.57414946895733,
					308.2180687032014
				],
				[
					-105.15675285167526,
					309.42676701184064
				],
				[
					-101.53065792575944,
					311.8441636291209
				],
				[
					-99.11326130847738,
					313.0528619377601
				],
				[
					-97.90456299983634,
					314.26156024640113
				],
				[
					-96.69586469119531,
					314.26156024640113
				],
				[
					-95.48716638256155,
					314.26156024640113
				],
				[
					-94.27846807392052,
					315.47025855504035
				],
				[
					-93.06976976527949,
					315.47025855504035
				],
				[
					-91.86107145663846,
					315.47025855504035
				],
				[
					-90.65237314799742,
					316.6789568636814
				],
				[
					-88.23497653071536,
					317.8876551723206
				],
				[
					-85.81757991344057,
					320.30505178960084
				],
				[
					-80.98278667887644,
					322.7224484068811
				],
				[
					-76.14799344431958,
					323.9311467155203
				],
				[
					-70.1045019011217,
					327.5572416414416
				],
				[
					-62.8523120492755,
					328.7659399500808
				],
				[
					-54.39142388879554,
					332.39203487600025
				],
				[
					-45.93053572831559,
					334.8094314932805
				],
				[
					-36.260949259194604,
					337.22682811056075
				],
				[
					-25.38266448143986,
					339.644224727841
				],
				[
					-16.921776320959907,
					339.644224727841
				],
				[
					-9.669586469120986,
					340.8529230364802
				],
				[
					-2.4173966172747896,
					340.8529230364802
				],
				[
					2.4173966172820656,
					340.8529230364802
				],
				[
					7.252189851838921,
					340.8529230364802
				],
				[
					10.878284777762019,
					340.8529230364802
				],
				[
					12.086983086403052,
					340.8529230364802
				],
				[
					13.295681395044085,
					340.8529230364802
				],
				[
					14.504379703685117,
					340.8529230364802
				],
				[
					15.713078012318874,
					340.8529230364802
				],
				[
					16.921776320959907,
					340.8529230364802
				],
				[
					19.339172938241973,
					340.8529230364802
				],
				[
					22.96526786416507,
					340.8529230364802
				],
				[
					24.173966172798828,
					339.644224727841
				],
				[
					27.800061098721926,
					338.4355264192018
				],
				[
					30.21745771600399,
					334.8094314932805
				],
				[
					33.843552641919814,
					331.18333656736104
				],
				[
					36.26094925920188,
					328.7659399500808
				],
				[
					38.678345876483945,
					326.34854333280055
				],
				[
					41.095742493758735,
					323.9311467155203
				],
				[
					43.5131391110408,
					321.51375009824187
				],
				[
					44.72183741968183,
					319.0963534809616
				],
				[
					44.72183741968183,
					317.8876551723206
				],
				[
					44.72183741968183,
					316.6789568636814
				],
				[
					44.72183741968183,
					315.47025855504035
				],
				[
					44.72183741968183,
					314.26156024640113
				],
				[
					44.72183741968183,
					311.8441636291209
				],
				[
					44.72183741968183,
					309.42676701184064
				],
				[
					44.72183741968183,
					307.0093703945604
				],
				[
					44.72183741968183,
					304.59197377728015
				],
				[
					44.72183741968183,
					300.9658788513607
				],
				[
					44.72183741968183,
					299.75718054272147
				],
				[
					44.72183741968183,
					297.3397839254412
				],
				[
					44.72183741968183,
					296.1310856168002
				],
				[
					44.72183741968183,
					294.922387308161
				],
				[
					44.72183741968183,
					292.50499069088073
				],
				[
					47.1392340369639,
					291.2962923822415
				],
				[
					48.34793234560493,
					288.87889576496127
				],
				[
					49.55663065423869,
					286.461499147681
				],
				[
					53.18272558016179,
					282.83540422176156
				],
				[
					55.60012219744385,
					280.4180076044813
				],
				[
					58.01751881471864,
					276.79191267856004
				],
				[
					61.64361374064174,
					273.1658177526406
				],
				[
					65.26970866656484,
					271.95711944400136
				],
				[
					67.68710528383963,
					269.5397228267211
				],
				[
					68.89580359248066,
					268.3310245180801
				],
				[
					71.31320020976273,
					268.3310245180801
				],
				[
					72.52189851840376,
					267.12232620944087
				],
				[
					74.93929513567855,
					267.12232620944087
				],
				[
					76.14799344431958,
					267.12232620944087
				],
				[
					77.35669175296061,
					265.91362790080166
				],
				[
					78.56539006160165,
					265.91362790080166
				],
				[
					79.77408837024268,
					264.7049295921606
				],
				[
					80.98278667888371,
					264.7049295921606
				],
				[
					82.19148498752475,
					263.4962312835214
				],
				[
					83.4001832961585,
					262.2875329748804
				],
				[
					85.81757991344057,
					261.07883466624116
				],
				[
					88.23497653072263,
					258.6614380489609
				],
				[
					90.6523731480047,
					255.03534312304146
				],
				[
					91.86107145664573,
					252.6179465057612
				],
				[
					93.06976976527949,
					248.99185157984175
				],
				[
					94.27846807392052,
					245.36575665392047
				],
				[
					95.48716638256155,
					242.94836003664022
				],
				[
					95.48716638256155,
					240.5309634193618
				],
				[
					96.69586469120259,
					238.11356680208155
				],
				[
					97.90456299984362,
					235.6961701848013
				],
				[
					97.90456299984362,
					233.27877356752106
				],
				[
					97.90456299984362,
					232.07007525888184
				],
				[
					99.11326130848465,
					229.6526786416016
				],
				[
					99.11326130848465,
					227.23528202432135
				],
				[
					100.32195961712569,
					224.8178854070411
				],
				[
					100.32195961712569,
					222.40048878976086
				],
				[
					100.32195961712569,
					219.9830921724806
				],
				[
					100.32195961712569,
					217.56569555520036
				],
				[
					99.11326130848465,
					213.9396006292809
				],
				[
					99.11326130848465,
					211.52220401200066
				],
				[
					97.90456299984362,
					209.1048073947204
				],
				[
					97.90456299984362,
					206.68741077744016
				],
				[
					97.90456299984362,
					204.27001416015992
				],
				[
					97.90456299984362,
					203.0613158515207
				],
				[
					97.90456299984362,
					200.64391923424046
				],
				[
					97.90456299984362,
					198.2265226169602
				],
				[
					97.90456299984362,
					197.017824308321
				],
				[
					97.90456299984362,
					194.60042769104075
				],
				[
					97.90456299984362,
					193.39172938240154
				],
				[
					99.11326130848465,
					189.76563445648026
				],
				[
					99.11326130848465,
					186.1395395305608
				],
				[
					100.32195961712569,
					181.3047462960003
				],
				[
					100.32195961712569,
					175.2612547528006
				],
				[
					101.53065792575944,
					170.4264615182401
				],
				[
					102.73935623440047,
					165.59166828368143
				],
				[
					105.15675285168254,
					159.54817674048172
				],
				[
					107.5741494689646,
					155.92208181456044
				],
				[
					108.78284777760564,
					151.08728858000177
				],
				[
					111.20024439488043,
					145.04379703680024
				],
				[
					112.40894270352146,
					140.20900380224157
				],
				[
					113.6176410121625,
					136.5829088763203
				],
				[
					114.82633932080353,
					132.95681395040083
				],
				[
					117.24373593808559,
					129.33071902448137
				],
				[
					118.45243424671935,
					124.49592578992088
				],
				[
					118.45243424671935,
					120.86983086400141
				],
				[
					118.45243424671935,
					118.45243424672117
				],
				[
					118.45243424671935,
					114.82633932079989
				],
				[
					118.45243424671935,
					111.20024439488043
				],
				[
					118.45243424671935,
					108.78284777760018
				],
				[
					118.45243424671935,
					106.36545116031994
				],
				[
					118.45243424671935,
					103.94805454304151
				],
				[
					118.45243424671935,
					101.53065792576126
				],
				[
					118.45243424671935,
					99.11326130848101
				],
				[
					118.45243424671935,
					96.69586469120077
				],
				[
					118.45243424671935,
					95.48716638256155
				],
				[
					118.45243424671935,
					93.06976976528131
				],
				[
					118.45243424671935,
					91.86107145664027
				],
				[
					118.45243424671935,
					90.65237314800106
				],
				[
					118.45243424671935,
					89.44367483936003
				],
				[
					118.45243424671935,
					88.23497653072081
				],
				[
					118.45243424671935,
					87.0262782220816
				],
				[
					117.24373593808559,
					85.81757991344057
				],
				[
					116.03503762944456,
					83.40018329616032
				],
				[
					114.82633932080353,
					80.98278667888007
				],
				[
					114.82633932080353,
					78.56539006160165
				],
				[
					113.6176410121625,
					76.1479934443214
				],
				[
					112.40894270352146,
					73.73059682704115
				],
				[
					112.40894270352146,
					71.31320020976091
				],
				[
					109.9915460862394,
					68.89580359248066
				],
				[
					109.9915460862394,
					66.47840697520041
				],
				[
					108.78284777760564,
					64.06101035792017
				],
				[
					107.5741494689646,
					61.64361374064174
				],
				[
					105.15675285168254,
					59.226217123361494
				],
				[
					103.94805454304151,
					56.80882050608125
				],
				[
					103.94805454304151,
					54.391423888801
				],
				[
					101.53065792575944,
					51.974027271520754
				],
				[
					100.32195961712569,
					49.55663065424051
				],
				[
					99.11326130848465,
					45.93053572832105
				],
				[
					96.69586469120259,
					43.5131391110408
				],
				[
					95.48716638256155,
					39.88704418512134
				],
				[
					95.48716638256155,
					37.46964756784109
				],
				[
					94.27846807392052,
					33.84355264192163
				],
				[
					91.86107145664573,
					31.426156024641386
				],
				[
					91.86107145664573,
					29.00875940736114
				],
				[
					90.6523731480047,
					26.591362790080893
				],
				[
					90.6523731480047,
					25.38266448144168
				],
				[
					89.44367483936367,
					24.173966172800647
				],
				[
					88.23497653072263,
					21.7565695555204
				],
				[
					87.0262782220816,
					21.7565695555204
				],
				[
					85.81757991344057,
					20.547871246881186
				],
				[
					85.81757991344057,
					19.339172938240154
				],
				[
					84.60888160479954,
					19.339172938240154
				],
				[
					83.4001832961585,
					19.339172938240154
				],
				[
					82.19148498752475,
					19.339172938240154
				],
				[
					80.98278667888371,
					18.13047462960094
				],
				[
					79.77408837024268,
					16.921776320959907
				],
				[
					77.35669175296061,
					16.921776320959907
				],
				[
					76.14799344431958,
					16.921776320959907
				],
				[
					74.93929513567855,
					16.921776320959907
				],
				[
					72.52189851840376,
					15.713078012320693
				],
				[
					71.31320020976273,
					15.713078012320693
				],
				[
					68.89580359248066,
					15.713078012320693
				],
				[
					66.4784069751986,
					15.713078012320693
				],
				[
					65.26970866656484,
					15.713078012320693
				],
				[
					64.0610103579238,
					15.713078012320693
				],
				[
					61.64361374064174,
					15.713078012320693
				],
				[
					60.43491543200071,
					15.713078012320693
				],
				[
					59.226217123359675,
					15.713078012320693
				],
				[
					56.808820506084885,
					14.50437970368148
				],
				[
					55.60012219744385,
					14.50437970368148
				],
				[
					54.39142388880282,
					14.50437970368148
				],
				[
					54.39142388880282,
					13.295681395040447
				],
				[
					51.974027271520754,
					13.295681395040447
				],
				[
					50.76532896287972,
					13.295681395040447
				],
				[
					49.55663065423869,
					12.086983086401233
				],
				[
					48.34793234560493,
					12.086983086401233
				],
				[
					47.1392340369639,
					12.086983086401233
				],
				[
					45.930535728322866,
					10.8782847777602
				],
				[
					44.72183741968183,
					10.8782847777602
				],
				[
					43.5131391110408,
					10.8782847777602
				],
				[
					42.30444080239977,
					9.669586469120986
				],
				[
					41.095742493758735,
					9.669586469120986
				],
				[
					39.88704418512498,
					9.669586469120986
				],
				[
					39.88704418512498,
					8.460888160479954
				],
				[
					38.678345876483945,
					8.460888160479954
				],
				[
					37.46964756784291,
					8.460888160479954
				],
				[
					36.26094925920188,
					8.460888160479954
				],
				[
					35.05225095056085,
					8.460888160479954
				],
				[
					33.843552641919814,
					8.460888160479954
				],
				[
					33.843552641919814,
					7.25218985184074
				],
				[
					32.63485433327878,
					7.25218985184074
				],
				[
					31.426156024645024,
					7.25218985184074
				],
				[
					30.21745771600399,
					6.043491543201526
				],
				[
					29.00875940736296,
					6.043491543201526
				],
				[
					27.800061098721926,
					4.834793234560493
				],
				[
					26.591362790080893,
					4.834793234560493
				],
				[
					25.38266448143986,
					4.834793234560493
				],
				[
					25.38266448143986,
					3.6260949259212794
				],
				[
					24.173966172798828,
					3.6260949259212794
				],
				[
					22.96526786416507,
					3.6260949259212794
				],
				[
					21.756569555524038,
					3.6260949259212794
				],
				[
					20.547871246883005,
					3.6260949259212794
				],
				[
					19.339172938241973,
					3.6260949259212794
				],
				[
					18.13047462960094,
					3.6260949259212794
				],
				[
					15.713078012318874,
					3.6260949259212794
				],
				[
					14.504379703685117,
					3.6260949259212794
				],
				[
					13.295681395044085,
					3.6260949259212794
				],
				[
					12.086983086403052,
					3.6260949259212794
				],
				[
					10.878284777762019,
					2.4173966172802466
				],
				[
					9.669586469120986,
					2.4173966172802466
				],
				[
					8.460888160479954,
					2.4173966172802466
				],
				[
					7.252189851838921,
					2.4173966172802466
				],
				[
					6.043491543205164,
					2.4173966172802466
				],
				[
					4.834793234564131,
					2.4173966172802466
				],
				[
					3.6260949259230983,
					2.4173966172802466
				],
				[
					2.4173966172820656,
					2.4173966172802466
				],
				[
					1.2086983086410328,
					2.4173966172802466
				],
				[
					0,
					2.4173966172802466
				],
				[
					-1.2086983086410328,
					2.4173966172802466
				],
				[
					-2.4173966172747896,
					2.4173966172802466
				],
				[
					-3.6260949259158224,
					2.4173966172802466
				],
				[
					-4.834793234556855,
					2.4173966172802466
				],
				[
					0,
					0
				]
			],
			"lastCommittedPoint": null,
			"simulatePressure": true,
			"pressures": []
		},
		{
			"type": "ellipse",
			"version": 48,
			"versionNonce": 1665833046,
			"isDeleted": false,
			"id": "D2xU6iWIbHqDo4ZCvdhrt",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 40,
			"angle": 0,
			"x": -5732.401458385248,
			"y": -2105.101109512909,
			"strokeColor": "#e03131",
			"backgroundColor": "transparent",
			"width": 24.173966172800647,
			"height": 24.173966172800647,
			"seed": 704903498,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840094,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 111,
			"versionNonce": 1983978902,
			"isDeleted": false,
			"id": "gn1LJajYnaIaKtLrnLhnC",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 40,
			"angle": 0,
			"x": -5650.20997339773,
			"y": -2105.101109512909,
			"strokeColor": "#e03131",
			"backgroundColor": "transparent",
			"width": 24.173966172800647,
			"height": 24.173966172800647,
			"seed": 1049247754,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840094,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 159,
			"versionNonce": 179632854,
			"isDeleted": false,
			"id": "R8LI1dxj2k81NKH7FVwTF",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 40,
			"angle": 0,
			"x": -5561.974996867008,
			"y": -2105.101109512909,
			"strokeColor": "#e03131",
			"backgroundColor": "transparent",
			"width": 24.173966172800647,
			"height": 24.173966172800647,
			"seed": 1612295882,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840094,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 220,
			"versionNonce": 926625814,
			"isDeleted": false,
			"id": "c9xLeGQWKMn6pbhwFwnh-",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 40,
			"angle": 0,
			"x": -5471.322623719003,
			"y": -2105.101109512909,
			"strokeColor": "#e03131",
			"backgroundColor": "transparent",
			"width": 24.173966172800647,
			"height": 24.173966172800647,
			"seed": 1666008458,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840094,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 274,
			"versionNonce": 2009644374,
			"isDeleted": false,
			"id": "wpTrKKeDweobhhU8fq8gk",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 40,
			"angle": 0,
			"x": -5368.583267484602,
			"y": -2105.1011095129106,
			"strokeColor": "#e03131",
			"backgroundColor": "transparent",
			"width": 24.173966172802977,
			"height": 24.173966172802977,
			"seed": 1365247050,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840094,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 316,
			"versionNonce": 28484246,
			"isDeleted": false,
			"id": "3Cpd3lH0hI5cyavn0ybco",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 40,
			"angle": 0,
			"x": -5268.261307867484,
			"y": -2105.1011095129106,
			"strokeColor": "#e03131",
			"backgroundColor": "transparent",
			"width": 24.173966172802977,
			"height": 24.173966172802977,
			"seed": 1412229898,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840094,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 373,
			"versionNonce": 397270998,
			"isDeleted": false,
			"id": "XbwtoJ08drnolagTPS0Uo",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 40,
			"angle": 0,
			"x": -5147.391477003483,
			"y": -2105.1011095129106,
			"strokeColor": "#9c36b5",
			"backgroundColor": "transparent",
			"width": 24.173966172802977,
			"height": 24.173966172802977,
			"seed": 573503946,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840094,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 426,
			"versionNonce": 1573877014,
			"isDeleted": false,
			"id": "ffUAB8RKKroOj1C4kBkAW",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 40,
			"angle": 0,
			"x": -5008.39117150988,
			"y": -2105.1011095129106,
			"strokeColor": "#e03131",
			"backgroundColor": "transparent",
			"width": 24.173966172802977,
			"height": 24.173966172802977,
			"seed": 1786851466,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840094,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 466,
			"versionNonce": 764174934,
			"isDeleted": false,
			"id": "RXJY2u_nBopjwltKNUhHJ",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 40,
			"angle": 0,
			"x": -4870.599564324926,
			"y": -2105.1011095129106,
			"strokeColor": "#e03131",
			"backgroundColor": "transparent",
			"width": 24.173966172802977,
			"height": 24.173966172802977,
			"seed": 1088327498,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840094,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 529,
			"versionNonce": 1773774742,
			"isDeleted": false,
			"id": "7baG_6BN2LtIw38x8QxJh",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 40,
			"angle": 0,
			"x": -4760.6080182386795,
			"y": -2105.1011095129106,
			"strokeColor": "#e03131",
			"backgroundColor": "transparent",
			"width": 24.173966172802977,
			"height": 24.173966172802977,
			"seed": 161617418,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840094,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 569,
			"versionNonce": 1384924374,
			"isDeleted": false,
			"id": "nT_iMnp_pZvcm4auo_576",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 40,
			"angle": 0,
			"x": -4653.033868769722,
			"y": -2105.1011095129106,
			"strokeColor": "#e03131",
			"backgroundColor": "transparent",
			"width": 24.173966172802977,
			"height": 24.173966172802977,
			"seed": 1707525322,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840094,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 632,
			"versionNonce": 1503214102,
			"isDeleted": false,
			"id": "kVU2sREGv9wFPvI50DASm",
			"fillStyle": "hachure",
			"strokeWidth": 4,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": -4559.964099004443,
			"y": -2105.1011095129106,
			"strokeColor": "#e03131",
			"backgroundColor": "#ffc9c9",
			"width": 24.173966172802977,
			"height": 24.173966172802977,
			"seed": 518495114,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840094,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 673,
			"versionNonce": 1976928086,
			"isDeleted": false,
			"id": "eNxbCdV04LoqD9tSRonJa",
			"fillStyle": "hachure",
			"strokeWidth": 4,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": -4454.807346152767,
			"y": -2105.1011095129106,
			"strokeColor": "#9c36b5",
			"backgroundColor": "#ffc9c9",
			"width": 24.173966172802977,
			"height": 24.173966172802977,
			"seed": 322935370,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840094,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 61,
			"versionNonce": 2006330518,
			"isDeleted": false,
			"id": "vThbpz7su_wJNhI2ZDhT0",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 40,
			"angle": 0,
			"x": -5732.401458385248,
			"y": -2030.1618143772284,
			"strokeColor": "#e03131",
			"backgroundColor": "transparent",
			"width": 24.173966172800647,
			"height": 24.173966172800647,
			"seed": 564773130,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840094,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 124,
			"versionNonce": 1552951766,
			"isDeleted": false,
			"id": "NZxORcr8evo72j_uKe0FW",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 40,
			"angle": 0,
			"x": -5650.20997339773,
			"y": -2030.1618143772284,
			"strokeColor": "#e03131",
			"backgroundColor": "transparent",
			"width": 24.173966172800647,
			"height": 24.173966172800647,
			"seed": 362876874,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840094,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 172,
			"versionNonce": 601390870,
			"isDeleted": false,
			"id": "XLoYXTGcITo-AZuy01epa",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 40,
			"angle": 0,
			"x": -5561.974996867008,
			"y": -2030.1618143772284,
			"strokeColor": "#e03131",
			"backgroundColor": "transparent",
			"width": 24.173966172800647,
			"height": 24.173966172800647,
			"seed": 322995850,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840094,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 233,
			"versionNonce": 568601686,
			"isDeleted": false,
			"id": "WD0r9LTnOs0uJ_ggjlSxy",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 40,
			"angle": 0,
			"x": -5471.322623719003,
			"y": -2030.1618143772284,
			"strokeColor": "#e03131",
			"backgroundColor": "transparent",
			"width": 24.173966172800647,
			"height": 24.173966172800647,
			"seed": 54732106,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840094,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 289,
			"versionNonce": 1418211734,
			"isDeleted": false,
			"id": "tQiMcpivwdwhfGo0kzzQf",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 40,
			"angle": 0,
			"x": -5368.583267484602,
			"y": -2030.1618143772303,
			"strokeColor": "#9c36b5",
			"backgroundColor": "transparent",
			"width": 24.173966172802977,
			"height": 24.173966172802977,
			"seed": 2130963466,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840094,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 329,
			"versionNonce": 922324694,
			"isDeleted": false,
			"id": "8neRDD2L1U-tTWhMtp43D",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 40,
			"angle": 0,
			"x": -5268.261307867484,
			"y": -2030.1618143772303,
			"strokeColor": "#e03131",
			"backgroundColor": "transparent",
			"width": 24.173966172802977,
			"height": 24.173966172802977,
			"seed": 1014880970,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840094,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 480,
			"versionNonce": 365773846,
			"isDeleted": false,
			"id": "lKJsvfI6Mzz-b8be-ixCZ",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 40,
			"angle": 0,
			"x": -4870.599564324926,
			"y": -2030.1618143772303,
			"strokeColor": "#9c36b5",
			"backgroundColor": "transparent",
			"width": 24.173966172802977,
			"height": 24.173966172802977,
			"seed": 2051797386,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840094,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 544,
			"versionNonce": 1660440918,
			"isDeleted": false,
			"id": "HTpwect2zR62AsKxLj2Vv",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 40,
			"angle": 0,
			"x": -4760.6080182386795,
			"y": -2030.1618143772303,
			"strokeColor": "#e03131",
			"backgroundColor": "transparent",
			"width": 24.173966172802977,
			"height": 24.173966172802977,
			"seed": 1806250058,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840094,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 584,
			"versionNonce": 164607638,
			"isDeleted": false,
			"id": "_fJWV9sEJSYWcE_fSGTJ4",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 40,
			"angle": 0,
			"x": -4653.033868769722,
			"y": -2030.1618143772303,
			"strokeColor": "#e03131",
			"backgroundColor": "transparent",
			"width": 24.173966172802977,
			"height": 24.173966172802977,
			"seed": 611358474,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840094,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 687,
			"versionNonce": 1124627414,
			"isDeleted": false,
			"id": "lW9o1rvg_turwXvimcPw1",
			"fillStyle": "hachure",
			"strokeWidth": 4,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": -4454.807346152767,
			"y": -2030.1618143772303,
			"strokeColor": "#e03131",
			"backgroundColor": "#ffc9c9",
			"width": 24.173966172802977,
			"height": 24.173966172802977,
			"seed": 85796298,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840094,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 97,
			"versionNonce": 1756858646,
			"isDeleted": false,
			"id": "iCUaCZedvmufX1zNUFU-c",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 40,
			"angle": 0,
			"x": -5732.401458385248,
			"y": -1950.3877260069894,
			"strokeColor": "#e03131",
			"backgroundColor": "transparent",
			"width": 24.173966172800647,
			"height": 24.173966172800647,
			"seed": 650763402,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840094,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 162,
			"versionNonce": 1246885462,
			"isDeleted": false,
			"id": "LYyOx6HyCaAujl1LtHbUH",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 40,
			"angle": 0,
			"x": -5650.20997339773,
			"y": -1950.3877260069894,
			"strokeColor": "#9c36b5",
			"backgroundColor": "transparent",
			"width": 24.173966172800647,
			"height": 24.173966172800647,
			"seed": 1194441546,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840094,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 208,
			"versionNonce": 11320214,
			"isDeleted": false,
			"id": "FV0OcIdGybKYiT8kgo5lB",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 40,
			"angle": 0,
			"x": -5561.974996867008,
			"y": -1950.3877260069894,
			"strokeColor": "#e03131",
			"backgroundColor": "transparent",
			"width": 24.173966172800647,
			"height": 24.173966172800647,
			"seed": 883933706,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840094,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 269,
			"versionNonce": 1107089622,
			"isDeleted": false,
			"id": "YY3nEXtZ1d-qZF5z7H59Q",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 40,
			"angle": 0,
			"x": -5471.322623719003,
			"y": -1950.3877260069894,
			"strokeColor": "#e03131",
			"backgroundColor": "transparent",
			"width": 24.173966172800647,
			"height": 24.173966172800647,
			"seed": 977203402,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840094,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 323,
			"versionNonce": 903302678,
			"isDeleted": false,
			"id": "b-1HCwSNbzs5O7Xpby5F-",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 40,
			"angle": 0,
			"x": -5368.583267484602,
			"y": -1950.3877260069912,
			"strokeColor": "#e03131",
			"backgroundColor": "transparent",
			"width": 24.173966172802977,
			"height": 24.173966172802977,
			"seed": 192563082,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840094,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 365,
			"versionNonce": 1227955030,
			"isDeleted": false,
			"id": "TeaYsvY80Zz27F_lqfTl5",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 40,
			"angle": 0,
			"x": -5268.261307867484,
			"y": -1950.3877260069912,
			"strokeColor": "#e03131",
			"backgroundColor": "transparent",
			"width": 24.173966172802977,
			"height": 24.173966172802977,
			"seed": 815580746,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840095,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 515,
			"versionNonce": 39796886,
			"isDeleted": false,
			"id": "AyygnGMEJ4nS4rIBz-IhC",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 40,
			"angle": 0,
			"x": -4870.599564324926,
			"y": -1950.3877260069912,
			"strokeColor": "#e03131",
			"backgroundColor": "transparent",
			"width": 24.173966172802977,
			"height": 24.173966172802977,
			"seed": 1921084682,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840095,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 581,
			"versionNonce": 1427553750,
			"isDeleted": false,
			"id": "pbTPFBd773CGklM6Vti9p",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 40,
			"angle": 0,
			"x": -4760.6080182386795,
			"y": -1950.3877260069912,
			"strokeColor": "#9c36b5",
			"backgroundColor": "transparent",
			"width": 24.173966172802977,
			"height": 24.173966172802977,
			"seed": 1185102794,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840095,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 127,
			"versionNonce": 1986827030,
			"isDeleted": false,
			"id": "toaduGfytJjT6NYFfKyCe",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 40,
			"angle": 0,
			"x": -5732.401458385248,
			"y": -1859.7353528589883,
			"strokeColor": "#e03131",
			"backgroundColor": "transparent",
			"width": 24.173966172800647,
			"height": 24.173966172800647,
			"seed": 991769226,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840095,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 190,
			"versionNonce": 819314774,
			"isDeleted": false,
			"id": "nbC9i6vCEOoDtttf6qmyg",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 40,
			"angle": 0,
			"x": -5650.20997339773,
			"y": -1859.7353528589883,
			"strokeColor": "#e03131",
			"backgroundColor": "transparent",
			"width": 24.173966172800647,
			"height": 24.173966172800647,
			"seed": 1655329098,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840095,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 240,
			"versionNonce": 942097814,
			"isDeleted": false,
			"id": "ksDHi6G2E8I0XvTP24q3v",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 40,
			"angle": 0,
			"x": -5561.974996867008,
			"y": -1859.7353528589883,
			"strokeColor": "#9c36b5",
			"backgroundColor": "transparent",
			"width": 24.173966172800647,
			"height": 24.173966172800647,
			"seed": 1084594186,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840095,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 299,
			"versionNonce": 2106991318,
			"isDeleted": false,
			"id": "Ym-LnlkTNfXM3aIYcjUEo",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 40,
			"angle": 0,
			"x": -5471.322623719003,
			"y": -1859.7353528589883,
			"strokeColor": "#e03131",
			"backgroundColor": "transparent",
			"width": 24.173966172800647,
			"height": 24.173966172800647,
			"seed": 889849546,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840095,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 353,
			"versionNonce": 62347286,
			"isDeleted": false,
			"id": "w_cLcEI9xuKf3Jso7w-Dg",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 40,
			"angle": 0,
			"x": -5368.583267484602,
			"y": -1859.7353528589902,
			"strokeColor": "#e03131",
			"backgroundColor": "transparent",
			"width": 24.173966172802977,
			"height": 24.173966172802977,
			"seed": 1752341898,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840095,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 545,
			"versionNonce": 847242582,
			"isDeleted": false,
			"id": "VV-fTGeEPzJL9J9NlGHpC",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 40,
			"angle": 0,
			"x": -4870.599564324926,
			"y": -1859.7353528589902,
			"strokeColor": "#e03131",
			"backgroundColor": "transparent",
			"width": 24.173966172802977,
			"height": 24.173966172802977,
			"seed": 941251658,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840095,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 610,
			"versionNonce": 725928598,
			"isDeleted": false,
			"id": "QKZRWj8QCtNUd0FtWTili",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 40,
			"angle": 0,
			"x": -4760.6080182386795,
			"y": -1859.7353528589902,
			"strokeColor": "#e03131",
			"backgroundColor": "transparent",
			"width": 24.173966172802977,
			"height": 24.173966172802977,
			"seed": 568083210,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840095,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 158,
			"versionNonce": 482019286,
			"isDeleted": false,
			"id": "wGLDcRvVLbEs96zqoFaXq",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 40,
			"angle": 0,
			"x": -5732.401458385248,
			"y": -1782.3786611060295,
			"strokeColor": "#e03131",
			"backgroundColor": "transparent",
			"width": 24.173966172800647,
			"height": 24.173966172800647,
			"seed": 808669642,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840095,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 221,
			"versionNonce": 385326358,
			"isDeleted": false,
			"id": "59ZKrVbTH5MxKRxbwiWe4",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 40,
			"angle": 0,
			"x": -5650.20997339773,
			"y": -1782.3786611060295,
			"strokeColor": "#e03131",
			"backgroundColor": "transparent",
			"width": 24.173966172800647,
			"height": 24.173966172800647,
			"seed": 1715112074,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840095,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 269,
			"versionNonce": 1601145430,
			"isDeleted": false,
			"id": "AMQJ7CPabuvgqxEsez6LY",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 40,
			"angle": 0,
			"x": -5561.974996867008,
			"y": -1782.3786611060295,
			"strokeColor": "#e03131",
			"backgroundColor": "transparent",
			"width": 24.173966172800647,
			"height": 24.173966172800647,
			"seed": 732751690,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840095,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 330,
			"versionNonce": 1157091222,
			"isDeleted": false,
			"id": "mK0JTBi079Q6PTiyPXvXU",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 40,
			"angle": 0,
			"x": -5471.322623719003,
			"y": -1782.3786611060295,
			"strokeColor": "#e03131",
			"backgroundColor": "transparent",
			"width": 24.173966172800647,
			"height": 24.173966172800647,
			"seed": 954560010,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840095,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 385,
			"versionNonce": 1942318294,
			"isDeleted": false,
			"id": "kXyUeU-h6PZC0gcWKgK0n",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 40,
			"angle": 0,
			"x": -5368.583267484602,
			"y": -1782.3786611060314,
			"strokeColor": "#6741d9",
			"backgroundColor": "transparent",
			"width": 24.173966172802977,
			"height": 24.173966172802977,
			"seed": 48176330,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840095,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 576,
			"versionNonce": 1231905302,
			"isDeleted": false,
			"id": "xvcdiT9obt0SR3kCEjkL-",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 40,
			"angle": 0,
			"x": -4870.599564324926,
			"y": -1782.3786611060314,
			"strokeColor": "#e03131",
			"backgroundColor": "transparent",
			"width": 24.173966172802977,
			"height": 24.173966172802977,
			"seed": 657781642,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840095,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 641,
			"versionNonce": 686075734,
			"isDeleted": false,
			"id": "Y2zZOgiPdn1S-Cz3pdllv",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 40,
			"angle": 0,
			"x": -4760.6080182386795,
			"y": -1782.3786611060314,
			"strokeColor": "#e03131",
			"backgroundColor": "transparent",
			"width": 24.173966172802977,
			"height": 24.173966172802977,
			"seed": 1478619722,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840095,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 189,
			"versionNonce": 1317033110,
			"isDeleted": false,
			"id": "YsBD4uFx7_DIWZYrVseFG",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 40,
			"angle": 0,
			"x": -5732.401458385248,
			"y": -1707.4393659703492,
			"strokeColor": "#6741d9",
			"backgroundColor": "transparent",
			"width": 24.173966172800647,
			"height": 24.173966172800647,
			"seed": 1216420106,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840095,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 251,
			"versionNonce": 603279830,
			"isDeleted": false,
			"id": "iZmzTbecD2IGSWGzD-fcD",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 40,
			"angle": 0,
			"x": -5650.20997339773,
			"y": -1707.4393659703492,
			"strokeColor": "#e03131",
			"backgroundColor": "transparent",
			"width": 24.173966172800647,
			"height": 24.173966172800647,
			"seed": 399337418,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840095,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 299,
			"versionNonce": 341354262,
			"isDeleted": false,
			"id": "Kv0dd6_UxKl0cnG1AcNc7",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 40,
			"angle": 0,
			"x": -5561.974996867008,
			"y": -1707.4393659703492,
			"strokeColor": "#e03131",
			"backgroundColor": "transparent",
			"width": 24.173966172800647,
			"height": 24.173966172800647,
			"seed": 1042407050,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840095,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 360,
			"versionNonce": 1612665942,
			"isDeleted": false,
			"id": "oNT4ke6ONqSy6vjCLqGPT",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 40,
			"angle": 0,
			"x": -5471.322623719003,
			"y": -1707.4393659703492,
			"strokeColor": "#e03131",
			"backgroundColor": "transparent",
			"width": 24.173966172800647,
			"height": 24.173966172800647,
			"seed": 2017033546,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840095,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 414,
			"versionNonce": 1897814422,
			"isDeleted": false,
			"id": "fjMy0aLqLG9UKXuA1a_ji",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 40,
			"angle": 0,
			"x": -5368.583267484602,
			"y": -1707.439365970351,
			"strokeColor": "#e03131",
			"backgroundColor": "transparent",
			"width": 24.173966172802977,
			"height": 24.173966172802977,
			"seed": 862929930,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840095,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 566,
			"versionNonce": 780842710,
			"isDeleted": false,
			"id": "jNg1EVH4ePou49p80fhG6",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 40,
			"angle": 0,
			"x": -5008.39117150988,
			"y": -1707.439365970351,
			"strokeColor": "#e03131",
			"backgroundColor": "transparent",
			"width": 24.173966172802977,
			"height": 24.173966172802977,
			"seed": 2042507978,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840095,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 607,
			"versionNonce": 1358523414,
			"isDeleted": false,
			"id": "KysHSpU-sGXYy2S2gIvCC",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 40,
			"angle": 0,
			"x": -4870.599564324926,
			"y": -1707.439365970351,
			"strokeColor": "#9c36b5",
			"backgroundColor": "transparent",
			"width": 24.173966172802977,
			"height": 24.173966172802977,
			"seed": 1572948362,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840095,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 671,
			"versionNonce": 912226646,
			"isDeleted": false,
			"id": "0z6OSS7aqhAGhD-iehCLH",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 40,
			"angle": 0,
			"x": -4760.6080182386795,
			"y": -1707.439365970351,
			"strokeColor": "#e03131",
			"backgroundColor": "transparent",
			"width": 24.173966172802977,
			"height": 24.173966172802977,
			"seed": 1723041866,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840095,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 800,
			"versionNonce": 907140758,
			"isDeleted": false,
			"id": "VgcKpOu_VcOOvvCGtozr0",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 40,
			"angle": 0,
			"x": -4454.807346152767,
			"y": -1707.439365970351,
			"strokeColor": "#e03131",
			"backgroundColor": "transparent",
			"width": 24.173966172802977,
			"height": 24.173966172802977,
			"seed": 2087710474,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840095,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 220,
			"versionNonce": 1959107542,
			"isDeleted": false,
			"id": "V-PxOloQ5OBI3z_7Bx7cT",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 40,
			"angle": 0,
			"x": -5732.401458385248,
			"y": -1630.0826742173886,
			"strokeColor": "#e03131",
			"backgroundColor": "transparent",
			"width": 24.173966172800647,
			"height": 24.173966172800647,
			"seed": 1399946698,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840095,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 283,
			"versionNonce": 948941078,
			"isDeleted": false,
			"id": "ckO-NpO2ejtsmF5WmSMyo",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 40,
			"angle": 0,
			"x": -5650.20997339773,
			"y": -1630.0826742173886,
			"strokeColor": "#e03131",
			"backgroundColor": "transparent",
			"width": 24.173966172800647,
			"height": 24.173966172800647,
			"seed": 1490236554,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840095,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 331,
			"versionNonce": 1021648470,
			"isDeleted": false,
			"id": "7q8gDZjynZdLF9WmTuonu",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 40,
			"angle": 0,
			"x": -5561.974996867008,
			"y": -1630.0826742173886,
			"strokeColor": "#e03131",
			"backgroundColor": "transparent",
			"width": 24.173966172800647,
			"height": 24.173966172800647,
			"seed": 508564298,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840095,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 393,
			"versionNonce": 110814102,
			"isDeleted": false,
			"id": "n1xHGUuZbdnDmjf3uHkIQ",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 40,
			"angle": 0,
			"x": -5471.322623719003,
			"y": -1630.0826742173886,
			"strokeColor": "#9c36b5",
			"backgroundColor": "transparent",
			"width": 24.173966172800647,
			"height": 24.173966172800647,
			"seed": 1178802698,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840095,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 446,
			"versionNonce": 937820374,
			"isDeleted": false,
			"id": "jVtQaj802tEhhh_zVMVGP",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 40,
			"angle": 0,
			"x": -5368.583267484602,
			"y": -1630.0826742173904,
			"strokeColor": "#e03131",
			"backgroundColor": "transparent",
			"width": 24.173966172802977,
			"height": 24.173966172802977,
			"seed": 1873234122,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840095,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 488,
			"versionNonce": 1683715606,
			"isDeleted": false,
			"id": "7LLNA-0vaZRANSnrnvSU1",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 40,
			"angle": 0,
			"x": -5268.261307867484,
			"y": -1630.0826742173904,
			"strokeColor": "#e03131",
			"backgroundColor": "transparent",
			"width": 24.173966172802977,
			"height": 24.173966172802977,
			"seed": 571973514,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840095,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 544,
			"versionNonce": 1693467478,
			"isDeleted": false,
			"id": "xXz_Ez0GY-mkltwdpe8Md",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 40,
			"angle": 0,
			"x": -5147.391477003483,
			"y": -1630.0826742173904,
			"strokeColor": "#e03131",
			"backgroundColor": "transparent",
			"width": 24.173966172802977,
			"height": 24.173966172802977,
			"seed": 969875018,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840095,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 598,
			"versionNonce": 737765526,
			"isDeleted": false,
			"id": "i9zmVR_3tBdLkcUz2LQSp",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 40,
			"angle": 0,
			"x": -5008.39117150988,
			"y": -1630.0826742173904,
			"strokeColor": "#e03131",
			"backgroundColor": "transparent",
			"width": 24.173966172802977,
			"height": 24.173966172802977,
			"seed": 1403569418,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840095,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 638,
			"versionNonce": 422307286,
			"isDeleted": false,
			"id": "WtdDznKVDQjBbGuws6ZnW",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 40,
			"angle": 0,
			"x": -4870.599564324926,
			"y": -1630.0826742173904,
			"strokeColor": "#e03131",
			"backgroundColor": "transparent",
			"width": 24.173966172802977,
			"height": 24.173966172802977,
			"seed": 958370762,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840095,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 703,
			"versionNonce": 1302117142,
			"isDeleted": false,
			"id": "icV3ONC2SNz5wRm0Z7vTt",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 40,
			"angle": 0,
			"x": -4760.6080182386795,
			"y": -1630.0826742173904,
			"strokeColor": "#e03131",
			"backgroundColor": "transparent",
			"width": 24.173966172802977,
			"height": 24.173966172802977,
			"seed": 1280215690,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840095,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 743,
			"versionNonce": 2143348822,
			"isDeleted": false,
			"id": "916NK-0WXVLPas8Ny0h-O",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 40,
			"angle": 0,
			"x": -4653.033868769722,
			"y": -1630.0826742173904,
			"strokeColor": "#e03131",
			"backgroundColor": "transparent",
			"width": 24.173966172802977,
			"height": 24.173966172802977,
			"seed": 1945151818,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840095,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 793,
			"versionNonce": 1332571542,
			"isDeleted": false,
			"id": "MyMw-qX_kkTBhKKvZl5QZ",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 40,
			"angle": 0,
			"x": -4559.964099004443,
			"y": -1630.0826742173904,
			"strokeColor": "#9c36b5",
			"backgroundColor": "transparent",
			"width": 24.173966172802977,
			"height": 24.173966172802977,
			"seed": 123793418,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840095,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 832,
			"versionNonce": 433539798,
			"isDeleted": false,
			"id": "xMnUfNBhqj88HupNjo6-Q",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 40,
			"angle": 0,
			"x": -4454.807346152767,
			"y": -1630.0826742173904,
			"strokeColor": "#e03131",
			"backgroundColor": "transparent",
			"width": 24.173966172802977,
			"height": 24.173966172802977,
			"seed": 983195338,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840095,
			"link": null,
			"locked": false
		},
		{
			"type": "text",
			"version": 901,
			"versionNonce": 214692751,
			"isDeleted": false,
			"id": "sv2A7O8y",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": -5738.625440998861,
			"y": -2722.932300164619,
			"strokeColor": "#1971c2",
			"backgroundColor": "#ffc9c9",
			"width": 128.90625,
			"height": 24,
			"seed": 171439498,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717272345044,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 3,
			"text": "NPC_Manager",
			"rawText": "NPC_Manager",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "NPC_Manager",
			"lineHeight": 1.2,
			"baseline": 19
		},
		{
			"type": "text",
			"version": 25,
			"versionNonce": 1825181921,
			"isDeleted": false,
			"id": "5S53aibG",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 40,
			"angle": 0,
			"x": -5138.930588843017,
			"y": -1880.2832241058695,
			"strokeColor": "#1971c2",
			"backgroundColor": "#ffc9c9",
			"width": 46.875,
			"height": 24,
			"seed": 661959754,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717272345044,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 3,
			"text": "City",
			"rawText": "City",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "City",
			"lineHeight": 1.2,
			"baseline": 19
		},
		{
			"type": "text",
			"version": 86,
			"versionNonce": 692365743,
			"isDeleted": false,
			"id": "xagiBAto",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 40,
			"angle": 0,
			"x": -4593.807651646377,
			"y": -1880.2832241058695,
			"strokeColor": "#1971c2",
			"backgroundColor": "#ffc9c9",
			"width": 46.875,
			"height": 24,
			"seed": 1680579338,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717272345044,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 3,
			"text": "City",
			"rawText": "City",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "City",
			"lineHeight": 1.2,
			"baseline": 19
		},
		{
			"type": "text",
			"version": 1976,
			"versionNonce": 2046250177,
			"isDeleted": false,
			"id": "QZhHRgzN",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": -5736.208044381601,
			"y": -2686.617660233165,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffc9c9",
			"width": 574.21875,
			"height": 504,
			"seed": 517450186,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [
				{
					"id": "0PhEuR88UdXHVtKfUi5KJ",
					"type": "arrow"
				},
				{
					"id": "1j_OzzKl01DWWo4yrr6eF",
					"type": "arrow"
				},
				{
					"id": "GPUUVGcuN4CDzzdVzh64y",
					"type": "arrow"
				},
				{
					"id": "GQr1_NU3bJb6g57Oqi-Dw",
					"type": "arrow"
				}
			],
			"updated": 1717272345045,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 3,
			"text": "AmbientNPCs[]:\n - ActorToSpawn: BlackRoseWarrior,\n - PopulationCount: 100,\n - ExclusiveToZones[]:\n    - zone.village.azrakaan,\n    - zone.city.ironglad\n    - zone.stronghold.blackguard\n\nSimulationRadius: 200,\nSimulationCap: 50,\n\nAmbientNPCRespawnDelay: 15mins,\n\n-------------------------------\nState\n-------------------------------\nGridCells[]:\n - Subcells[4]:\n   - SpawnPoints: (Actor, Loc)\nNPCsPendingRespawn: [(Actor, Loc), (Actor, Loc)],\n",
			"rawText": "AmbientNPCs[]:\n - ActorToSpawn: BlackRoseWarrior,\n - PopulationCount: 100,\n - ExclusiveToZones[]:\n    - zone.village.azrakaan,\n    - zone.city.ironglad\n    - zone.stronghold.blackguard\n\nSimulationRadius: 200,\nSimulationCap: 50,\n\nAmbientNPCRespawnDelay: 15mins,\n\n-------------------------------\nState\n-------------------------------\nGridCells[]:\n - Subcells[4]:\n   - SpawnPoints: (Actor, Loc)\nNPCsPendingRespawn: [(Actor, Loc), (Actor, Loc)],\n",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "AmbientNPCs[]:\n - ActorToSpawn: BlackRoseWarrior,\n - PopulationCount: 100,\n - ExclusiveToZones[]:\n    - zone.village.azrakaan,\n    - zone.city.ironglad\n    - zone.stronghold.blackguard\n\nSimulationRadius: 200,\nSimulationCap: 50,\n\nAmbientNPCRespawnDelay: 15mins,\n\n-------------------------------\nState\n-------------------------------\nGridCells[]:\n - Subcells[4]:\n   - SpawnPoints: (Actor, Loc)\nNPCsPendingRespawn: [(Actor, Loc), (Actor, Loc)],\n",
			"lineHeight": 1.2,
			"baseline": 499
		},
		{
			"type": "diamond",
			"version": 2028,
			"versionNonce": 494912790,
			"isDeleted": false,
			"id": "-4EQJebE6t447oqdikfEW",
			"fillStyle": "solid",
			"strokeWidth": 4,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 70,
			"angle": 0,
			"x": -5002.223590777685,
			"y": -1852.6152145208252,
			"strokeColor": "#9c36b5",
			"backgroundColor": "#da77f2",
			"width": 21.998076754942304,
			"height": 21.998076754942304,
			"seed": 781443210,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [
				{
					"id": "KrWsm7JNwot38uWRyi-NN",
					"type": "arrow"
				}
			],
			"updated": 1717259840095,
			"link": null,
			"locked": false
		},
		{
			"type": "text",
			"version": 16,
			"versionNonce": 1031904207,
			"isDeleted": false,
			"id": "CQvHSo30",
			"fillStyle": "solid",
			"strokeWidth": 4,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 70,
			"angle": 0,
			"x": -5047.530857121797,
			"y": -1908.2494383716821,
			"strokeColor": "#9c36b5",
			"backgroundColor": "#da77f2",
			"width": 117.1875,
			"height": 24,
			"seed": 1327185738,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [
				{
					"id": "KrWsm7JNwot38uWRyi-NN",
					"type": "arrow"
				}
			],
			"updated": 1717272345045,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 3,
			"text": "TrackedNPC",
			"rawText": "TrackedNPC",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "TrackedNPC",
			"lineHeight": 1.2,
			"baseline": 19
		},
		{
			"type": "arrow",
			"version": 3833,
			"versionNonce": 362149782,
			"isDeleted": false,
			"id": "KrWsm7JNwot38uWRyi-NN",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 20,
			"angle": 0,
			"x": -4991.97885469404,
			"y": -1880.5077926322338,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#da77f2",
			"width": 1.4183735547048855,
			"height": 22.905895037771188,
			"seed": 214484490,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840095,
			"link": null,
			"locked": false,
			"startBinding": {
				"elementId": "CQvHSo30",
				"focus": 0.07616180944351926,
				"gap": 3.7416457394483587
			},
			"endBinding": {
				"elementId": "-4EQJebE6t447oqdikfEW",
				"focus": 0.1503709110278197,
				"gap": 5.0307055883279785
			},
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": "triangle",
			"points": [
				[
					0,
					0
				],
				[
					1.4183735547048855,
					22.905895037771188
				]
			]
		},
		{
			"type": "freedraw",
			"version": 210,
			"versionNonce": 1583256790,
			"isDeleted": false,
			"id": "_Gtztzig_oP8np06K8-_5",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 20,
			"angle": 0,
			"x": -5033.903382021679,
			"y": -1841.0854539499433,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#da77f2",
			"width": 434.13242104488745,
			"height": 21.414603728671864,
			"seed": 815232202,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840095,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					0.9733910785726039,
					0
				],
				[
					1.9467821571524837,
					0
				],
				[
					2.9201732357250876,
					0
				],
				[
					3.8935643143049674,
					0
				],
				[
					4.866955392877571,
					0
				],
				[
					5.840346471457451,
					0
				],
				[
					6.813737550030055,
					0
				],
				[
					7.787128628609935,
					0
				],
				[
					8.760519707182539,
					0
				],
				[
					9.733910785762419,
					0
				],
				[
					10.707301864335022,
					0
				],
				[
					10.707301864335022,
					-0.9733910785762419
				],
				[
					12.654084021487506,
					-0.9733910785762419
				],
				[
					13.62747510006011,
					-0.9733910785762419
				],
				[
					14.60086617863999,
					-0.9733910785762419
				],
				[
					15.574257257212594,
					-0.9733910785762419
				],
				[
					17.521039414365077,
					-0.9733910785762419
				],
				[
					18.494430492944957,
					-0.9733910785762419
				],
				[
					20.44121265009744,
					-0.9733910785762419
				],
				[
					21.414603728670045,
					-0.9733910785762419
				],
				[
					22.387994807249925,
					-0.9733910785762419
				],
				[
					24.33477696440241,
					-1.9467821571524837
				],
				[
					26.281559121547616,
					-1.9467821571524837
				],
				[
					27.254950200127496,
					-1.9467821571524837
				],
				[
					29.20173235727998,
					-1.9467821571524837
				],
				[
					31.148514514432463,
					-2.9201732357287256
				],
				[
					33.09529667158495,
					-2.9201732357287256
				],
				[
					34.06868775015755,
					-2.9201732357287256
				],
				[
					35.04207882873743,
					-2.9201732357287256
				],
				[
					36.988860985889914,
					-2.9201732357287256
				],
				[
					38.9356431430424,
					-2.9201732357287256
				],
				[
					39.909034221615,
					-2.9201732357287256
				],
				[
					40.882425300187606,
					-2.9201732357287256
				],
				[
					41.855816378767486,
					-2.9201732357287256
				],
				[
					43.80259853591997,
					-2.9201732357287256
				],
				[
					44.77598961449257,
					-2.9201732357287256
				],
				[
					45.74938069307245,
					-2.9201732357287256
				],
				[
					46.72277177164506,
					-2.9201732357287256
				],
				[
					48.66955392879754,
					-2.9201732357287256
				],
				[
					49.64294500737742,
					-3.8935643143049674
				],
				[
					50.616336085950024,
					-3.8935643143049674
				],
				[
					52.56311824310251,
					-3.8935643143049674
				],
				[
					54.50990040025499,
					-3.8935643143049674
				],
				[
					56.456682557407476,
					-3.8935643143049674
				],
				[
					58.40346471455996,
					-3.8935643143049674
				],
				[
					61.32363795028505,
					-3.8935643143049674
				],
				[
					63.27042010743753,
					-3.8935643143049674
				],
				[
					66.1905933431699,
					-4.866955392881209
				],
				[
					68.1373755003151,
					-4.866955392881209
				],
				[
					70.08415765746759,
					-4.866955392881209
				],
				[
					73.00433089319995,
					-4.866955392881209
				],
				[
					73.97772197177255,
					-4.866955392881209
				],
				[
					75.92450412892504,
					-4.866955392881209
				],
				[
					77.87128628607752,
					-4.866955392881209
				],
				[
					80.79145952180988,
					-5.840346471455632
				],
				[
					81.76485060038249,
					-5.840346471455632
				],
				[
					83.71163275753497,
					-5.840346471455632
				],
				[
					85.65841491468746,
					-5.840346471455632
				],
				[
					86.63180599326006,
					-5.840346471455632
				],
				[
					88.57858815041254,
					-5.840346471455632
				],
				[
					90.52537030756503,
					-5.840346471455632
				],
				[
					91.4987613861449,
					-5.840346471455632
				],
				[
					94.41893462187,
					-5.840346471455632
				],
				[
					96.36571677902248,
					-5.840346471455632
				],
				[
					98.31249893617496,
					-5.840346471455632
				],
				[
					100.25928109332744,
					-5.840346471455632
				],
				[
					102.20606325047993,
					-5.840346471455632
				],
				[
					105.12623648620502,
					-5.840346471455632
				],
				[
					107.0730186433575,
					-5.840346471455632
				],
				[
					109.01980080050998,
					-5.840346471455632
				],
				[
					111.93997403623507,
					-5.840346471455632
				],
				[
					113.88675619338755,
					-5.840346471455632
				],
				[
					116.80692942911992,
					-5.840346471455632
				],
				[
					118.7537115862724,
					-5.840346471455632
				],
				[
					121.67388482199749,
					-5.840346471455632
				],
				[
					124.59405805772258,
					-5.840346471455632
				],
				[
					127.51423129345494,
					-5.840346471455632
				],
				[
					130.43440452918003,
					-5.840346471455632
				],
				[
					133.3545777649124,
					-5.840346471455632
				],
				[
					136.27475100063748,
					-6.813737550031874
				],
				[
					139.19492423636257,
					-6.813737550031874
				],
				[
					142.11509747209493,
					-6.813737550031874
				],
				[
					145.03527070782002,
					-6.813737550031874
				],
				[
					147.95544394355238,
					-6.813737550031874
				],
				[
					149.90222610070487,
					-6.813737550031874
				],
				[
					152.82239933642995,
					-6.813737550031874
				],
				[
					155.74257257215504,
					-6.813737550031874
				],
				[
					157.68935472930752,
					-7.787128628608116
				],
				[
					160.6095279650399,
					-7.787128628608116
				],
				[
					163.52970120076498,
					-7.787128628608116
				],
				[
					167.42326551506994,
					-7.787128628608116
				],
				[
					171.3168298293749,
					-7.787128628608116
				],
				[
					176.18378522225248,
					-8.760519707184358
				],
				[
					181.05074061513005,
					-8.760519707184358
				],
				[
					184.94430492943502,
					-8.760519707184358
				],
				[
					189.81126032231987,
					-8.760519707184358
				],
				[
					195.65160679377004,
					-9.7339107857606
				],
				[
					199.545171108075,
					-9.7339107857606
				],
				[
					204.41212650095986,
					-9.7339107857606
				],
				[
					209.27908189383743,
					-9.7339107857606
				],
				[
					214.146037286715,
					-9.7339107857606
				],
				[
					218.03960160101997,
					-9.7339107857606
				],
				[
					222.90655699389754,
					-9.7339107857606
				],
				[
					226.8001213082025,
					-9.7339107857606
				],
				[
					231.66707670108735,
					-10.707301864336841
				],
				[
					235.56064101538504,
					-10.707301864336841
				],
				[
					238.4808142511174,
					-10.707301864336841
				],
				[
					242.37437856542238,
					-10.707301864336841
				],
				[
					246.26794287972734,
					-10.707301864336841
				],
				[
					250.16150719402503,
					-10.707301864336841
				],
				[
					254.05507150833,
					-10.707301864336841
				],
				[
					256.97524474406237,
					-10.707301864336841
				],
				[
					259.89541797978745,
					-10.707301864336841
				],
				[
					261.84220013693994,
					-10.707301864336841
				],
				[
					264.762373372665,
					-10.707301864336841
				],
				[
					265.7357644512449,
					-10.707301864336841
				],
				[
					268.65593768697,
					-10.707301864336841
				],
				[
					270.6027198441225,
					-11.680692942913083
				],
				[
					273.52289307985484,
					-11.680692942913083
				],
				[
					276.4430663155799,
					-11.680692942913083
				],
				[
					278.3898484727324,
					-11.680692942913083
				],
				[
					282.2834127870374,
					-12.654084021487506
				],
				[
					287.15036817991495,
					-12.654084021487506
				],
				[
					290.07054141564004,
					-12.654084021487506
				],
				[
					293.964105729945,
					-13.627475100063748
				],
				[
					298.83106112282985,
					-13.627475100063748
				],
				[
					302.7246254371348,
					-13.627475100063748
				],
				[
					306.6181897514325,
					-14.60086617863999
				],
				[
					309.5383629871649,
					-14.60086617863999
				],
				[
					313.43192730146984,
					-14.60086617863999
				],
				[
					316.35210053719493,
					-14.60086617863999
				],
				[
					319.27227377292,
					-14.60086617863999
				],
				[
					322.1924470086524,
					-15.574257257216232
				],
				[
					324.13922916580486,
					-15.574257257216232
				],
				[
					327.05940240152995,
					-15.574257257216232
				],
				[
					329.00618455868243,
					-15.574257257216232
				],
				[
					331.9263577944075,
					-15.574257257216232
				],
				[
					334.8465310301399,
					-15.574257257216232
				],
				[
					337.766704265865,
					-15.574257257216232
				],
				[
					341.66026858016994,
					-15.574257257216232
				],
				[
					344.5804418159023,
					-15.574257257216232
				],
				[
					347.5006150516274,
					-15.574257257216232
				],
				[
					349.4473972087799,
					-15.574257257216232
				],
				[
					352.36757044450496,
					-16.547648335792474
				],
				[
					354.31435260165745,
					-16.547648335792474
				],
				[
					355.2877436802373,
					-16.547648335792474
				],
				[
					357.2345258373898,
					-16.547648335792474
				],
				[
					359.1813079945423,
					-16.547648335792474
				],
				[
					361.1280901516875,
					-16.547648335792474
				],
				[
					363.07487230884,
					-16.547648335792474
				],
				[
					364.04826338741987,
					-16.547648335792474
				],
				[
					366.96843662314495,
					-17.521039414368715
				],
				[
					367.94182770172483,
					-17.521039414368715
				],
				[
					370.8620009374499,
					-17.521039414368715
				],
				[
					371.8353920160298,
					-17.521039414368715
				],
				[
					373.782174173175,
					-17.521039414368715
				],
				[
					375.7289563303275,
					-17.521039414368715
				],
				[
					377.67573848748,
					-17.521039414368715
				],
				[
					378.64912956605986,
					-17.521039414368715
				],
				[
					379.62252064463246,
					-17.521039414368715
				],
				[
					381.56930280178494,
					-17.521039414368715
				],
				[
					382.5426938803648,
					-17.521039414368715
				],
				[
					383.5160849589374,
					-18.494430492944957
				],
				[
					384.4894760375173,
					-18.494430492944957
				],
				[
					385.4628671160899,
					-18.494430492944957
				],
				[
					386.4362581946698,
					-18.494430492944957
				],
				[
					387.4096492732424,
					-18.494430492944957
				],
				[
					388.3830403518223,
					-18.494430492944957
				],
				[
					390.3298225089675,
					-18.494430492944957
				],
				[
					391.30321358754736,
					-18.494430492944957
				],
				[
					392.27660466611997,
					-18.494430492944957
				],
				[
					394.22338682327245,
					-18.494430492944957
				],
				[
					395.19677790185233,
					-18.494430492944957
				],
				[
					396.17016898042493,
					-18.494430492944957
				],
				[
					397.1435600590048,
					-19.4678215715212
				],
				[
					399.0903422161573,
					-19.4678215715212
				],
				[
					400.0637332947299,
					-19.4678215715212
				],
				[
					402.0105154518824,
					-20.441212650095622
				],
				[
					402.983906530455,
					-20.441212650095622
				],
				[
					403.95729760903487,
					-20.441212650095622
				],
				[
					405.90407976618735,
					-20.441212650095622
				],
				[
					406.87747084475996,
					-20.441212650095622
				],
				[
					409.7976440804923,
					-20.441212650095622
				],
				[
					410.7710351590649,
					-20.441212650095622
				],
				[
					412.7178173162174,
					-20.441212650095622
				],
				[
					414.6645994733699,
					-20.441212650095622
				],
				[
					415.6379905519425,
					-20.441212650095622
				],
				[
					416.6113816305224,
					-20.441212650095622
				],
				[
					418.55816378767486,
					-20.441212650095622
				],
				[
					420.50494594482734,
					-21.414603728671864
				],
				[
					421.47833702339994,
					-21.414603728671864
				],
				[
					422.4517281019798,
					-21.414603728671864
				],
				[
					423.42511918055243,
					-21.414603728671864
				],
				[
					424.3985102591323,
					-21.414603728671864
				],
				[
					425.3719013377049,
					-21.414603728671864
				],
				[
					426.3452924162848,
					-21.414603728671864
				],
				[
					427.3186834948574,
					-21.414603728671864
				],
				[
					428.2920745734373,
					-21.414603728671864
				],
				[
					429.2654656520099,
					-21.414603728671864
				],
				[
					430.23885673058976,
					-21.414603728671864
				],
				[
					431.21224780916236,
					-21.414603728671864
				],
				[
					432.18563888773497,
					-21.414603728671864
				],
				[
					433.15902996631485,
					-21.414603728671864
				],
				[
					434.13242104488745,
					-21.414603728671864
				],
				[
					434.13242104488745,
					-21.414603728671864
				]
			],
			"lastCommittedPoint": null,
			"simulatePressure": true,
			"pressures": []
		},
		{
			"type": "arrow",
			"version": 3870,
			"versionNonce": 1453427222,
			"isDeleted": false,
			"id": "0PhEuR88UdXHVtKfUi5KJ",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 20,
			"angle": 0,
			"x": -5330.326172876696,
			"y": -2181.617660233165,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#da77f2",
			"width": 0,
			"height": 0,
			"seed": 740445066,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840095,
			"link": null,
			"locked": false,
			"startBinding": {
				"elementId": "QZhHRgzN",
				"focus": 0,
				"gap": 1
			},
			"endBinding": {
				"elementId": "QZhHRgzN",
				"focus": -0.942073977264212,
				"gap": 1
			},
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": "triangle",
			"points": [
				[
					0,
					0
				],
				[
					0,
					0
				]
			]
		},
		{
			"type": "text",
			"version": 978,
			"versionNonce": 164760737,
			"isDeleted": false,
			"id": "lJqw5kfX",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 60,
			"angle": 0,
			"x": -5333.908478467987,
			"y": -2685.9748417661576,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#da77f2",
			"width": 1066.40625,
			"height": 24,
			"seed": 94653002,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [
				{
					"id": "0PhEuR88UdXHVtKfUi5KJ",
					"type": "arrow"
				},
				{
					"id": "1j_OzzKl01DWWo4yrr6eF",
					"type": "arrow"
				}
			],
			"updated": 1717272345046,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 3,
			"text": "In BeginPlay, EQS is used to populate 100 black rose mercenary spawn points across 3 zones.",
			"rawText": "In BeginPlay, EQS is used to populate 100 black rose mercenary spawn points across 3 zones.",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "In BeginPlay, EQS is used to populate 100 black rose mercenary spawn points across 3 zones.",
			"lineHeight": 1.2,
			"baseline": 19
		},
		{
			"type": "text",
			"version": 1114,
			"versionNonce": 1033587183,
			"isDeleted": false,
			"id": "lZx113Z6",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 60,
			"angle": 0,
			"x": -5333.908478467987,
			"y": -2493.9438691331816,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#da77f2",
			"width": 597.65625,
			"height": 24,
			"seed": 1140355338,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [
				{
					"id": "Wlbgn0mmPDjt08_pBS_TN",
					"type": "arrow"
				}
			],
			"updated": 1717272345046,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 3,
			"text": "50 NPCs within 200m of the player will be simulated",
			"rawText": "50 NPCs within 200m of the player will be simulated",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "50 NPCs within 200m of the player will be simulated",
			"lineHeight": 1.2,
			"baseline": 19
		},
		{
			"type": "arrow",
			"version": 1942,
			"versionNonce": 79329750,
			"isDeleted": false,
			"id": "Wlbgn0mmPDjt08_pBS_TN",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 20,
			"angle": 0,
			"x": -5345.279061359426,
			"y": -2485.52894580893,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#da77f2",
			"width": 123.4520428217802,
			"height": 0,
			"seed": 1520025546,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840095,
			"link": null,
			"locked": false,
			"startBinding": {
				"elementId": "lZx113Z6",
				"focus": 0.29875638964570816,
				"gap": 11.370582891438971
			},
			"endBinding": null,
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": "triangle",
			"points": [
				[
					0,
					0
				],
				[
					-123.4520428217802,
					0
				]
			]
		},
		{
			"type": "rectangle",
			"version": 773,
			"versionNonce": 1916325654,
			"isDeleted": false,
			"id": "SLoS0ZrghryQMpCFRbgf_",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 20,
			"angle": 0,
			"x": -4875.503546047417,
			"y": -1842.066563584478,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#1e1e1e",
			"width": 146.1932086047309,
			"height": 146.1932086047309,
			"seed": 363017866,
			"groupIds": [
				"zSP_6gUFf6MPyTusQTIpf"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840095,
			"link": null,
			"locked": false
		},
		{
			"type": "rectangle",
			"version": 886,
			"versionNonce": 1606057046,
			"isDeleted": false,
			"id": "FzWt0xuUw_JtlLo-3B0VD",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 20,
			"angle": 0,
			"x": -4729.655201801041,
			"y": -1842.066563584478,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#1e1e1e",
			"width": 146.1932086047309,
			"height": 146.1932086047309,
			"seed": 97506634,
			"groupIds": [
				"zSP_6gUFf6MPyTusQTIpf"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840095,
			"link": null,
			"locked": false
		},
		{
			"type": "rectangle",
			"version": 855,
			"versionNonce": 588546454,
			"isDeleted": false,
			"id": "iPBxb7bTxGWFOGIDNSS9c",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 20,
			"angle": 0,
			"x": -4876.603788163011,
			"y": -1696.3432962136285,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#1e1e1e",
			"width": 146.1932086047309,
			"height": 146.1932086047309,
			"seed": 1819974666,
			"groupIds": [
				"zSP_6gUFf6MPyTusQTIpf"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840095,
			"link": null,
			"locked": false
		},
		{
			"type": "rectangle",
			"version": 969,
			"versionNonce": 259776214,
			"isDeleted": false,
			"id": "UogMY9lBvJpYMdemYjfX_",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 20,
			"angle": 0,
			"x": -4729.655201801041,
			"y": -1696.3432962136285,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#1e1e1e",
			"width": 146.1932086047309,
			"height": 146.1932086047309,
			"seed": 664701642,
			"groupIds": [
				"zSP_6gUFf6MPyTusQTIpf"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840095,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 29987,
			"versionNonce": 1233490966,
			"isDeleted": false,
			"id": "KmQlLSMuXf1xjqg4YbsWy",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 40,
			"angle": 0,
			"x": -4806.126968281176,
			"y": -2149.673168593443,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffc9c9",
			"width": 232.0700752588794,
			"height": 232.0700752588794,
			"seed": 500605322,
			"groupIds": [
				"T9I4qKjg1hgbPzU5AYyU5"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [
				{
					"id": "Tgk6NVRm4qDCMPvrd0MH3",
					"type": "arrow"
				}
			],
			"updated": 1717259840095,
			"link": null,
			"locked": false
		},
		{
			"type": "diamond",
			"version": 29909,
			"versionNonce": 455516502,
			"isDeleted": false,
			"id": "iXUX-VwIwKWtwN7WzkgGQ",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 40,
			"angle": 0,
			"x": -4707.013706972692,
			"y": -2056.6033988281633,
			"strokeColor": "#1971c2",
			"backgroundColor": "#a5d8ff",
			"width": 39.8870441851177,
			"height": 39.8870441851177,
			"seed": 710795338,
			"groupIds": [
				"T9I4qKjg1hgbPzU5AYyU5"
			],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840095,
			"link": null,
			"locked": false
		},
		{
			"type": "arrow",
			"version": 2609,
			"versionNonce": 1202980502,
			"isDeleted": false,
			"id": "1j_OzzKl01DWWo4yrr6eF",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 30,
			"angle": 0,
			"x": -5328.284718462004,
			"y": -2687.617660233165,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"width": 0,
			"height": 0,
			"seed": 151996170,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840095,
			"link": null,
			"locked": false,
			"startBinding": {
				"elementId": "lJqw5kfX",
				"focus": 0,
				"gap": 1.6428184670076007
			},
			"endBinding": {
				"elementId": "QZhHRgzN",
				"focus": -0.9525125221164579,
				"gap": 1
			},
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": "triangle",
			"points": [
				[
					0,
					0
				],
				[
					0,
					0
				]
			]
		},
		{
			"type": "text",
			"version": 1363,
			"versionNonce": 1946800257,
			"isDeleted": false,
			"id": "i9uJVEtV",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 60,
			"angle": 0,
			"x": -5315.120909163161,
			"y": -2424.0804770000523,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#da77f2",
			"width": 562.5,
			"height": 24,
			"seed": 1113970122,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [
				{
					"id": "X17tBAwdInbl87cf9bC6X",
					"type": "arrow"
				}
			],
			"updated": 1717272345046,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 3,
			"text": "Add killed NPCs back to population every 15mins ",
			"rawText": "Add killed NPCs back to population every 15mins ",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Add killed NPCs back to population every 15mins ",
			"lineHeight": 1.2,
			"baseline": 19
		},
		{
			"type": "arrow",
			"version": 2463,
			"versionNonce": 365418774,
			"isDeleted": false,
			"id": "X17tBAwdInbl87cf9bC6X",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 20,
			"angle": 0,
			"x": -5329.0162700164,
			"y": -2409.3536087712982,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#da77f2",
			"width": 38.30899894349568,
			"height": 0,
			"seed": 394038410,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840095,
			"link": null,
			"locked": false,
			"startBinding": {
				"elementId": "i9uJVEtV",
				"focus": -0.22723901906283575,
				"gap": 13.895360853239254
			},
			"endBinding": null,
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": "triangle",
			"points": [
				[
					0,
					0
				],
				[
					-38.30899894349568,
					0
				]
			]
		},
		{
			"type": "text",
			"version": 2236,
			"versionNonce": 110769167,
			"isDeleted": false,
			"id": "Ik7xI7bp",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 60,
			"angle": 0,
			"x": -5041.854076097399,
			"y": -2253.072557398553,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#da77f2",
			"width": 1160.15625,
			"height": 48,
			"seed": 1846438730,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [
				{
					"id": "GPUUVGcuN4CDzzdVzh64y",
					"type": "arrow"
				},
				{
					"id": "GQr1_NU3bJb6g57Oqi-Dw",
					"type": "arrow"
				}
			],
			"updated": 1717272345047,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 3,
			"text": "When a player killed enemies at these spawn points, those spawn points were removed from the grid, \nafter 15 mins these spawn points will be added back to the grid.",
			"rawText": "When a player killed enemies at these spawn points, those spawn points were removed from the grid, \nafter 15 mins these spawn points will be added back to the grid.",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "When a player killed enemies at these spawn points, those spawn points were removed from the grid, \nafter 15 mins these spawn points will be added back to the grid.",
			"lineHeight": 1.2,
			"baseline": 43
		},
		{
			"type": "arrow",
			"version": 3740,
			"versionNonce": 1105791894,
			"isDeleted": false,
			"id": "GPUUVGcuN4CDzzdVzh64y",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 20,
			"angle": 0,
			"x": -4185.995798544311,
			"y": -2115.408749041808,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#da77f2",
			"width": 0,
			"height": 0,
			"seed": 1014395402,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840095,
			"link": null,
			"locked": false,
			"startBinding": null,
			"endBinding": null,
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": "triangle",
			"points": [
				[
					0,
					0
				],
				[
					0,
					0
				]
			]
		},
		{
			"type": "ellipse",
			"version": 361,
			"versionNonce": 925837526,
			"isDeleted": false,
			"id": "-aRaYV8PNazMITP1v-0Nw",
			"fillStyle": "hachure",
			"strokeWidth": 4,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": -4950.473803628527,
			"y": -1850.3383932944107,
			"strokeColor": "#9c36b5",
			"backgroundColor": "#eebefa",
			"width": 3.6429781875183047,
			"height": 3.6429781875183047,
			"seed": 1974444234,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840095,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 396,
			"versionNonce": 1883217430,
			"isDeleted": false,
			"id": "sf2pQB2curkp4Z6PF5E8D",
			"fillStyle": "hachure",
			"strokeWidth": 4,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": -4932.929218463672,
			"y": -1850.9232127999057,
			"strokeColor": "#9c36b5",
			"backgroundColor": "#eebefa",
			"width": 3.6429781875183047,
			"height": 3.6429781875183047,
			"seed": 1968502666,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840095,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 427,
			"versionNonce": 839871318,
			"isDeleted": false,
			"id": "_WlAxzow03esW_IyJvS-X",
			"fillStyle": "hachure",
			"strokeWidth": 4,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": -4916.5542723098115,
			"y": -1851.5080323054008,
			"strokeColor": "#9c36b5",
			"backgroundColor": "#eebefa",
			"width": 3.6429781875183047,
			"height": 3.6429781875183047,
			"seed": 1805743690,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840095,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 468,
			"versionNonce": 1525911702,
			"isDeleted": false,
			"id": "MazzJQ8AMfPi6l1bFRO3l",
			"fillStyle": "hachure",
			"strokeWidth": 4,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": -4900.764145661444,
			"y": -1850.9232127999057,
			"strokeColor": "#9c36b5",
			"backgroundColor": "#eebefa",
			"width": 3.6429781875183047,
			"height": 3.6429781875183047,
			"seed": 1232084234,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840095,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 522,
			"versionNonce": 916524502,
			"isDeleted": false,
			"id": "pc_aK_fHsiT-hEsptD_ab",
			"fillStyle": "hachure",
			"strokeWidth": 4,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": -4886.1436580240625,
			"y": -1850.9232127999057,
			"strokeColor": "#9c36b5",
			"backgroundColor": "#eebefa",
			"width": 3.6429781875183047,
			"height": 3.6429781875183047,
			"seed": 742124490,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840095,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 546,
			"versionNonce": 1378673430,
			"isDeleted": false,
			"id": "nlxRskc52J3OxYIFaOK_k",
			"fillStyle": "hachure",
			"strokeWidth": 4,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": -4869.183892364708,
			"y": -1852.6776713163908,
			"strokeColor": "#9c36b5",
			"backgroundColor": "#eebefa",
			"width": 3.6429781875183047,
			"height": 3.6429781875183047,
			"seed": 1243603594,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840095,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 566,
			"versionNonce": 1342967894,
			"isDeleted": false,
			"id": "KH5Xx_0EyIZ068FKmwVi0",
			"fillStyle": "hachure",
			"strokeWidth": 4,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": -4852.224126705347,
			"y": -1852.6776713163908,
			"strokeColor": "#9c36b5",
			"backgroundColor": "#eebefa",
			"width": 3.6429781875183047,
			"height": 3.6429781875183047,
			"seed": 1574371658,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840095,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 587,
			"versionNonce": 1007916438,
			"isDeleted": false,
			"id": "YLrAJYT4g9R-jUbUdDZru",
			"fillStyle": "hachure",
			"strokeWidth": 4,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": -4837.603639067973,
			"y": -1853.2624908218859,
			"strokeColor": "#9c36b5",
			"backgroundColor": "#eebefa",
			"width": 3.6429781875183047,
			"height": 3.6429781875183047,
			"seed": 314329098,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840095,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 611,
			"versionNonce": 1601729238,
			"isDeleted": false,
			"id": "xDdSPATLEFaVEXb5TgaZg",
			"fillStyle": "hachure",
			"strokeWidth": 4,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": -4822.398331925098,
			"y": -1854.432129832876,
			"strokeColor": "#9c36b5",
			"backgroundColor": "#eebefa",
			"width": 3.6429781875183047,
			"height": 3.6429781875183047,
			"seed": 1892333258,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840095,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 662,
			"versionNonce": 349153302,
			"isDeleted": false,
			"id": "emwRVVvOXKgOK3wCh9dvB",
			"fillStyle": "hachure",
			"strokeWidth": 4,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": -4806.023385771237,
			"y": -1854.432129832876,
			"strokeColor": "#9c36b5",
			"backgroundColor": "#eebefa",
			"width": 3.6429781875183047,
			"height": 3.6429781875183047,
			"seed": 1218268554,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840095,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 683,
			"versionNonce": 470693206,
			"isDeleted": false,
			"id": "TgwO2hMxjaWgGwg8WqLuN",
			"fillStyle": "hachure",
			"strokeWidth": 4,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": -4793.7421761558435,
			"y": -1854.432129832876,
			"strokeColor": "#9c36b5",
			"backgroundColor": "#eebefa",
			"width": 3.6429781875183047,
			"height": 3.6429781875183047,
			"seed": 527371338,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840095,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 731,
			"versionNonce": 1854478998,
			"isDeleted": false,
			"id": "bWE2K7lKt3AGUe5tK9DX9",
			"fillStyle": "hachure",
			"strokeWidth": 4,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": -4781.460966540442,
			"y": -1855.016949338371,
			"strokeColor": "#9c36b5",
			"backgroundColor": "#eebefa",
			"width": 3.6429781875183047,
			"height": 3.6429781875183047,
			"seed": 454750986,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840095,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 750,
			"versionNonce": 318068694,
			"isDeleted": false,
			"id": "EHmgyuuDxIe3eXM61VASO",
			"fillStyle": "hachure",
			"strokeWidth": 4,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": -4769.179756925048,
			"y": -1856.186588349361,
			"strokeColor": "#9c36b5",
			"backgroundColor": "#eebefa",
			"width": 3.6429781875183047,
			"height": 3.6429781875183047,
			"seed": 1847329226,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840095,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 768,
			"versionNonce": 1902636310,
			"isDeleted": false,
			"id": "iznTAnCRVd0NvJox4aiVX",
			"fillStyle": "hachure",
			"strokeWidth": 4,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": -4754.559269287667,
			"y": -1856.186588349361,
			"strokeColor": "#9c36b5",
			"backgroundColor": "#eebefa",
			"width": 3.6429781875183047,
			"height": 3.6429781875183047,
			"seed": 1133328522,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840095,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 797,
			"versionNonce": 659937878,
			"isDeleted": false,
			"id": "Wci5qPA6AUmeEKnX3zgLe",
			"fillStyle": "hachure",
			"strokeWidth": 4,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": -4739.938781650286,
			"y": -1856.771407854856,
			"strokeColor": "#9c36b5",
			"backgroundColor": "#eebefa",
			"width": 3.6429781875183047,
			"height": 3.6429781875183047,
			"seed": 724145994,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840095,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 825,
			"versionNonce": 1536434070,
			"isDeleted": false,
			"id": "SJ1gAVLammdCK6JVIyKRh",
			"fillStyle": "hachure",
			"strokeWidth": 4,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": -4724.733474507419,
			"y": -1856.771407854856,
			"strokeColor": "#9c36b5",
			"backgroundColor": "#eebefa",
			"width": 3.6429781875183047,
			"height": 3.6429781875183047,
			"seed": 88874506,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840095,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 881,
			"versionNonce": 307739862,
			"isDeleted": false,
			"id": "3fn8waeDIi1-JVa2Ymt3q",
			"fillStyle": "hachure",
			"strokeWidth": 4,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": -4711.8674453865315,
			"y": -1857.356227360351,
			"strokeColor": "#9c36b5",
			"backgroundColor": "#eebefa",
			"width": 3.6429781875183047,
			"height": 3.6429781875183047,
			"seed": 1861209290,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840095,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 914,
			"versionNonce": 20296214,
			"isDeleted": false,
			"id": "eL3zlulHhE6PZIleFN_iU",
			"fillStyle": "hachure",
			"strokeWidth": 4,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": -4697.24695774915,
			"y": -1859.1106858768362,
			"strokeColor": "#9c36b5",
			"backgroundColor": "#eebefa",
			"width": 3.6429781875183047,
			"height": 3.6429781875183047,
			"seed": 766485386,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840095,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 945,
			"versionNonce": 1663237974,
			"isDeleted": false,
			"id": "H8EQ2GCFrZNex6dDBHpXl",
			"fillStyle": "hachure",
			"strokeWidth": 4,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": -4683.211289617262,
			"y": -1859.6955053823312,
			"strokeColor": "#9c36b5",
			"backgroundColor": "#eebefa",
			"width": 3.6429781875183047,
			"height": 3.6429781875183047,
			"seed": 466002506,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840095,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 969,
			"versionNonce": 1282712726,
			"isDeleted": false,
			"id": "o5B9leJPIyUAQq-yORVwI",
			"fillStyle": "hachure",
			"strokeWidth": 4,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": -4669.175621485381,
			"y": -1860.2803248878263,
			"strokeColor": "#9c36b5",
			"backgroundColor": "#eebefa",
			"width": 3.6429781875183047,
			"height": 3.6429781875183047,
			"seed": 336578826,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840095,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 1002,
			"versionNonce": 2128585174,
			"isDeleted": false,
			"id": "01WIL989fFu8nl4-qRmbk",
			"fillStyle": "hachure",
			"strokeWidth": 4,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": -4658.648870386474,
			"y": -1862.0347834043114,
			"strokeColor": "#9c36b5",
			"backgroundColor": "#eebefa",
			"width": 3.6429781875183047,
			"height": 3.6429781875183047,
			"seed": 1577457610,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840095,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 1029,
			"versionNonce": 1031337750,
			"isDeleted": false,
			"id": "M-jmS3sll4wCXsig35rU2",
			"fillStyle": "hachure",
			"strokeWidth": 4,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": -4645.198021760087,
			"y": -1862.0347834043114,
			"strokeColor": "#9c36b5",
			"backgroundColor": "#eebefa",
			"width": 3.6429781875183047,
			"height": 3.6429781875183047,
			"seed": 432311946,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840095,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 1053,
			"versionNonce": 548774998,
			"isDeleted": false,
			"id": "gN2JwPQTZ2ymsShdouvBD",
			"fillStyle": "hachure",
			"strokeWidth": 4,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": -4632.9168121446855,
			"y": -1863.7892419207965,
			"strokeColor": "#9c36b5",
			"backgroundColor": "#eebefa",
			"width": 3.6429781875183047,
			"height": 3.6429781875183047,
			"seed": 738602314,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840095,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 1077,
			"versionNonce": 1785375126,
			"isDeleted": false,
			"id": "0K7a06-qUtAxT_8D03DnY",
			"fillStyle": "hachure",
			"strokeWidth": 4,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": -4620.050783023791,
			"y": -1864.3740614262915,
			"strokeColor": "#9c36b5",
			"backgroundColor": "#eebefa",
			"width": 3.6429781875183047,
			"height": 3.6429781875183047,
			"seed": 707130378,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840095,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 1113,
			"versionNonce": 1506608854,
			"isDeleted": false,
			"id": "QbvSvxE2_9P-kSkhGtXDG",
			"fillStyle": "hachure",
			"strokeWidth": 4,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": -4609.524031924884,
			"y": -1864.9588809317866,
			"strokeColor": "#9c36b5",
			"backgroundColor": "#eebefa",
			"width": 3.6429781875183047,
			"height": 3.6429781875183047,
			"seed": 1176429258,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840095,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 1135,
			"versionNonce": 2138160150,
			"isDeleted": false,
			"id": "Kz7Pm5Pg-jrFLGBGl3TpU",
			"fillStyle": "hachure",
			"strokeWidth": 4,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": -4597.827641814976,
			"y": -1865.5437004372816,
			"strokeColor": "#9c36b5",
			"backgroundColor": "#eebefa",
			"width": 3.6429781875183047,
			"height": 3.6429781875183047,
			"seed": 982251914,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840095,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 397,
			"versionNonce": 290310486,
			"isDeleted": false,
			"id": "PZv-I_lW7NwqUhpmJ4zt7",
			"fillStyle": "hachure",
			"strokeWidth": 4,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": -4962.170193738428,
			"y": -1847.9991152724306,
			"strokeColor": "#9c36b5",
			"backgroundColor": "#eebefa",
			"width": 3.6429781875183047,
			"height": 3.6429781875183047,
			"seed": 916994122,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840095,
			"link": null,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 415,
			"versionNonce": 1052126870,
			"isDeleted": false,
			"id": "DqspYsgsdc9uosI3esWdY",
			"fillStyle": "hachure",
			"strokeWidth": 4,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": -4975.036222859322,
			"y": -1846.8294762614387,
			"strokeColor": "#9c36b5",
			"backgroundColor": "#eebefa",
			"width": 3.6429781875183047,
			"height": 3.6429781875183047,
			"seed": 1246666506,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840095,
			"link": null,
			"locked": false
		},
		{
			"type": "arrow",
			"version": 1439,
			"versionNonce": 73395158,
			"isDeleted": false,
			"id": "GQr1_NU3bJb6g57Oqi-Dw",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 40,
			"angle": 0,
			"x": -5054.526446902892,
			"y": -2227.5996135707464,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#eebefa",
			"width": 98.88315988921386,
			"height": 3.058518179183011,
			"seed": 1375350218,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840095,
			"link": null,
			"locked": false,
			"startBinding": {
				"elementId": "Ik7xI7bp",
				"focus": 0.40201059591875504,
				"gap": 12.672370805492392
			},
			"endBinding": {
				"elementId": "QZhHRgzN",
				"focus": 0.8403174467576245,
				"gap": 8.579687589495734
			},
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": "triangle",
			"points": [
				[
					0,
					0
				],
				[
					-98.88315988921386,
					3.058518179183011
				]
			]
		},
		{
			"type": "arrow",
			"version": 297,
			"versionNonce": 6291734,
			"isDeleted": false,
			"id": "Tgk6NVRm4qDCMPvrd0MH3",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 40,
			"angle": 0,
			"x": -3918.471326719031,
			"y": -2026.1057994531802,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#eebefa",
			"width": 646.3202950113409,
			"height": 8.459342591208042,
			"seed": 1657136266,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717259840095,
			"link": null,
			"locked": false,
			"startBinding": null,
			"endBinding": {
				"elementId": "KmQlLSMuXf1xjqg4YbsWy",
				"focus": -0.02212073515741286,
				"gap": 9.26870040471924
			},
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": "triangle",
			"points": [
				[
					0,
					0
				],
				[
					-646.3202950113409,
					-8.459342591208042
				]
			]
		},
		{
			"type": "text",
			"version": 252,
			"versionNonce": 1851660385,
			"isDeleted": false,
			"id": "8NHn04NW",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 40,
			"angle": 0,
			"x": -3912.1593818145266,
			"y": -2039.9920782430872,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#eebefa",
			"width": 386.71875,
			"height": 24,
			"seed": 913097546,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1717272345047,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 3,
			"text": "Every 15s send loc to NPC_Manager",
			"rawText": "Every 15s send loc to NPC_Manager",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Every 15s send loc to NPC_Manager",
			"lineHeight": 1.2,
			"baseline": 19
		}
	],
	"appState": {
		"theme": "dark",
		"viewBackgroundColor": "#ffffff",
		"currentItemStrokeColor": "#1e1e1e",
		"currentItemBackgroundColor": "transparent",
		"currentItemFillStyle": "solid",
		"currentItemStrokeWidth": 2,
		"currentItemStrokeStyle": "dashed",
		"currentItemRoughness": 1,
		"currentItemOpacity": 100,
		"currentItemFontFamily": 3,
		"currentItemFontSize": 28,
		"currentItemTextAlign": "left",
		"currentItemStartArrowhead": null,
		"currentItemEndArrowhead": "arrow",
		"scrollX": 5858.735981933918,
		"scrollY": 2965.3757154304003,
		"zoom": {
			"value": 0.65
		},
		"currentItemRoundness": "sharp",
		"gridSize": null,
		"gridColor": {
			"Bold": "#C9C9C9FF",
			"Regular": "#EDEDEDFF"
		},
		"currentStrokeOptions": null,
		"previousGridSize": null,
		"frameRendering": {
			"enabled": true,
			"clip": true,
			"name": true,
			"outline": true
		}
	},
	"files": {}
}
```
%%