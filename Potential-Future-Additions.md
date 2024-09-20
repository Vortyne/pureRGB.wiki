## Next version - Already implemented

Explanations on the options menu for each option by pressing SELECT

typo in pokedex ratings "geting"

Moltres dungeon (unfinished content from the beta code, allows moltres to be obtained earlier, like when articuno/zapdos can be obtained)
- new tileset
- new animated tiles for volcano tileset
- lava suit overworld graphics
- volcano rumbling in background
- drilling animation
- drilling down to next floor code
- (right) floor 1
- (right) floor 2
- (right) floor 3 - avoid lava flows
- (right) floor 4 - lava ocean
- lava surfing
- in battle non-fire/rock/ground type pokemon will be burned when they are sent out in the volcano
- moltres battle intro animation
- entrance scripts
- main room scripts (start)
- end of floor 4 success message
- main room drainage
- entrance room ending (blaine says hey)
- remap arcanine sprite
- prevent entering west area early
- wild pokemon setup and code to avoid encounters when shouldn't be like flood tiles or current tiles
- keep autosurf active between moltres room and regular room
- town map entry

BUG: Original game: if you hurt yourself in confusion or get fully paralyzed while in the charging turn of dig or fly, you get stuck in the invulnerability state and can't get hit ever. Fixed it so this never happens to the opponent or in link battles, but can still happen to the player in normal play because it's funny.

BUG: Using dig in dungeons to get out can cause arbitrary behaviour due to missed pop from the stack

Visual Water currents in seafoam islands

Fancy shit happens when you engage an overworld pokemon 
- articuno
- snorlax (snorlax should stay if you run away)
- zapdos
- Missingno (cerulean rocket house basement)
- mewtwo

BUG - original game: If you are facing a strength boulder, and walk towards another strength boulder, it will instantly push the one you walked towards. This can only happen on seafoam islands b3f but it's annoying when it does happen.

Power Plant extra stuff
- beta power plant tileset from spaceworld used
- create roof map
- add buttons to open electrical gates in the main area
- Zapdos absorbs electricity, causing power in the power plant to go out (like rock tunnel visually) then flies away to the roof
- On roof, animation of zapdos calling down lightning / rain.
- Event that can make magneton immune to ground (magnets were powered up!) 

Improve Moves
- Defense Curl protects against super effective attacks
- Improve doubleslap -> extra damage on sleeping pokemon but causes them to wake up
- Improve sonicboom -> ghost type move? -> Priority ghost type move 50 pow
- Make acid armor more useful
- Explosion + Selfdestruct still do 1/4 of the user's HP if they miss. Also, if the user has less than 1/3rd HP left, using them instantly faints the user, but does the original effect of the moves with 250 power and halving defense included.
- Raise bonemerang speed lower chance or damage, Bonemerang can hit flying types
- rage animation needs "anger" mark
- bone animations need...a bone
- Make firewall more useful - 20 base power, 90 accuracy, always causes burn. Hitting a burned opponent with it will repeatedly increase its power by 30 up to a max of 80 power. If the user is above level 50, it will increase power by 60 up to a maximum of 140.
- "conversion" has 5 PP, when activated 2 modes can be chosen (offense or defense), defense boosts special by 2 stages, offense uses an attack that is always super effective against the opponent (chosen from lookup table)

"Signature moves"
- Signature Move NPC in saffron city house east of gym

BUG: Player overlapping with pewter city kid who leads you to the gym in certain cases due to 60fps

BUG: Rival looking randomly around for a moment after battle occasionally

Itemfinder can detect hidden coins in game corner

After helping the captain on SS Anne your SS ticket is removed and he says he'll tell the crew to always let you aboard for your good deed.

Change route 23 to have more varied pokemon but have better exp yield on all of them instead of just chanseys (hardcoded)

- messed up fade in when finishing onix subquest crap
- mewtwo transform fade messed up
- fade routine messes up curse gengar animation

More alt front sprites

Improved Pinsir sw back sprite
Improved Scyther sw back sprite

Optionally tweak cries for duplicate ones

"View Pkmn" option in PC - (Press select on WITHDRAW instead of A to trigger)

Able to eat food on the SS Anne to heal (in the kitchen)

Saffron extra stuff: Event that can make weezing immune to ground (weezing was filled with super light gases!)

Sort movedex alphabetically

Lower music volume when nicknaming pokemon

Proximity digletts in diglett's cave (only in OG+ icons mode)

Fix bug: wrap still applies to ghost pokemon

Defeating giovanni in viridian gym results in a scene with ghost marowak if you have it with you - can go to catacombs to say goodbye to ghost marowak after. Generates cubone at the same level. Learns sonicboom. Must fight a bunch of restless spirits to get it.

Fix original game bug: When opponent has used minimize or substitute, opening your FIGHT menu, exiting it, going to PARTY, viewing a mon's status, then going back to the battle view will mess up visuals of both pokemon.

Fix original game bug: Opening the status screen of a pokemon then exiting in a battle against a GHOST without silph scope will reveal the pokemon.

Indicate "Apex" chip status in status screen

"Rainbow" palette when reading sign in celadon city.

better "quotation marks" in font (replace unused square brackets)

Animation for using pokedoll in battle

Original game bug: Fix wavy screen effect first line not waving

NPC that can buff dragonair to have similar stats to dragonite (special stat swapped with attack stat, lower attack stat) -> npc and player train at bottom floor of seafoam (+eric and sara not pointless NPCs)

-Erik and Sara reunited

-Erik and Sara's house on route 19

## Next Version - To be implemented

NPC that can buff dragonair to have similar stats to dragonite (special stat swapped with attack stat, lower attack stat) -> npc and player train at bottom floor of seafoam (+eric and sara not pointless NPCs)

-Erik and sara bring player to seafoam bottom floor for research

bug: "Info" prompt on options goes away when you change icon settings

"Signature moves"
- check movesets w/ signature moves makes sense, pkmn league opponents, gym leaders, champ arena movesets

Improve learnsets
- Sharpen + status combo on some pokemon?

Using swift on pokemon that resists it trainer AI

Moltres dungeon (later)
- reassess the item placements
- clearer indication of how rubies work
- animation showing warp tiles on floor 2 appearing
- test super rod in lava (shouldn't work)
- general test / tweaks / polish
- lava suit in battle?
- (left) floor - magmar buff
- hide pokemon areas for the volcano when it's turned off

Dragonair Event (Later)
- scuba diving back sprite for player in battle?

"save file updater" between versions? "which version did you come from?" *does different stuff based on user choice*

If save file updater implemented - increase PC space to 60

Update github galleries

Update features page

BPS Patch

## Side Features (Probably will come along with other big changes in some way)

Reward for completing pokedex

Reward for completing movedex

Reward for completing champ arena

safari zone hq is useless - make something to make it less useless? 

Grandma outside of gym 4 after beating erika?

Add in cut beta content: Ribbon/Bow

## Later version planned possible features

Learnsets in pokedex?

"Water" sounds when near fast current in seafoam.

Optionally play "won battle" music when caught pokemon?

Tweak more spaceworld back sprites:
- Dodrio (needs complete retooling)
- Golduck (needs complete retooling?)
- Aerodactyl (larger bottom jaw)
- Scyther (scythe visible)
- separate back sprite for winter dragonair?

Fix minor things about dragonair event
- actual animation for winter dragonair power up
- fix underwater warp out visuals for dragonair event

"How do you respond" choices in Champ Arena

NPC that can buff farfetch'd/wigglytuff/lickitung. They can get stab on every type of attack. Makes them a bit more unique.
Cut content Island? (ocean to route 14 and vermilion city)
-> old lady on island. messed up house. Her husband is gone. Wants you to play their music to people around the world. Uses unused trade theme. Starts with only one channel of it playing at low tempo. As you help her in multiple ways plays other channels of the track.
Farfetch'd helps grow some crops.
Lickitung helps keep bugs away from flowers outside by eating them.
Wigglytuff sings with her the second part of the song.

Move sunbathing person to vermilion seaway - can rest on a chair for a buff to one pokemon's experience gain

- beta hermit sprite?
- beta "mysterious masked character" sprite?

Improve other moves
- Differentiate minimize / double team?
- differentiate smokescreen / sand attack?
- bone club needs to be slightly more useful possibly
- reinstate razor wind with different effect?
- Improve THRASH on primeape?
- screech?

Fancy shit happens when you engage an overworld pokemon 
- mew

GBC2 color scheme (lighter)

make play time hours able to go above 255?

Additional game corner games other than slots (ones that are actually fun)

Option: encounter rate increase

Sound test?

"Trainer archives"? - in one of the bigger buildings in saffron - sort of "library" with an archive of the trainer types the player has fought - includes fan club of trainers - can give trainers pointers?
- beta pigtail girl sprite (add glasses?) (archive librarian or something?)
- girl playing gameboy sprite
- unused beta girl sprite?
- beta fat guy sprite
- unused beta black hair girl sprite?
- unused beta youngster sprite?
- "adjusts glasses"
- "paige"

Ability to spruce up pallet town/your house/champ room? "Beautification project" or something, unlocked in vermilion, talking to specific people lets you add stuff to pallet town?
-add a mart to pallet town, TM kid and gym guide move there.

WARP - ghost type move - HM alternative to FLY?

Level 100 trainer at very end.

Replace semicolon in font with more useful character? Heart character?

### Audio stuff

Improve/Lengthen Safari Zone Music

Add new seafoam islands music? -> incorporates pinball seel theme "ocean wave drum sounds"

Finish beta diglett's cave music

Panning sound effects to left / right based on attack animations during battle

Music unique to volcano area

route 3 early music gate usage
1. gates around saffron city
2. gates around cycling road
3. underground path entrances

"rare pokemon" battle music?

## Notes

Places with empty houses:

Cerulean City (2)

Vermilion City (2)

Celadon City (11)

Saffron City (14 accessible, 9 inaccessible)

Routes with not much in them of interest:

Route 6

Route 9

Lower part of Route 10

Route 13 sort of

Route 14

Route 15

Route 18 sort of

Route 19

## Known issues

When loading a save, if you load a save into a map that has togglable overworld sprites togglable with the ICONS option in the options, if you change this option, the game won't reload them dynamically until you load another map first. In other situations they will be reloaded properly.

Weird visual bug when scrolling trainers in champ arena battles