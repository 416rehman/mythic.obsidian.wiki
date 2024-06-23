---

excalidraw-plugin: parsed
tags: [excalidraw]

---

![[_Networking.svg]]

==⚠  Switch to EXCALIDRAW VIEW in the MORE OPTIONS menu of this document. ⚠==

# Text Elements
FX is NOT replicated (Value exists on owner only / visual effects) ^YvlgCqlk

Server ^kGmaEMYD

Client0 ^UbY0rpKe

FX: 0 ^vj4Q0ZGn

Client tells everyone to activate its proxy's FX. (Multicast) ^47RCT32x

FX: 1 ^vITR1Rd2

Server ^hGCNBjlT

Client ^wZTS5UuO

X: 10 ^tz9yJDHF

X: 10 ^779c0Y04

Ask server to update X (Run On Server RPC) ^zsYre7Vy

X: 11 ^JI24dxlm

X: 11 ^7d8RdS1k

X's value is automatically updated on client
because X is replicated. ^r5l08mbP

No RPC needed ^0UzwuFKE

X is replicated (Server owns X) ^T8PrOxYK

Server ^9ikTGrcr

Client ^p5Fco8md

X: 11 ^7lFh0Qg4

X: 10 ^3CEIOKR9

X: 11 ^F5y0HP7X

Client updated its local copy of X.
X is still 10 on server.
Now the client is out of sync from the server ^mxfKvprh

X: 10 ^GqInsIkf

local X is automatically reset to the actual
value from the server when server updates it. ^sC7VlUr9

X: 15 ^t0n3sVyz

Server updates its X ^DSNDZAYa

Client activated its FX. no one else knows 
and they cant see it. ^oE6how0A

client0.fx = 1 ^CJSdhTfl

client0.fx = 1 ^Gl82ELMY

client0 ^30EbKHJE

client2 ^oPgvjwF9

client0.fx = 1 ^V4zvxCQ0

client1 ^WPcFMCbI

client0 ^PKQQBv68

NEVER have effects replicated. ^UeK5RiiD

NEVER update a replicated value locally ^ll4xyfXs

ALWAYS update a replicated value via RPC ^GH2rUG4Q

CreateItemInstance(ItemDef) ^yt3NkRQb

Inventory is full - fail. ^FqlQ5TqG

If ItemInstance.ItemDef.MaxStackSize > 0
    - Add to existing stack
        - FindSlotsOfItem(ItemDef)
            - Loop through all slots, and return matched slots.
        - Loop through matchedSlots
            - availableSpace = matchedSlot.itemInstance.itemDef.maxStackSize - matchedSlot.itemInstance.quantity;
            - if availableSpace > 0;
            - amountToAdd = min(ItemInstance.quantity, availableSpace)
            - matchedSlot.itemInstance.quantity += amountToAdd;
            - ItemInstance.quantity -= amountToAdd;
    - If ItemInstance.quantity <=0, pickup is complete.
      and remove itemInstance from owner's replicated list.

- Find free slot
    - loop through slots, return first slot where itemInstance == nullptr;
- if slot found, Set itemSlot.itemInstance to ItemInstance and remove itemInstance from owner's replicated list.
- if none free, return fail. ^aRPfWKU2

AddToAnySlot(ItemInstance, Owner) ^hyyxHDDx

Player ^fpnS71hL

LootManager ^JYa583UC

SpawnToWorld(ItemDef, Qty); ^H8pbU3nq

SpawnToInventory(InventoryComp, ItemDef, Qty); ^9quahZEF

SpawnToWorldForPlayer(Player, ItemDef, Qty); ^Wm1USiRh

Item Goes Straight to inventory component.
(If inventory is full, SpawnToWorldForPlayer will be called). ^A28OuO49

Server spawns a non-replicated world-item.
When world-item is picked up, send RPC to LootManager, to call SpawnToInventory for the players inventory. ^8EpYyyVS

Loot Manager spawns a replicated world-item, whoever picks it up, gets the item added to their inventory. ^xGyAvd8N

Inventory B ^A0xNojNT

Inventory A ^pA8AIuQs

If inventoryA's slot is taken, partial transfer
 will be attempted. If it is available, the itemintance 
is set to null on inventoryB's slot. ^YbOOEeQR

SendItem(TargetInventory, SourceSlot, TargetSlot)
    - TargetInventory.AddToAnySlot(SourceSlot.ItemInstance, this)
    - if all sent, set SourceSlot.ItemInstance to nullptr ^7vD7mahz

ReceiveItem(FromInventory, Instance, TargetSlot)
    - If TargetSlot is specified
        - check if slot is free
            - if free, set slots itemInstance.
            - return the quantity added (itemInstance.qty)
        - if not free, return the quantity added (0)
    - else return AddToAnySlot(Instance)
        
 ^TFWzY6xY

Replicated
Inventory ^o1EoCY4I

Client1 ^XL6n2CRi

Server ^aE0GUG5x

Inventory ^sgsmAQ3F

client1 ^Z7kHbrvo

LootManager ^pYW7XIQM

SpawnToWorldForPlayer(Player, ItemInst); ^ON1WaIrt

SpawnToInventory(InventoryComp, ItemInst); ^Q5Ah3YiP

Tell client to spawn a world Item. ^4HdtBrCN

Pickup ^FhJdwqeK

Tell Server I want to pickup this item ^jMUTRiTj

itemInstance ^Nlyi5D7z

WorldItem.ItemInstance is the same as the one here and 
player inventory can store it? Add to Player's inventory ^G4vE3Ngj

SpawnToWorld(ItemInst); ^QLVDBSC8

spawns a replicated worldItem ^XRVTEKOj

CreateItemInstance(ItemDef, Qty) ^pxdRrQDT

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
			"version": 236,
			"versionNonce": 1464415428,
			"isDeleted": false,
			"id": "DTfYoxlfJHQrQOQQ3VtIK",
			"fillStyle": "cross-hatch",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 3726.7308054915757,
			"y": 1838.1113140331804,
			"strokeColor": "#000000",
			"backgroundColor": "#ced4da",
			"width": 776,
			"height": 1240.6666666666674,
			"seed": 1803329988,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"boundElements": [
				{
					"id": "UXbjTLAjL0HhDXlYDP34x",
					"type": "arrow"
				}
			],
			"updated": 1678226063253,
			"link": null,
			"locked": false,
			"customData": {
				"legacyTextWrap": true
			}
		},
		{
			"type": "rectangle",
			"version": 311,
			"versionNonce": 1067340284,
			"isDeleted": false,
			"id": "Q-FfL5pgNTB4B0qAWn9RQ",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 1,
			"opacity": 30,
			"angle": 0,
			"x": -473.8484848484842,
			"y": 159.6403206168834,
			"strokeColor": "#000000",
			"backgroundColor": "#51fb5c",
			"width": 1052.0000000000007,
			"height": 548.0000000000005,
			"seed": 1432298499,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"boundElements": [],
			"updated": 1678225854533,
			"link": null,
			"locked": false
		},
		{
			"type": "rectangle",
			"version": 236,
			"versionNonce": 1302649796,
			"isDeleted": false,
			"id": "GQR77bajeElZ00JolMG1k",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 1,
			"opacity": 30,
			"angle": 0,
			"x": -473.8484848484842,
			"y": -452.35967938311694,
			"strokeColor": "#000000",
			"backgroundColor": "#fa5252",
			"width": 1052.0000000000007,
			"height": 548.0000000000005,
			"seed": 923614051,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"boundElements": [],
			"updated": 1678225854533,
			"link": null,
			"locked": false
		},
		{
			"type": "rectangle",
			"version": 677,
			"versionNonce": 1887089276,
			"isDeleted": false,
			"id": "IcfbiUTUnylm8gbHCvaki",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 1,
			"opacity": 30,
			"angle": 0,
			"x": 704.4372294372307,
			"y": -469.5025365259743,
			"strokeColor": "#000000",
			"backgroundColor": "#fa5252",
			"width": 1128.0000000000007,
			"height": 548.0000000000005,
			"seed": 439890819,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"boundElements": [],
			"updated": 1678225854533,
			"link": null,
			"locked": false
		},
		{
			"type": "freedraw",
			"version": 167,
			"versionNonce": 1872544580,
			"isDeleted": false,
			"id": "uqTgYmSU2ZhFU-dpX8cms",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -371.3409090909091,
			"y": -317.1356534090909,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 70,
			"height": 75,
			"seed": 960272355,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678225854533,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					-1,
					0
				],
				[
					-1,
					-1
				],
				[
					-1,
					-2
				],
				[
					-1,
					-3
				],
				[
					-1,
					-4
				],
				[
					-1,
					-5
				],
				[
					0,
					-6
				],
				[
					1,
					-7
				],
				[
					2,
					-8
				],
				[
					4,
					-8
				],
				[
					6,
					-10
				],
				[
					7,
					-11
				],
				[
					9,
					-11
				],
				[
					12,
					-12
				],
				[
					15,
					-13
				],
				[
					18,
					-14
				],
				[
					22,
					-14
				],
				[
					25,
					-15
				],
				[
					29,
					-15
				],
				[
					33,
					-15
				],
				[
					36,
					-15
				],
				[
					40,
					-13
				],
				[
					42,
					-12
				],
				[
					45,
					-11
				],
				[
					48,
					-8
				],
				[
					50,
					-6
				],
				[
					52,
					-3
				],
				[
					55,
					0
				],
				[
					56,
					3
				],
				[
					58,
					7
				],
				[
					60,
					11
				],
				[
					61,
					15
				],
				[
					62,
					20
				],
				[
					63,
					24
				],
				[
					63,
					28
				],
				[
					63,
					32
				],
				[
					63,
					36
				],
				[
					63,
					39
				],
				[
					61,
					42
				],
				[
					60,
					45
				],
				[
					58,
					48
				],
				[
					56,
					50
				],
				[
					54,
					52
				],
				[
					51,
					54
				],
				[
					48,
					56
				],
				[
					44,
					57
				],
				[
					42,
					58
				],
				[
					39,
					59
				],
				[
					35,
					60
				],
				[
					32,
					60
				],
				[
					29,
					60
				],
				[
					27,
					60
				],
				[
					24,
					60
				],
				[
					21,
					60
				],
				[
					19,
					58
				],
				[
					16,
					57
				],
				[
					13,
					55
				],
				[
					10,
					53
				],
				[
					8,
					50
				],
				[
					5,
					48
				],
				[
					3,
					45
				],
				[
					0,
					42
				],
				[
					-1,
					39
				],
				[
					-2,
					37
				],
				[
					-4,
					34
				],
				[
					-5,
					31
				],
				[
					-5,
					29
				],
				[
					-6,
					26
				],
				[
					-6,
					23
				],
				[
					-6,
					21
				],
				[
					-6,
					18
				],
				[
					-6,
					16
				],
				[
					-6,
					13
				],
				[
					-6,
					11
				],
				[
					-6,
					9
				],
				[
					-6,
					7
				],
				[
					-6,
					5
				],
				[
					-6,
					4
				],
				[
					-6,
					3
				],
				[
					-6,
					2
				],
				[
					-6,
					1
				],
				[
					-6,
					0
				],
				[
					-7,
					-1
				],
				[
					-7,
					-2
				],
				[
					-7,
					-3
				],
				[
					-6,
					-3
				],
				[
					-5,
					-3
				],
				[
					-3,
					-3
				],
				[
					-2,
					-3
				],
				[
					-1,
					-3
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
			"version": 139,
			"versionNonce": 2012676860,
			"isDeleted": false,
			"id": "pXVKiXlrP1A-o8f3d_Zzl",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -342.3409090909091,
			"y": -257.1356534090909,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 78,
			"height": 329,
			"seed": 1514513283,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678225854533,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					5
				],
				[
					0,
					7
				],
				[
					0,
					10
				],
				[
					-1,
					15
				],
				[
					-1,
					20
				],
				[
					-1,
					26
				],
				[
					-1,
					34
				],
				[
					-1,
					41
				],
				[
					-1,
					51
				],
				[
					-1,
					60
				],
				[
					-1,
					70
				],
				[
					-1,
					82
				],
				[
					-2,
					92
				],
				[
					-3,
					103
				],
				[
					-4,
					113
				],
				[
					-5,
					124
				],
				[
					-6,
					135
				],
				[
					-6,
					145
				],
				[
					-6,
					155
				],
				[
					-7,
					164
				],
				[
					-7,
					173
				],
				[
					-7,
					183
				],
				[
					-7,
					191
				],
				[
					-7,
					198
				],
				[
					-6,
					203
				],
				[
					-5,
					209
				],
				[
					-4,
					214
				],
				[
					-4,
					218
				],
				[
					-4,
					222
				],
				[
					-3,
					225
				],
				[
					-3,
					228
				],
				[
					-3,
					231
				],
				[
					-3,
					233
				],
				[
					-3,
					236
				],
				[
					-3,
					237
				],
				[
					-3,
					240
				],
				[
					-3,
					241
				],
				[
					-3,
					243
				],
				[
					-3,
					244
				],
				[
					-3,
					245
				],
				[
					-4,
					245
				],
				[
					-5,
					245
				],
				[
					-7,
					247
				],
				[
					-9,
					250
				],
				[
					-12,
					254
				],
				[
					-16,
					259
				],
				[
					-20,
					265
				],
				[
					-26,
					273
				],
				[
					-32,
					280
				],
				[
					-38,
					286
				],
				[
					-44,
					293
				],
				[
					-50,
					299
				],
				[
					-55,
					305
				],
				[
					-60,
					309
				],
				[
					-63,
					313
				],
				[
					-67,
					316
				],
				[
					-70,
					319
				],
				[
					-72,
					322
				],
				[
					-74,
					324
				],
				[
					-76,
					326
				],
				[
					-77,
					327
				],
				[
					-78,
					328
				],
				[
					-78,
					329
				],
				[
					-78,
					329
				]
			],
			"lastCommittedPoint": null,
			"simulatePressure": true,
			"pressures": []
		},
		{
			"type": "freedraw",
			"version": 102,
			"versionNonce": 1764473540,
			"isDeleted": false,
			"id": "KbmLue5PpPL3lCjtL_0Gk",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -342.3409090909091,
			"y": -11.135653409090878,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 56,
			"height": 70,
			"seed": 2037136163,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678225854533,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					1,
					0
				],
				[
					3,
					1
				],
				[
					4,
					3
				],
				[
					7,
					6
				],
				[
					10,
					10
				],
				[
					12,
					13
				],
				[
					16,
					19
				],
				[
					18,
					23
				],
				[
					21,
					28
				],
				[
					24,
					32
				],
				[
					27,
					37
				],
				[
					29,
					40
				],
				[
					32,
					45
				],
				[
					35,
					48
				],
				[
					38,
					52
				],
				[
					41,
					55
				],
				[
					43,
					58
				],
				[
					46,
					61
				],
				[
					48,
					63
				],
				[
					50,
					65
				],
				[
					52,
					67
				],
				[
					54,
					68
				],
				[
					55,
					69
				],
				[
					56,
					70
				],
				[
					55,
					70
				],
				[
					54,
					69
				],
				[
					54,
					69
				]
			],
			"lastCommittedPoint": null,
			"simulatePressure": true,
			"pressures": []
		},
		{
			"type": "freedraw",
			"version": 107,
			"versionNonce": 1553286012,
			"isDeleted": false,
			"id": "ioVj5CLMNE4wssQjijwx3",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -439.7954545454545,
			"y": -152.135653409091,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 181,
			"height": 11,
			"seed": 320790211,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678225854533,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					1,
					0
				],
				[
					4,
					0
				],
				[
					9,
					0
				],
				[
					16,
					0
				],
				[
					22,
					0
				],
				[
					31,
					0
				],
				[
					43,
					-1
				],
				[
					54,
					-1
				],
				[
					67,
					-2
				],
				[
					80,
					-2
				],
				[
					92,
					-3
				],
				[
					106,
					-4
				],
				[
					120,
					-5
				],
				[
					131,
					-6
				],
				[
					141,
					-7
				],
				[
					152,
					-8
				],
				[
					160,
					-8
				],
				[
					168,
					-10
				],
				[
					173,
					-10
				],
				[
					176,
					-10
				],
				[
					178,
					-11
				],
				[
					179,
					-11
				],
				[
					180,
					-11
				],
				[
					181,
					-11
				],
				[
					181,
					-11
				]
			],
			"lastCommittedPoint": null,
			"simulatePressure": true,
			"pressures": []
		},
		{
			"type": "text",
			"version": 267,
			"versionNonce": 1424998980,
			"isDeleted": false,
			"id": "T8PrOxYK",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -52.61363636363626,
			"y": -535.2265625000002,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 305.41973876953125,
			"height": 25,
			"seed": 594166211,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678225854533,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 1,
			"text": "X is replicated (Server owns X)",
			"rawText": "X is replicated (Server owns X)",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "X is replicated (Server owns X)",
			"lineHeight": 1.25,
			"baseline": 18
		},
		{
			"type": "text",
			"version": 50,
			"versionNonce": 77034492,
			"isDeleted": false,
			"id": "9ikTGrcr",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 392.84090909090946,
			"y": -418.86292613636374,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 61.69993591308594,
			"height": 25,
			"seed": 301731427,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678225854533,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 1,
			"text": "Server",
			"rawText": "Server",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Server",
			"lineHeight": 1.25,
			"baseline": 18
		},
		{
			"type": "text",
			"version": 203,
			"versionNonce": 1237768644,
			"isDeleted": false,
			"id": "p5Fco8md",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -365.34090909090935,
			"y": -398.86292613636374,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 54.099945068359375,
			"height": 25,
			"seed": 147999235,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678225854533,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 1,
			"text": "Client",
			"rawText": "Client",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Client",
			"lineHeight": 1.25,
			"baseline": 18
		},
		{
			"type": "rectangle",
			"version": 422,
			"versionNonce": 1040159868,
			"isDeleted": false,
			"id": "5ox2MxAIqqQa2eBye_kjK",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 376.4772727272732,
			"y": -375.3174715909092,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 152.72727272727275,
			"height": 413.2727272727277,
			"seed": 748687779,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"boundElements": [
				{
					"id": "EHXO_FmAmMqUZ-wnkNZi_",
					"type": "arrow"
				}
			],
			"updated": 1678225854533,
			"link": null,
			"locked": false,
			"customData": {
				"legacyTextWrap": true
			}
		},
		{
			"type": "text",
			"version": 117,
			"versionNonce": 1389297988,
			"isDeleted": false,
			"id": "GqInsIkf",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 383.7500000000002,
			"y": -349.7720170454546,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 131.31883239746094,
			"height": 71.40151515151506,
			"seed": 676224195,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [
				{
					"id": "lD0Bad6CrSSzy886qd4rH",
					"type": "arrow"
				}
			],
			"updated": 1678225854533,
			"link": null,
			"locked": false,
			"customData": {
				"legacyTextWrap": true
			},
			"fontSize": 57.12121212121205,
			"fontFamily": 1,
			"text": "X: 10",
			"rawText": "X: 10",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "X: 10",
			"lineHeight": 1.25,
			"baseline": 50
		},
		{
			"type": "text",
			"version": 215,
			"versionNonce": 1183819004,
			"isDeleted": false,
			"id": "3CEIOKR9",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -254.43181818181847,
			"y": -349.7720170454546,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 131.31883239746094,
			"height": 71.40151515151506,
			"seed": 369902819,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678225854533,
			"link": null,
			"locked": false,
			"fontSize": 57.12121212121205,
			"fontFamily": 1,
			"text": "X: 10",
			"rawText": "X: 10",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "X: 10",
			"lineHeight": 1.25,
			"baseline": 50
		},
		{
			"type": "text",
			"version": 261,
			"versionNonce": 1734752452,
			"isDeleted": false,
			"id": "t0n3sVyz",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -236.25000000000023,
			"y": -186.13565340909088,
			"strokeColor": "#a61e4d",
			"backgroundColor": "transparent",
			"width": 127.3204345703125,
			"height": 71.40151515151506,
			"seed": 11261517,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678225854533,
			"link": null,
			"locked": false,
			"fontSize": 57.12121212121205,
			"fontFamily": 1,
			"text": "X: 15",
			"rawText": "X: 15",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "X: 15",
			"lineHeight": 1.25,
			"baseline": 50
		},
		{
			"type": "arrow",
			"version": 118,
			"versionNonce": 1405724028,
			"isDeleted": false,
			"id": "Jyu8XH0yjSiUW8LMaUEMZ",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -207.08614125294739,
			"y": -273.49928977272725,
			"strokeColor": "#a61e4d",
			"backgroundColor": "transparent",
			"width": 3.0060629751644967,
			"height": 78.18181818181824,
			"seed": 2113185827,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 2
			},
			"boundElements": [],
			"updated": 1678225854533,
			"link": null,
			"locked": false,
			"startBinding": {
				"focus": 0.31923819730227315,
				"gap": 4.871212121212324,
				"elementId": "3CEIOKR9"
			},
			"endBinding": {
				"focus": -0.37409164843508397,
				"gap": 9.181818181818137,
				"elementId": "W7DPbEkX"
			},
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"points": [
				[
					0,
					0
				],
				[
					3.0060629751644967,
					78.18181818181824
				]
			]
		},
		{
			"type": "text",
			"version": 163,
			"versionNonce": 1663729732,
			"isDeleted": false,
			"id": "mxfKvprh",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -96.25,
			"y": -169.7720170454545,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 453.49957275390625,
			"height": 75,
			"seed": 638692291,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678225854533,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 1,
			"text": "Client updated its local copy of X.\nX is still 10 on server.\nNow the client is out of sync from the server",
			"rawText": "Client updated its local copy of X.\nX is still 10 on server.\nNow the client is out of sync from the server",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Client updated its local copy of X.\nX is still 10 on server.\nNow the client is out of sync from the server",
			"lineHeight": 1.25,
			"baseline": 68
		},
		{
			"type": "freedraw",
			"version": 251,
			"versionNonce": 451909116,
			"isDeleted": false,
			"id": "2ynjsgIjIx1cNnq737RTO",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -371.3409090909091,
			"y": 295.5916193181823,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 70,
			"height": 75,
			"seed": 540346883,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678225854533,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					-1,
					0
				],
				[
					-1,
					-1
				],
				[
					-1,
					-2
				],
				[
					-1,
					-3
				],
				[
					-1,
					-4
				],
				[
					-1,
					-5
				],
				[
					0,
					-6
				],
				[
					1,
					-7
				],
				[
					2,
					-8
				],
				[
					4,
					-8
				],
				[
					6,
					-10
				],
				[
					7,
					-11
				],
				[
					9,
					-11
				],
				[
					12,
					-12
				],
				[
					15,
					-13
				],
				[
					18,
					-14
				],
				[
					22,
					-14
				],
				[
					25,
					-15
				],
				[
					29,
					-15
				],
				[
					33,
					-15
				],
				[
					36,
					-15
				],
				[
					40,
					-13
				],
				[
					42,
					-12
				],
				[
					45,
					-11
				],
				[
					48,
					-8
				],
				[
					50,
					-6
				],
				[
					52,
					-3
				],
				[
					55,
					0
				],
				[
					56,
					3
				],
				[
					58,
					7
				],
				[
					60,
					11
				],
				[
					61,
					15
				],
				[
					62,
					20
				],
				[
					63,
					24
				],
				[
					63,
					28
				],
				[
					63,
					32
				],
				[
					63,
					36
				],
				[
					63,
					39
				],
				[
					61,
					42
				],
				[
					60,
					45
				],
				[
					58,
					48
				],
				[
					56,
					50
				],
				[
					54,
					52
				],
				[
					51,
					54
				],
				[
					48,
					56
				],
				[
					44,
					57
				],
				[
					42,
					58
				],
				[
					39,
					59
				],
				[
					35,
					60
				],
				[
					32,
					60
				],
				[
					29,
					60
				],
				[
					27,
					60
				],
				[
					24,
					60
				],
				[
					21,
					60
				],
				[
					19,
					58
				],
				[
					16,
					57
				],
				[
					13,
					55
				],
				[
					10,
					53
				],
				[
					8,
					50
				],
				[
					5,
					48
				],
				[
					3,
					45
				],
				[
					0,
					42
				],
				[
					-1,
					39
				],
				[
					-2,
					37
				],
				[
					-4,
					34
				],
				[
					-5,
					31
				],
				[
					-5,
					29
				],
				[
					-6,
					26
				],
				[
					-6,
					23
				],
				[
					-6,
					21
				],
				[
					-6,
					18
				],
				[
					-6,
					16
				],
				[
					-6,
					13
				],
				[
					-6,
					11
				],
				[
					-6,
					9
				],
				[
					-6,
					7
				],
				[
					-6,
					5
				],
				[
					-6,
					4
				],
				[
					-6,
					3
				],
				[
					-6,
					2
				],
				[
					-6,
					1
				],
				[
					-6,
					0
				],
				[
					-7,
					-1
				],
				[
					-7,
					-2
				],
				[
					-7,
					-3
				],
				[
					-6,
					-3
				],
				[
					-5,
					-3
				],
				[
					-3,
					-3
				],
				[
					-2,
					-3
				],
				[
					-1,
					-3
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
			"version": 223,
			"versionNonce": 2113525700,
			"isDeleted": false,
			"id": "DU0_-zoJpdqclfr5Q4asR",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -342.3409090909091,
			"y": 355.5916193181823,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 78,
			"height": 329,
			"seed": 1235931555,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678225854533,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					5
				],
				[
					0,
					7
				],
				[
					0,
					10
				],
				[
					-1,
					15
				],
				[
					-1,
					20
				],
				[
					-1,
					26
				],
				[
					-1,
					34
				],
				[
					-1,
					41
				],
				[
					-1,
					51
				],
				[
					-1,
					60
				],
				[
					-1,
					70
				],
				[
					-1,
					82
				],
				[
					-2,
					92
				],
				[
					-3,
					103
				],
				[
					-4,
					113
				],
				[
					-5,
					124
				],
				[
					-6,
					135
				],
				[
					-6,
					145
				],
				[
					-6,
					155
				],
				[
					-7,
					164
				],
				[
					-7,
					173
				],
				[
					-7,
					183
				],
				[
					-7,
					191
				],
				[
					-7,
					198
				],
				[
					-6,
					203
				],
				[
					-5,
					209
				],
				[
					-4,
					214
				],
				[
					-4,
					218
				],
				[
					-4,
					222
				],
				[
					-3,
					225
				],
				[
					-3,
					228
				],
				[
					-3,
					231
				],
				[
					-3,
					233
				],
				[
					-3,
					236
				],
				[
					-3,
					237
				],
				[
					-3,
					240
				],
				[
					-3,
					241
				],
				[
					-3,
					243
				],
				[
					-3,
					244
				],
				[
					-3,
					245
				],
				[
					-4,
					245
				],
				[
					-5,
					245
				],
				[
					-7,
					247
				],
				[
					-9,
					250
				],
				[
					-12,
					254
				],
				[
					-16,
					259
				],
				[
					-20,
					265
				],
				[
					-26,
					273
				],
				[
					-32,
					280
				],
				[
					-38,
					286
				],
				[
					-44,
					293
				],
				[
					-50,
					299
				],
				[
					-55,
					305
				],
				[
					-60,
					309
				],
				[
					-63,
					313
				],
				[
					-67,
					316
				],
				[
					-70,
					319
				],
				[
					-72,
					322
				],
				[
					-74,
					324
				],
				[
					-76,
					326
				],
				[
					-77,
					327
				],
				[
					-78,
					328
				],
				[
					-78,
					329
				],
				[
					-78,
					329
				]
			],
			"lastCommittedPoint": null,
			"simulatePressure": true,
			"pressures": []
		},
		{
			"type": "freedraw",
			"version": 186,
			"versionNonce": 1493399164,
			"isDeleted": false,
			"id": "raUzM925dr32KxQMCrDzG",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -342.3409090909091,
			"y": 601.5916193181823,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 56,
			"height": 70,
			"seed": 1011262787,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678225854533,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					1,
					0
				],
				[
					3,
					1
				],
				[
					4,
					3
				],
				[
					7,
					6
				],
				[
					10,
					10
				],
				[
					12,
					13
				],
				[
					16,
					19
				],
				[
					18,
					23
				],
				[
					21,
					28
				],
				[
					24,
					32
				],
				[
					27,
					37
				],
				[
					29,
					40
				],
				[
					32,
					45
				],
				[
					35,
					48
				],
				[
					38,
					52
				],
				[
					41,
					55
				],
				[
					43,
					58
				],
				[
					46,
					61
				],
				[
					48,
					63
				],
				[
					50,
					65
				],
				[
					52,
					67
				],
				[
					54,
					68
				],
				[
					55,
					69
				],
				[
					56,
					70
				],
				[
					55,
					70
				],
				[
					54,
					69
				],
				[
					54,
					69
				]
			],
			"lastCommittedPoint": null,
			"simulatePressure": true,
			"pressures": []
		},
		{
			"type": "freedraw",
			"version": 191,
			"versionNonce": 1139949380,
			"isDeleted": false,
			"id": "nnKGmpt19PFpW_DeHGp6b",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -439.7954545454545,
			"y": 460.5916193181822,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 181,
			"height": 11,
			"seed": 2137457891,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678225854533,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					1,
					0
				],
				[
					4,
					0
				],
				[
					9,
					0
				],
				[
					16,
					0
				],
				[
					22,
					0
				],
				[
					31,
					0
				],
				[
					43,
					-1
				],
				[
					54,
					-1
				],
				[
					67,
					-2
				],
				[
					80,
					-2
				],
				[
					92,
					-3
				],
				[
					106,
					-4
				],
				[
					120,
					-5
				],
				[
					131,
					-6
				],
				[
					141,
					-7
				],
				[
					152,
					-8
				],
				[
					160,
					-8
				],
				[
					168,
					-10
				],
				[
					173,
					-10
				],
				[
					176,
					-10
				],
				[
					178,
					-11
				],
				[
					179,
					-11
				],
				[
					180,
					-11
				],
				[
					181,
					-11
				],
				[
					181,
					-11
				]
			],
			"lastCommittedPoint": null,
			"simulatePressure": true,
			"pressures": []
		},
		{
			"type": "text",
			"version": 134,
			"versionNonce": 1523009276,
			"isDeleted": false,
			"id": "hGCNBjlT",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 392.84090909090946,
			"y": 193.86434659090946,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 61.69993591308594,
			"height": 25,
			"seed": 714764419,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678225854533,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 1,
			"text": "Server",
			"rawText": "Server",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Server",
			"lineHeight": 1.25,
			"baseline": 18
		},
		{
			"type": "text",
			"version": 287,
			"versionNonce": 225556164,
			"isDeleted": false,
			"id": "wZTS5UuO",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -365.34090909090935,
			"y": 213.86434659090946,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 54.099945068359375,
			"height": 25,
			"seed": 1604282403,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678225854533,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 1,
			"text": "Client",
			"rawText": "Client",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Client",
			"lineHeight": 1.25,
			"baseline": 18
		},
		{
			"type": "rectangle",
			"version": 520,
			"versionNonce": 79497084,
			"isDeleted": false,
			"id": "NEAKCl7jHfB9Uf75QBKoO",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 376.4772727272732,
			"y": 237.40980113636402,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 152.72727272727275,
			"height": 258.18181818181847,
			"seed": 73690051,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"boundElements": [],
			"updated": 1678225854533,
			"link": null,
			"locked": false
		},
		{
			"type": "text",
			"version": 198,
			"versionNonce": 1997946436,
			"isDeleted": false,
			"id": "tz9yJDHF",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 383.7500000000002,
			"y": 262.9552556818186,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 131.31883239746094,
			"height": 71.40151515151506,
			"seed": 1023933283,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678225854533,
			"link": null,
			"locked": false,
			"fontSize": 57.12121212121205,
			"fontFamily": 1,
			"text": "X: 10",
			"rawText": "X: 10",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "X: 10",
			"lineHeight": 1.25,
			"baseline": 50
		},
		{
			"type": "text",
			"version": 300,
			"versionNonce": 1529264124,
			"isDeleted": false,
			"id": "779c0Y04",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -254.43181818181847,
			"y": 262.9552556818186,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 131.31883239746094,
			"height": 71.40151515151506,
			"seed": 634951427,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678225854533,
			"link": null,
			"locked": false,
			"fontSize": 57.12121212121205,
			"fontFamily": 1,
			"text": "X: 10",
			"rawText": "X: 10",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "X: 10",
			"lineHeight": 1.25,
			"baseline": 50
		},
		{
			"type": "arrow",
			"version": 1169,
			"versionNonce": 1505613252,
			"isDeleted": false,
			"id": "Xi4vTjFuW8xsxVsZ0P6uq",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -232.1792765278828,
			"y": 386.43377881398123,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 589.0765495856697,
			"height": 10.961140388866852,
			"seed": 1297399459,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 2
			},
			"boundElements": [],
			"updated": 1678225854533,
			"link": null,
			"locked": false,
			"startBinding": null,
			"endBinding": {
				"focus": -0.055065302483272134,
				"gap": 19.579999669486313,
				"elementId": "NEAKCl7jHfB9Uf75QBKoO"
			},
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"points": [
				[
					0,
					0
				],
				[
					589.0765495856697,
					-10.961140388866852
				]
			]
		},
		{
			"type": "text",
			"version": 147,
			"versionNonce": 168188028,
			"isDeleted": false,
			"id": "zsYre7Vy",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -103.52272727272714,
			"y": 337.5007102272733,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 451.1796875,
			"height": 25,
			"seed": 1848308291,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678225854533,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 1,
			"text": "Ask server to update X (Run On Server RPC)",
			"rawText": "Ask server to update X (Run On Server RPC)",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Ask server to update X (Run On Server RPC)",
			"lineHeight": 1.25,
			"baseline": 18
		},
		{
			"type": "text",
			"version": 393,
			"versionNonce": 1116110148,
			"isDeleted": false,
			"id": "JI24dxlm",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 394.6590909090912,
			"y": 386.5916193181823,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 107.49978637695312,
			"height": 71.40151515151506,
			"seed": 1765388771,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678225854534,
			"link": null,
			"locked": false,
			"fontSize": 57.12121212121205,
			"fontFamily": 1,
			"text": "X: 11",
			"rawText": "X: 11",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "X: 11",
			"lineHeight": 1.25,
			"baseline": 50
		},
		{
			"type": "text",
			"version": 514,
			"versionNonce": 1830676732,
			"isDeleted": false,
			"id": "7d8RdS1k",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -241.5909090909089,
			"y": 444.0916193181823,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 107.49978637695312,
			"height": 71.40151515151506,
			"seed": 2140110211,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678225854534,
			"link": null,
			"locked": false,
			"fontSize": 57.12121212121205,
			"fontFamily": 1,
			"text": "X: 11",
			"rawText": "X: 11",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "X: 11",
			"lineHeight": 1.25,
			"baseline": 50
		},
		{
			"type": "arrow",
			"version": 167,
			"versionNonce": 1791898820,
			"isDeleted": false,
			"id": "ff-9tXajcDfu44IoO6fJs",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 371.9015151515159,
			"y": 485.64032061688374,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 488.7500000000001,
			"height": 5,
			"seed": 1282069795,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 2
			},
			"boundElements": [],
			"updated": 1678225854534,
			"link": null,
			"locked": false,
			"startBinding": {
				"focus": -0.910985232110675,
				"gap": 4.5757575757572795,
				"elementId": "NEAKCl7jHfB9Uf75QBKoO"
			},
			"endBinding": {
				"focus": 0.3080240560130073,
				"gap": 14.742424242424704,
				"elementId": "7d8RdS1k"
			},
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"points": [
				[
					0,
					0
				],
				[
					-488.7500000000001,
					5
				]
			]
		},
		{
			"type": "text",
			"version": 247,
			"versionNonce": 401566076,
			"isDeleted": false,
			"id": "r5l08mbP",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -80.59848484848419,
			"y": 422.89032061688374,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 438.0196533203125,
			"height": 50,
			"seed": 2134522051,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678225854534,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 1,
			"text": "X's value is automatically updated on client\nbecause X is replicated.",
			"rawText": "X's value is automatically updated on client\nbecause X is replicated.",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "X's value is automatically updated on client\nbecause X is replicated.",
			"lineHeight": 1.25,
			"baseline": 43
		},
		{
			"type": "text",
			"version": 99,
			"versionNonce": 808647748,
			"isDeleted": false,
			"id": "0UzwuFKE",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -68.09848484848419,
			"y": 495.39032061688374,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 148.53988647460938,
			"height": 25,
			"seed": 1436297315,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678225854534,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 1,
			"text": "No RPC needed",
			"rawText": "No RPC needed",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "No RPC needed",
			"lineHeight": 1.25,
			"baseline": 18
		},
		{
			"type": "text",
			"version": 547,
			"versionNonce": 1572657660,
			"isDeleted": false,
			"id": "YvlgCqlk",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 923.6720779220784,
			"y": -554.3694196428576,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 660.87939453125,
			"height": 25,
			"seed": 1964518189,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678225854534,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 1,
			"text": "FX is NOT replicated (Value exists on owner only / visual effects)",
			"rawText": "FX is NOT replicated (Value exists on owner only / visual effects)",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "FX is NOT replicated (Value exists on owner only / visual effects)",
			"lineHeight": 1.25,
			"baseline": 18
		},
		{
			"type": "freedraw",
			"version": 521,
			"versionNonce": 210949060,
			"isDeleted": false,
			"id": "fJRcnjYvAGjlENyfz9-b-",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 822.9448051948058,
			"y": -334.2785105519482,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 70,
			"height": 75,
			"seed": 1109006925,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678225854534,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					-1,
					0
				],
				[
					-1,
					-1
				],
				[
					-1,
					-2
				],
				[
					-1,
					-3
				],
				[
					-1,
					-4
				],
				[
					-1,
					-5
				],
				[
					0,
					-6
				],
				[
					1,
					-7
				],
				[
					2,
					-8
				],
				[
					4,
					-8
				],
				[
					6,
					-10
				],
				[
					7,
					-11
				],
				[
					9,
					-11
				],
				[
					12,
					-12
				],
				[
					15,
					-13
				],
				[
					18,
					-14
				],
				[
					22,
					-14
				],
				[
					25,
					-15
				],
				[
					29,
					-15
				],
				[
					33,
					-15
				],
				[
					36,
					-15
				],
				[
					40,
					-13
				],
				[
					42,
					-12
				],
				[
					45,
					-11
				],
				[
					48,
					-8
				],
				[
					50,
					-6
				],
				[
					52,
					-3
				],
				[
					55,
					0
				],
				[
					56,
					3
				],
				[
					58,
					7
				],
				[
					60,
					11
				],
				[
					61,
					15
				],
				[
					62,
					20
				],
				[
					63,
					24
				],
				[
					63,
					28
				],
				[
					63,
					32
				],
				[
					63,
					36
				],
				[
					63,
					39
				],
				[
					61,
					42
				],
				[
					60,
					45
				],
				[
					58,
					48
				],
				[
					56,
					50
				],
				[
					54,
					52
				],
				[
					51,
					54
				],
				[
					48,
					56
				],
				[
					44,
					57
				],
				[
					42,
					58
				],
				[
					39,
					59
				],
				[
					35,
					60
				],
				[
					32,
					60
				],
				[
					29,
					60
				],
				[
					27,
					60
				],
				[
					24,
					60
				],
				[
					21,
					60
				],
				[
					19,
					58
				],
				[
					16,
					57
				],
				[
					13,
					55
				],
				[
					10,
					53
				],
				[
					8,
					50
				],
				[
					5,
					48
				],
				[
					3,
					45
				],
				[
					0,
					42
				],
				[
					-1,
					39
				],
				[
					-2,
					37
				],
				[
					-4,
					34
				],
				[
					-5,
					31
				],
				[
					-5,
					29
				],
				[
					-6,
					26
				],
				[
					-6,
					23
				],
				[
					-6,
					21
				],
				[
					-6,
					18
				],
				[
					-6,
					16
				],
				[
					-6,
					13
				],
				[
					-6,
					11
				],
				[
					-6,
					9
				],
				[
					-6,
					7
				],
				[
					-6,
					5
				],
				[
					-6,
					4
				],
				[
					-6,
					3
				],
				[
					-6,
					2
				],
				[
					-6,
					1
				],
				[
					-6,
					0
				],
				[
					-7,
					-1
				],
				[
					-7,
					-2
				],
				[
					-7,
					-3
				],
				[
					-6,
					-3
				],
				[
					-5,
					-3
				],
				[
					-3,
					-3
				],
				[
					-2,
					-3
				],
				[
					-1,
					-3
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
			"version": 392,
			"versionNonce": 1502100092,
			"isDeleted": false,
			"id": "XFU-6G7B50eyAX5z65SPE",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 851.9448051948058,
			"y": -274.2785105519482,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 78,
			"height": 329,
			"seed": 836454573,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678225854534,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					5
				],
				[
					0,
					7
				],
				[
					0,
					10
				],
				[
					-1,
					15
				],
				[
					-1,
					20
				],
				[
					-1,
					26
				],
				[
					-1,
					34
				],
				[
					-1,
					41
				],
				[
					-1,
					51
				],
				[
					-1,
					60
				],
				[
					-1,
					70
				],
				[
					-1,
					82
				],
				[
					-2,
					92
				],
				[
					-3,
					103
				],
				[
					-4,
					113
				],
				[
					-5,
					124
				],
				[
					-6,
					135
				],
				[
					-6,
					145
				],
				[
					-6,
					155
				],
				[
					-7,
					164
				],
				[
					-7,
					173
				],
				[
					-7,
					183
				],
				[
					-7,
					191
				],
				[
					-7,
					198
				],
				[
					-6,
					203
				],
				[
					-5,
					209
				],
				[
					-4,
					214
				],
				[
					-4,
					218
				],
				[
					-4,
					222
				],
				[
					-3,
					225
				],
				[
					-3,
					228
				],
				[
					-3,
					231
				],
				[
					-3,
					233
				],
				[
					-3,
					236
				],
				[
					-3,
					237
				],
				[
					-3,
					240
				],
				[
					-3,
					241
				],
				[
					-3,
					243
				],
				[
					-3,
					244
				],
				[
					-3,
					245
				],
				[
					-4,
					245
				],
				[
					-5,
					245
				],
				[
					-7,
					247
				],
				[
					-9,
					250
				],
				[
					-12,
					254
				],
				[
					-16,
					259
				],
				[
					-20,
					265
				],
				[
					-26,
					273
				],
				[
					-32,
					280
				],
				[
					-38,
					286
				],
				[
					-44,
					293
				],
				[
					-50,
					299
				],
				[
					-55,
					305
				],
				[
					-60,
					309
				],
				[
					-63,
					313
				],
				[
					-67,
					316
				],
				[
					-70,
					319
				],
				[
					-72,
					322
				],
				[
					-74,
					324
				],
				[
					-76,
					326
				],
				[
					-77,
					327
				],
				[
					-78,
					328
				],
				[
					-78,
					329
				],
				[
					-78,
					329
				]
			],
			"lastCommittedPoint": null,
			"simulatePressure": true,
			"pressures": []
		},
		{
			"type": "freedraw",
			"version": 456,
			"versionNonce": 235649860,
			"isDeleted": false,
			"id": "0R9RB3RvUirZPreLzlLml",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 851.9448051948058,
			"y": -28.278510551948216,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 56,
			"height": 70,
			"seed": 1109895949,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678225854534,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					1,
					0
				],
				[
					3,
					1
				],
				[
					4,
					3
				],
				[
					7,
					6
				],
				[
					10,
					10
				],
				[
					12,
					13
				],
				[
					16,
					19
				],
				[
					18,
					23
				],
				[
					21,
					28
				],
				[
					24,
					32
				],
				[
					27,
					37
				],
				[
					29,
					40
				],
				[
					32,
					45
				],
				[
					35,
					48
				],
				[
					38,
					52
				],
				[
					41,
					55
				],
				[
					43,
					58
				],
				[
					46,
					61
				],
				[
					48,
					63
				],
				[
					50,
					65
				],
				[
					52,
					67
				],
				[
					54,
					68
				],
				[
					55,
					69
				],
				[
					56,
					70
				],
				[
					55,
					70
				],
				[
					54,
					69
				],
				[
					54,
					69
				]
			],
			"lastCommittedPoint": null,
			"simulatePressure": true,
			"pressures": []
		},
		{
			"type": "freedraw",
			"version": 461,
			"versionNonce": 1980992252,
			"isDeleted": false,
			"id": "9GsgtLn2V0dsCsxu63Nhq",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 754.4902597402604,
			"y": -169.27851055194833,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 181,
			"height": 11,
			"seed": 595116397,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678225854534,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					1,
					0
				],
				[
					4,
					0
				],
				[
					9,
					0
				],
				[
					16,
					0
				],
				[
					22,
					0
				],
				[
					31,
					0
				],
				[
					43,
					-1
				],
				[
					54,
					-1
				],
				[
					67,
					-2
				],
				[
					80,
					-2
				],
				[
					92,
					-3
				],
				[
					106,
					-4
				],
				[
					120,
					-5
				],
				[
					131,
					-6
				],
				[
					141,
					-7
				],
				[
					152,
					-8
				],
				[
					160,
					-8
				],
				[
					168,
					-10
				],
				[
					173,
					-10
				],
				[
					176,
					-10
				],
				[
					178,
					-11
				],
				[
					179,
					-11
				],
				[
					180,
					-11
				],
				[
					181,
					-11
				],
				[
					181,
					-11
				]
			],
			"lastCommittedPoint": null,
			"simulatePressure": true,
			"pressures": []
		},
		{
			"type": "text",
			"version": 301,
			"versionNonce": 1325118148,
			"isDeleted": false,
			"id": "kGmaEMYD",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 1587.1266233766246,
			"y": -436.0057832792211,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 61.69993591308594,
			"height": 25,
			"seed": 269279555,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678225854534,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 1,
			"text": "Server",
			"rawText": "Server",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Server",
			"lineHeight": 1.25,
			"baseline": 18
		},
		{
			"type": "text",
			"version": 455,
			"versionNonce": 1977666428,
			"isDeleted": false,
			"id": "UbY0rpKe",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 828.9448051948056,
			"y": -416.0057832792211,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 67.85993957519531,
			"height": 25,
			"seed": 1996865763,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678225854534,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 1,
			"text": "Client0",
			"rawText": "Client0",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Client0",
			"lineHeight": 1.25,
			"baseline": 18
		},
		{
			"type": "rectangle",
			"version": 749,
			"versionNonce": 1845541444,
			"isDeleted": false,
			"id": "9MmUbwE3TS2qTW3lb-s_K",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 1600.762987012988,
			"y": -392.4603287337665,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 216.7272727272728,
			"height": 431.2727272727277,
			"seed": 922856579,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"boundElements": [
				{
					"id": "TpTGwHBa0lh8Srj173AfF",
					"type": "arrow"
				},
				{
					"id": "oeNZ8dRN8zsM_ChGFIWFi",
					"type": "arrow"
				}
			],
			"updated": 1678225854534,
			"link": null,
			"locked": false,
			"customData": {
				"legacyTextWrap": true
			}
		},
		{
			"type": "text",
			"version": 492,
			"versionNonce": 2066873340,
			"isDeleted": false,
			"id": "vj4Q0ZGn",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 939.8538961038964,
			"y": -366.91487418831196,
			"strokeColor": "#c92a2a",
			"backgroundColor": "transparent",
			"width": 148.62620544433594,
			"height": 71.40151515151506,
			"seed": 1428989891,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [
				{
					"id": "E56VFh6W8gybBJGJYYPmV",
					"type": "arrow"
				}
			],
			"updated": 1678225854534,
			"link": null,
			"locked": false,
			"customData": {
				"legacyTextWrap": true
			},
			"fontSize": 57.12121212121205,
			"fontFamily": 1,
			"text": "FX: 0",
			"rawText": "FX: 0",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "FX: 0",
			"lineHeight": 1.25,
			"baseline": 50
		},
		{
			"type": "text",
			"version": 514,
			"versionNonce": 100192708,
			"isDeleted": false,
			"id": "vITR1Rd2",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 958.0357142857147,
			"y": -203.27851055194822,
			"strokeColor": "#c92a2a",
			"backgroundColor": "transparent",
			"width": 124.80715942382812,
			"height": 71.40151515151506,
			"seed": 142733731,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [
				{
					"id": "E56VFh6W8gybBJGJYYPmV",
					"type": "arrow"
				},
				{
					"id": "NdLx36vUswCUiCtne3cSd",
					"type": "arrow"
				}
			],
			"updated": 1678225854534,
			"link": null,
			"locked": false,
			"customData": {
				"legacyTextWrap": true
			},
			"fontSize": 57.12121212121205,
			"fontFamily": 1,
			"text": "FX: 1",
			"rawText": "FX: 1",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "FX: 1",
			"lineHeight": 1.25,
			"baseline": 50
		},
		{
			"type": "arrow",
			"version": 703,
			"versionNonce": 269032572,
			"isDeleted": false,
			"id": "E56VFh6W8gybBJGJYYPmV",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 992.6355496713591,
			"y": -290.0436620670996,
			"strokeColor": "#c92a2a",
			"backgroundColor": "transparent",
			"width": 2.9302343823351293,
			"height": 77.58333333333326,
			"seed": 1447242957,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 2
			},
			"boundElements": [],
			"updated": 1678225854534,
			"link": null,
			"locked": false,
			"startBinding": {
				"elementId": "vj4Q0ZGn",
				"focus": 0.31566623714751124,
				"gap": 4.871212121212352
			},
			"endBinding": {
				"elementId": "vITR1Rd2",
				"focus": -0.37409164843508746,
				"gap": 9.18181818181813
			},
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"points": [
				[
					0,
					0
				],
				[
					2.9302343823351293,
					77.58333333333326
				]
			]
		},
		{
			"type": "text",
			"version": 594,
			"versionNonce": 637663556,
			"isDeleted": false,
			"id": "oE6how0A",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 1100.035714285715,
			"y": -186.91487418831184,
			"strokeColor": "#c92a2a",
			"backgroundColor": "transparent",
			"width": 429.0196533203125,
			"height": 50,
			"seed": 1670039171,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678225854534,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 1,
			"text": "Client activated its FX. no one else knows \nand they cant see it.",
			"rawText": "Client activated its FX. no one else knows \nand they cant see it.",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Client activated its FX. no one else knows \nand they cant see it.",
			"lineHeight": 1.25,
			"baseline": 43
		},
		{
			"type": "text",
			"version": 230,
			"versionNonce": 774384892,
			"isDeleted": false,
			"id": "7lFh0Qg4",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 387.7500000000002,
			"y": -99.77201704545439,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 107.49978637695312,
			"height": 71.40151515151506,
			"seed": 244573507,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [
				{
					"id": "lD0Bad6CrSSzy886qd4rH",
					"type": "arrow"
				}
			],
			"updated": 1678225854534,
			"link": null,
			"locked": false,
			"customData": {
				"legacyTextWrap": true
			},
			"fontSize": 57.12121212121205,
			"fontFamily": 1,
			"text": "X: 11",
			"rawText": "X: 11",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "X: 11",
			"lineHeight": 1.25,
			"baseline": 50
		},
		{
			"type": "arrow",
			"version": 208,
			"versionNonce": 1232744644,
			"isDeleted": false,
			"id": "lD0Bad6CrSSzy886qd4rH",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 1,
			"opacity": 30,
			"angle": 0,
			"x": 445.13942560611673,
			"y": -270.3596793831165,
			"strokeColor": "#000000",
			"backgroundColor": "#51fb5c",
			"width": 2.4624557077298164,
			"height": 166.00000000000023,
			"seed": 1642758243,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 2
			},
			"boundElements": [],
			"updated": 1678225854534,
			"link": null,
			"locked": false,
			"startBinding": {
				"elementId": "GqInsIkf",
				"focus": 0.11881078691422177,
				"gap": 8.01082251082309
			},
			"endBinding": {
				"elementId": "7lFh0Qg4",
				"focus": 0.09820936639120068,
				"gap": 4.587662337661868
			},
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"points": [
				[
					0,
					0
				],
				[
					2.4624557077298164,
					166.00000000000023
				]
			]
		},
		{
			"type": "text",
			"version": 228,
			"versionNonce": 1192308092,
			"isDeleted": false,
			"id": "DSNDZAYa",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 1,
			"opacity": 30,
			"angle": 0,
			"x": 462.15151515151604,
			"y": -127.35967938311637,
			"strokeColor": "#000000",
			"backgroundColor": "#51fb5c",
			"width": 209.23980712890625,
			"height": 25,
			"seed": 1580911437,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678225854534,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 1,
			"text": "Server updates its X",
			"rawText": "Server updates its X",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Server updates its X",
			"lineHeight": 1.25,
			"baseline": 18
		},
		{
			"type": "arrow",
			"version": 198,
			"versionNonce": 1342142532,
			"isDeleted": false,
			"id": "EHXO_FmAmMqUZ-wnkNZi_",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 1,
			"opacity": 30,
			"angle": 0,
			"x": 362.15151515151615,
			"y": -8.359679383116259,
			"strokeColor": "#000000",
			"backgroundColor": "#51fb5c",
			"width": 480.00000000000034,
			"height": 2,
			"seed": 1445379661,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 2
			},
			"boundElements": [],
			"updated": 1678225854534,
			"link": null,
			"locked": false,
			"startBinding": {
				"elementId": "5ox2MxAIqqQa2eBye_kjK",
				"focus": -0.7764956343105383,
				"gap": 14.325757575757052
			},
			"endBinding": {
				"elementId": "F5y0HP7X",
				"focus": 0.1521371191584089,
				"gap": 8.401515151516037
			},
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"points": [
				[
					0,
					0
				],
				[
					-480.00000000000034,
					-2
				]
			]
		},
		{
			"type": "text",
			"version": 316,
			"versionNonce": 1275469308,
			"isDeleted": false,
			"id": "F5y0HP7X",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -236.25000000000023,
			"y": -52.135653409090764,
			"strokeColor": "#5c940d",
			"backgroundColor": "transparent",
			"width": 107.49978637695312,
			"height": 71.40151515151506,
			"seed": 983019651,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [
				{
					"id": "EHXO_FmAmMqUZ-wnkNZi_",
					"type": "arrow"
				}
			],
			"updated": 1678225854534,
			"link": null,
			"locked": false,
			"customData": {
				"legacyTextWrap": true
			},
			"fontSize": 57.12121212121205,
			"fontFamily": 1,
			"text": "X: 11",
			"rawText": "X: 11",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "X: 11",
			"lineHeight": 1.25,
			"baseline": 50
		},
		{
			"type": "text",
			"version": 607,
			"versionNonce": 1970261956,
			"isDeleted": false,
			"id": "sC7VlUr9",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -123.8484848484843,
			"y": -73.35967938311626,
			"strokeColor": "#2b8a3e",
			"backgroundColor": "#51fb5c",
			"width": 477.23492431640625,
			"height": 51.99999999999994,
			"seed": 943169517,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678225854534,
			"link": null,
			"locked": false,
			"fontSize": 20.799999999999976,
			"fontFamily": 1,
			"text": "local X is automatically reset to the actual\nvalue from the server when server updates it.",
			"rawText": "local X is automatically reset to the actual\nvalue from the server when server updates it.",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "local X is automatically reset to the actual\nvalue from the server when server updates it.",
			"lineHeight": 1.25,
			"baseline": 44
		},
		{
			"type": "rectangle",
			"version": 1110,
			"versionNonce": 906559100,
			"isDeleted": false,
			"id": "6WPBo1KoiLfbwpgElodW4",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 1,
			"opacity": 30,
			"angle": 0,
			"x": 1872.437229437232,
			"y": -471.5025365259743,
			"strokeColor": "#2b8a3e",
			"backgroundColor": "#82c91e",
			"width": 508.0000000000002,
			"height": 270.0000000000001,
			"seed": 811480643,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"boundElements": [],
			"updated": 1678225854534,
			"link": null,
			"locked": false
		},
		{
			"type": "arrow",
			"version": 753,
			"versionNonce": 1240020804,
			"isDeleted": false,
			"id": "NdLx36vUswCUiCtne3cSd",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 992.6355496713591,
			"y": -124.04366206709949,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 2.9302343823351293,
			"height": 77.58333333333326,
			"seed": 1455543043,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 2
			},
			"boundElements": [],
			"updated": 1678225854534,
			"link": null,
			"locked": false,
			"startBinding": {
				"elementId": "vITR1Rd2",
				"focus": 0.47075619482548725,
				"gap": 7.234848484848726
			},
			"endBinding": {
				"elementId": "47RCT32x",
				"focus": -1.0484207239230503,
				"gap": 14.469930232020715
			},
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"points": [
				[
					0,
					0
				],
				[
					2.9302343823351293,
					77.58333333333326
				]
			]
		},
		{
			"type": "text",
			"version": 743,
			"versionNonce": 232509180,
			"isDeleted": false,
			"id": "47RCT32x",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 1010.0357142857149,
			"y": -72.91487418831184,
			"strokeColor": "#2b8a3e",
			"backgroundColor": "transparent",
			"width": 596.8994750976562,
			"height": 25,
			"seed": 95845027,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [
				{
					"id": "NdLx36vUswCUiCtne3cSd",
					"type": "arrow"
				},
				{
					"id": "TpTGwHBa0lh8Srj173AfF",
					"type": "arrow"
				}
			],
			"updated": 1678225854534,
			"link": null,
			"locked": false,
			"customData": {
				"legacyTextWrap": true
			},
			"fontSize": 20,
			"fontFamily": 1,
			"text": "Client tells everyone to activate its proxy's FX. (Multicast)",
			"rawText": "Client tells everyone to activate its proxy's FX. (Multicast)",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Client tells everyone to activate its proxy's FX. (Multicast)",
			"lineHeight": 1.25,
			"baseline": 18
		},
		{
			"type": "arrow",
			"version": 483,
			"versionNonce": 701083332,
			"isDeleted": false,
			"id": "TpTGwHBa0lh8Srj173AfF",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 1020.4372294372301,
			"y": -31.502536525973596,
			"strokeColor": "#000000",
			"backgroundColor": "#51fb5c",
			"width": 571.3492063492067,
			"height": 7.4746130298385935,
			"seed": 88404579,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 2
			},
			"boundElements": [],
			"updated": 1678225854534,
			"link": null,
			"locked": false,
			"startBinding": null,
			"endBinding": {
				"elementId": "47RCT32x",
				"focus": -1.5306352534240801,
				"gap": 8.937724632499652
			},
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"points": [
				[
					0,
					0
				],
				[
					571.3492063492067,
					-7.4746130298385935
				]
			]
		},
		{
			"type": "rectangle",
			"version": 519,
			"versionNonce": 1946193788,
			"isDeleted": false,
			"id": "Wm4yarVLLfru35ZvCaPVP",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 1609.9372294372306,
			"y": -75.50253652597371,
			"strokeColor": "#2b8a3e",
			"backgroundColor": "#fab005",
			"width": 197,
			"height": 68,
			"seed": 1734178723,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"boundElements": [
				{
					"type": "text",
					"id": "Gl82ELMY"
				},
				{
					"id": "oeNZ8dRN8zsM_ChGFIWFi",
					"type": "arrow"
				},
				{
					"id": "BVh-0BbHH4KPrn__wnoWu",
					"type": "arrow"
				}
			],
			"updated": 1678225854534,
			"link": null,
			"locked": false,
			"customData": {
				"legacyTextWrap": true
			}
		},
		{
			"type": "text",
			"version": 419,
			"versionNonce": 2121309893,
			"isDeleted": false,
			"id": "Gl82ELMY",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 1617.9832728332267,
			"y": -59.00253652597371,
			"strokeColor": "#2b8a3e",
			"backgroundColor": "#51fb5c",
			"width": 180.9079132080078,
			"height": 35,
			"seed": 414485315,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1714617781982,
			"link": null,
			"locked": false,
			"fontSize": 28,
			"fontFamily": 1,
			"text": "client0.fx = 1",
			"rawText": "client0.fx = 1",
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "Wm4yarVLLfru35ZvCaPVP",
			"originalText": "client0.fx = 1",
			"lineHeight": 1.25,
			"baseline": 25
		},
		{
			"type": "arrow",
			"version": 793,
			"versionNonce": 1121615397,
			"isDeleted": false,
			"id": "oeNZ8dRN8zsM_ChGFIWFi",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 1810.4372294372308,
			"y": -36.00432592461456,
			"strokeColor": "#000000",
			"backgroundColor": "#fab005",
			"width": 342.0000000000002,
			"height": 233.3097868669794,
			"seed": 53482339,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 2
			},
			"boundElements": [],
			"updated": 1714617781982,
			"link": null,
			"locked": false,
			"startBinding": {
				"elementId": "Wm4yarVLLfru35ZvCaPVP",
				"gap": 3.5,
				"focus": 0.9165670068173476
			},
			"endBinding": {
				"elementId": "txPTC69070YzUFFE5MQ9k",
				"gap": 5.5,
				"focus": 0.40927686829794263
			},
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"points": [
				[
					0,
					0
				],
				[
					91.99999999999977,
					-201.49821060135912
				],
				[
					342.0000000000002,
					-233.3097868669794
				]
			]
		},
		{
			"type": "rectangle",
			"version": 828,
			"versionNonce": 1249365444,
			"isDeleted": false,
			"id": "txPTC69070YzUFFE5MQ9k",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 2157.937229437231,
			"y": -297.50253652597394,
			"strokeColor": "#2b8a3e",
			"backgroundColor": "#fab005",
			"width": 197,
			"height": 68,
			"seed": 207910371,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"boundElements": [
				{
					"id": "oeNZ8dRN8zsM_ChGFIWFi",
					"type": "arrow"
				},
				{
					"type": "text",
					"id": "V4zvxCQ0"
				}
			],
			"updated": 1678225854534,
			"link": null,
			"locked": false,
			"customData": {
				"legacyTextWrap": true
			}
		},
		{
			"type": "text",
			"version": 729,
			"versionNonce": 131266789,
			"isDeleted": false,
			"id": "V4zvxCQ0",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 2165.983272833227,
			"y": -281.00253652597394,
			"strokeColor": "#2b8a3e",
			"backgroundColor": "#51fb5c",
			"width": 180.9079132080078,
			"height": 35,
			"seed": 2025963907,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1714617781982,
			"link": null,
			"locked": false,
			"fontSize": 28,
			"fontFamily": 1,
			"text": "client0.fx = 1",
			"rawText": "client0.fx = 1",
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "txPTC69070YzUFFE5MQ9k",
			"originalText": "client0.fx = 1",
			"lineHeight": 1.25,
			"baseline": 25
		},
		{
			"type": "freedraw",
			"version": 886,
			"versionNonce": 2034332996,
			"isDeleted": false,
			"id": "hpbXXE378y9L_hIAuRV-u",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 1933.8732480390913,
			"y": -448.1547481757106,
			"strokeColor": "#2b8a3e",
			"backgroundColor": "transparent",
			"width": 23.91089108910887,
			"height": 25.618811881188076,
			"seed": 1857329443,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678225854534,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					-0.341584158415841,
					0
				],
				[
					-0.341584158415841,
					-0.341584158415841
				],
				[
					-0.341584158415841,
					-0.683168316831682
				],
				[
					-0.341584158415841,
					-1.024752475247523
				],
				[
					-0.341584158415841,
					-1.366336633663364
				],
				[
					-0.341584158415841,
					-1.707920792079205
				],
				[
					0,
					-2.049504950495046
				],
				[
					0.341584158415841,
					-2.391089108910887
				],
				[
					0.683168316831682,
					-2.732673267326728
				],
				[
					1.366336633663364,
					-2.732673267326728
				],
				[
					2.049504950495046,
					-3.41584158415841
				],
				[
					2.391089108910887,
					-3.757425742574251
				],
				[
					3.074257425742569,
					-3.757425742574251
				],
				[
					4.099009900990092,
					-4.099009900990092
				],
				[
					5.1237623762376145,
					-4.440594059405933
				],
				[
					6.148514851485138,
					-4.782178217821774
				],
				[
					7.514851485148502,
					-4.782178217821774
				],
				[
					8.539603960396025,
					-5.1237623762376145
				],
				[
					9.90594059405939,
					-5.1237623762376145
				],
				[
					11.272277227722753,
					-5.1237623762376145
				],
				[
					12.297029702970276,
					-5.1237623762376145
				],
				[
					13.66336633663364,
					-4.440594059405933
				],
				[
					14.346534653465323,
					-4.099009900990092
				],
				[
					15.371287128712845,
					-3.757425742574251
				],
				[
					16.396039603960368,
					-2.732673267326728
				],
				[
					17.07920792079205,
					-2.049504950495046
				],
				[
					17.762376237623734,
					-1.024752475247523
				],
				[
					18.787128712871255,
					0
				],
				[
					19.128712871287096,
					1.024752475247523
				],
				[
					19.81188118811878,
					2.391089108910887
				],
				[
					20.495049504950458,
					3.757425742574251
				],
				[
					20.8366336633663,
					5.1237623762376145
				],
				[
					21.17821782178214,
					6.83168316831682
				],
				[
					21.519801980197983,
					8.198019801980184
				],
				[
					21.519801980197983,
					9.564356435643548
				],
				[
					21.519801980197983,
					10.930693069306912
				],
				[
					21.519801980197983,
					12.297029702970276
				],
				[
					21.519801980197983,
					13.321782178217799
				],
				[
					20.8366336633663,
					14.346534653465323
				],
				[
					20.495049504950458,
					15.371287128712845
				],
				[
					19.81188118811878,
					16.396039603960368
				],
				[
					19.128712871287096,
					17.07920792079205
				],
				[
					18.445544554455413,
					17.762376237623734
				],
				[
					17.420792079207892,
					18.445544554455413
				],
				[
					16.396039603960368,
					19.128712871287096
				],
				[
					15.029702970297004,
					19.470297029702937
				],
				[
					14.346534653465323,
					19.81188118811878
				],
				[
					13.321782178217799,
					20.15346534653462
				],
				[
					11.955445544554435,
					20.495049504950458
				],
				[
					10.930693069306912,
					20.495049504950458
				],
				[
					9.90594059405939,
					20.495049504950458
				],
				[
					9.222772277227707,
					20.495049504950458
				],
				[
					8.198019801980184,
					20.495049504950458
				],
				[
					7.173267326732661,
					20.495049504950458
				],
				[
					6.4900990099009785,
					19.81188118811878
				],
				[
					5.465346534653456,
					19.470297029702937
				],
				[
					4.440594059405933,
					18.787128712871255
				],
				[
					3.41584158415841,
					18.10396039603957
				],
				[
					2.732673267326728,
					17.07920792079205
				],
				[
					1.707920792079205,
					16.396039603960368
				],
				[
					1.024752475247523,
					15.371287128712845
				],
				[
					0,
					14.346534653465323
				],
				[
					-0.341584158415841,
					13.321782178217799
				],
				[
					-0.683168316831682,
					12.638613861386117
				],
				[
					-1.366336633663364,
					11.613861386138595
				],
				[
					-1.707920792079205,
					10.58910891089107
				],
				[
					-1.707920792079205,
					9.90594059405939
				],
				[
					-2.049504950495046,
					8.881188118811867
				],
				[
					-2.049504950495046,
					7.8564356435643425
				],
				[
					-2.049504950495046,
					7.173267326732661
				],
				[
					-2.049504950495046,
					6.148514851485138
				],
				[
					-2.049504950495046,
					5.465346534653456
				],
				[
					-2.049504950495046,
					4.440594059405933
				],
				[
					-2.049504950495046,
					3.757425742574251
				],
				[
					-2.049504950495046,
					3.074257425742569
				],
				[
					-2.049504950495046,
					2.391089108910887
				],
				[
					-2.049504950495046,
					1.707920792079205
				],
				[
					-2.049504950495046,
					1.366336633663364
				],
				[
					-2.049504950495046,
					1.024752475247523
				],
				[
					-2.049504950495046,
					0.683168316831682
				],
				[
					-2.049504950495046,
					0.341584158415841
				],
				[
					-2.049504950495046,
					0
				],
				[
					-2.391089108910887,
					-0.341584158415841
				],
				[
					-2.391089108910887,
					-0.683168316831682
				],
				[
					-2.391089108910887,
					-1.024752475247523
				],
				[
					-2.049504950495046,
					-1.024752475247523
				],
				[
					-1.707920792079205,
					-1.024752475247523
				],
				[
					-1.024752475247523,
					-1.024752475247523
				],
				[
					-0.683168316831682,
					-1.024752475247523
				],
				[
					-0.341584158415841,
					-1.024752475247523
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
			"version": 809,
			"versionNonce": 1303277820,
			"isDeleted": false,
			"id": "Av6aEA0RNXE22DGYiOUkI",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 1943.7791886331506,
			"y": -427.6596986707601,
			"strokeColor": "#2b8a3e",
			"backgroundColor": "transparent",
			"width": 26.643564356435597,
			"height": 112.38118811881169,
			"seed": 1001094339,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678225854534,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					1.707920792079205
				],
				[
					0,
					2.391089108910887
				],
				[
					0,
					3.41584158415841
				],
				[
					-0.341584158415841,
					5.1237623762376145
				],
				[
					-0.341584158415841,
					6.83168316831682
				],
				[
					-0.341584158415841,
					8.881188118811867
				],
				[
					-0.341584158415841,
					11.613861386138595
				],
				[
					-0.341584158415841,
					14.004950495049481
				],
				[
					-0.341584158415841,
					17.420792079207892
				],
				[
					-0.341584158415841,
					20.495049504950458
				],
				[
					-0.341584158415841,
					23.91089108910887
				],
				[
					-0.341584158415841,
					28.009900990098963
				],
				[
					-0.683168316831682,
					31.42574257425737
				],
				[
					-1.024752475247523,
					35.183168316831626
				],
				[
					-1.366336633663364,
					38.59900990099003
				],
				[
					-1.707920792079205,
					42.35643564356428
				],
				[
					-2.049504950495046,
					46.11386138613854
				],
				[
					-2.049504950495046,
					49.529702970296945
				],
				[
					-2.049504950495046,
					52.94554455445535
				],
				[
					-2.391089108910887,
					56.019801980197926
				],
				[
					-2.391089108910887,
					59.09405940594049
				],
				[
					-2.391089108910887,
					62.509900990098906
				],
				[
					-2.391089108910887,
					65.24257425742563
				],
				[
					-2.391089108910887,
					67.63366336633652
				],
				[
					-2.049504950495046,
					69.34158415841573
				],
				[
					-1.707920792079205,
					71.39108910891076
				],
				[
					-1.366336633663364,
					73.09900990098997
				],
				[
					-1.366336633663364,
					74.46534653465334
				],
				[
					-1.366336633663364,
					75.8316831683167
				],
				[
					-1.024752475247523,
					76.85643564356423
				],
				[
					-1.024752475247523,
					77.88118811881175
				],
				[
					-1.024752475247523,
					78.90594059405927
				],
				[
					-1.024752475247523,
					79.58910891089096
				],
				[
					-1.024752475247523,
					80.61386138613848
				],
				[
					-1.024752475247523,
					80.95544554455432
				],
				[
					-1.024752475247523,
					81.98019801980183
				],
				[
					-1.024752475247523,
					82.32178217821767
				],
				[
					-1.024752475247523,
					83.00495049504936
				],
				[
					-1.024752475247523,
					83.3465346534652
				],
				[
					-1.024752475247523,
					83.68811881188104
				],
				[
					-1.366336633663364,
					83.68811881188104
				],
				[
					-1.707920792079205,
					83.68811881188104
				],
				[
					-2.391089108910887,
					84.37128712871272
				],
				[
					-3.074257425742569,
					85.39603960396025
				],
				[
					-4.099009900990092,
					86.76237623762361
				],
				[
					-5.465346534653456,
					88.47029702970282
				],
				[
					-6.83168316831682,
					90.51980198019787
				],
				[
					-8.881188118811867,
					93.25247524752459
				],
				[
					-10.930693069306912,
					95.64356435643548
				],
				[
					-12.980198019801957,
					97.69306930693052
				],
				[
					-15.029702970297004,
					100.08415841584142
				],
				[
					-17.07920792079205,
					102.13366336633646
				],
				[
					-18.787128712871255,
					104.1831683168315
				],
				[
					-20.495049504950458,
					105.54950495049486
				],
				[
					-21.519801980197983,
					106.91584158415823
				],
				[
					-22.88613861386135,
					107.94059405940575
				],
				[
					-23.91089108910887,
					108.96534653465328
				],
				[
					-24.594059405940552,
					109.9900990099008
				],
				[
					-25.277227722772235,
					110.67326732673249
				],
				[
					-25.960396039603914,
					111.35643564356417
				],
				[
					-26.301980198019756,
					111.69801980198001
				],
				[
					-26.643564356435597,
					112.03960396039585
				],
				[
					-26.643564356435597,
					112.38118811881169
				],
				[
					-26.643564356435597,
					112.38118811881169
				]
			],
			"lastCommittedPoint": null,
			"simulatePressure": true,
			"pressures": []
		},
		{
			"type": "freedraw",
			"version": 821,
			"versionNonce": 2137664708,
			"isDeleted": false,
			"id": "KIjyqoF-6z0lnfA0tOUSV",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 1943.7791886331506,
			"y": -343.62999570046327,
			"strokeColor": "#2b8a3e",
			"backgroundColor": "transparent",
			"width": 19.128712871287096,
			"height": 23.91089108910887,
			"seed": 2068114531,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678225854534,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					0.341584158415841,
					0
				],
				[
					1.024752475247523,
					0.341584158415841
				],
				[
					1.366336633663364,
					1.024752475247523
				],
				[
					2.391089108910887,
					2.049504950495046
				],
				[
					3.41584158415841,
					3.41584158415841
				],
				[
					4.099009900990092,
					4.440594059405933
				],
				[
					5.465346534653456,
					6.4900990099009785
				],
				[
					6.148514851485138,
					7.8564356435643425
				],
				[
					7.173267326732661,
					9.564356435643548
				],
				[
					8.198019801980184,
					10.930693069306912
				],
				[
					9.222772277227707,
					12.638613861386117
				],
				[
					9.90594059405939,
					13.66336633663364
				],
				[
					10.930693069306912,
					15.371287128712845
				],
				[
					11.955445544554435,
					16.396039603960368
				],
				[
					12.980198019801957,
					17.762376237623734
				],
				[
					14.004950495049481,
					18.787128712871255
				],
				[
					14.688118811881163,
					19.81188118811878
				],
				[
					15.712871287128685,
					20.8366336633663
				],
				[
					16.396039603960368,
					21.519801980197983
				],
				[
					17.07920792079205,
					22.202970297029665
				],
				[
					17.762376237623734,
					22.88613861386135
				],
				[
					18.445544554455413,
					23.22772277227719
				],
				[
					18.787128712871255,
					23.569306930693028
				],
				[
					19.128712871287096,
					23.91089108910887
				],
				[
					18.787128712871255,
					23.91089108910887
				],
				[
					18.445544554455413,
					23.569306930693028
				],
				[
					18.445544554455413,
					23.569306930693028
				]
			],
			"lastCommittedPoint": null,
			"simulatePressure": true,
			"pressures": []
		},
		{
			"type": "freedraw",
			"version": 826,
			"versionNonce": 623833468,
			"isDeleted": false,
			"id": "5UN0WR9LEWkjuu_pWk67H",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 1910.4902597402615,
			"y": -391.79336203709687,
			"strokeColor": "#2b8a3e",
			"backgroundColor": "transparent",
			"width": 61.82673267326722,
			"height": 3.757425742574251,
			"seed": 1364158467,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678225854534,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					0.341584158415841,
					0
				],
				[
					1.366336633663364,
					0
				],
				[
					3.074257425742569,
					0
				],
				[
					5.465346534653456,
					0
				],
				[
					7.514851485148502,
					0
				],
				[
					10.58910891089107,
					0
				],
				[
					14.688118811881163,
					-0.341584158415841
				],
				[
					18.445544554455413,
					-0.341584158415841
				],
				[
					22.88613861386135,
					-0.683168316831682
				],
				[
					27.32673267326728,
					-0.683168316831682
				],
				[
					31.42574257425737,
					-1.024752475247523
				],
				[
					36.20792079207914,
					-1.366336633663364
				],
				[
					40.990099009900916,
					-1.707920792079205
				],
				[
					44.74752475247517,
					-2.049504950495046
				],
				[
					48.16336633663358,
					-2.391089108910887
				],
				[
					51.92079207920783,
					-2.732673267326728
				],
				[
					54.65346534653456,
					-2.732673267326728
				],
				[
					57.38613861386129,
					-3.41584158415841
				],
				[
					59.09405940594049,
					-3.41584158415841
				],
				[
					60.118811881188016,
					-3.41584158415841
				],
				[
					60.8019801980197,
					-3.757425742574251
				],
				[
					61.14356435643554,
					-3.757425742574251
				],
				[
					61.48514851485138,
					-3.757425742574251
				],
				[
					61.82673267326722,
					-3.757425742574251
				],
				[
					61.82673267326722,
					-3.757425742574251
				]
			],
			"lastCommittedPoint": null,
			"simulatePressure": true,
			"pressures": []
		},
		{
			"type": "text",
			"version": 387,
			"versionNonce": 1049621572,
			"isDeleted": false,
			"id": "WPcFMCbI",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 1952.437229437231,
			"y": -394.0025365259738,
			"strokeColor": "#2b8a3e",
			"backgroundColor": "#fab005",
			"width": 79.35195922851562,
			"height": 35,
			"seed": 1674145699,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678225854534,
			"link": null,
			"locked": false,
			"fontSize": 28,
			"fontFamily": 1,
			"text": "client1",
			"rawText": "client1",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "client1",
			"lineHeight": 1.25,
			"baseline": 25
		},
		{
			"type": "freedraw",
			"version": 983,
			"versionNonce": 701194748,
			"isDeleted": false,
			"id": "wZsNlZQrbJqA_Ffe36QFH",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 50,
			"angle": 0,
			"x": 2253.8732480390913,
			"y": -448.1547481757106,
			"strokeColor": "#2b8a3e",
			"backgroundColor": "transparent",
			"width": 23.91089108910887,
			"height": 25.618811881188076,
			"seed": 350323523,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678225854534,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					-0.341584158415841,
					0
				],
				[
					-0.341584158415841,
					-0.341584158415841
				],
				[
					-0.341584158415841,
					-0.683168316831682
				],
				[
					-0.341584158415841,
					-1.024752475247523
				],
				[
					-0.341584158415841,
					-1.366336633663364
				],
				[
					-0.341584158415841,
					-1.707920792079205
				],
				[
					0,
					-2.049504950495046
				],
				[
					0.341584158415841,
					-2.391089108910887
				],
				[
					0.683168316831682,
					-2.732673267326728
				],
				[
					1.366336633663364,
					-2.732673267326728
				],
				[
					2.049504950495046,
					-3.41584158415841
				],
				[
					2.391089108910887,
					-3.757425742574251
				],
				[
					3.074257425742569,
					-3.757425742574251
				],
				[
					4.099009900990092,
					-4.099009900990092
				],
				[
					5.1237623762376145,
					-4.440594059405933
				],
				[
					6.148514851485138,
					-4.782178217821774
				],
				[
					7.514851485148502,
					-4.782178217821774
				],
				[
					8.539603960396025,
					-5.1237623762376145
				],
				[
					9.90594059405939,
					-5.1237623762376145
				],
				[
					11.272277227722753,
					-5.1237623762376145
				],
				[
					12.297029702970276,
					-5.1237623762376145
				],
				[
					13.66336633663364,
					-4.440594059405933
				],
				[
					14.346534653465323,
					-4.099009900990092
				],
				[
					15.371287128712845,
					-3.757425742574251
				],
				[
					16.396039603960368,
					-2.732673267326728
				],
				[
					17.07920792079205,
					-2.049504950495046
				],
				[
					17.762376237623734,
					-1.024752475247523
				],
				[
					18.787128712871255,
					0
				],
				[
					19.128712871287096,
					1.024752475247523
				],
				[
					19.81188118811878,
					2.391089108910887
				],
				[
					20.495049504950458,
					3.757425742574251
				],
				[
					20.8366336633663,
					5.1237623762376145
				],
				[
					21.17821782178214,
					6.83168316831682
				],
				[
					21.519801980197983,
					8.198019801980184
				],
				[
					21.519801980197983,
					9.564356435643548
				],
				[
					21.519801980197983,
					10.930693069306912
				],
				[
					21.519801980197983,
					12.297029702970276
				],
				[
					21.519801980197983,
					13.321782178217799
				],
				[
					20.8366336633663,
					14.346534653465323
				],
				[
					20.495049504950458,
					15.371287128712845
				],
				[
					19.81188118811878,
					16.396039603960368
				],
				[
					19.128712871287096,
					17.07920792079205
				],
				[
					18.445544554455413,
					17.762376237623734
				],
				[
					17.420792079207892,
					18.445544554455413
				],
				[
					16.396039603960368,
					19.128712871287096
				],
				[
					15.029702970297004,
					19.470297029702937
				],
				[
					14.346534653465323,
					19.81188118811878
				],
				[
					13.321782178217799,
					20.15346534653462
				],
				[
					11.955445544554435,
					20.495049504950458
				],
				[
					10.930693069306912,
					20.495049504950458
				],
				[
					9.90594059405939,
					20.495049504950458
				],
				[
					9.222772277227707,
					20.495049504950458
				],
				[
					8.198019801980184,
					20.495049504950458
				],
				[
					7.173267326732661,
					20.495049504950458
				],
				[
					6.4900990099009785,
					19.81188118811878
				],
				[
					5.465346534653456,
					19.470297029702937
				],
				[
					4.440594059405933,
					18.787128712871255
				],
				[
					3.41584158415841,
					18.10396039603957
				],
				[
					2.732673267326728,
					17.07920792079205
				],
				[
					1.707920792079205,
					16.396039603960368
				],
				[
					1.024752475247523,
					15.371287128712845
				],
				[
					0,
					14.346534653465323
				],
				[
					-0.341584158415841,
					13.321782178217799
				],
				[
					-0.683168316831682,
					12.638613861386117
				],
				[
					-1.366336633663364,
					11.613861386138595
				],
				[
					-1.707920792079205,
					10.58910891089107
				],
				[
					-1.707920792079205,
					9.90594059405939
				],
				[
					-2.049504950495046,
					8.881188118811867
				],
				[
					-2.049504950495046,
					7.8564356435643425
				],
				[
					-2.049504950495046,
					7.173267326732661
				],
				[
					-2.049504950495046,
					6.148514851485138
				],
				[
					-2.049504950495046,
					5.465346534653456
				],
				[
					-2.049504950495046,
					4.440594059405933
				],
				[
					-2.049504950495046,
					3.757425742574251
				],
				[
					-2.049504950495046,
					3.074257425742569
				],
				[
					-2.049504950495046,
					2.391089108910887
				],
				[
					-2.049504950495046,
					1.707920792079205
				],
				[
					-2.049504950495046,
					1.366336633663364
				],
				[
					-2.049504950495046,
					1.024752475247523
				],
				[
					-2.049504950495046,
					0.683168316831682
				],
				[
					-2.049504950495046,
					0.341584158415841
				],
				[
					-2.049504950495046,
					0
				],
				[
					-2.391089108910887,
					-0.341584158415841
				],
				[
					-2.391089108910887,
					-0.683168316831682
				],
				[
					-2.391089108910887,
					-1.024752475247523
				],
				[
					-2.049504950495046,
					-1.024752475247523
				],
				[
					-1.707920792079205,
					-1.024752475247523
				],
				[
					-1.024752475247523,
					-1.024752475247523
				],
				[
					-0.683168316831682,
					-1.024752475247523
				],
				[
					-0.341584158415841,
					-1.024752475247523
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
			"version": 906,
			"versionNonce": 881904580,
			"isDeleted": false,
			"id": "EVWak5I17yFovsxdX9lky",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 50,
			"angle": 0,
			"x": 2263.7791886331506,
			"y": -427.6596986707601,
			"strokeColor": "#2b8a3e",
			"backgroundColor": "transparent",
			"width": 26.643564356435597,
			"height": 112.38118811881169,
			"seed": 2096505571,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678225854534,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					1.707920792079205
				],
				[
					0,
					2.391089108910887
				],
				[
					0,
					3.41584158415841
				],
				[
					-0.341584158415841,
					5.1237623762376145
				],
				[
					-0.341584158415841,
					6.83168316831682
				],
				[
					-0.341584158415841,
					8.881188118811867
				],
				[
					-0.341584158415841,
					11.613861386138595
				],
				[
					-0.341584158415841,
					14.004950495049481
				],
				[
					-0.341584158415841,
					17.420792079207892
				],
				[
					-0.341584158415841,
					20.495049504950458
				],
				[
					-0.341584158415841,
					23.91089108910887
				],
				[
					-0.341584158415841,
					28.009900990098963
				],
				[
					-0.683168316831682,
					31.42574257425737
				],
				[
					-1.024752475247523,
					35.183168316831626
				],
				[
					-1.366336633663364,
					38.59900990099003
				],
				[
					-1.707920792079205,
					42.35643564356428
				],
				[
					-2.049504950495046,
					46.11386138613854
				],
				[
					-2.049504950495046,
					49.529702970296945
				],
				[
					-2.049504950495046,
					52.94554455445535
				],
				[
					-2.391089108910887,
					56.019801980197926
				],
				[
					-2.391089108910887,
					59.09405940594049
				],
				[
					-2.391089108910887,
					62.509900990098906
				],
				[
					-2.391089108910887,
					65.24257425742563
				],
				[
					-2.391089108910887,
					67.63366336633652
				],
				[
					-2.049504950495046,
					69.34158415841573
				],
				[
					-1.707920792079205,
					71.39108910891076
				],
				[
					-1.366336633663364,
					73.09900990098997
				],
				[
					-1.366336633663364,
					74.46534653465334
				],
				[
					-1.366336633663364,
					75.8316831683167
				],
				[
					-1.024752475247523,
					76.85643564356423
				],
				[
					-1.024752475247523,
					77.88118811881175
				],
				[
					-1.024752475247523,
					78.90594059405927
				],
				[
					-1.024752475247523,
					79.58910891089096
				],
				[
					-1.024752475247523,
					80.61386138613848
				],
				[
					-1.024752475247523,
					80.95544554455432
				],
				[
					-1.024752475247523,
					81.98019801980183
				],
				[
					-1.024752475247523,
					82.32178217821767
				],
				[
					-1.024752475247523,
					83.00495049504936
				],
				[
					-1.024752475247523,
					83.3465346534652
				],
				[
					-1.024752475247523,
					83.68811881188104
				],
				[
					-1.366336633663364,
					83.68811881188104
				],
				[
					-1.707920792079205,
					83.68811881188104
				],
				[
					-2.391089108910887,
					84.37128712871272
				],
				[
					-3.074257425742569,
					85.39603960396025
				],
				[
					-4.099009900990092,
					86.76237623762361
				],
				[
					-5.465346534653456,
					88.47029702970282
				],
				[
					-6.83168316831682,
					90.51980198019787
				],
				[
					-8.881188118811867,
					93.25247524752459
				],
				[
					-10.930693069306912,
					95.64356435643548
				],
				[
					-12.980198019801957,
					97.69306930693052
				],
				[
					-15.029702970297004,
					100.08415841584142
				],
				[
					-17.07920792079205,
					102.13366336633646
				],
				[
					-18.787128712871255,
					104.1831683168315
				],
				[
					-20.495049504950458,
					105.54950495049486
				],
				[
					-21.519801980197983,
					106.91584158415823
				],
				[
					-22.88613861386135,
					107.94059405940575
				],
				[
					-23.91089108910887,
					108.96534653465328
				],
				[
					-24.594059405940552,
					109.9900990099008
				],
				[
					-25.277227722772235,
					110.67326732673249
				],
				[
					-25.960396039603914,
					111.35643564356417
				],
				[
					-26.301980198019756,
					111.69801980198001
				],
				[
					-26.643564356435597,
					112.03960396039585
				],
				[
					-26.643564356435597,
					112.38118811881169
				],
				[
					-26.643564356435597,
					112.38118811881169
				]
			],
			"lastCommittedPoint": null,
			"simulatePressure": true,
			"pressures": []
		},
		{
			"type": "freedraw",
			"version": 918,
			"versionNonce": 847626876,
			"isDeleted": false,
			"id": "9sgbhcNp_EgObgI2Wh9rh",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 50,
			"angle": 0,
			"x": 2263.7791886331506,
			"y": -343.62999570046327,
			"strokeColor": "#2b8a3e",
			"backgroundColor": "transparent",
			"width": 19.128712871287096,
			"height": 23.91089108910887,
			"seed": 613797507,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678225854534,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					0.341584158415841,
					0
				],
				[
					1.024752475247523,
					0.341584158415841
				],
				[
					1.366336633663364,
					1.024752475247523
				],
				[
					2.391089108910887,
					2.049504950495046
				],
				[
					3.41584158415841,
					3.41584158415841
				],
				[
					4.099009900990092,
					4.440594059405933
				],
				[
					5.465346534653456,
					6.4900990099009785
				],
				[
					6.148514851485138,
					7.8564356435643425
				],
				[
					7.173267326732661,
					9.564356435643548
				],
				[
					8.198019801980184,
					10.930693069306912
				],
				[
					9.222772277227707,
					12.638613861386117
				],
				[
					9.90594059405939,
					13.66336633663364
				],
				[
					10.930693069306912,
					15.371287128712845
				],
				[
					11.955445544554435,
					16.396039603960368
				],
				[
					12.980198019801957,
					17.762376237623734
				],
				[
					14.004950495049481,
					18.787128712871255
				],
				[
					14.688118811881163,
					19.81188118811878
				],
				[
					15.712871287128685,
					20.8366336633663
				],
				[
					16.396039603960368,
					21.519801980197983
				],
				[
					17.07920792079205,
					22.202970297029665
				],
				[
					17.762376237623734,
					22.88613861386135
				],
				[
					18.445544554455413,
					23.22772277227719
				],
				[
					18.787128712871255,
					23.569306930693028
				],
				[
					19.128712871287096,
					23.91089108910887
				],
				[
					18.787128712871255,
					23.91089108910887
				],
				[
					18.445544554455413,
					23.569306930693028
				],
				[
					18.445544554455413,
					23.569306930693028
				]
			],
			"lastCommittedPoint": null,
			"simulatePressure": true,
			"pressures": []
		},
		{
			"type": "freedraw",
			"version": 923,
			"versionNonce": 1938469700,
			"isDeleted": false,
			"id": "QQvpY5xSRLZ-QzyckSp3d",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 50,
			"angle": 0,
			"x": 2230.4902597402615,
			"y": -391.79336203709687,
			"strokeColor": "#2b8a3e",
			"backgroundColor": "transparent",
			"width": 61.82673267326722,
			"height": 3.757425742574251,
			"seed": 2122253859,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678225854534,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					0.341584158415841,
					0
				],
				[
					1.366336633663364,
					0
				],
				[
					3.074257425742569,
					0
				],
				[
					5.465346534653456,
					0
				],
				[
					7.514851485148502,
					0
				],
				[
					10.58910891089107,
					0
				],
				[
					14.688118811881163,
					-0.341584158415841
				],
				[
					18.445544554455413,
					-0.341584158415841
				],
				[
					22.88613861386135,
					-0.683168316831682
				],
				[
					27.32673267326728,
					-0.683168316831682
				],
				[
					31.42574257425737,
					-1.024752475247523
				],
				[
					36.20792079207914,
					-1.366336633663364
				],
				[
					40.990099009900916,
					-1.707920792079205
				],
				[
					44.74752475247517,
					-2.049504950495046
				],
				[
					48.16336633663358,
					-2.391089108910887
				],
				[
					51.92079207920783,
					-2.732673267326728
				],
				[
					54.65346534653456,
					-2.732673267326728
				],
				[
					57.38613861386129,
					-3.41584158415841
				],
				[
					59.09405940594049,
					-3.41584158415841
				],
				[
					60.118811881188016,
					-3.41584158415841
				],
				[
					60.8019801980197,
					-3.757425742574251
				],
				[
					61.14356435643554,
					-3.757425742574251
				],
				[
					61.48514851485138,
					-3.757425742574251
				],
				[
					61.82673267326722,
					-3.757425742574251
				],
				[
					61.82673267326722,
					-3.757425742574251
				]
			],
			"lastCommittedPoint": null,
			"simulatePressure": true,
			"pressures": []
		},
		{
			"type": "text",
			"version": 486,
			"versionNonce": 1713378044,
			"isDeleted": false,
			"id": "PKQQBv68",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 50,
			"angle": 0,
			"x": 2272.437229437231,
			"y": -394.0025365259738,
			"strokeColor": "#2b8a3e",
			"backgroundColor": "#fab005",
			"width": 91.0279541015625,
			"height": 35,
			"seed": 564152771,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678225854534,
			"link": null,
			"locked": false,
			"fontSize": 28,
			"fontFamily": 1,
			"text": "client0",
			"rawText": "client0",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "client0",
			"lineHeight": 1.25,
			"baseline": 25
		},
		{
			"type": "rectangle",
			"version": 1176,
			"versionNonce": 433826500,
			"isDeleted": false,
			"id": "8f8ZYv7HKorgjnZ5y9ymD",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 1,
			"opacity": 30,
			"angle": 0,
			"x": 1872.437229437232,
			"y": -175.50253652597394,
			"strokeColor": "#2b8a3e",
			"backgroundColor": "#82c91e",
			"width": 508.0000000000002,
			"height": 270.0000000000001,
			"seed": 124763181,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"boundElements": [
				{
					"id": "oeNZ8dRN8zsM_ChGFIWFi",
					"type": "arrow"
				}
			],
			"updated": 1678225854534,
			"link": null,
			"locked": false,
			"customData": {
				"legacyTextWrap": true
			}
		},
		{
			"type": "rectangle",
			"version": 893,
			"versionNonce": 1125929852,
			"isDeleted": false,
			"id": "5LgKy0k5KE_mmFwKPZUiE",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 2157.937229437231,
			"y": -1.5025365259735963,
			"strokeColor": "#2b8a3e",
			"backgroundColor": "#fab005",
			"width": 197,
			"height": 68,
			"seed": 1517585037,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"boundElements": [
				{
					"type": "text",
					"id": "CJSdhTfl"
				},
				{
					"id": "oeNZ8dRN8zsM_ChGFIWFi",
					"type": "arrow"
				},
				{
					"id": "BVh-0BbHH4KPrn__wnoWu",
					"type": "arrow"
				}
			],
			"updated": 1678225854534,
			"link": null,
			"locked": false,
			"customData": {
				"legacyTextWrap": true
			}
		},
		{
			"type": "text",
			"version": 794,
			"versionNonce": 149817093,
			"isDeleted": false,
			"id": "CJSdhTfl",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 2165.983272833227,
			"y": 14.997463474026404,
			"strokeColor": "#2b8a3e",
			"backgroundColor": "#51fb5c",
			"width": 180.9079132080078,
			"height": 35,
			"seed": 1479698083,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1714617781982,
			"link": null,
			"locked": false,
			"fontSize": 28,
			"fontFamily": 1,
			"text": "client0.fx = 1",
			"rawText": "client0.fx = 1",
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "5LgKy0k5KE_mmFwKPZUiE",
			"originalText": "client0.fx = 1",
			"lineHeight": 1.25,
			"baseline": 25
		},
		{
			"type": "freedraw",
			"version": 952,
			"versionNonce": 666665980,
			"isDeleted": false,
			"id": "l9BoWmcw4ibK6l_DzTjyC",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 1933.8732480390913,
			"y": -152.15474817571027,
			"strokeColor": "#2b8a3e",
			"backgroundColor": "transparent",
			"width": 23.91089108910887,
			"height": 25.618811881188076,
			"seed": 1497482829,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678225854534,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					-0.341584158415841,
					0
				],
				[
					-0.341584158415841,
					-0.341584158415841
				],
				[
					-0.341584158415841,
					-0.683168316831682
				],
				[
					-0.341584158415841,
					-1.024752475247523
				],
				[
					-0.341584158415841,
					-1.366336633663364
				],
				[
					-0.341584158415841,
					-1.707920792079205
				],
				[
					0,
					-2.049504950495046
				],
				[
					0.341584158415841,
					-2.391089108910887
				],
				[
					0.683168316831682,
					-2.732673267326728
				],
				[
					1.366336633663364,
					-2.732673267326728
				],
				[
					2.049504950495046,
					-3.41584158415841
				],
				[
					2.391089108910887,
					-3.757425742574251
				],
				[
					3.074257425742569,
					-3.757425742574251
				],
				[
					4.099009900990092,
					-4.099009900990092
				],
				[
					5.1237623762376145,
					-4.440594059405933
				],
				[
					6.148514851485138,
					-4.782178217821774
				],
				[
					7.514851485148502,
					-4.782178217821774
				],
				[
					8.539603960396025,
					-5.1237623762376145
				],
				[
					9.90594059405939,
					-5.1237623762376145
				],
				[
					11.272277227722753,
					-5.1237623762376145
				],
				[
					12.297029702970276,
					-5.1237623762376145
				],
				[
					13.66336633663364,
					-4.440594059405933
				],
				[
					14.346534653465323,
					-4.099009900990092
				],
				[
					15.371287128712845,
					-3.757425742574251
				],
				[
					16.396039603960368,
					-2.732673267326728
				],
				[
					17.07920792079205,
					-2.049504950495046
				],
				[
					17.762376237623734,
					-1.024752475247523
				],
				[
					18.787128712871255,
					0
				],
				[
					19.128712871287096,
					1.024752475247523
				],
				[
					19.81188118811878,
					2.391089108910887
				],
				[
					20.495049504950458,
					3.757425742574251
				],
				[
					20.8366336633663,
					5.1237623762376145
				],
				[
					21.17821782178214,
					6.83168316831682
				],
				[
					21.519801980197983,
					8.198019801980184
				],
				[
					21.519801980197983,
					9.564356435643548
				],
				[
					21.519801980197983,
					10.930693069306912
				],
				[
					21.519801980197983,
					12.297029702970276
				],
				[
					21.519801980197983,
					13.321782178217799
				],
				[
					20.8366336633663,
					14.346534653465323
				],
				[
					20.495049504950458,
					15.371287128712845
				],
				[
					19.81188118811878,
					16.396039603960368
				],
				[
					19.128712871287096,
					17.07920792079205
				],
				[
					18.445544554455413,
					17.762376237623734
				],
				[
					17.420792079207892,
					18.445544554455413
				],
				[
					16.396039603960368,
					19.128712871287096
				],
				[
					15.029702970297004,
					19.470297029702937
				],
				[
					14.346534653465323,
					19.81188118811878
				],
				[
					13.321782178217799,
					20.15346534653462
				],
				[
					11.955445544554435,
					20.495049504950458
				],
				[
					10.930693069306912,
					20.495049504950458
				],
				[
					9.90594059405939,
					20.495049504950458
				],
				[
					9.222772277227707,
					20.495049504950458
				],
				[
					8.198019801980184,
					20.495049504950458
				],
				[
					7.173267326732661,
					20.495049504950458
				],
				[
					6.4900990099009785,
					19.81188118811878
				],
				[
					5.465346534653456,
					19.470297029702937
				],
				[
					4.440594059405933,
					18.787128712871255
				],
				[
					3.41584158415841,
					18.10396039603957
				],
				[
					2.732673267326728,
					17.07920792079205
				],
				[
					1.707920792079205,
					16.396039603960368
				],
				[
					1.024752475247523,
					15.371287128712845
				],
				[
					0,
					14.346534653465323
				],
				[
					-0.341584158415841,
					13.321782178217799
				],
				[
					-0.683168316831682,
					12.638613861386117
				],
				[
					-1.366336633663364,
					11.613861386138595
				],
				[
					-1.707920792079205,
					10.58910891089107
				],
				[
					-1.707920792079205,
					9.90594059405939
				],
				[
					-2.049504950495046,
					8.881188118811867
				],
				[
					-2.049504950495046,
					7.8564356435643425
				],
				[
					-2.049504950495046,
					7.173267326732661
				],
				[
					-2.049504950495046,
					6.148514851485138
				],
				[
					-2.049504950495046,
					5.465346534653456
				],
				[
					-2.049504950495046,
					4.440594059405933
				],
				[
					-2.049504950495046,
					3.757425742574251
				],
				[
					-2.049504950495046,
					3.074257425742569
				],
				[
					-2.049504950495046,
					2.391089108910887
				],
				[
					-2.049504950495046,
					1.707920792079205
				],
				[
					-2.049504950495046,
					1.366336633663364
				],
				[
					-2.049504950495046,
					1.024752475247523
				],
				[
					-2.049504950495046,
					0.683168316831682
				],
				[
					-2.049504950495046,
					0.341584158415841
				],
				[
					-2.049504950495046,
					0
				],
				[
					-2.391089108910887,
					-0.341584158415841
				],
				[
					-2.391089108910887,
					-0.683168316831682
				],
				[
					-2.391089108910887,
					-1.024752475247523
				],
				[
					-2.049504950495046,
					-1.024752475247523
				],
				[
					-1.707920792079205,
					-1.024752475247523
				],
				[
					-1.024752475247523,
					-1.024752475247523
				],
				[
					-0.683168316831682,
					-1.024752475247523
				],
				[
					-0.341584158415841,
					-1.024752475247523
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
			"version": 875,
			"versionNonce": 591055300,
			"isDeleted": false,
			"id": "xNmBnj2gp3FBOpiyfFF_X",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 1943.7791886331506,
			"y": -131.65969867075978,
			"strokeColor": "#2b8a3e",
			"backgroundColor": "transparent",
			"width": 26.643564356435597,
			"height": 112.38118811881169,
			"seed": 1596814509,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678225854534,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					1.707920792079205
				],
				[
					0,
					2.391089108910887
				],
				[
					0,
					3.41584158415841
				],
				[
					-0.341584158415841,
					5.1237623762376145
				],
				[
					-0.341584158415841,
					6.83168316831682
				],
				[
					-0.341584158415841,
					8.881188118811867
				],
				[
					-0.341584158415841,
					11.613861386138595
				],
				[
					-0.341584158415841,
					14.004950495049481
				],
				[
					-0.341584158415841,
					17.420792079207892
				],
				[
					-0.341584158415841,
					20.495049504950458
				],
				[
					-0.341584158415841,
					23.91089108910887
				],
				[
					-0.341584158415841,
					28.009900990098963
				],
				[
					-0.683168316831682,
					31.42574257425737
				],
				[
					-1.024752475247523,
					35.183168316831626
				],
				[
					-1.366336633663364,
					38.59900990099003
				],
				[
					-1.707920792079205,
					42.35643564356428
				],
				[
					-2.049504950495046,
					46.11386138613854
				],
				[
					-2.049504950495046,
					49.529702970296945
				],
				[
					-2.049504950495046,
					52.94554455445535
				],
				[
					-2.391089108910887,
					56.019801980197926
				],
				[
					-2.391089108910887,
					59.09405940594049
				],
				[
					-2.391089108910887,
					62.509900990098906
				],
				[
					-2.391089108910887,
					65.24257425742563
				],
				[
					-2.391089108910887,
					67.63366336633652
				],
				[
					-2.049504950495046,
					69.34158415841573
				],
				[
					-1.707920792079205,
					71.39108910891076
				],
				[
					-1.366336633663364,
					73.09900990098997
				],
				[
					-1.366336633663364,
					74.46534653465334
				],
				[
					-1.366336633663364,
					75.8316831683167
				],
				[
					-1.024752475247523,
					76.85643564356423
				],
				[
					-1.024752475247523,
					77.88118811881175
				],
				[
					-1.024752475247523,
					78.90594059405927
				],
				[
					-1.024752475247523,
					79.58910891089096
				],
				[
					-1.024752475247523,
					80.61386138613848
				],
				[
					-1.024752475247523,
					80.95544554455432
				],
				[
					-1.024752475247523,
					81.98019801980183
				],
				[
					-1.024752475247523,
					82.32178217821767
				],
				[
					-1.024752475247523,
					83.00495049504936
				],
				[
					-1.024752475247523,
					83.3465346534652
				],
				[
					-1.024752475247523,
					83.68811881188104
				],
				[
					-1.366336633663364,
					83.68811881188104
				],
				[
					-1.707920792079205,
					83.68811881188104
				],
				[
					-2.391089108910887,
					84.37128712871272
				],
				[
					-3.074257425742569,
					85.39603960396025
				],
				[
					-4.099009900990092,
					86.76237623762361
				],
				[
					-5.465346534653456,
					88.47029702970282
				],
				[
					-6.83168316831682,
					90.51980198019787
				],
				[
					-8.881188118811867,
					93.25247524752459
				],
				[
					-10.930693069306912,
					95.64356435643548
				],
				[
					-12.980198019801957,
					97.69306930693052
				],
				[
					-15.029702970297004,
					100.08415841584142
				],
				[
					-17.07920792079205,
					102.13366336633646
				],
				[
					-18.787128712871255,
					104.1831683168315
				],
				[
					-20.495049504950458,
					105.54950495049486
				],
				[
					-21.519801980197983,
					106.91584158415823
				],
				[
					-22.88613861386135,
					107.94059405940575
				],
				[
					-23.91089108910887,
					108.96534653465328
				],
				[
					-24.594059405940552,
					109.9900990099008
				],
				[
					-25.277227722772235,
					110.67326732673249
				],
				[
					-25.960396039603914,
					111.35643564356417
				],
				[
					-26.301980198019756,
					111.69801980198001
				],
				[
					-26.643564356435597,
					112.03960396039585
				],
				[
					-26.643564356435597,
					112.38118811881169
				],
				[
					-26.643564356435597,
					112.38118811881169
				]
			],
			"lastCommittedPoint": null,
			"simulatePressure": true,
			"pressures": []
		},
		{
			"type": "freedraw",
			"version": 887,
			"versionNonce": 1510122620,
			"isDeleted": false,
			"id": "tn_PGSVvm5EN7fZ6CpbZe",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 1943.7791886331506,
			"y": -47.62999570046293,
			"strokeColor": "#2b8a3e",
			"backgroundColor": "transparent",
			"width": 19.128712871287096,
			"height": 23.91089108910887,
			"seed": 1549031181,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678225854534,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					0.341584158415841,
					0
				],
				[
					1.024752475247523,
					0.341584158415841
				],
				[
					1.366336633663364,
					1.024752475247523
				],
				[
					2.391089108910887,
					2.049504950495046
				],
				[
					3.41584158415841,
					3.41584158415841
				],
				[
					4.099009900990092,
					4.440594059405933
				],
				[
					5.465346534653456,
					6.4900990099009785
				],
				[
					6.148514851485138,
					7.8564356435643425
				],
				[
					7.173267326732661,
					9.564356435643548
				],
				[
					8.198019801980184,
					10.930693069306912
				],
				[
					9.222772277227707,
					12.638613861386117
				],
				[
					9.90594059405939,
					13.66336633663364
				],
				[
					10.930693069306912,
					15.371287128712845
				],
				[
					11.955445544554435,
					16.396039603960368
				],
				[
					12.980198019801957,
					17.762376237623734
				],
				[
					14.004950495049481,
					18.787128712871255
				],
				[
					14.688118811881163,
					19.81188118811878
				],
				[
					15.712871287128685,
					20.8366336633663
				],
				[
					16.396039603960368,
					21.519801980197983
				],
				[
					17.07920792079205,
					22.202970297029665
				],
				[
					17.762376237623734,
					22.88613861386135
				],
				[
					18.445544554455413,
					23.22772277227719
				],
				[
					18.787128712871255,
					23.569306930693028
				],
				[
					19.128712871287096,
					23.91089108910887
				],
				[
					18.787128712871255,
					23.91089108910887
				],
				[
					18.445544554455413,
					23.569306930693028
				],
				[
					18.445544554455413,
					23.569306930693028
				]
			],
			"lastCommittedPoint": null,
			"simulatePressure": true,
			"pressures": []
		},
		{
			"type": "freedraw",
			"version": 892,
			"versionNonce": 944042308,
			"isDeleted": false,
			"id": "6QDi0VY0MPsNwkX9ZE1vA",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 1910.4902597402615,
			"y": -95.79336203709653,
			"strokeColor": "#2b8a3e",
			"backgroundColor": "transparent",
			"width": 61.82673267326722,
			"height": 3.757425742574251,
			"seed": 724561261,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678225854534,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					0.341584158415841,
					0
				],
				[
					1.366336633663364,
					0
				],
				[
					3.074257425742569,
					0
				],
				[
					5.465346534653456,
					0
				],
				[
					7.514851485148502,
					0
				],
				[
					10.58910891089107,
					0
				],
				[
					14.688118811881163,
					-0.341584158415841
				],
				[
					18.445544554455413,
					-0.341584158415841
				],
				[
					22.88613861386135,
					-0.683168316831682
				],
				[
					27.32673267326728,
					-0.683168316831682
				],
				[
					31.42574257425737,
					-1.024752475247523
				],
				[
					36.20792079207914,
					-1.366336633663364
				],
				[
					40.990099009900916,
					-1.707920792079205
				],
				[
					44.74752475247517,
					-2.049504950495046
				],
				[
					48.16336633663358,
					-2.391089108910887
				],
				[
					51.92079207920783,
					-2.732673267326728
				],
				[
					54.65346534653456,
					-2.732673267326728
				],
				[
					57.38613861386129,
					-3.41584158415841
				],
				[
					59.09405940594049,
					-3.41584158415841
				],
				[
					60.118811881188016,
					-3.41584158415841
				],
				[
					60.8019801980197,
					-3.757425742574251
				],
				[
					61.14356435643554,
					-3.757425742574251
				],
				[
					61.48514851485138,
					-3.757425742574251
				],
				[
					61.82673267326722,
					-3.757425742574251
				],
				[
					61.82673267326722,
					-3.757425742574251
				]
			],
			"lastCommittedPoint": null,
			"simulatePressure": true,
			"pressures": []
		},
		{
			"type": "text",
			"version": 454,
			"versionNonce": 263238908,
			"isDeleted": false,
			"id": "oPgvjwF9",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 1952.437229437231,
			"y": -98.00253652597348,
			"strokeColor": "#2b8a3e",
			"backgroundColor": "#fab005",
			"width": 91.699951171875,
			"height": 35,
			"seed": 453621709,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678225854534,
			"link": null,
			"locked": false,
			"fontSize": 28,
			"fontFamily": 1,
			"text": "client2",
			"rawText": "client2",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "client2",
			"lineHeight": 1.25,
			"baseline": 25
		},
		{
			"type": "freedraw",
			"version": 1049,
			"versionNonce": 144582852,
			"isDeleted": false,
			"id": "MSBMR03oh_LAHi1P--loZ",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 50,
			"angle": 0,
			"x": 2253.8732480390913,
			"y": -152.15474817571027,
			"strokeColor": "#2b8a3e",
			"backgroundColor": "transparent",
			"width": 23.91089108910887,
			"height": 25.618811881188076,
			"seed": 99998403,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678225854534,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					-0.341584158415841,
					0
				],
				[
					-0.341584158415841,
					-0.341584158415841
				],
				[
					-0.341584158415841,
					-0.683168316831682
				],
				[
					-0.341584158415841,
					-1.024752475247523
				],
				[
					-0.341584158415841,
					-1.366336633663364
				],
				[
					-0.341584158415841,
					-1.707920792079205
				],
				[
					0,
					-2.049504950495046
				],
				[
					0.341584158415841,
					-2.391089108910887
				],
				[
					0.683168316831682,
					-2.732673267326728
				],
				[
					1.366336633663364,
					-2.732673267326728
				],
				[
					2.049504950495046,
					-3.41584158415841
				],
				[
					2.391089108910887,
					-3.757425742574251
				],
				[
					3.074257425742569,
					-3.757425742574251
				],
				[
					4.099009900990092,
					-4.099009900990092
				],
				[
					5.1237623762376145,
					-4.440594059405933
				],
				[
					6.148514851485138,
					-4.782178217821774
				],
				[
					7.514851485148502,
					-4.782178217821774
				],
				[
					8.539603960396025,
					-5.1237623762376145
				],
				[
					9.90594059405939,
					-5.1237623762376145
				],
				[
					11.272277227722753,
					-5.1237623762376145
				],
				[
					12.297029702970276,
					-5.1237623762376145
				],
				[
					13.66336633663364,
					-4.440594059405933
				],
				[
					14.346534653465323,
					-4.099009900990092
				],
				[
					15.371287128712845,
					-3.757425742574251
				],
				[
					16.396039603960368,
					-2.732673267326728
				],
				[
					17.07920792079205,
					-2.049504950495046
				],
				[
					17.762376237623734,
					-1.024752475247523
				],
				[
					18.787128712871255,
					0
				],
				[
					19.128712871287096,
					1.024752475247523
				],
				[
					19.81188118811878,
					2.391089108910887
				],
				[
					20.495049504950458,
					3.757425742574251
				],
				[
					20.8366336633663,
					5.1237623762376145
				],
				[
					21.17821782178214,
					6.83168316831682
				],
				[
					21.519801980197983,
					8.198019801980184
				],
				[
					21.519801980197983,
					9.564356435643548
				],
				[
					21.519801980197983,
					10.930693069306912
				],
				[
					21.519801980197983,
					12.297029702970276
				],
				[
					21.519801980197983,
					13.321782178217799
				],
				[
					20.8366336633663,
					14.346534653465323
				],
				[
					20.495049504950458,
					15.371287128712845
				],
				[
					19.81188118811878,
					16.396039603960368
				],
				[
					19.128712871287096,
					17.07920792079205
				],
				[
					18.445544554455413,
					17.762376237623734
				],
				[
					17.420792079207892,
					18.445544554455413
				],
				[
					16.396039603960368,
					19.128712871287096
				],
				[
					15.029702970297004,
					19.470297029702937
				],
				[
					14.346534653465323,
					19.81188118811878
				],
				[
					13.321782178217799,
					20.15346534653462
				],
				[
					11.955445544554435,
					20.495049504950458
				],
				[
					10.930693069306912,
					20.495049504950458
				],
				[
					9.90594059405939,
					20.495049504950458
				],
				[
					9.222772277227707,
					20.495049504950458
				],
				[
					8.198019801980184,
					20.495049504950458
				],
				[
					7.173267326732661,
					20.495049504950458
				],
				[
					6.4900990099009785,
					19.81188118811878
				],
				[
					5.465346534653456,
					19.470297029702937
				],
				[
					4.440594059405933,
					18.787128712871255
				],
				[
					3.41584158415841,
					18.10396039603957
				],
				[
					2.732673267326728,
					17.07920792079205
				],
				[
					1.707920792079205,
					16.396039603960368
				],
				[
					1.024752475247523,
					15.371287128712845
				],
				[
					0,
					14.346534653465323
				],
				[
					-0.341584158415841,
					13.321782178217799
				],
				[
					-0.683168316831682,
					12.638613861386117
				],
				[
					-1.366336633663364,
					11.613861386138595
				],
				[
					-1.707920792079205,
					10.58910891089107
				],
				[
					-1.707920792079205,
					9.90594059405939
				],
				[
					-2.049504950495046,
					8.881188118811867
				],
				[
					-2.049504950495046,
					7.8564356435643425
				],
				[
					-2.049504950495046,
					7.173267326732661
				],
				[
					-2.049504950495046,
					6.148514851485138
				],
				[
					-2.049504950495046,
					5.465346534653456
				],
				[
					-2.049504950495046,
					4.440594059405933
				],
				[
					-2.049504950495046,
					3.757425742574251
				],
				[
					-2.049504950495046,
					3.074257425742569
				],
				[
					-2.049504950495046,
					2.391089108910887
				],
				[
					-2.049504950495046,
					1.707920792079205
				],
				[
					-2.049504950495046,
					1.366336633663364
				],
				[
					-2.049504950495046,
					1.024752475247523
				],
				[
					-2.049504950495046,
					0.683168316831682
				],
				[
					-2.049504950495046,
					0.341584158415841
				],
				[
					-2.049504950495046,
					0
				],
				[
					-2.391089108910887,
					-0.341584158415841
				],
				[
					-2.391089108910887,
					-0.683168316831682
				],
				[
					-2.391089108910887,
					-1.024752475247523
				],
				[
					-2.049504950495046,
					-1.024752475247523
				],
				[
					-1.707920792079205,
					-1.024752475247523
				],
				[
					-1.024752475247523,
					-1.024752475247523
				],
				[
					-0.683168316831682,
					-1.024752475247523
				],
				[
					-0.341584158415841,
					-1.024752475247523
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
			"version": 972,
			"versionNonce": 1984476540,
			"isDeleted": false,
			"id": "tIUoVb2AVsRNtt3JPsogc",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 50,
			"angle": 0,
			"x": 2263.7791886331506,
			"y": -131.65969867075978,
			"strokeColor": "#2b8a3e",
			"backgroundColor": "transparent",
			"width": 26.643564356435597,
			"height": 112.38118811881169,
			"seed": 143886947,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678225854534,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					1.707920792079205
				],
				[
					0,
					2.391089108910887
				],
				[
					0,
					3.41584158415841
				],
				[
					-0.341584158415841,
					5.1237623762376145
				],
				[
					-0.341584158415841,
					6.83168316831682
				],
				[
					-0.341584158415841,
					8.881188118811867
				],
				[
					-0.341584158415841,
					11.613861386138595
				],
				[
					-0.341584158415841,
					14.004950495049481
				],
				[
					-0.341584158415841,
					17.420792079207892
				],
				[
					-0.341584158415841,
					20.495049504950458
				],
				[
					-0.341584158415841,
					23.91089108910887
				],
				[
					-0.341584158415841,
					28.009900990098963
				],
				[
					-0.683168316831682,
					31.42574257425737
				],
				[
					-1.024752475247523,
					35.183168316831626
				],
				[
					-1.366336633663364,
					38.59900990099003
				],
				[
					-1.707920792079205,
					42.35643564356428
				],
				[
					-2.049504950495046,
					46.11386138613854
				],
				[
					-2.049504950495046,
					49.529702970296945
				],
				[
					-2.049504950495046,
					52.94554455445535
				],
				[
					-2.391089108910887,
					56.019801980197926
				],
				[
					-2.391089108910887,
					59.09405940594049
				],
				[
					-2.391089108910887,
					62.509900990098906
				],
				[
					-2.391089108910887,
					65.24257425742563
				],
				[
					-2.391089108910887,
					67.63366336633652
				],
				[
					-2.049504950495046,
					69.34158415841573
				],
				[
					-1.707920792079205,
					71.39108910891076
				],
				[
					-1.366336633663364,
					73.09900990098997
				],
				[
					-1.366336633663364,
					74.46534653465334
				],
				[
					-1.366336633663364,
					75.8316831683167
				],
				[
					-1.024752475247523,
					76.85643564356423
				],
				[
					-1.024752475247523,
					77.88118811881175
				],
				[
					-1.024752475247523,
					78.90594059405927
				],
				[
					-1.024752475247523,
					79.58910891089096
				],
				[
					-1.024752475247523,
					80.61386138613848
				],
				[
					-1.024752475247523,
					80.95544554455432
				],
				[
					-1.024752475247523,
					81.98019801980183
				],
				[
					-1.024752475247523,
					82.32178217821767
				],
				[
					-1.024752475247523,
					83.00495049504936
				],
				[
					-1.024752475247523,
					83.3465346534652
				],
				[
					-1.024752475247523,
					83.68811881188104
				],
				[
					-1.366336633663364,
					83.68811881188104
				],
				[
					-1.707920792079205,
					83.68811881188104
				],
				[
					-2.391089108910887,
					84.37128712871272
				],
				[
					-3.074257425742569,
					85.39603960396025
				],
				[
					-4.099009900990092,
					86.76237623762361
				],
				[
					-5.465346534653456,
					88.47029702970282
				],
				[
					-6.83168316831682,
					90.51980198019787
				],
				[
					-8.881188118811867,
					93.25247524752459
				],
				[
					-10.930693069306912,
					95.64356435643548
				],
				[
					-12.980198019801957,
					97.69306930693052
				],
				[
					-15.029702970297004,
					100.08415841584142
				],
				[
					-17.07920792079205,
					102.13366336633646
				],
				[
					-18.787128712871255,
					104.1831683168315
				],
				[
					-20.495049504950458,
					105.54950495049486
				],
				[
					-21.519801980197983,
					106.91584158415823
				],
				[
					-22.88613861386135,
					107.94059405940575
				],
				[
					-23.91089108910887,
					108.96534653465328
				],
				[
					-24.594059405940552,
					109.9900990099008
				],
				[
					-25.277227722772235,
					110.67326732673249
				],
				[
					-25.960396039603914,
					111.35643564356417
				],
				[
					-26.301980198019756,
					111.69801980198001
				],
				[
					-26.643564356435597,
					112.03960396039585
				],
				[
					-26.643564356435597,
					112.38118811881169
				],
				[
					-26.643564356435597,
					112.38118811881169
				]
			],
			"lastCommittedPoint": null,
			"simulatePressure": true,
			"pressures": []
		},
		{
			"type": "freedraw",
			"version": 984,
			"versionNonce": 2011459652,
			"isDeleted": false,
			"id": "Qi2OXc6Nja0qIIhmszo6L",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 50,
			"angle": 0,
			"x": 2263.7791886331506,
			"y": -47.62999570046293,
			"strokeColor": "#2b8a3e",
			"backgroundColor": "transparent",
			"width": 19.128712871287096,
			"height": 23.91089108910887,
			"seed": 924468739,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678225854534,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					0.341584158415841,
					0
				],
				[
					1.024752475247523,
					0.341584158415841
				],
				[
					1.366336633663364,
					1.024752475247523
				],
				[
					2.391089108910887,
					2.049504950495046
				],
				[
					3.41584158415841,
					3.41584158415841
				],
				[
					4.099009900990092,
					4.440594059405933
				],
				[
					5.465346534653456,
					6.4900990099009785
				],
				[
					6.148514851485138,
					7.8564356435643425
				],
				[
					7.173267326732661,
					9.564356435643548
				],
				[
					8.198019801980184,
					10.930693069306912
				],
				[
					9.222772277227707,
					12.638613861386117
				],
				[
					9.90594059405939,
					13.66336633663364
				],
				[
					10.930693069306912,
					15.371287128712845
				],
				[
					11.955445544554435,
					16.396039603960368
				],
				[
					12.980198019801957,
					17.762376237623734
				],
				[
					14.004950495049481,
					18.787128712871255
				],
				[
					14.688118811881163,
					19.81188118811878
				],
				[
					15.712871287128685,
					20.8366336633663
				],
				[
					16.396039603960368,
					21.519801980197983
				],
				[
					17.07920792079205,
					22.202970297029665
				],
				[
					17.762376237623734,
					22.88613861386135
				],
				[
					18.445544554455413,
					23.22772277227719
				],
				[
					18.787128712871255,
					23.569306930693028
				],
				[
					19.128712871287096,
					23.91089108910887
				],
				[
					18.787128712871255,
					23.91089108910887
				],
				[
					18.445544554455413,
					23.569306930693028
				],
				[
					18.445544554455413,
					23.569306930693028
				]
			],
			"lastCommittedPoint": null,
			"simulatePressure": true,
			"pressures": []
		},
		{
			"type": "freedraw",
			"version": 989,
			"versionNonce": 990684668,
			"isDeleted": false,
			"id": "RVFU0mNaN-ciMc6_9wdxW",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 50,
			"angle": 0,
			"x": 2230.4902597402615,
			"y": -95.79336203709653,
			"strokeColor": "#2b8a3e",
			"backgroundColor": "transparent",
			"width": 61.82673267326722,
			"height": 3.757425742574251,
			"seed": 1216908707,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678225854534,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					0.341584158415841,
					0
				],
				[
					1.366336633663364,
					0
				],
				[
					3.074257425742569,
					0
				],
				[
					5.465346534653456,
					0
				],
				[
					7.514851485148502,
					0
				],
				[
					10.58910891089107,
					0
				],
				[
					14.688118811881163,
					-0.341584158415841
				],
				[
					18.445544554455413,
					-0.341584158415841
				],
				[
					22.88613861386135,
					-0.683168316831682
				],
				[
					27.32673267326728,
					-0.683168316831682
				],
				[
					31.42574257425737,
					-1.024752475247523
				],
				[
					36.20792079207914,
					-1.366336633663364
				],
				[
					40.990099009900916,
					-1.707920792079205
				],
				[
					44.74752475247517,
					-2.049504950495046
				],
				[
					48.16336633663358,
					-2.391089108910887
				],
				[
					51.92079207920783,
					-2.732673267326728
				],
				[
					54.65346534653456,
					-2.732673267326728
				],
				[
					57.38613861386129,
					-3.41584158415841
				],
				[
					59.09405940594049,
					-3.41584158415841
				],
				[
					60.118811881188016,
					-3.41584158415841
				],
				[
					60.8019801980197,
					-3.757425742574251
				],
				[
					61.14356435643554,
					-3.757425742574251
				],
				[
					61.48514851485138,
					-3.757425742574251
				],
				[
					61.82673267326722,
					-3.757425742574251
				],
				[
					61.82673267326722,
					-3.757425742574251
				]
			],
			"lastCommittedPoint": null,
			"simulatePressure": true,
			"pressures": []
		},
		{
			"type": "text",
			"version": 552,
			"versionNonce": 1173735364,
			"isDeleted": false,
			"id": "30EbKHJE",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 50,
			"angle": 0,
			"x": 2272.437229437231,
			"y": -98.00253652597348,
			"strokeColor": "#2b8a3e",
			"backgroundColor": "#fab005",
			"width": 91.0279541015625,
			"height": 35,
			"seed": 1271394947,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678225854534,
			"link": null,
			"locked": false,
			"fontSize": 28,
			"fontFamily": 1,
			"text": "client0",
			"rawText": "client0",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "client0",
			"lineHeight": 1.25,
			"baseline": 25
		},
		{
			"type": "arrow",
			"version": 676,
			"versionNonce": 1059886149,
			"isDeleted": false,
			"id": "BVh-0BbHH4KPrn__wnoWu",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 50,
			"angle": 0,
			"x": 1816.4372294372308,
			"y": -27.502536525973476,
			"strokeColor": "#000000",
			"backgroundColor": "#fab005",
			"width": 334.0000000000002,
			"height": 59.99999999999999,
			"seed": 1781683651,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 2
			},
			"boundElements": [],
			"updated": 1714617781982,
			"link": null,
			"locked": false,
			"startBinding": {
				"elementId": "Wm4yarVLLfru35ZvCaPVP",
				"gap": 9.5,
				"focus": -0.48659544446683795
			},
			"endBinding": {
				"elementId": "5LgKy0k5KE_mmFwKPZUiE",
				"gap": 7.5,
				"focus": 0.07529798602547952
			},
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"points": [
				[
					0,
					0
				],
				[
					118,
					59.99999999999999
				],
				[
					334.0000000000002,
					58.242155016169725
				]
			]
		},
		{
			"type": "text",
			"version": 213,
			"versionNonce": 116404036,
			"isDeleted": false,
			"id": "ll4xyfXs",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -257.20562770562583,
			"y": -440.31767451298686,
			"strokeColor": "#c92a2a",
			"backgroundColor": "#fab005",
			"width": 563.1917724609375,
			"height": 35,
			"seed": 31152771,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678225854534,
			"link": null,
			"locked": false,
			"fontSize": 28,
			"fontFamily": 1,
			"text": "NEVER update a replicated value locally",
			"rawText": "NEVER update a replicated value locally",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "NEVER update a replicated value locally",
			"lineHeight": 1.25,
			"baseline": 25
		},
		{
			"type": "text",
			"version": 343,
			"versionNonce": 1121998588,
			"isDeleted": false,
			"id": "GH2rUG4Q",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -257.20562770562583,
			"y": 179.68232548701314,
			"strokeColor": "#2b8a3e",
			"backgroundColor": "#fab005",
			"width": 605.331787109375,
			"height": 35,
			"seed": 1836332781,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678225854534,
			"link": null,
			"locked": false,
			"fontSize": 28,
			"fontFamily": 1,
			"text": "ALWAYS update a replicated value via RPC",
			"rawText": "ALWAYS update a replicated value via RPC",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "ALWAYS update a replicated value via RPC",
			"lineHeight": 1.25,
			"baseline": 25
		},
		{
			"type": "text",
			"version": 560,
			"versionNonce": 456238788,
			"isDeleted": false,
			"id": "UeK5RiiD",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 1012.7943722943742,
			"y": -448.31767451298686,
			"strokeColor": "#c92a2a",
			"backgroundColor": "#fab005",
			"width": 438.75982666015625,
			"height": 35,
			"seed": 930099597,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678225854534,
			"link": null,
			"locked": false,
			"fontSize": 28,
			"fontFamily": 1,
			"text": "NEVER have effects replicated.",
			"rawText": "NEVER have effects replicated.",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "NEVER have effects replicated.",
			"lineHeight": 1.25,
			"baseline": 25
		},
		{
			"type": "line",
			"version": 288,
			"versionNonce": 657725308,
			"isDeleted": false,
			"id": "l8xR-GYoWO07QD-fxdLhs",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -589.2056277056258,
			"y": 788.1823254870131,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 2790,
			"height": 0,
			"seed": 181849540,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 2
			},
			"boundElements": [],
			"updated": 1678225854534,
			"link": null,
			"locked": false,
			"startBinding": null,
			"endBinding": null,
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"points": [
				[
					0,
					0
				],
				[
					2790,
					0
				]
			]
		},
		{
			"type": "text",
			"version": 376,
			"versionNonce": 660090436,
			"isDeleted": false,
			"id": "hyyxHDDx",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -519.8722943722923,
			"y": 1506.34899215368,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 2181.09375,
			"height": 135.36000000000013,
			"seed": 1814749948,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [
				{
					"id": "oS2eMtixnznwOvH9Bs3sp",
					"type": "arrow"
				}
			],
			"updated": 1678225854534,
			"link": null,
			"locked": false,
			"customData": {
				"legacyTextWrap": true
			},
			"fontSize": 112.80000000000011,
			"fontFamily": 3,
			"text": "AddToAnySlot(ItemInstance, Owner)",
			"rawText": "AddToAnySlot(ItemInstance, Owner)",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "AddToAnySlot(ItemInstance, Owner)",
			"lineHeight": 1.2,
			"baseline": 109
		},
		{
			"type": "text",
			"version": 1359,
			"versionNonce": 1010550780,
			"isDeleted": false,
			"id": "aRPfWKU2",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -327.20562770562583,
			"y": 1701.6823254870133,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 1853.90625,
			"height": 571.2,
			"seed": 1902456772,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678225854534,
			"link": null,
			"locked": false,
			"fontSize": 28,
			"fontFamily": 3,
			"text": "If ItemInstance.ItemDef.MaxStackSize > 0\n    - Add to existing stack\n        - FindSlotsOfItem(ItemDef)\n            - Loop through all slots, and return matched slots.\n        - Loop through matchedSlots\n            - availableSpace = matchedSlot.itemInstance.itemDef.maxStackSize - matchedSlot.itemInstance.quantity;\n            - if availableSpace > 0;\n            - amountToAdd = min(ItemInstance.quantity, availableSpace)\n            - matchedSlot.itemInstance.quantity += amountToAdd;\n            - ItemInstance.quantity -= amountToAdd;\n    - If ItemInstance.quantity <=0, pickup is complete.\n      and remove itemInstance from owner's replicated list.\n\n- Find free slot\n    - loop through slots, return first slot where itemInstance == nullptr;\n- if slot found, Set itemSlot.itemInstance to ItemInstance and remove itemInstance from owner's replicated list.\n- if none free, return fail.",
			"rawText": "If ItemInstance.ItemDef.MaxStackSize > 0\n    - Add to existing stack\n        - FindSlotsOfItem(ItemDef)\n            - Loop through all slots, and return matched slots.\n        - Loop through matchedSlots\n            - availableSpace = matchedSlot.itemInstance.itemDef.maxStackSize - matchedSlot.itemInstance.quantity;\n            - if availableSpace > 0;\n            - amountToAdd = min(ItemInstance.quantity, availableSpace)\n            - matchedSlot.itemInstance.quantity += amountToAdd;\n            - ItemInstance.quantity -= amountToAdd;\n    - If ItemInstance.quantity <=0, pickup is complete.\n      and remove itemInstance from owner's replicated list.\n\n- Find free slot\n    - loop through slots, return first slot where itemInstance == nullptr;\n- if slot found, Set itemSlot.itemInstance to ItemInstance and remove itemInstance from owner's replicated list.\n- if none free, return fail.",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "If ItemInstance.ItemDef.MaxStackSize > 0\n    - Add to existing stack\n        - FindSlotsOfItem(ItemDef)\n            - Loop through all slots, and return matched slots.\n        - Loop through matchedSlots\n            - availableSpace = matchedSlot.itemInstance.itemDef.maxStackSize - matchedSlot.itemInstance.quantity;\n            - if availableSpace > 0;\n            - amountToAdd = min(ItemInstance.quantity, availableSpace)\n            - matchedSlot.itemInstance.quantity += amountToAdd;\n            - ItemInstance.quantity -= amountToAdd;\n    - If ItemInstance.quantity <=0, pickup is complete.\n      and remove itemInstance from owner's replicated list.\n\n- Find free slot\n    - loop through slots, return first slot where itemInstance == nullptr;\n- if slot found, Set itemSlot.itemInstance to ItemInstance and remove itemInstance from owner's replicated list.\n- if none free, return fail.",
			"lineHeight": 1.2,
			"baseline": 564
		},
		{
			"type": "text",
			"version": 308,
			"versionNonce": 205637060,
			"isDeleted": false,
			"id": "FqlQ5TqG",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -207.20562770562583,
			"y": 2393.6823254870133,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 410.15625,
			"height": 33.6,
			"seed": 743039100,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678225854534,
			"link": null,
			"locked": false,
			"fontSize": 28,
			"fontFamily": 3,
			"text": "Inventory is full - fail.",
			"rawText": "Inventory is full - fail.",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Inventory is full - fail.",
			"lineHeight": 1.2,
			"baseline": 26
		},
		{
			"type": "text",
			"version": 438,
			"versionNonce": 637102204,
			"isDeleted": false,
			"id": "yt3NkRQb",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -347.20562770562583,
			"y": 1149.682325487013,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 1784.53125,
			"height": 135.36000000000013,
			"seed": 386814204,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678225854534,
			"link": null,
			"locked": false,
			"fontSize": 112.80000000000011,
			"fontFamily": 3,
			"text": "CreateItemInstance(ItemDef)",
			"rawText": "CreateItemInstance(ItemDef)",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "CreateItemInstance(ItemDef)",
			"lineHeight": 1.2,
			"baseline": 109
		},
		{
			"type": "arrow",
			"version": 165,
			"versionNonce": 1594649924,
			"isDeleted": false,
			"id": "oS2eMtixnznwOvH9Bs3sp",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 470.79437229437417,
			"y": 1260.1823254870133,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 25.358082160148456,
			"height": 226.66666666666697,
			"seed": 1558216004,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 2
			},
			"boundElements": [],
			"updated": 1678225854534,
			"link": null,
			"locked": false,
			"startBinding": null,
			"endBinding": {
				"elementId": "hyyxHDDx",
				"focus": -0.0598172363305902,
				"gap": 19.499999999999773
			},
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"points": [
				[
					0,
					0
				],
				[
					25.358082160148456,
					226.66666666666697
				]
			]
		},
		{
			"type": "rectangle",
			"version": 275,
			"versionNonce": 942602492,
			"isDeleted": false,
			"id": "UgPQZjob-hjg7FaJBIBgU",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -555.2056277056256,
			"y": 1042.1823254870135,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 2183.999999999999,
			"height": 1515.9999999999998,
			"seed": 306275652,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"boundElements": [
				{
					"id": "RykkQRKyEIfEfWiZyISoH",
					"type": "arrow"
				},
				{
					"id": "gGbOv9W52T0GEH_mmeCBJ",
					"type": "arrow"
				},
				{
					"id": "9bhMTXoNm6eozKP-CW1HU",
					"type": "arrow"
				}
			],
			"updated": 1678225854534,
			"link": null,
			"locked": false,
			"customData": {
				"legacyTextWrap": true
			}
		},
		{
			"type": "text",
			"version": 63,
			"versionNonce": 1628841156,
			"isDeleted": false,
			"id": "fpnS71hL",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -543.2056277056256,
			"y": 916.6823254870135,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 318.4453125,
			"height": 108.70588235294116,
			"seed": 398522364,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678225854534,
			"link": null,
			"locked": false,
			"fontSize": 90.58823529411764,
			"fontFamily": 3,
			"text": "Player",
			"rawText": "Player",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Player",
			"lineHeight": 1.2,
			"baseline": 87
		},
		{
			"type": "rectangle",
			"version": 533,
			"versionNonce": 2120120700,
			"isDeleted": false,
			"id": "3PuV1rlydV3gyqlkfFxJT",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 2654.302234063006,
			"y": 1417.0002029220777,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 780,
			"height": 585.7142857142858,
			"seed": 203192516,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"boundElements": [],
			"updated": 1678225854534,
			"link": null,
			"locked": false
		},
		{
			"type": "text",
			"version": 264,
			"versionNonce": 2013064260,
			"isDeleted": false,
			"id": "JYa583UC",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 2658.302234063006,
			"y": 1337.2144886363635,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 329.033203125,
			"height": 61.270588235294085,
			"seed": 311190724,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678225854534,
			"link": null,
			"locked": false,
			"fontSize": 51.05882352941174,
			"fontFamily": 3,
			"text": "LootManager",
			"rawText": "LootManager",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "LootManager",
			"lineHeight": 1.2,
			"baseline": 49
		},
		{
			"type": "text",
			"version": 299,
			"versionNonce": 1137306108,
			"isDeleted": false,
			"id": "9quahZEF",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 2668.587948348721,
			"y": 1457.2144886363633,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 754.6875,
			"height": 33.6,
			"seed": 81524932,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [
				{
					"id": "RykkQRKyEIfEfWiZyISoH",
					"type": "arrow"
				}
			],
			"updated": 1678225854534,
			"link": null,
			"locked": false,
			"customData": {
				"legacyTextWrap": true
			},
			"fontSize": 28,
			"fontFamily": 3,
			"text": "SpawnToInventory(InventoryComp, ItemDef, Qty);",
			"rawText": "SpawnToInventory(InventoryComp, ItemDef, Qty);",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "SpawnToInventory(InventoryComp, ItemDef, Qty);",
			"lineHeight": 1.2,
			"baseline": 26
		},
		{
			"type": "text",
			"version": 418,
			"versionNonce": 631161796,
			"isDeleted": false,
			"id": "Wm1USiRh",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 2686.365726126499,
			"y": 1673.087504509379,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 721.875,
			"height": 33.6,
			"seed": 1115971068,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [
				{
					"id": "gGbOv9W52T0GEH_mmeCBJ",
					"type": "arrow"
				}
			],
			"updated": 1678225854534,
			"link": null,
			"locked": false,
			"customData": {
				"legacyTextWrap": true
			},
			"fontSize": 28,
			"fontFamily": 3,
			"text": "SpawnToWorldForPlayer(Player, ItemDef, Qty);",
			"rawText": "SpawnToWorldForPlayer(Player, ItemDef, Qty);",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "SpawnToWorldForPlayer(Player, ItemDef, Qty);",
			"lineHeight": 1.2,
			"baseline": 26
		},
		{
			"type": "text",
			"version": 483,
			"versionNonce": 460540540,
			"isDeleted": false,
			"id": "H8pbU3nq",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 2697.47683723761,
			"y": 1888.960520382395,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 442.96875,
			"height": 33.6,
			"seed": 44425852,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [
				{
					"id": "9bhMTXoNm6eozKP-CW1HU",
					"type": "arrow"
				}
			],
			"updated": 1678225854534,
			"link": null,
			"locked": false,
			"customData": {
				"legacyTextWrap": true
			},
			"fontSize": 28,
			"fontFamily": 3,
			"text": "SpawnToWorld(ItemDef, Qty);",
			"rawText": "SpawnToWorld(ItemDef, Qty);",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "SpawnToWorld(ItemDef, Qty);",
			"lineHeight": 1.2,
			"baseline": 26
		},
		{
			"type": "arrow",
			"version": 753,
			"versionNonce": 1682244,
			"isDeleted": false,
			"id": "RykkQRKyEIfEfWiZyISoH",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 2660.016519777292,
			"y": 1458.1005032271057,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 1014.2857142857151,
			"height": 6.602351310662016,
			"seed": 423632196,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 2
			},
			"boundElements": [
				{
					"type": "text",
					"id": "A28OuO49"
				}
			],
			"updated": 1678225854534,
			"link": null,
			"locked": false,
			"customData": {
				"legacyTextWrap": true
			},
			"startBinding": {
				"elementId": "9quahZEF",
				"focus": 0.9573454117785556,
				"gap": 8.571428571428896
			},
			"endBinding": {
				"elementId": "UgPQZjob-hjg7FaJBIBgU",
				"focus": -0.4290386571753203,
				"gap": 16.93643319720354
			},
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"points": [
				[
					0,
					0
				],
				[
					-1014.2857142857151,
					6.602351310662016
				]
			]
		},
		{
			"type": "text",
			"version": 258,
			"versionNonce": 1746705148,
			"isDeleted": false,
			"id": "A28OuO49",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 1717.3736626344344,
			"y": 1410.4016788824367,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 689.0625,
			"height": 100.80000000000001,
			"seed": 1712965372,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678225854534,
			"link": null,
			"locked": false,
			"fontSize": 28,
			"fontFamily": 3,
			"text": "Item Goes Straight to inventory component.\n(If inventory is full,\nSpawnToWorldForPlayer will be called).",
			"rawText": "Item Goes Straight to inventory component.\n(If inventory is full, SpawnToWorldForPlayer will be called).",
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "RykkQRKyEIfEfWiZyISoH",
			"originalText": "Item Goes Straight to inventory component.\n(If inventory is full, SpawnToWorldForPlayer will be called).",
			"lineHeight": 1.2,
			"baseline": 93
		},
		{
			"type": "arrow",
			"version": 560,
			"versionNonce": 701211332,
			"isDeleted": false,
			"id": "gGbOv9W52T0GEH_mmeCBJ",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 2685.365726126499,
			"y": 1686.6949996448363,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 1051.0634920634934,
			"height": 16.65193505474508,
			"seed": 1521240828,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 2
			},
			"boundElements": [
				{
					"type": "text",
					"id": "8EpYyyVS"
				}
			],
			"updated": 1678225854534,
			"link": null,
			"locked": false,
			"customData": {
				"legacyTextWrap": true
			},
			"startBinding": {
				"elementId": "Wm1USiRh",
				"focus": 0.4023371221019798,
				"gap": 1
			},
			"endBinding": {
				"elementId": "UgPQZjob-hjg7FaJBIBgU",
				"focus": -0.10247335254407902,
				"gap": 5.507861768631983
			},
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"points": [
				[
					0,
					0
				],
				[
					-1051.0634920634934,
					16.65193505474508
				]
			]
		},
		{
			"type": "text",
			"version": 271,
			"versionNonce": 1682430844,
			"isDeleted": false,
			"id": "8EpYyyVS",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 1683.3339800947524,
			"y": 1644.0209671722089,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 689.0625,
			"height": 134.4,
			"seed": 1866727164,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678225854534,
			"link": null,
			"locked": false,
			"fontSize": 28,
			"fontFamily": 3,
			"text": "Server spawns a non-replicated world-item.\nWhen world-item is picked up, send RPC to\nLootManager, to call SpawnToInventory for\nthe players inventory.",
			"rawText": "Server spawns a non-replicated world-item.\nWhen world-item is picked up, send RPC to LootManager, to call SpawnToInventory for the players inventory.",
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "gGbOv9W52T0GEH_mmeCBJ",
			"originalText": "Server spawns a non-replicated world-item.\nWhen world-item is picked up, send RPC to LootManager, to call SpawnToInventory for the players inventory.",
			"lineHeight": 1.2,
			"baseline": 127
		},
		{
			"type": "arrow",
			"version": 408,
			"versionNonce": 1230154308,
			"isDeleted": false,
			"id": "9bhMTXoNm6eozKP-CW1HU",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 2683.191122951895,
			"y": 1914.887940167644,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 1044.4444444444448,
			"height": 3.1655515044785716,
			"seed": 778243396,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 2
			},
			"boundElements": [
				{
					"type": "text",
					"id": "xGyAvd8N"
				}
			],
			"updated": 1678225854534,
			"link": null,
			"locked": false,
			"customData": {
				"legacyTextWrap": true
			},
			"startBinding": {
				"elementId": "H8pbU3nq",
				"focus": -0.4628623870612818,
				"gap": 14.28571428571513
			},
			"endBinding": {
				"elementId": "UgPQZjob-hjg7FaJBIBgU",
				"focus": 0.15921380956878828,
				"gap": 9.952306213077009
			},
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"points": [
				[
					0,
					0
				],
				[
					-1044.4444444444448,
					3.1655515044785716
				]
			]
		},
		{
			"type": "text",
			"version": 184,
			"versionNonce": 708250620,
			"isDeleted": false,
			"id": "xGyAvd8N",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 1684.468900729673,
			"y": 1882.4707159198833,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 721.875,
			"height": 100.80000000000001,
			"seed": 2010647364,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678225854534,
			"link": null,
			"locked": false,
			"fontSize": 28,
			"fontFamily": 3,
			"text": "Loot Manager spawns a replicated world-item,\nwhoever picks it up, gets the item added to\ntheir inventory.",
			"rawText": "Loot Manager spawns a replicated world-item, whoever picks it up, gets the item added to their inventory.",
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "9bhMTXoNm6eozKP-CW1HU",
			"originalText": "Loot Manager spawns a replicated world-item, whoever picks it up, gets the item added to their inventory.",
			"lineHeight": 1.2,
			"baseline": 93
		},
		{
			"type": "rectangle",
			"version": 637,
			"versionNonce": 26001860,
			"isDeleted": false,
			"id": "wHoXR5WfAtGWYSQpKujOM",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -984.8088770481057,
			"y": 2925.9684568903285,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 286.66666666666663,
			"height": 316.6666666666665,
			"seed": 1320162500,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"boundElements": [
				{
					"id": "iym63NNNa5fUQ0mOcMUq9",
					"type": "arrow"
				}
			],
			"updated": 1678225854534,
			"link": null,
			"locked": false,
			"customData": {
				"legacyTextWrap": true
			}
		},
		{
			"type": "rectangle",
			"version": 664,
			"versionNonce": 1005333628,
			"isDeleted": false,
			"id": "ehstlAznrZucqev200XJt",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -671.4755437147722,
			"y": 2925.9684568903285,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 286.66666666666663,
			"height": 316.6666666666665,
			"seed": 138828540,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"boundElements": [
				{
					"id": "iym63NNNa5fUQ0mOcMUq9",
					"type": "arrow"
				}
			],
			"updated": 1678225854534,
			"link": null,
			"locked": false,
			"customData": {
				"legacyTextWrap": true
			}
		},
		{
			"type": "freedraw",
			"version": 330,
			"versionNonce": 1771563332,
			"isDeleted": false,
			"id": "6JMzv46Uy4447kLbHC8Bp",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 1221.8577896185604,
			"y": 2949.301790223662,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 236.66666666666697,
			"height": 230,
			"seed": 429444220,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678225854534,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					3.3333333333339397,
					0
				],
				[
					6.66666666666697,
					-3.333333333333485
				],
				[
					13.33333333333394,
					-3.333333333333485
				],
				[
					26.66666666666697,
					-6.666666666666515
				],
				[
					43.33333333333394,
					-6.666666666666515
				],
				[
					60,
					-6.666666666666515
				],
				[
					86.66666666666697,
					-10
				],
				[
					96.66666666666697,
					-10
				],
				[
					110,
					-13.333333333333485
				],
				[
					130,
					-13.333333333333485
				],
				[
					146.66666666666697,
					-16.666666666666515
				],
				[
					160,
					-16.666666666666515
				],
				[
					173.33333333333394,
					-16.666666666666515
				],
				[
					186.66666666666697,
					-16.666666666666515
				],
				[
					193.33333333333394,
					-16.666666666666515
				],
				[
					200,
					-16.666666666666515
				],
				[
					203.33333333333394,
					-16.666666666666515
				],
				[
					203.33333333333394,
					-13.333333333333485
				],
				[
					203.33333333333394,
					-10
				],
				[
					203.33333333333394,
					0
				],
				[
					203.33333333333394,
					13.333333333333485
				],
				[
					203.33333333333394,
					30
				],
				[
					203.33333333333394,
					43.333333333333485
				],
				[
					203.33333333333394,
					60
				],
				[
					203.33333333333394,
					76.66666666666652
				],
				[
					206.66666666666697,
					93.33333333333348
				],
				[
					210,
					113.33333333333348
				],
				[
					213.33333333333394,
					126.66666666666652
				],
				[
					216.66666666666697,
					153.33333333333348
				],
				[
					216.66666666666697,
					160
				],
				[
					223.33333333333394,
					166.66666666666652
				],
				[
					223.33333333333394,
					173.33333333333348
				],
				[
					226.66666666666697,
					176.66666666666652
				],
				[
					230,
					180
				],
				[
					230,
					186.66666666666652
				],
				[
					233.33333333333394,
					186.66666666666652
				],
				[
					236.66666666666697,
					190
				],
				[
					236.66666666666697,
					193.33333333333348
				],
				[
					233.33333333333394,
					193.33333333333348
				],
				[
					230,
					196.66666666666652
				],
				[
					226.66666666666697,
					196.66666666666652
				],
				[
					216.66666666666697,
					200
				],
				[
					206.66666666666697,
					200
				],
				[
					196.66666666666697,
					203.33333333333348
				],
				[
					190,
					203.33333333333348
				],
				[
					176.66666666666697,
					203.33333333333348
				],
				[
					163.33333333333394,
					203.33333333333348
				],
				[
					150,
					203.33333333333348
				],
				[
					136.66666666666697,
					206.66666666666652
				],
				[
					110,
					206.66666666666652
				],
				[
					100,
					206.66666666666652
				],
				[
					90,
					206.66666666666652
				],
				[
					73.33333333333394,
					206.66666666666652
				],
				[
					60,
					206.66666666666652
				],
				[
					50,
					206.66666666666652
				],
				[
					36.66666666666697,
					210
				],
				[
					26.66666666666697,
					210
				],
				[
					20,
					213.33333333333348
				],
				[
					10,
					213.33333333333348
				],
				[
					6.66666666666697,
					213.33333333333348
				],
				[
					6.66666666666697,
					210
				],
				[
					6.66666666666697,
					203.33333333333348
				],
				[
					10,
					193.33333333333348
				],
				[
					10,
					183.33333333333348
				],
				[
					13.33333333333394,
					170
				],
				[
					16.66666666666697,
					156.66666666666652
				],
				[
					16.66666666666697,
					143.33333333333348
				],
				[
					16.66666666666697,
					123.33333333333348
				],
				[
					16.66666666666697,
					113.33333333333348
				],
				[
					16.66666666666697,
					86.66666666666652
				],
				[
					16.66666666666697,
					76.66666666666652
				],
				[
					16.66666666666697,
					70
				],
				[
					16.66666666666697,
					63.333333333333485
				],
				[
					16.66666666666697,
					60
				],
				[
					16.66666666666697,
					53.333333333333485
				],
				[
					13.33333333333394,
					46.666666666666515
				],
				[
					13.33333333333394,
					40
				],
				[
					13.33333333333394,
					33.333333333333485
				],
				[
					13.33333333333394,
					30
				],
				[
					10,
					26.666666666666515
				],
				[
					10,
					23.333333333333485
				],
				[
					10,
					20
				],
				[
					10,
					16.666666666666515
				],
				[
					10,
					13.333333333333485
				],
				[
					10,
					10
				],
				[
					10,
					6.666666666666515
				],
				[
					6.66666666666697,
					6.666666666666515
				],
				[
					6.66666666666697,
					3.333333333333485
				],
				[
					6.66666666666697,
					0
				],
				[
					6.66666666666697,
					-3.333333333333485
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
			"version": 342,
			"versionNonce": 187251964,
			"isDeleted": false,
			"id": "91WThWoPRViuSvmzUwdwh",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 1505.1911229518944,
			"y": 2935.9684568903285,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 223.33333333333303,
			"height": 243.33333333333348,
			"seed": 71779324,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678225854534,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					3.33333333333303,
					0
				],
				[
					10,
					0
				],
				[
					16.66666666666606,
					0
				],
				[
					26.66666666666606,
					0
				],
				[
					46.66666666666606,
					0
				],
				[
					53.33333333333303,
					-3.33333333333303
				],
				[
					60,
					-3.33333333333303
				],
				[
					76.66666666666606,
					-3.33333333333303
				],
				[
					90,
					-3.33333333333303
				],
				[
					103.33333333333303,
					-6.666666666666515
				],
				[
					120,
					-6.666666666666515
				],
				[
					143.33333333333303,
					-6.666666666666515
				],
				[
					150,
					-6.666666666666515
				],
				[
					156.66666666666606,
					-6.666666666666515
				],
				[
					170,
					-6.666666666666515
				],
				[
					180,
					-6.666666666666515
				],
				[
					190,
					-6.666666666666515
				],
				[
					196.66666666666697,
					-6.666666666666515
				],
				[
					200,
					-6.666666666666515
				],
				[
					203.33333333333303,
					-6.666666666666515
				],
				[
					203.33333333333303,
					-3.33333333333303
				],
				[
					203.33333333333303,
					13.333333333333485
				],
				[
					203.33333333333303,
					16.66666666666697
				],
				[
					203.33333333333303,
					26.66666666666697
				],
				[
					203.33333333333303,
					40
				],
				[
					203.33333333333303,
					50
				],
				[
					206.66666666666697,
					80
				],
				[
					206.66666666666697,
					86.66666666666697
				],
				[
					206.66666666666697,
					106.66666666666697
				],
				[
					206.66666666666697,
					130
				],
				[
					206.66666666666697,
					146.66666666666697
				],
				[
					206.66666666666697,
					163.33333333333348
				],
				[
					206.66666666666697,
					176.66666666666697
				],
				[
					210,
					200
				],
				[
					210,
					203.33333333333348
				],
				[
					210,
					210
				],
				[
					213.33333333333303,
					216.66666666666697
				],
				[
					213.33333333333303,
					223.33333333333348
				],
				[
					220,
					226.66666666666697
				],
				[
					220,
					230
				],
				[
					223.33333333333303,
					233.33333333333348
				],
				[
					223.33333333333303,
					236.66666666666697
				],
				[
					220,
					236.66666666666697
				],
				[
					216.66666666666697,
					236.66666666666697
				],
				[
					213.33333333333303,
					236.66666666666697
				],
				[
					210,
					233.33333333333348
				],
				[
					203.33333333333303,
					233.33333333333348
				],
				[
					200,
					233.33333333333348
				],
				[
					193.33333333333303,
					233.33333333333348
				],
				[
					186.66666666666697,
					230
				],
				[
					176.66666666666697,
					230
				],
				[
					170,
					226.66666666666697
				],
				[
					156.66666666666606,
					226.66666666666697
				],
				[
					146.66666666666606,
					223.33333333333348
				],
				[
					136.66666666666606,
					220
				],
				[
					130,
					220
				],
				[
					120,
					220
				],
				[
					113.33333333333303,
					220
				],
				[
					100,
					216.66666666666697
				],
				[
					96.66666666666606,
					216.66666666666697
				],
				[
					93.33333333333303,
					216.66666666666697
				],
				[
					90,
					216.66666666666697
				],
				[
					86.66666666666606,
					216.66666666666697
				],
				[
					80,
					216.66666666666697
				],
				[
					76.66666666666606,
					216.66666666666697
				],
				[
					73.33333333333303,
					216.66666666666697
				],
				[
					70,
					216.66666666666697
				],
				[
					66.66666666666606,
					216.66666666666697
				],
				[
					63.33333333333303,
					216.66666666666697
				],
				[
					60,
					216.66666666666697
				],
				[
					56.66666666666606,
					216.66666666666697
				],
				[
					53.33333333333303,
					216.66666666666697
				],
				[
					50,
					216.66666666666697
				],
				[
					50,
					213.33333333333348
				],
				[
					46.66666666666606,
					213.33333333333348
				],
				[
					43.33333333333303,
					213.33333333333348
				],
				[
					40,
					206.66666666666697
				],
				[
					40,
					203.33333333333348
				],
				[
					40,
					196.66666666666697
				],
				[
					40,
					190
				],
				[
					40,
					180
				],
				[
					40,
					173.33333333333348
				],
				[
					40,
					160
				],
				[
					40,
					150
				],
				[
					40,
					136.66666666666697
				],
				[
					40,
					126.66666666666697
				],
				[
					40,
					110
				],
				[
					40,
					103.33333333333348
				],
				[
					40,
					96.66666666666697
				],
				[
					40,
					90
				],
				[
					40,
					80
				],
				[
					40,
					70
				],
				[
					40,
					63.333333333333485
				],
				[
					40,
					53.333333333333485
				],
				[
					40,
					50
				],
				[
					43.33333333333303,
					43.333333333333485
				],
				[
					43.33333333333303,
					36.66666666666697
				],
				[
					43.33333333333303,
					33.333333333333485
				],
				[
					43.33333333333303,
					26.66666666666697
				],
				[
					43.33333333333303,
					23.333333333333485
				],
				[
					43.33333333333303,
					20
				],
				[
					43.33333333333303,
					16.66666666666697
				],
				[
					40,
					16.66666666666697
				],
				[
					40,
					16.66666666666697
				]
			],
			"lastCommittedPoint": null,
			"simulatePressure": true,
			"pressures": []
		},
		{
			"type": "freedraw",
			"version": 374,
			"versionNonce": 80879812,
			"isDeleted": false,
			"id": "ATjD2L-7OY3Y60wPyr8lR",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 1778.5244562852272,
			"y": 2935.9684568903285,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 240,
			"height": 270,
			"seed": 1053941372,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678225854534,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					3.3333333333339397,
					0
				],
				[
					20,
					-3.33333333333303
				],
				[
					23.33333333333394,
					-6.666666666666515
				],
				[
					30,
					-6.666666666666515
				],
				[
					40,
					-10
				],
				[
					50,
					-13.33333333333303
				],
				[
					60,
					-16.666666666666515
				],
				[
					66.66666666666697,
					-16.666666666666515
				],
				[
					80,
					-20
				],
				[
					90,
					-20
				],
				[
					100,
					-23.33333333333303
				],
				[
					110,
					-23.33333333333303
				],
				[
					126.66666666666697,
					-26.666666666666515
				],
				[
					136.66666666666697,
					-26.666666666666515
				],
				[
					146.66666666666697,
					-26.666666666666515
				],
				[
					156.66666666666697,
					-26.666666666666515
				],
				[
					163.33333333333394,
					-26.666666666666515
				],
				[
					173.33333333333394,
					-26.666666666666515
				],
				[
					180,
					-26.666666666666515
				],
				[
					186.66666666666697,
					-26.666666666666515
				],
				[
					190,
					-26.666666666666515
				],
				[
					196.66666666666697,
					-26.666666666666515
				],
				[
					200,
					-26.666666666666515
				],
				[
					206.66666666666697,
					-23.33333333333303
				],
				[
					210,
					-23.33333333333303
				],
				[
					213.33333333333394,
					-23.33333333333303
				],
				[
					216.66666666666697,
					-23.33333333333303
				],
				[
					220,
					-23.33333333333303
				],
				[
					223.33333333333394,
					-23.33333333333303
				],
				[
					223.33333333333394,
					-20
				],
				[
					223.33333333333394,
					-16.666666666666515
				],
				[
					226.66666666666697,
					-3.33333333333303
				],
				[
					226.66666666666697,
					10
				],
				[
					226.66666666666697,
					36.66666666666697
				],
				[
					226.66666666666697,
					43.333333333333485
				],
				[
					226.66666666666697,
					56.66666666666697
				],
				[
					226.66666666666697,
					73.33333333333348
				],
				[
					226.66666666666697,
					90
				],
				[
					226.66666666666697,
					103.33333333333348
				],
				[
					226.66666666666697,
					116.66666666666697
				],
				[
					226.66666666666697,
					130
				],
				[
					226.66666666666697,
					136.66666666666697
				],
				[
					226.66666666666697,
					146.66666666666697
				],
				[
					230,
					150
				],
				[
					230,
					160
				],
				[
					230,
					166.66666666666697
				],
				[
					230,
					173.33333333333348
				],
				[
					233.33333333333394,
					176.66666666666697
				],
				[
					233.33333333333394,
					183.33333333333348
				],
				[
					236.66666666666697,
					186.66666666666697
				],
				[
					236.66666666666697,
					193.33333333333348
				],
				[
					236.66666666666697,
					196.66666666666697
				],
				[
					236.66666666666697,
					200
				],
				[
					240,
					203.33333333333348
				],
				[
					240,
					206.66666666666697
				],
				[
					240,
					210
				],
				[
					240,
					213.33333333333348
				],
				[
					240,
					216.66666666666697
				],
				[
					240,
					220
				],
				[
					240,
					223.33333333333348
				],
				[
					240,
					226.66666666666697
				],
				[
					240,
					230
				],
				[
					240,
					233.33333333333348
				],
				[
					240,
					236.66666666666697
				],
				[
					236.66666666666697,
					236.66666666666697
				],
				[
					236.66666666666697,
					240
				],
				[
					233.33333333333394,
					240
				],
				[
					230,
					240
				],
				[
					226.66666666666697,
					240
				],
				[
					216.66666666666697,
					240
				],
				[
					213.33333333333394,
					240
				],
				[
					203.33333333333394,
					243.33333333333348
				],
				[
					196.66666666666697,
					243.33333333333348
				],
				[
					186.66666666666697,
					243.33333333333348
				],
				[
					173.33333333333394,
					243.33333333333348
				],
				[
					166.66666666666697,
					243.33333333333348
				],
				[
					156.66666666666697,
					243.33333333333348
				],
				[
					146.66666666666697,
					243.33333333333348
				],
				[
					136.66666666666697,
					243.33333333333348
				],
				[
					130,
					243.33333333333348
				],
				[
					120,
					243.33333333333348
				],
				[
					113.33333333333394,
					243.33333333333348
				],
				[
					100,
					243.33333333333348
				],
				[
					96.66666666666697,
					243.33333333333348
				],
				[
					86.66666666666697,
					243.33333333333348
				],
				[
					80,
					243.33333333333348
				],
				[
					70,
					243.33333333333348
				],
				[
					63.33333333333394,
					243.33333333333348
				],
				[
					56.66666666666697,
					243.33333333333348
				],
				[
					50,
					243.33333333333348
				],
				[
					46.66666666666697,
					243.33333333333348
				],
				[
					43.33333333333394,
					243.33333333333348
				],
				[
					40,
					243.33333333333348
				],
				[
					36.66666666666697,
					240
				],
				[
					30,
					240
				],
				[
					26.66666666666697,
					240
				],
				[
					26.66666666666697,
					236.66666666666697
				],
				[
					26.66666666666697,
					233.33333333333348
				],
				[
					26.66666666666697,
					230
				],
				[
					23.33333333333394,
					226.66666666666697
				],
				[
					23.33333333333394,
					220
				],
				[
					23.33333333333394,
					216.66666666666697
				],
				[
					23.33333333333394,
					206.66666666666697
				],
				[
					23.33333333333394,
					203.33333333333348
				],
				[
					23.33333333333394,
					193.33333333333348
				],
				[
					20,
					186.66666666666697
				],
				[
					20,
					180
				],
				[
					16.66666666666697,
					166.66666666666697
				],
				[
					16.66666666666697,
					160
				],
				[
					16.66666666666697,
					146.66666666666697
				],
				[
					13.33333333333394,
					133.33333333333348
				],
				[
					13.33333333333394,
					123.33333333333348
				],
				[
					13.33333333333394,
					106.66666666666697
				],
				[
					10,
					96.66666666666697
				],
				[
					10,
					90
				],
				[
					10,
					83.33333333333348
				],
				[
					10,
					80
				],
				[
					10,
					70
				],
				[
					10,
					66.66666666666697
				],
				[
					10,
					63.333333333333485
				],
				[
					10,
					56.66666666666697
				],
				[
					10,
					53.333333333333485
				],
				[
					10,
					46.66666666666697
				],
				[
					10,
					40
				],
				[
					10,
					36.66666666666697
				],
				[
					10,
					33.333333333333485
				],
				[
					10,
					30
				],
				[
					10,
					26.66666666666697
				],
				[
					10,
					23.333333333333485
				],
				[
					10,
					20
				],
				[
					10,
					13.333333333333485
				],
				[
					10,
					10
				],
				[
					10,
					6.66666666666697
				],
				[
					10,
					3.333333333333485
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
			"type": "rectangle",
			"version": 314,
			"versionNonce": 24132988,
			"isDeleted": false,
			"id": "SP3skp491VYpsREWoeiob",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 1091.8577896185604,
			"y": 2832.6351235569955,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 1196.666666666667,
			"height": 446.6666666666665,
			"seed": 1804431612,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"boundElements": [],
			"updated": 1678225854534,
			"link": null,
			"locked": false
		},
		{
			"type": "rectangle",
			"version": 547,
			"versionNonce": 987326532,
			"isDeleted": false,
			"id": "_moRmnuyaSkIqPWyIuOmS",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -1048.1422103814398,
			"y": 2889.3017902236616,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 766.6666666666667,
			"height": 403.3333333333335,
			"seed": 1662948804,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"boundElements": [],
			"updated": 1678225854534,
			"link": null,
			"locked": false
		},
		{
			"type": "freedraw",
			"version": 424,
			"versionNonce": 134426108,
			"isDeleted": false,
			"id": "t1DycS3RJiWxJvaMbg2qJ",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -648.1422103814394,
			"y": 3062.6351235569946,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 156.66666666666652,
			"height": 143.33333333333348,
			"seed": 1297834308,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678225854534,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					3.333333333333485
				],
				[
					0,
					6.66666666666697
				],
				[
					3.33333333333303,
					10
				],
				[
					10,
					16.66666666666697
				],
				[
					13.33333333333303,
					20
				],
				[
					16.666666666666515,
					26.66666666666697
				],
				[
					23.33333333333303,
					30
				],
				[
					26.666666666666515,
					36.66666666666697
				],
				[
					30,
					40
				],
				[
					36.666666666666515,
					43.333333333333485
				],
				[
					40,
					50
				],
				[
					43.33333333333303,
					53.333333333333485
				],
				[
					46.666666666666515,
					56.66666666666697
				],
				[
					50,
					60
				],
				[
					53.33333333333303,
					63.333333333333485
				],
				[
					56.666666666666515,
					66.66666666666697
				],
				[
					56.666666666666515,
					70
				],
				[
					60,
					73.33333333333348
				],
				[
					63.33333333333303,
					73.33333333333348
				],
				[
					63.33333333333303,
					76.66666666666697
				],
				[
					66.66666666666652,
					76.66666666666697
				],
				[
					70,
					66.66666666666697
				],
				[
					73.33333333333303,
					60
				],
				[
					80,
					50
				],
				[
					90,
					36.66666666666697
				],
				[
					96.66666666666652,
					26.66666666666697
				],
				[
					103.33333333333303,
					10
				],
				[
					106.66666666666652,
					6.66666666666697
				],
				[
					113.33333333333303,
					-6.666666666666515
				],
				[
					120,
					-16.666666666666515
				],
				[
					126.66666666666652,
					-26.666666666666515
				],
				[
					130,
					-33.33333333333303
				],
				[
					133.33333333333303,
					-40
				],
				[
					140,
					-46.666666666666515
				],
				[
					143.33333333333303,
					-53.33333333333303
				],
				[
					150,
					-60
				],
				[
					153.33333333333303,
					-60
				],
				[
					153.33333333333303,
					-63.33333333333303
				],
				[
					156.66666666666652,
					-63.33333333333303
				],
				[
					156.66666666666652,
					-66.66666666666652
				],
				[
					156.66666666666652,
					-66.66666666666652
				]
			],
			"lastCommittedPoint": null,
			"simulatePressure": true,
			"pressures": []
		},
		{
			"type": "text",
			"version": 218,
			"versionNonce": 1334558660,
			"isDeleted": false,
			"id": "pA8AIuQs",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -1051.4755437147724,
			"y": 2779.135123556995,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 551.9765625,
			"height": 102.77647058823554,
			"seed": 88325372,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678225854534,
			"link": null,
			"locked": false,
			"fontSize": 85.64705882352962,
			"fontFamily": 3,
			"text": "Inventory A",
			"rawText": "Inventory A",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Inventory A",
			"lineHeight": 1.2,
			"baseline": 82
		},
		{
			"type": "text",
			"version": 231,
			"versionNonce": 266604156,
			"isDeleted": false,
			"id": "A0xNojNT",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 1091.8577896185616,
			"y": 2732.4684568903285,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 551.9765625,
			"height": 102.77647058823554,
			"seed": 1995685884,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678225854534,
			"link": null,
			"locked": false,
			"fontSize": 85.64705882352962,
			"fontFamily": 3,
			"text": "Inventory B",
			"rawText": "Inventory B",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Inventory B",
			"lineHeight": 1.2,
			"baseline": 82
		},
		{
			"type": "arrow",
			"version": 1325,
			"versionNonce": 1527195460,
			"isDeleted": false,
			"id": "iym63NNNa5fUQ0mOcMUq9",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 1248.5244562852283,
			"y": 3092.6351235569955,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 1616.6666666666674,
			"height": 6.66666666666697,
			"seed": 1280436092,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 2
			},
			"boundElements": [
				{
					"type": "text",
					"id": "YbOOEeQR"
				}
			],
			"updated": 1678225854535,
			"link": null,
			"locked": false,
			"customData": {
				"legacyTextWrap": true
			},
			"startBinding": null,
			"endBinding": {
				"elementId": "ehstlAznrZucqev200XJt",
				"focus": 0.04783185519555326,
				"gap": 16.66666666666646
			},
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"points": [
				[
					0,
					0
				],
				[
					-739.9999999999995,
					6.66666666666697
				],
				[
					-1616.6666666666674,
					0.427536839471486
				]
			]
		},
		{
			"type": "text",
			"version": 429,
			"versionNonce": 433381116,
			"isDeleted": false,
			"id": "YbOOEeQR",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -82.47554371477122,
			"y": 3034.8017902236625,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 1181.25,
			"height": 129.6,
			"seed": 633661764,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678225854535,
			"link": null,
			"locked": false,
			"fontSize": 36,
			"fontFamily": 3,
			"text": "If inventoryA's slot is taken, partial transfer\n will be attempted. If it is available, the itemintance \nis set to null on inventoryB's slot.",
			"rawText": "If inventoryA's slot is taken, partial transfer\n will be attempted. If it is available, the itemintance \nis set to null on inventoryB's slot.",
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "iym63NNNa5fUQ0mOcMUq9",
			"originalText": "If inventoryA's slot is taken, partial transfer\n will be attempted. If it is available, the itemintance \nis set to null on inventoryB's slot.",
			"lineHeight": 1.2,
			"baseline": 121
		},
		{
			"type": "text",
			"version": 643,
			"versionNonce": 1101635268,
			"isDeleted": false,
			"id": "7vD7mahz",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 1175.1911229518957,
			"y": 3301.8017902236597,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 1371.09375,
			"height": 129.6,
			"seed": 1142416068,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678225854535,
			"link": null,
			"locked": false,
			"fontSize": 36,
			"fontFamily": 3,
			"text": "SendItem(TargetInventory, SourceSlot, TargetSlot)\n    - TargetInventory.AddToAnySlot(SourceSlot.ItemInstance, this)\n    - if all sent, set SourceSlot.ItemInstance to nullptr",
			"rawText": "SendItem(TargetInventory, SourceSlot, TargetSlot)\n    - TargetInventory.AddToAnySlot(SourceSlot.ItemInstance, this)\n    - if all sent, set SourceSlot.ItemInstance to nullptr",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "SendItem(TargetInventory, SourceSlot, TargetSlot)\n    - TargetInventory.AddToAnySlot(SourceSlot.ItemInstance, this)\n    - if all sent, set SourceSlot.ItemInstance to nullptr",
			"lineHeight": 1.2,
			"baseline": 121
		},
		{
			"type": "text",
			"version": 580,
			"versionNonce": 1045929852,
			"isDeleted": false,
			"id": "TFWzY6xY",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -961.475543714774,
			"y": 3348.468456890325,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 1223.4375,
			"height": 388.79999999999995,
			"seed": 1422599676,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678225854535,
			"link": null,
			"locked": false,
			"fontSize": 36,
			"fontFamily": 3,
			"text": "ReceiveItem(FromInventory, Instance, TargetSlot)\n    - If TargetSlot is specified\n        - check if slot is free\n            - if free, set slots itemInstance.\n            - return the quantity added (itemInstance.qty)\n        - if not free, return the quantity added (0)\n    - else return AddToAnySlot(Instance)\n        \n",
			"rawText": "ReceiveItem(FromInventory, Instance, TargetSlot)\n    - If TargetSlot is specified\n        - check if slot is free\n            - if free, set slots itemInstance.\n            - return the quantity added (itemInstance.qty)\n        - if not free, return the quantity added (0)\n    - else return AddToAnySlot(Instance)\n        \n",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "ReceiveItem(FromInventory, Instance, TargetSlot)\n    - If TargetSlot is specified\n        - check if slot is free\n            - if free, set slots itemInstance.\n            - return the quantity added (itemInstance.qty)\n        - if not free, return the quantity added (0)\n    - else return AddToAnySlot(Instance)\n        \n",
			"lineHeight": 1.2,
			"baseline": 381
		},
		{
			"type": "rectangle",
			"version": 399,
			"versionNonce": 136485244,
			"isDeleted": false,
			"id": "RZ4LCROuAS2fk8HTUoBQw",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 5634.730805491576,
			"y": 2284.1113140331804,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 1012.0000000000002,
			"height": 789.9999999999998,
			"seed": 361148540,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"boundElements": [],
			"updated": 1678226155637,
			"link": null,
			"locked": false
		},
		{
			"type": "diamond",
			"version": 289,
			"versionNonce": 900616188,
			"isDeleted": false,
			"id": "V1jFWHDEjYH6i64Bk_RVf",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 3864.7308054915757,
			"y": 1892.1113140331804,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 464,
			"height": 464,
			"seed": 1631963972,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 2
			},
			"boundElements": [],
			"updated": 1678225854535,
			"link": null,
			"locked": false
		},
		{
			"type": "text",
			"version": 75,
			"versionNonce": 2132524484,
			"isDeleted": false,
			"id": "o1EoCY4I",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 3996.7308054915757,
			"y": 2092.6113140331804,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 210.9375,
			"height": 86.39999999999999,
			"seed": 68644292,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678225854535,
			"link": null,
			"locked": false,
			"fontSize": 36,
			"fontFamily": 3,
			"text": "Replicated\nInventory",
			"rawText": "Replicated\nInventory",
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Replicated\nInventory",
			"lineHeight": 1.2,
			"baseline": 78
		},
		{
			"type": "rectangle",
			"version": 694,
			"versionNonce": 1410034500,
			"isDeleted": false,
			"id": "sCgjgG_W6Ul95kuEAt5NH",
			"fillStyle": "solid",
			"strokeWidth": 4,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 5582.064138824909,
			"y": 1806.7779806998474,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 2432.333333333333,
			"height": 1359.6666666666674,
			"seed": 318898244,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"boundElements": [],
			"updated": 1678226161922,
			"link": null,
			"locked": false
		},
		{
			"type": "text",
			"version": 93,
			"versionNonce": 1407673668,
			"isDeleted": false,
			"id": "aE0GUG5x",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 5598.230805491576,
			"y": 1740.6113140331804,
			"strokeColor": "#000000",
			"backgroundColor": "#fa5252",
			"width": 111.0598846435547,
			"height": 45,
			"seed": 1293478340,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678225854535,
			"link": null,
			"locked": false,
			"fontSize": 36,
			"fontFamily": 3,
			"text": "Server",
			"rawText": "Server",
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Server",
			"lineHeight": 1.25,
			"baseline": 36
		},
		{
			"type": "text",
			"version": 151,
			"versionNonce": 1285521660,
			"isDeleted": false,
			"id": "XL6n2CRi",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 4023.7308054915757,
			"y": 1768.6113140331804,
			"strokeColor": "#000000",
			"backgroundColor": "#fa5252",
			"width": 147.65625,
			"height": 43.199999999999996,
			"seed": 1143067332,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678225854535,
			"link": null,
			"locked": false,
			"fontSize": 36,
			"fontFamily": 3,
			"text": "Client1",
			"rawText": "Client1",
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Client1",
			"lineHeight": 1.2,
			"baseline": 35
		},
		{
			"type": "rectangle",
			"version": 434,
			"versionNonce": 2115828164,
			"isDeleted": false,
			"id": "t0_YjjgOjvZhxz_B3UljE",
			"fillStyle": "cross-hatch",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 5964.767684924199,
			"y": 1902.1113140331804,
			"strokeColor": "#000000",
			"backgroundColor": "#ced4da",
			"width": 320.62978723404257,
			"height": 302.81702127659577,
			"seed": 1645121860,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"boundElements": [
				{
					"id": "uEpP55fsBu_GlgZsmfNqV",
					"type": "arrow"
				},
				{
					"id": "_kZwTYi_AILv8DYdqNhmN",
					"type": "arrow"
				}
			],
			"updated": 1678225925889,
			"link": null,
			"locked": false,
			"customData": {
				"legacyTextWrap": true
			}
		},
		{
			"type": "diamond",
			"version": 496,
			"versionNonce": 515113468,
			"isDeleted": false,
			"id": "x7qJ1tp_t_th3CNDMXz-5",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 5963.397472158242,
			"y": 1904.8517395650954,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 293.2255319148936,
			"height": 293.2255319148936,
			"seed": 137611460,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 2
			},
			"boundElements": [
				{
					"id": "uEpP55fsBu_GlgZsmfNqV",
					"type": "arrow"
				}
			],
			"updated": 1678226269662,
			"link": null,
			"locked": false,
			"customData": {
				"legacyTextWrap": true
			}
		},
		{
			"type": "text",
			"version": 462,
			"versionNonce": 1102356548,
			"isDeleted": false,
			"id": "sgsmAQ3F",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 6046.980450881646,
			"y": 2033.9942927565844,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 130.04296875,
			"height": 29.596595744680847,
			"seed": 868618308,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678225925890,
			"link": null,
			"locked": false,
			"fontSize": 24.66382978723404,
			"fontFamily": 3,
			"text": "Inventory",
			"rawText": "Inventory",
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Inventory",
			"lineHeight": 1.2,
			"baseline": 23
		},
		{
			"type": "text",
			"version": 182,
			"versionNonce": 1503098364,
			"isDeleted": false,
			"id": "Z7kHbrvo",
			"fillStyle": "cross-hatch",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 5972.397472158242,
			"y": 1846.6113140331804,
			"strokeColor": "#000000",
			"backgroundColor": "#ced4da",
			"width": 102.0239475795201,
			"height": 45,
			"seed": 1772100476,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678225925890,
			"link": null,
			"locked": false,
			"fontSize": 36,
			"fontFamily": 3,
			"text": "client1",
			"rawText": "client1",
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "client1",
			"lineHeight": 1.25,
			"baseline": 36
		},
		{
			"type": "text",
			"version": 109,
			"versionNonce": 1590401732,
			"isDeleted": false,
			"id": "pYW7XIQM",
			"fillStyle": "cross-hatch",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 5645.730805491576,
			"y": 2234.6113140331804,
			"strokeColor": "#000000",
			"backgroundColor": "#ced4da",
			"width": 231.9911524337559,
			"height": 43.2,
			"seed": 1141965948,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678225854535,
			"link": null,
			"locked": false,
			"fontSize": 36,
			"fontFamily": 3,
			"text": "LootManager",
			"rawText": "LootManager",
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "LootManager",
			"lineHeight": 1.2000000000000002,
			"baseline": 35
		},
		{
			"type": "text",
			"version": 138,
			"versionNonce": 700766332,
			"isDeleted": false,
			"id": "Q5Ah3YiP",
			"fillStyle": "cross-hatch",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 5683.69905945983,
			"y": 2427.714488636355,
			"strokeColor": "#000000",
			"backgroundColor": "#ced4da",
			"width": 885.9375,
			"height": 43.199999999999996,
			"seed": 313812676,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [
				{
					"id": "uEpP55fsBu_GlgZsmfNqV",
					"type": "arrow"
				}
			],
			"updated": 1678226262433,
			"link": null,
			"locked": false,
			"customData": {
				"legacyTextWrap": true
			},
			"fontSize": 36,
			"fontFamily": 3,
			"text": "SpawnToInventory(InventoryComp, ItemInst);",
			"rawText": "SpawnToInventory(InventoryComp, ItemInst);",
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "SpawnToInventory(InventoryComp, ItemInst);",
			"lineHeight": 1.2,
			"baseline": 35
		},
		{
			"type": "arrow",
			"version": 350,
			"versionNonce": 1476537284,
			"isDeleted": false,
			"id": "uEpP55fsBu_GlgZsmfNqV",
			"fillStyle": "cross-hatch",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 6127.09646063047,
			"y": 2425.285917207783,
			"strokeColor": "#000000",
			"backgroundColor": "#ced4da",
			"width": 0.8059685483567591,
			"height": 205.95238095238028,
			"seed": 302659652,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 2
			},
			"boundElements": [],
			"updated": 1678226270210,
			"link": null,
			"locked": false,
			"startBinding": {
				"elementId": "Q5Ah3YiP",
				"focus": -0.0015678115992529575,
				"gap": 2.4285714285720132
			},
			"endBinding": {
				"elementId": "x7qJ1tp_t_th3CNDMXz-5",
				"focus": -0.1265178043978553,
				"gap": 27.68213859642171
			},
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"points": [
				[
					0,
					0
				],
				[
					0.8059685483567591,
					-205.95238095238028
				]
			]
		},
		{
			"type": "text",
			"version": 214,
			"versionNonce": 631330044,
			"isDeleted": false,
			"id": "ON1WaIrt",
			"fillStyle": "cross-hatch",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 5687.913345174115,
			"y": 2528.428774350641,
			"strokeColor": "#000000",
			"backgroundColor": "#ced4da",
			"width": 843.75,
			"height": 43.199999999999996,
			"seed": 805253884,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [
				{
					"id": "uEpP55fsBu_GlgZsmfNqV",
					"type": "arrow"
				},
				{
					"id": "7FgB3vhYgZX6PhFnFXUNB",
					"type": "arrow"
				}
			],
			"updated": 1678226272748,
			"link": null,
			"locked": false,
			"customData": {
				"legacyTextWrap": true
			},
			"fontSize": 36,
			"fontFamily": 3,
			"text": "SpawnToWorldForPlayer(Player, ItemInst);",
			"rawText": "SpawnToWorldForPlayer(Player, ItemInst);",
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "SpawnToWorldForPlayer(Player, ItemInst);",
			"lineHeight": 1.2,
			"baseline": 35
		},
		{
			"type": "arrow",
			"version": 240,
			"versionNonce": 2139588804,
			"isDeleted": false,
			"id": "7FgB3vhYgZX6PhFnFXUNB",
			"fillStyle": "cross-hatch",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 6538.413345174115,
			"y": 2561.0280037937337,
			"strokeColor": "#000000",
			"backgroundColor": "#ced4da",
			"width": 248.07142857142844,
			"height": 0.027800871664112492,
			"seed": 1525807172,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 2
			},
			"boundElements": [],
			"updated": 1678226272748,
			"link": null,
			"locked": false,
			"startBinding": {
				"elementId": "ON1WaIrt",
				"focus": 0.5173309100350513,
				"gap": 4.5
			},
			"endBinding": null,
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"points": [
				[
					0,
					0
				],
				[
					248.07142857142844,
					-0.027800871664112492
				]
			]
		},
		{
			"type": "text",
			"version": 665,
			"versionNonce": 883709948,
			"isDeleted": false,
			"id": "4HdtBrCN",
			"fillStyle": "cross-hatch",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 6783.651440412211,
			"y": 2616.0002029220695,
			"strokeColor": "#000000",
			"backgroundColor": "#ced4da",
			"width": 717.1875,
			"height": 43.199999999999996,
			"seed": 549089092,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [
				{
					"id": "UXbjTLAjL0HhDXlYDP34x",
					"type": "arrow"
				},
				{
					"id": "xSknt_J9OY2Mrlea_Aiuj",
					"type": "arrow"
				}
			],
			"updated": 1678225980547,
			"link": null,
			"locked": false,
			"customData": {
				"legacyTextWrap": true
			},
			"fontSize": 36,
			"fontFamily": 3,
			"text": "Tell client to spawn a world Item.",
			"rawText": "Tell client to spawn a world Item.",
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Tell client to spawn a world Item.",
			"lineHeight": 1.2,
			"baseline": 35
		},
		{
			"type": "arrow",
			"version": 412,
			"versionNonce": 208857340,
			"isDeleted": false,
			"id": "UXbjTLAjL0HhDXlYDP34x",
			"fillStyle": "cross-hatch",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 6773.984773745544,
			"y": 2637.7376020451807,
			"strokeColor": "#000000",
			"backgroundColor": "#ced4da",
			"width": 2255,
			"height": 21.723226362979858,
			"seed": 1034595268,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 2
			},
			"boundElements": [],
			"updated": 1678226063253,
			"link": null,
			"locked": false,
			"startBinding": {
				"elementId": "4HdtBrCN",
				"gap": 9.66666666666697,
				"focus": 0.12135316976973508
			},
			"endBinding": {
				"elementId": "DTfYoxlfJHQrQOQQ3VtIK",
				"gap": 16.253968253968196,
				"focus": 0.33190184424863733
			},
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"points": [
				[
					0,
					0
				],
				[
					-2255,
					21.723226362979858
				]
			]
		},
		{
			"type": "freedraw",
			"version": 191,
			"versionNonce": 1463232764,
			"isDeleted": false,
			"id": "v0uEDeveXOIOxY9mDvCaW",
			"fillStyle": "cross-hatch",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 4228.15144041221,
			"y": 2459.3335362554026,
			"strokeColor": "#000000",
			"backgroundColor": "#ced4da",
			"width": 145.00000000000009,
			"height": 197.5,
			"seed": 234437956,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678226105446,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					2.5,
					0
				],
				[
					5,
					0
				],
				[
					12.5,
					-8.881784197001252e-16
				],
				[
					15,
					8.881784197001252e-16
				],
				[
					22.5,
					1.7763568394002505e-15
				],
				[
					30,
					1.7763568394002505e-15
				],
				[
					37.5,
					0
				],
				[
					42.5,
					0
				],
				[
					50,
					-3.552713678800501e-15
				],
				[
					55,
					0
				],
				[
					62.5,
					0
				],
				[
					65,
					0
				],
				[
					70,
					-7.105427357601002e-15
				],
				[
					72.5,
					0
				],
				[
					70,
					-7.105427357601002e-15
				],
				[
					67.5,
					2.4999999999999893
				],
				[
					65,
					2.5
				],
				[
					62.500000000000014,
					5.0000000000000036
				],
				[
					57.5,
					7.5
				],
				[
					55,
					10
				],
				[
					52.5,
					12.5
				],
				[
					50,
					17.499999999999996
				],
				[
					47.5,
					20
				],
				[
					42.50000000000001,
					22.500000000000007
				],
				[
					37.49999999999999,
					27.5
				],
				[
					35.00000000000001,
					30
				],
				[
					32.5,
					32.5
				],
				[
					27.500000000000007,
					37.5
				],
				[
					25,
					42.5
				],
				[
					22.5,
					47.5
				],
				[
					17.5,
					50
				],
				[
					15.000000000000004,
					55
				],
				[
					10,
					60.00000000000001
				],
				[
					7.5,
					62.500000000000014
				],
				[
					5,
					65
				],
				[
					2.5,
					70
				],
				[
					0,
					75
				],
				[
					-5,
					77.5
				],
				[
					-7.500000000000007,
					82.5
				],
				[
					-12.500000000000014,
					87.5
				],
				[
					-15.000000000000021,
					92.50000000000003
				],
				[
					-17.5,
					95
				],
				[
					-19.999999999999993,
					100
				],
				[
					-22.5,
					105
				],
				[
					-25,
					109.99999999999999
				],
				[
					-25,
					114.99999999999999
				],
				[
					-25.00000000000003,
					120.00000000000003
				],
				[
					-25.00000000000002,
					125
				],
				[
					-25.000000000000014,
					130
				],
				[
					-25.000000000000007,
					132.5
				],
				[
					-25,
					135
				],
				[
					-25,
					137.5
				],
				[
					-24.999999999999986,
					142.5
				],
				[
					-22.5,
					145
				],
				[
					-22.499999999999986,
					147.5
				],
				[
					-20.000000000000014,
					152.5
				],
				[
					-17.499999999999986,
					155
				],
				[
					-17.5,
					157.5
				],
				[
					-12.5,
					160
				],
				[
					-10,
					162.5
				],
				[
					-2.500000000000014,
					170.00000000000003
				],
				[
					0,
					172.5
				],
				[
					2.5,
					175
				],
				[
					7.5,
					180
				],
				[
					12.5,
					182.5
				],
				[
					14.999999999999943,
					185
				],
				[
					20.00000000000003,
					187.5
				],
				[
					22.499999999999986,
					190
				],
				[
					25,
					192.5
				],
				[
					30.000000000000014,
					192.5
				],
				[
					32.500000000000014,
					195
				],
				[
					37.49999999999997,
					195
				],
				[
					40.000000000000014,
					197.5
				],
				[
					45.000000000000014,
					197.5
				],
				[
					50.000000000000014,
					197.5
				],
				[
					60.00000000000007,
					197.5
				],
				[
					65.00000000000003,
					197.5
				],
				[
					70,
					197.5
				],
				[
					75,
					197.5
				],
				[
					77.50000000000007,
					197.5
				],
				[
					82.50000000000006,
					197.5
				],
				[
					85,
					195
				],
				[
					87.49999999999999,
					190
				],
				[
					92.5,
					190.00000000000006
				],
				[
					95,
					185
				],
				[
					100.00000000000006,
					182.49999999999994
				],
				[
					102.49999999999997,
					180
				],
				[
					105,
					177.5
				],
				[
					107.5,
					175
				],
				[
					110,
					172.5
				],
				[
					112.5,
					170
				],
				[
					112.5,
					167.5
				],
				[
					115,
					165
				],
				[
					114.99999999999999,
					162.5
				],
				[
					117.5,
					160
				],
				[
					117.49999999999997,
					157.5
				],
				[
					117.5,
					155
				],
				[
					117.49999999999999,
					149.99999999999997
				],
				[
					119.99999999999999,
					147.49999999999997
				],
				[
					120.00000000000003,
					142.5
				],
				[
					120.00000000000001,
					140
				],
				[
					120.00000000000001,
					135
				],
				[
					120,
					132.5
				],
				[
					120,
					127.5
				],
				[
					120.00000000000006,
					122.5
				],
				[
					120.00000000000003,
					117.49999999999999
				],
				[
					117.50000000000001,
					112.49999999999999
				],
				[
					114.99999999999996,
					105.00000000000001
				],
				[
					115,
					102.5
				],
				[
					115.00000000000001,
					100.00000000000001
				],
				[
					112.49999999999999,
					97.5
				],
				[
					112.49999999999999,
					95.00000000000003
				],
				[
					109.99999999999999,
					92.50000000000003
				],
				[
					109.99999999999999,
					90
				],
				[
					109.99999999999999,
					87.5
				],
				[
					107.5,
					87.50000000000001
				],
				[
					107.49999999999999,
					85.00000000000001
				],
				[
					107.5,
					82.5
				],
				[
					105,
					82.5
				],
				[
					105.00000000000001,
					80
				],
				[
					102.50000000000003,
					77.50000000000003
				],
				[
					100,
					75
				],
				[
					97.5,
					72.5
				],
				[
					95.00000000000001,
					72.5
				],
				[
					95,
					67.5
				],
				[
					90,
					65
				],
				[
					87.5,
					62.5
				],
				[
					85,
					60
				],
				[
					82.5,
					60.00000000000001
				],
				[
					80,
					60.000000000000014
				],
				[
					77.5,
					54.99999999999999
				],
				[
					74.99999999999999,
					55
				],
				[
					72.5,
					52.5
				],
				[
					70,
					52.5
				],
				[
					67.5,
					50
				],
				[
					65.00000000000001,
					50.00000000000001
				],
				[
					62.50000000000001,
					47.50000000000001
				],
				[
					54.99999999999999,
					42.50000000000001
				],
				[
					52.5,
					42.5
				],
				[
					47.5,
					42.50000000000001
				],
				[
					45.00000000000001,
					40
				],
				[
					42.5,
					40.00000000000001
				],
				[
					37.5,
					37.5
				],
				[
					35,
					35
				],
				[
					27.500000000000007,
					35
				],
				[
					25,
					32.5
				],
				[
					22.5,
					32.5
				],
				[
					20,
					32.5
				],
				[
					17.49999999999999,
					30.000000000000007
				],
				[
					15,
					30.000000000000004
				],
				[
					12.500000000000004,
					27.5
				],
				[
					9.999999999999998,
					27.5
				],
				[
					7.5000000000000036,
					25
				],
				[
					5.000000000000002,
					25
				],
				[
					5,
					22.5
				],
				[
					2.4999999999999982,
					22.5
				],
				[
					2.5,
					20
				],
				[
					2.5,
					17.5
				],
				[
					1.7763568394002505e-15,
					17.5
				],
				[
					-8.881784197001252e-16,
					15
				],
				[
					-2.5,
					15
				],
				[
					-2.499999999999999,
					12.5
				],
				[
					-4.999999999999998,
					12.5
				],
				[
					-5,
					10
				],
				[
					-7.500000000000002,
					10
				],
				[
					-5,
					10
				],
				[
					-5,
					7.5
				],
				[
					-2.4999999999999996,
					7.5
				],
				[
					-4.440892098500626e-16,
					7.5
				],
				[
					2.5000000000000004,
					5
				],
				[
					5,
					5
				],
				[
					10,
					5
				],
				[
					12.5,
					5
				],
				[
					12.5,
					2.5
				],
				[
					15,
					2.5
				],
				[
					17.5,
					2.5
				],
				[
					20,
					2.5
				],
				[
					22.5,
					2.5
				],
				[
					25,
					2.5
				],
				[
					27.5,
					2.5
				],
				[
					30,
					2.5
				],
				[
					32.5,
					2.5
				],
				[
					32.5,
					2.5
				]
			],
			"lastCommittedPoint": null,
			"simulatePressure": true,
			"pressures": []
		},
		{
			"type": "freedraw",
			"version": 59,
			"versionNonce": 1826662780,
			"isDeleted": false,
			"id": "IHpcVJcOwlfy8xmetrs30",
			"fillStyle": "cross-hatch",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 4290.65144041221,
			"y": 2556.8335362554026,
			"strokeColor": "#000000",
			"backgroundColor": "#ced4da",
			"width": 35,
			"height": 45,
			"seed": 971568324,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678226105446,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					-2.5,
					0
				],
				[
					-5,
					-2.5
				],
				[
					-7.5,
					-2.4999999999999996
				],
				[
					-10,
					-2.5
				],
				[
					-12.5,
					-2.5
				],
				[
					-15,
					-2.5
				],
				[
					-17.5,
					-2.5
				],
				[
					-20,
					-2.5
				],
				[
					-22.5,
					0
				],
				[
					-22.5,
					2.5
				],
				[
					-22.5,
					5
				],
				[
					-22.5,
					7.5
				],
				[
					-22.5,
					10
				],
				[
					-22.5,
					12.5
				],
				[
					-20,
					12.5
				],
				[
					-17.5,
					12.5
				],
				[
					-15,
					12.5
				],
				[
					-12.5,
					15
				],
				[
					-10,
					15
				],
				[
					-10,
					17.5
				],
				[
					-7.5,
					17.5
				],
				[
					-5,
					17.5
				],
				[
					-2.5,
					17.5
				],
				[
					-2.5,
					20
				],
				[
					0,
					20
				],
				[
					0,
					22.5
				],
				[
					2.5,
					22.5
				],
				[
					5,
					25
				],
				[
					7.5,
					27.5
				],
				[
					7.5,
					30
				],
				[
					10,
					30
				],
				[
					10,
					32.5
				],
				[
					12.5,
					32.5
				],
				[
					12.5,
					35
				],
				[
					12.5,
					37.5
				],
				[
					10,
					37.5
				],
				[
					10,
					40
				],
				[
					7.5,
					40
				],
				[
					5,
					40
				],
				[
					2.5,
					40
				],
				[
					0,
					42.5
				],
				[
					-2.5,
					42.5
				],
				[
					-7.5,
					42.5
				],
				[
					-10,
					40
				],
				[
					-12.5,
					35
				],
				[
					-15,
					35
				],
				[
					-17.5,
					32.5
				],
				[
					-20,
					30
				],
				[
					-20,
					27.5
				],
				[
					-20,
					25
				],
				[
					-20,
					25
				]
			],
			"lastCommittedPoint": null,
			"simulatePressure": true,
			"pressures": []
		},
		{
			"type": "freedraw",
			"version": 35,
			"versionNonce": 42342908,
			"isDeleted": false,
			"id": "aRDPvjzNmb8hLiGAsuRrv",
			"fillStyle": "cross-hatch",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 4278.15144041221,
			"y": 2544.3335362554026,
			"strokeColor": "#000000",
			"backgroundColor": "#ced4da",
			"width": 12.5,
			"height": 70,
			"seed": 1307950148,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678226105446,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					2.5
				],
				[
					0,
					5
				],
				[
					-4.440892098500626e-16,
					7.5
				],
				[
					2.5,
					10
				],
				[
					2.5,
					12.5
				],
				[
					2.5,
					15
				],
				[
					2.5,
					20
				],
				[
					2.5,
					22.5
				],
				[
					2.5,
					25
				],
				[
					5,
					30
				],
				[
					5,
					32.5
				],
				[
					5,
					35
				],
				[
					7.5,
					40
				],
				[
					7.5,
					42.5
				],
				[
					7.5,
					45
				],
				[
					7.5,
					47.5
				],
				[
					10,
					50
				],
				[
					10,
					52.5
				],
				[
					10,
					55
				],
				[
					10,
					57.5
				],
				[
					10,
					60
				],
				[
					10,
					62.5
				],
				[
					12.5,
					62.5
				],
				[
					12.5,
					65
				],
				[
					12.5,
					67.5
				],
				[
					12.5,
					70
				],
				[
					12.5,
					70
				]
			],
			"lastCommittedPoint": null,
			"simulatePressure": true,
			"pressures": []
		},
		{
			"type": "arrow",
			"version": 31,
			"versionNonce": 1915860932,
			"isDeleted": false,
			"id": "2xgYezW_NyJ2qFrzM1Qbq",
			"fillStyle": "cross-hatch",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 4275.65144041221,
			"y": 2664.3335362554026,
			"strokeColor": "#000000",
			"backgroundColor": "#ced4da",
			"width": 2.5,
			"height": 65,
			"seed": 1230562628,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 2
			},
			"boundElements": [],
			"updated": 1678225854535,
			"link": null,
			"locked": false,
			"startBinding": null,
			"endBinding": {
				"elementId": "FhJdwqeK",
				"focus": 0.16720635855166321,
				"gap": 2.5
			},
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"points": [
				[
					0,
					0
				],
				[
					2.5,
					65
				]
			]
		},
		{
			"type": "text",
			"version": 35,
			"versionNonce": 1287231100,
			"isDeleted": false,
			"id": "FhJdwqeK",
			"fillStyle": "cross-hatch",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 4203.65144041221,
			"y": 2731.8335362554026,
			"strokeColor": "#000000",
			"backgroundColor": "#ced4da",
			"width": 126.5625,
			"height": 43.199999999999996,
			"seed": 1114015996,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [
				{
					"id": "2xgYezW_NyJ2qFrzM1Qbq",
					"type": "arrow"
				},
				{
					"id": "NhidqImrrSIkJmZ571yiB",
					"type": "arrow"
				}
			],
			"updated": 1678225854535,
			"link": null,
			"locked": false,
			"customData": {
				"legacyTextWrap": true
			},
			"fontSize": 36,
			"fontFamily": 3,
			"text": "Pickup",
			"rawText": "Pickup",
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Pickup",
			"lineHeight": 1.2,
			"baseline": 35
		},
		{
			"type": "arrow",
			"version": 985,
			"versionNonce": 258736380,
			"isDeleted": false,
			"id": "NhidqImrrSIkJmZ571yiB",
			"fillStyle": "cross-hatch",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 4343.15144041221,
			"y": 2762.4462440872426,
			"strokeColor": "#000000",
			"backgroundColor": "#ced4da",
			"width": 2369.166666666668,
			"height": 22.46353307687741,
			"seed": 992186748,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 2
			},
			"boundElements": [],
			"updated": 1678226048778,
			"link": null,
			"locked": false,
			"startBinding": {
				"elementId": "FhJdwqeK",
				"focus": 0.4416732955874783,
				"gap": 10.5
			},
			"endBinding": {
				"elementId": "G4vE3Ngj",
				"focus": 0.4731754209736252,
				"gap": 4.333333333331211
			},
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"points": [
				[
					0,
					0
				],
				[
					2369.166666666668,
					-22.46353307687741
				]
			]
		},
		{
			"type": "text",
			"version": 106,
			"versionNonce": 331341124,
			"isDeleted": false,
			"id": "jMUTRiTj",
			"fillStyle": "cross-hatch",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 4413.65144041221,
			"y": 2703.500202922069,
			"strokeColor": "#000000",
			"backgroundColor": "#ced4da",
			"width": 801.5625,
			"height": 43.199999999999996,
			"seed": 2117283836,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678225958821,
			"link": null,
			"locked": false,
			"fontSize": 36,
			"fontFamily": 3,
			"text": "Tell Server I want to pickup this item",
			"rawText": "Tell Server I want to pickup this item",
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Tell Server I want to pickup this item",
			"lineHeight": 1.2,
			"baseline": 35
		},
		{
			"type": "text",
			"version": 110,
			"versionNonce": 108439420,
			"isDeleted": false,
			"id": "Nlyi5D7z",
			"fillStyle": "cross-hatch",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 6845.65144041221,
			"y": 2525.166869588736,
			"strokeColor": "#000000",
			"backgroundColor": "#ced4da",
			"width": 253.125,
			"height": 43.199999999999996,
			"seed": 138441796,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [
				{
					"id": "xSknt_J9OY2Mrlea_Aiuj",
					"type": "arrow"
				}
			],
			"updated": 1678225980547,
			"link": null,
			"locked": false,
			"customData": {
				"legacyTextWrap": true
			},
			"fontSize": 36,
			"fontFamily": 3,
			"text": "itemInstance",
			"rawText": "itemInstance",
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "itemInstance",
			"lineHeight": 1.2,
			"baseline": 35
		},
		{
			"type": "freedraw",
			"version": 191,
			"versionNonce": 1146738044,
			"isDeleted": false,
			"id": "ciw2xA_xRaEvjIWByoSy4",
			"fillStyle": "cross-hatch",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 6833.15144041221,
			"y": 2529.333536255403,
			"strokeColor": "#000000",
			"backgroundColor": "#ced4da",
			"width": 35,
			"height": 45,
			"seed": 1044028740,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678225968345,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					-2.5,
					0
				],
				[
					-5,
					-2.5
				],
				[
					-7.5,
					-2.4999999999999996
				],
				[
					-10,
					-2.5
				],
				[
					-12.5,
					-2.5
				],
				[
					-15,
					-2.5
				],
				[
					-17.5,
					-2.5
				],
				[
					-20,
					-2.5
				],
				[
					-22.5,
					0
				],
				[
					-22.5,
					2.5
				],
				[
					-22.5,
					5
				],
				[
					-22.5,
					7.5
				],
				[
					-22.5,
					10
				],
				[
					-22.5,
					12.5
				],
				[
					-20,
					12.5
				],
				[
					-17.5,
					12.5
				],
				[
					-15,
					12.5
				],
				[
					-12.5,
					15
				],
				[
					-10,
					15
				],
				[
					-10,
					17.5
				],
				[
					-7.5,
					17.5
				],
				[
					-5,
					17.5
				],
				[
					-2.5,
					17.5
				],
				[
					-2.5,
					20
				],
				[
					0,
					20
				],
				[
					0,
					22.5
				],
				[
					2.5,
					22.5
				],
				[
					5,
					25
				],
				[
					7.5,
					27.5
				],
				[
					7.5,
					30
				],
				[
					10,
					30
				],
				[
					10,
					32.5
				],
				[
					12.5,
					32.5
				],
				[
					12.5,
					35
				],
				[
					12.5,
					37.5
				],
				[
					10,
					37.5
				],
				[
					10,
					40
				],
				[
					7.5,
					40
				],
				[
					5,
					40
				],
				[
					2.5,
					40
				],
				[
					0,
					42.5
				],
				[
					-2.5,
					42.5
				],
				[
					-7.5,
					42.5
				],
				[
					-10,
					40
				],
				[
					-12.5,
					35
				],
				[
					-15,
					35
				],
				[
					-17.5,
					32.5
				],
				[
					-20,
					30
				],
				[
					-20,
					27.5
				],
				[
					-20,
					25
				],
				[
					-20,
					25
				]
			],
			"lastCommittedPoint": null,
			"simulatePressure": true,
			"pressures": []
		},
		{
			"type": "freedraw",
			"version": 136,
			"versionNonce": 653611076,
			"isDeleted": false,
			"id": "Rl-IG8pEAR3AgMINCFjOt",
			"fillStyle": "cross-hatch",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 6820.65144041221,
			"y": 2516.833536255403,
			"strokeColor": "#000000",
			"backgroundColor": "#ced4da",
			"width": 12.5,
			"height": 70,
			"seed": 1312540924,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678225968345,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					2.5
				],
				[
					0,
					5
				],
				[
					-4.440892098500626e-16,
					7.5
				],
				[
					2.5,
					10
				],
				[
					2.5,
					12.5
				],
				[
					2.5,
					15
				],
				[
					2.5,
					20
				],
				[
					2.5,
					22.5
				],
				[
					2.5,
					25
				],
				[
					5,
					30
				],
				[
					5,
					32.5
				],
				[
					5,
					35
				],
				[
					7.5,
					40
				],
				[
					7.5,
					42.5
				],
				[
					7.5,
					45
				],
				[
					7.5,
					47.5
				],
				[
					10,
					50
				],
				[
					10,
					52.5
				],
				[
					10,
					55
				],
				[
					10,
					57.5
				],
				[
					10,
					60
				],
				[
					10,
					62.5
				],
				[
					12.5,
					62.5
				],
				[
					12.5,
					65
				],
				[
					12.5,
					67.5
				],
				[
					12.5,
					70
				],
				[
					12.5,
					70
				]
			],
			"lastCommittedPoint": null,
			"simulatePressure": true,
			"pressures": []
		},
		{
			"type": "text",
			"version": 439,
			"versionNonce": 574058620,
			"isDeleted": false,
			"id": "G4vE3Ngj",
			"fillStyle": "cross-hatch",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 6716.651440412209,
			"y": 2714.333536255402,
			"strokeColor": "#000000",
			"backgroundColor": "#ced4da",
			"width": 1181.25,
			"height": 86.39999999999999,
			"seed": 706989892,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [
				{
					"id": "NhidqImrrSIkJmZ571yiB",
					"type": "arrow"
				},
				{
					"id": "_kZwTYi_AILv8DYdqNhmN",
					"type": "arrow"
				}
			],
			"updated": 1678226048778,
			"link": null,
			"locked": false,
			"customData": {
				"legacyTextWrap": true
			},
			"fontSize": 36,
			"fontFamily": 3,
			"text": "WorldItem.ItemInstance is the same as the one here and \nplayer inventory can store it? Add to Player's inventory",
			"rawText": "WorldItem.ItemInstance is the same as the one here and \nplayer inventory can store it? Add to Player's inventory",
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "WorldItem.ItemInstance is the same as the one here and \nplayer inventory can store it? Add to Player's inventory",
			"lineHeight": 1.2,
			"baseline": 78
		},
		{
			"type": "arrow",
			"version": 1226,
			"versionNonce": 1846385860,
			"isDeleted": false,
			"id": "_kZwTYi_AILv8DYdqNhmN",
			"fillStyle": "cross-hatch",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 7797.103703846422,
			"y": 2709.8335362554026,
			"strokeColor": "#000000",
			"backgroundColor": "#ced4da",
			"width": 1492.2855967675468,
			"height": 594.4857817445773,
			"seed": 949067972,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 2
			},
			"boundElements": [],
			"updated": 1678226048778,
			"link": null,
			"locked": false,
			"startBinding": {
				"elementId": "G4vE3Ngj",
				"focus": 0.8383220043178098,
				"gap": 4.499999999999545
			},
			"endBinding": {
				"elementId": "t0_YjjgOjvZhxz_B3UljE",
				"focus": 0.3631754412227452,
				"gap": 19.420634920633802
			},
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"points": [
				[
					0,
					0
				],
				[
					-338.9522634342129,
					-561.3333333333339
				],
				[
					-1492.2855967675468,
					-594.4857817445773
				]
			]
		},
		{
			"type": "arrow",
			"version": 35,
			"versionNonce": 1061592644,
			"isDeleted": false,
			"id": "xSknt_J9OY2Mrlea_Aiuj",
			"fillStyle": "cross-hatch",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 7111.484773745542,
			"y": 2551.833536255404,
			"strokeColor": "#000000",
			"backgroundColor": "#ced4da",
			"width": 110,
			"height": 60,
			"seed": 156262140,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 2
			},
			"boundElements": [],
			"updated": 1678225980547,
			"link": null,
			"locked": false,
			"startBinding": {
				"elementId": "Nlyi5D7z",
				"focus": -0.7720086536861169,
				"gap": 10.83333333333212
			},
			"endBinding": {
				"elementId": "4HdtBrCN",
				"focus": 0.3143235150755416,
				"gap": 4.166666666665606
			},
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"points": [
				[
					0,
					0
				],
				[
					110,
					60
				]
			]
		},
		{
			"type": "text",
			"version": 649,
			"versionNonce": 1575305924,
			"isDeleted": false,
			"id": "QLVDBSC8",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 5702.318107078872,
			"y": 2948.1668695887342,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 539.6015625,
			"height": 48.05710508922655,
			"seed": 1858481532,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [
				{
					"id": "3LV2cUNAQW0tpMFKla-z6",
					"type": "arrow"
				}
			],
			"updated": 1678226256808,
			"link": null,
			"locked": false,
			"customData": {
				"legacyTextWrap": true
			},
			"fontSize": 40.04758757435546,
			"fontFamily": 3,
			"text": "SpawnToWorld(ItemInst);",
			"rawText": "SpawnToWorld(ItemInst);",
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "SpawnToWorld(ItemInst);",
			"lineHeight": 1.2,
			"baseline": 39
		},
		{
			"type": "freedraw",
			"version": 385,
			"versionNonce": 474302276,
			"isDeleted": false,
			"id": "ogfeWyyioei9RYuQeaWK9",
			"fillStyle": "cross-hatch",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 6831.484773745543,
			"y": 2869.333536255402,
			"strokeColor": "#000000",
			"backgroundColor": "#ced4da",
			"width": 145.00000000000009,
			"height": 197.5,
			"seed": 1238724092,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678226116852,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					2.5,
					0
				],
				[
					5,
					0
				],
				[
					12.5,
					-8.881784197001252e-16
				],
				[
					15,
					8.881784197001252e-16
				],
				[
					22.5,
					1.7763568394002505e-15
				],
				[
					30,
					1.7763568394002505e-15
				],
				[
					37.5,
					0
				],
				[
					42.5,
					0
				],
				[
					50,
					-3.552713678800501e-15
				],
				[
					55,
					0
				],
				[
					62.5,
					0
				],
				[
					65,
					0
				],
				[
					70,
					-7.105427357601002e-15
				],
				[
					72.5,
					0
				],
				[
					70,
					-7.105427357601002e-15
				],
				[
					67.5,
					2.4999999999999893
				],
				[
					65,
					2.5
				],
				[
					62.500000000000014,
					5.0000000000000036
				],
				[
					57.5,
					7.5
				],
				[
					55,
					10
				],
				[
					52.5,
					12.5
				],
				[
					50,
					17.499999999999996
				],
				[
					47.5,
					20
				],
				[
					42.50000000000001,
					22.500000000000007
				],
				[
					37.49999999999999,
					27.5
				],
				[
					35.00000000000001,
					30
				],
				[
					32.5,
					32.5
				],
				[
					27.500000000000007,
					37.5
				],
				[
					25,
					42.5
				],
				[
					22.5,
					47.5
				],
				[
					17.5,
					50
				],
				[
					15.000000000000004,
					55
				],
				[
					10,
					60.00000000000001
				],
				[
					7.5,
					62.500000000000014
				],
				[
					5,
					65
				],
				[
					2.5,
					70
				],
				[
					0,
					75
				],
				[
					-5,
					77.5
				],
				[
					-7.500000000000007,
					82.5
				],
				[
					-12.500000000000014,
					87.5
				],
				[
					-15.000000000000021,
					92.50000000000003
				],
				[
					-17.5,
					95
				],
				[
					-19.999999999999993,
					100
				],
				[
					-22.5,
					105
				],
				[
					-25,
					109.99999999999999
				],
				[
					-25,
					114.99999999999999
				],
				[
					-25.00000000000003,
					120.00000000000003
				],
				[
					-25.00000000000002,
					125
				],
				[
					-25.000000000000014,
					130
				],
				[
					-25.000000000000007,
					132.5
				],
				[
					-25,
					135
				],
				[
					-25,
					137.5
				],
				[
					-24.999999999999986,
					142.5
				],
				[
					-22.5,
					145
				],
				[
					-22.499999999999986,
					147.5
				],
				[
					-20.000000000000014,
					152.5
				],
				[
					-17.499999999999986,
					155
				],
				[
					-17.5,
					157.5
				],
				[
					-12.5,
					160
				],
				[
					-10,
					162.5
				],
				[
					-2.500000000000014,
					170.00000000000003
				],
				[
					0,
					172.5
				],
				[
					2.5,
					175
				],
				[
					7.5,
					180
				],
				[
					12.5,
					182.5
				],
				[
					14.999999999999943,
					185
				],
				[
					20.00000000000003,
					187.5
				],
				[
					22.499999999999986,
					190
				],
				[
					25,
					192.5
				],
				[
					30.000000000000014,
					192.5
				],
				[
					32.500000000000014,
					195
				],
				[
					37.49999999999997,
					195
				],
				[
					40.000000000000014,
					197.5
				],
				[
					45.000000000000014,
					197.5
				],
				[
					50.000000000000014,
					197.5
				],
				[
					60.00000000000007,
					197.5
				],
				[
					65.00000000000003,
					197.5
				],
				[
					70,
					197.5
				],
				[
					75,
					197.5
				],
				[
					77.50000000000007,
					197.5
				],
				[
					82.50000000000006,
					197.5
				],
				[
					85,
					195
				],
				[
					87.49999999999999,
					190
				],
				[
					92.5,
					190.00000000000006
				],
				[
					95,
					185
				],
				[
					100.00000000000006,
					182.49999999999994
				],
				[
					102.49999999999997,
					180
				],
				[
					105,
					177.5
				],
				[
					107.5,
					175
				],
				[
					110,
					172.5
				],
				[
					112.5,
					170
				],
				[
					112.5,
					167.5
				],
				[
					115,
					165
				],
				[
					114.99999999999999,
					162.5
				],
				[
					117.5,
					160
				],
				[
					117.49999999999997,
					157.5
				],
				[
					117.5,
					155
				],
				[
					117.49999999999999,
					149.99999999999997
				],
				[
					119.99999999999999,
					147.49999999999997
				],
				[
					120.00000000000003,
					142.5
				],
				[
					120.00000000000001,
					140
				],
				[
					120.00000000000001,
					135
				],
				[
					120,
					132.5
				],
				[
					120,
					127.5
				],
				[
					120.00000000000006,
					122.5
				],
				[
					120.00000000000003,
					117.49999999999999
				],
				[
					117.50000000000001,
					112.49999999999999
				],
				[
					114.99999999999996,
					105.00000000000001
				],
				[
					115,
					102.5
				],
				[
					115.00000000000001,
					100.00000000000001
				],
				[
					112.49999999999999,
					97.5
				],
				[
					112.49999999999999,
					95.00000000000003
				],
				[
					109.99999999999999,
					92.50000000000003
				],
				[
					109.99999999999999,
					90
				],
				[
					109.99999999999999,
					87.5
				],
				[
					107.5,
					87.50000000000001
				],
				[
					107.49999999999999,
					85.00000000000001
				],
				[
					107.5,
					82.5
				],
				[
					105,
					82.5
				],
				[
					105.00000000000001,
					80
				],
				[
					102.50000000000003,
					77.50000000000003
				],
				[
					100,
					75
				],
				[
					97.5,
					72.5
				],
				[
					95.00000000000001,
					72.5
				],
				[
					95,
					67.5
				],
				[
					90,
					65
				],
				[
					87.5,
					62.5
				],
				[
					85,
					60
				],
				[
					82.5,
					60.00000000000001
				],
				[
					80,
					60.000000000000014
				],
				[
					77.5,
					54.99999999999999
				],
				[
					74.99999999999999,
					55
				],
				[
					72.5,
					52.5
				],
				[
					70,
					52.5
				],
				[
					67.5,
					50
				],
				[
					65.00000000000001,
					50.00000000000001
				],
				[
					62.50000000000001,
					47.50000000000001
				],
				[
					54.99999999999999,
					42.50000000000001
				],
				[
					52.5,
					42.5
				],
				[
					47.5,
					42.50000000000001
				],
				[
					45.00000000000001,
					40
				],
				[
					42.5,
					40.00000000000001
				],
				[
					37.5,
					37.5
				],
				[
					35,
					35
				],
				[
					27.500000000000007,
					35
				],
				[
					25,
					32.5
				],
				[
					22.5,
					32.5
				],
				[
					20,
					32.5
				],
				[
					17.49999999999999,
					30.000000000000007
				],
				[
					15,
					30.000000000000004
				],
				[
					12.500000000000004,
					27.5
				],
				[
					9.999999999999998,
					27.5
				],
				[
					7.5000000000000036,
					25
				],
				[
					5.000000000000002,
					25
				],
				[
					5,
					22.5
				],
				[
					2.4999999999999982,
					22.5
				],
				[
					2.5,
					20
				],
				[
					2.5,
					17.5
				],
				[
					1.7763568394002505e-15,
					17.5
				],
				[
					-8.881784197001252e-16,
					15
				],
				[
					-2.5,
					15
				],
				[
					-2.499999999999999,
					12.5
				],
				[
					-4.999999999999998,
					12.5
				],
				[
					-5,
					10
				],
				[
					-7.500000000000002,
					10
				],
				[
					-5,
					10
				],
				[
					-5,
					7.5
				],
				[
					-2.4999999999999996,
					7.5
				],
				[
					-4.440892098500626e-16,
					7.5
				],
				[
					2.5000000000000004,
					5
				],
				[
					5,
					5
				],
				[
					10,
					5
				],
				[
					12.5,
					5
				],
				[
					12.5,
					2.5
				],
				[
					15,
					2.5
				],
				[
					17.5,
					2.5
				],
				[
					20,
					2.5
				],
				[
					22.5,
					2.5
				],
				[
					25,
					2.5
				],
				[
					27.5,
					2.5
				],
				[
					30,
					2.5
				],
				[
					32.5,
					2.5
				],
				[
					32.5,
					2.5
				]
			],
			"lastCommittedPoint": null,
			"simulatePressure": true,
			"pressures": []
		},
		{
			"type": "freedraw",
			"version": 253,
			"versionNonce": 721993468,
			"isDeleted": false,
			"id": "EvkB_UfVJt3vxdyXqqg-k",
			"fillStyle": "cross-hatch",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 6893.984773745543,
			"y": 2966.833536255402,
			"strokeColor": "#000000",
			"backgroundColor": "#ced4da",
			"width": 35,
			"height": 45,
			"seed": 1796886980,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678226116852,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					-2.5,
					0
				],
				[
					-5,
					-2.5
				],
				[
					-7.5,
					-2.4999999999999996
				],
				[
					-10,
					-2.5
				],
				[
					-12.5,
					-2.5
				],
				[
					-15,
					-2.5
				],
				[
					-17.5,
					-2.5
				],
				[
					-20,
					-2.5
				],
				[
					-22.5,
					0
				],
				[
					-22.5,
					2.5
				],
				[
					-22.5,
					5
				],
				[
					-22.5,
					7.5
				],
				[
					-22.5,
					10
				],
				[
					-22.5,
					12.5
				],
				[
					-20,
					12.5
				],
				[
					-17.5,
					12.5
				],
				[
					-15,
					12.5
				],
				[
					-12.5,
					15
				],
				[
					-10,
					15
				],
				[
					-10,
					17.5
				],
				[
					-7.5,
					17.5
				],
				[
					-5,
					17.5
				],
				[
					-2.5,
					17.5
				],
				[
					-2.5,
					20
				],
				[
					0,
					20
				],
				[
					0,
					22.5
				],
				[
					2.5,
					22.5
				],
				[
					5,
					25
				],
				[
					7.5,
					27.5
				],
				[
					7.5,
					30
				],
				[
					10,
					30
				],
				[
					10,
					32.5
				],
				[
					12.5,
					32.5
				],
				[
					12.5,
					35
				],
				[
					12.5,
					37.5
				],
				[
					10,
					37.5
				],
				[
					10,
					40
				],
				[
					7.5,
					40
				],
				[
					5,
					40
				],
				[
					2.5,
					40
				],
				[
					0,
					42.5
				],
				[
					-2.5,
					42.5
				],
				[
					-7.5,
					42.5
				],
				[
					-10,
					40
				],
				[
					-12.5,
					35
				],
				[
					-15,
					35
				],
				[
					-17.5,
					32.5
				],
				[
					-20,
					30
				],
				[
					-20,
					27.5
				],
				[
					-20,
					25
				],
				[
					-20,
					25
				]
			],
			"lastCommittedPoint": null,
			"simulatePressure": true,
			"pressures": []
		},
		{
			"type": "freedraw",
			"version": 229,
			"versionNonce": 1982054084,
			"isDeleted": false,
			"id": "ehUPplHCsX3mo2iWBhkhY",
			"fillStyle": "cross-hatch",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 6881.484773745543,
			"y": 2954.333536255402,
			"strokeColor": "#000000",
			"backgroundColor": "#ced4da",
			"width": 12.5,
			"height": 70,
			"seed": 1593112956,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678226116852,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					2.5
				],
				[
					0,
					5
				],
				[
					-4.440892098500626e-16,
					7.5
				],
				[
					2.5,
					10
				],
				[
					2.5,
					12.5
				],
				[
					2.5,
					15
				],
				[
					2.5,
					20
				],
				[
					2.5,
					22.5
				],
				[
					2.5,
					25
				],
				[
					5,
					30
				],
				[
					5,
					32.5
				],
				[
					5,
					35
				],
				[
					7.5,
					40
				],
				[
					7.5,
					42.5
				],
				[
					7.5,
					45
				],
				[
					7.5,
					47.5
				],
				[
					10,
					50
				],
				[
					10,
					52.5
				],
				[
					10,
					55
				],
				[
					10,
					57.5
				],
				[
					10,
					60
				],
				[
					10,
					62.5
				],
				[
					12.5,
					62.5
				],
				[
					12.5,
					65
				],
				[
					12.5,
					67.5
				],
				[
					12.5,
					70
				],
				[
					12.5,
					70
				]
			],
			"lastCommittedPoint": null,
			"simulatePressure": true,
			"pressures": []
		},
		{
			"type": "arrow",
			"version": 101,
			"versionNonce": 1343765372,
			"isDeleted": false,
			"id": "3LV2cUNAQW0tpMFKla-z6",
			"fillStyle": "cross-hatch",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 6247.014185510246,
			"y": 2964.66579586669,
			"strokeColor": "#000000",
			"backgroundColor": "#ced4da",
			"width": 531.1372549019588,
			"height": 3.8344070553775964,
			"seed": 1172531196,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 2
			},
			"boundElements": [],
			"updated": 1678226256808,
			"link": null,
			"locked": false,
			"startBinding": {
				"elementId": "QLVDBSC8",
				"focus": -0.36511019199032985,
				"gap": 2.69607843137328
			},
			"endBinding": null,
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"points": [
				[
					0,
					0
				],
				[
					531.1372549019588,
					3.8344070553775964
				]
			]
		},
		{
			"type": "text",
			"version": 118,
			"versionNonce": 854307964,
			"isDeleted": false,
			"id": "XRVTEKOj",
			"fillStyle": "cross-hatch",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 6967.8181070788705,
			"y": 2951.000202922068,
			"strokeColor": "#000000",
			"backgroundColor": "#ced4da",
			"width": 611.71875,
			"height": 43.199999999999996,
			"seed": 388775748,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678226131968,
			"link": null,
			"locked": false,
			"fontSize": 36,
			"fontFamily": 3,
			"text": "spawns a replicated worldItem",
			"rawText": "spawns a replicated worldItem",
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "spawns a replicated worldItem",
			"lineHeight": 1.2,
			"baseline": 35
		},
		{
			"type": "text",
			"version": 87,
			"versionNonce": 15683964,
			"isDeleted": false,
			"id": "pxdRrQDT",
			"fillStyle": "cross-hatch",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 5680.984773745537,
			"y": 2364.3335362554035,
			"strokeColor": "#000000",
			"backgroundColor": "#ced4da",
			"width": 675,
			"height": 43.199999999999996,
			"seed": 906632060,
			"groupIds": [],
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1678226243562,
			"link": null,
			"locked": false,
			"fontSize": 36,
			"fontFamily": 3,
			"text": "CreateItemInstance(ItemDef, Qty)",
			"rawText": "CreateItemInstance(ItemDef, Qty)",
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "CreateItemInstance(ItemDef, Qty)",
			"lineHeight": 1.2,
			"baseline": 35
		}
	],
	"appState": {
		"theme": "dark",
		"viewBackgroundColor": "#ffffff",
		"currentItemStrokeColor": "#000000",
		"currentItemBackgroundColor": "#ced4da",
		"currentItemFillStyle": "cross-hatch",
		"currentItemStrokeWidth": 1,
		"currentItemStrokeStyle": "solid",
		"currentItemRoughness": 1,
		"currentItemOpacity": 100,
		"currentItemFontFamily": 3,
		"currentItemFontSize": 36,
		"currentItemTextAlign": "center",
		"currentItemStartArrowhead": null,
		"currentItemEndArrowhead": "arrow",
		"scrollX": 1044.6259766152043,
		"scrollY": 999.5710103264877,
		"zoom": {
			"value": 0.39999999999999997
		},
		"currentItemRoundness": "round",
		"gridSize": null,
		"gridColor": {
			"Bold": "#C9C9C9FF",
			"Regular": "#EDEDEDFF"
		},
		"colorPalette": {},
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