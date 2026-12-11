# Night Session — recent changes

Game: https://claude.ai/artifact/DoEPww8UGhFNTtjxJLd8Q2 · Website (online play): https://night-session2.netlify.app/ · Old versions archive: https://claude.ai/artifact/YbzdonpCqyYwxsQmNwPbdf · Source: github.com/superheroboy186-eng/night-session2

## v265 — Online: no more microphone question
- **No prompt:** the game no longer asks to use the microphone when you Host, Join or Find a match, and it never switches the microphone on.
  - It used to ask so the browser would share the device's Wi-Fi address, which helps a direct link on the same Wi-Fi.
  - The game still tries a direct link as before. A browser that allowed the microphone before still shares the address without asking again.
- The "Direct · same Wi-Fi" description no longer mentions the microphone.

## v264 — Online: same-Wi-Fi direct links found faster
- **Faster tries:** on the same Wi-Fi the first four tries at a direct link now get 4.5 s each, and the next starts straight away (v263: 7 s each, then a 2–4 s gap). Inside one Wi-Fi a direct link comes up in a second or two when the network allows it, so a try that hasn't linked by then won't, and a fresh one often does.
- **Clearer scoreboard:** while a direct link is being set up it says "Relay · linking direct…", then "Direct" once it's up.
- **Every mode:** works the same for 1v1, random matches and online doubles. Each friend's game links to the host's.
- No change to how the games talk to each other: v262–v264 can still play each other.

## v263 — Online: less waiting for a direct link on the same Wi-Fi
- **Starts sooner:** before a match, the host now waits at most 3.5 s for a direct link (it was 9 s on "Direct · same Wi-Fi"), and then starts on the relay. The direct link keeps being set up in the background and takes over as soon as it's up.
- **Remembers your network:** each device remembers, per network, whether a direct link worked there (it keeps only a hash of the network's internet address, never shown).
  - On a network where it worked: the host waits up to 6 s, so the match usually starts already direct.
  - On a network where a whole match stayed on the relay (school Wi-Fi blocks devices from reaching each other): no wait at all.
- **Retries faster on the same Wi-Fi:** each try at a direct link now gets 7 s (was 12 s), and the next comes 2–4 s later (was up to 10 s). Inside one Wi-Fi a direct link is up in a second or two when it's possible at all.
- **Fewer pointless tries on a network that never links:** about one every 40 s instead of every ~20 s, so less background work during the match (helps on Chromebooks).
- No change to how the games talk to each other: v262 and v263 can still play each other.

## v262 — Two new CPU levels: Beyond Insane and Max
- **Beyond Insane**: quicker to the ball and to react than Insane, tighter timing, half Insane's unforced errors, handles more pace, attacks more, finds better passes and lobs. Its ratings are 120 (Insane 110), and it keeps more of its perfect strikes in.
- **Max**: the best the CPU gets. Fastest to the ball, the quickest reactions, the tightest timing, almost no unforced errors, full power, and it reads every ball. Ratings 132.
- Tested CPU vs CPU (best-of-3 sets): Beyond Insane beat Insane 9 matches to 3, Max beat Beyond Insane 11–1, and Max beat Insane 12–0. Each step is about as big as Hard to Insane.
- In Epics and Doubles the new levels raise the real players' ratings further (+14 and +20). Your Doubles partner plays at your chosen level from Insane up. The ball machine has two faster paces.
- Both are in every difficulty picker (Play, Epics, Doubles), now laid out as two rows of three. Beyond Insane is purple, Max is gold.
- Unchanged: Ansh (Saayan's summon) still plays like Insane, and the 25 challenge levels are the same.

## v261 — Emerson: more stamina back
- **PERFECT** (or better): steals **8%**, now gives Emerson **5%** (v260: 4.5%).
- **GOOD**: steals **4%**, gives **2.5%** (v260: 2.25%).
- **EARLY / LATE**: steals **2%**, gives **1.5%** (v260: 1.125%).
- Descriptions updated. Online version bumped (NET_V 13), so everyone in an online match needs v261.

## v260 — Emerson: PERFECT steals 8%
- **PERFECT** (or better): steals **8%** of the opponent's stamina (v259: 7%) and still gives Emerson **4.5%**.
- **GOOD** (half of a perfect): steals **4%**, gives **2.25%**.
- **EARLY / LATE** (half of a good): steals **2%**, gives **1.125%**.
- Descriptions updated. Online version bumped (NET_V 12), so everyone in an online match needs v260.

## v259 — Emerson buff: bigger stamina steals
- **PERFECT** (or better): steals **7%** of the opponent's stamina (was 6%) and gives Emerson **4.5%** (was 4%).
- **GOOD** (half of a perfect): steals **3.5%** (was 3%), gives **2.25%** (was 2%).
- **EARLY / LATE** (half of a good): steals **1.75%** (was 1.5%), gives **1.125%** (was 1%).
- Ability descriptions updated to match. Online version bumped (NET_V 11), so everyone in an online match needs v259.

## v258 — Emerson's cutscene: the girls roast him, a better fight, redesigned ABGs
- **The roast (new, right after he slips and belly-flops in):**
  - The three girls sprint to the edge, crying with laughter. ABG 1: "NOOO! He SLIPPED!"
  - He comes up gasping, spits out the pool and wipes his face. You see this through ABG 2's phone as she records (REC on screen). ABG 2: "Bro is NOT okay."
  - ABG 3 does an impression of him: his flex, "Watch thiiis.", then a windmilling fake slip (with a slide whistle).
  - ABG 2 kneels at the edge filming, peace sign up: "Say hi to the group chat!" (with a photo click)
  - Emerson, deadpan in the water: "...I meant to do that."
  - ABG 1 holds up a 0: "ZERO." Hands on hips.
  - He sinks slowly, one arm up, bubbles, gone. ABG 2: "...and he's gone." ABG 3 waves bye.
  - The girls giggle throughout. The rest of the cutscene plays as before, just later (the cutscene is about 5 s longer).
- **Speaker names are bigger** in the dialogue box, and the ABGs' names are pink.
- **The ABGs, redesigned:**
  - Long, glossy hair with caramel / ash / honey ends and soft waves. It covers the ears now and frames the face.
  - Glam makeup: a bolder, longer winged liner, deeper lips, more blush. Warmer skin tones.
  - Real pleated skirts: ABG 1 grey plaid, ABG 2 white, ABG 3 black.
  - Accessories: ABG 1 has sunglasses up on her head, ABG 2 a big pink bow, ABG 3 a cream headband.
  - ABG 2's phone screen shows her recording.
- **The fight, better animated:**
  - Emerson bounces in a boxer's stance, his weight shifting and fists moving.
  - The shark's lunge shoves him back a step. He winds up before the tentacle punch and drives his hips into the kick.
  - Orange motion trails follow his foot on the kicks and the backflip, and his fist on the punch and the uppercut.
  - The sharks are alive in their guard: bobbing, swaying, heads turning, jaws snapping.
    - The first coils back before it lunges and thrashes while he drains it.
    - The second draws the trident back before the thrust and stumbles when he takes it.
  - The girls run and back away on their feet instead of sliding. They tremble while hiding and flinch at every hit.
  - The girls' poses blend smoothly from one to the next.
- **Online:** a cutscene queued behind another now waits up to 75 s (was 45) before playing its effects without the cutscene, since Emerson's runs about 53 s.

## v257 — Emerson's cutscene: the girls talk, smoother moves, real shadows
- **The girls talk now**, named **ABG 1**, **ABG 2** and **ABG 3** in the dialogue box:
  - ABG 2: "He's actually doing it." · ABG 3: "Don't belly flop!"
  - ABG 1: "TEN! TEN! TEN!" · ABG 3: "Okay... that was actually clean." · ABG 2: "...and he's gone."
  - ABG 1: "WHAT IS THAT?!" · ABG 3: "Did he just—" · ABG 2: "EMERSON!"
  - ABG 1: "...okay. TEN." · ABG 2: "I got ALL of that on video."
  - Whoever is talking nods and gestures while she speaks.
- **Emerson moves better:**
  - Every joint eases into its next pose, so nothing snaps between moves (punches and kicks still land sharp).
  - He breathes in his stance.
  - His head tracks whichever shark (or the kraken) he's fighting.
- **Higher quality:** the sun follows the cutscene to the pool, so Emerson, the girls, the sharks, the diving board and tower cast real shadows on the deck. It goes back to the court afterwards.

## v256 — Victor: new combos, a WILD, never worse than GOOD; a smaller reel display
**Victor's Jackpot** (still 130 at everything after the cutscene):
- Every shot is now **never worse than GOOD** (it was never worse than PERFECT).
- **The WILD 🃏:** a new sixth symbol (8% a reel). It joins whichever symbol makes the best line. Three WILDs is a **WILD JACKPOT**: MEGA PERFECT, a golden ball 60% quicker, full stamina, and the next spin is a JACKPOT too.
- **New combos:**
  - **HIGH ROLLER** (7, star and diamond, any order): MEGA PERFECT, and the opponent loses 10% stamina.
  - **STRAIGHT** (three in a row: 7-cherries-bell, cherries-bell-star or bell-star-diamond): ULTRA PERFECT, and his next shot is a MEGA PERFECT.
  - **DOUBLE DOWN** (two 7s): MEGA PERFECT, 20% quicker.
- The rest is unchanged:
  - Every three of a kind is a MEGA PERFECT with its extra.
  - Any other pair is ULTRA or better, 12% quicker.
  - No match earns a lucky coin, and 2 coins make the next spin a JACKPOT.
- The 7 now comes up 32% of the time (36% before the WILD).

**The reel display:** it's smaller and sits just under the scoreboard in the top-left corner, out of the middle of the screen.

Online matches need v256 on both screens.

## v255 — Victor at 130
- After his Jackpot cutscene Victor now plays at **130 at everything**, movement included (v254: 120). The rest of his Jackpot is unchanged.
- Online matches need v255 on both screens.

## v254 — Victor toned down
- After his Jackpot cutscene Victor now plays at **120 at everything** (v253 had 140, movement 130). Movement is 120 too.
- The rest of his Jackpot is unchanged: never worse than PERFECT, every three of a kind a MEGA PERFECT with its extra, a pair ULTRA+, and 2 lucky coins for a jackpot. Diamonds still add +40 for 10 shots.
- Online matches need v254 on both screens.

## v253 — Big ability changes, a cleaner fight for Emerson, and the menu fixed after custom matches
**Abilities:**
- **Victor (Jackpot), much stronger:**
  - 140 at everything, movement 130 (was 120/120).
  - Every shot is never worse than PERFECT, and 7s come up 36% of the time.
  - Every three of a kind is now a MEGA PERFECT with its own extra:
    - 777: golden ball 50% quicker.
    - Cherries: 30% quicker.
    - Bells: full stamina and 15% quicker.
    - Stars: his next 8 shots ULTRA or better.
    - Diamonds: +40 to everything for 10 shots.
  - A pair is ULTRA PERFECT or better and 12% quicker.
  - 2 lucky coins (was 3) make the next spin a JACKPOT.
- **Saayan:** summoned Ansh now plays at 85 at everything (was 75).
- **Edwin:** the Shadow Titan now puts him at 155 at everything (was 150), movement 110.
- **Jehan:** his domain now slows the opponent 1.2% a second (was 1.5%).
- **Sungye (Breaking Point):** when it goes off he plays at 110 at everything, movement 120, with a little more reach. Every rating but movement goes up 6 each time he hits the ball (was 5), up to 182.
- **Emerson (Knockout):**
  - Every shot quality now steals stamina:
    - PERFECT or better: steals 6% of the opponent's stamina and gives him 4%.
    - GOOD: half that (3% / 2%).
    - EARLY or LATE: half again (1.5% / 1%).
  - The text that popped up on screen for each steal and for OVERDRIVE is gone. The ember stream and the fire round him still show it.

**Emerson's fight, cleaned up:**
- He fights with real fists now, not open hands with a finger out.
- The first shark lunges jaws-first with its arms swept back, and his hands follow it down as he drains it.
- The second shark's trident slips past him. He grabs the shaft, turns square and drives a kick into its chest, and it flies straight back into the pool. Then he tosses the trident away and it turns over in the air and sticks in the tiles.
- The camera now films each exchange from the side, wide enough to see both fighters and where they land.

**The menu after playing a custom character:**
- Abilities no longer carry over into the menu. Before, glowing eyes, Victor's shades, fire and embers, the Titan, the reels and a half-played cutscene could stay stuck on the menu's player, and on every player you flipped to.

Online matches need v253 on both screens (the online version number went up).

## v252 — Emerson's cutscene rebuilt: prettier friends, real enemies, a story that makes sense
**His friends at the pool** now actually look like girls:
- Softer faces with a little makeup: winged eyeliner, a wash of colour on the lids, blush and tinted lips.
- Long dark hair falling past their shoulders and framing their faces.
- Slimmer builds, and pleated skirts.
- The camera now goes in close on one of them while she cheers.

**The fight, rebuilt as a story** (the funny opening is the same: the perfect dive, the bow, the slip, 2-1-0):
- Underwater, the drain at the bottom of the deep end cracks open into a red whirlpool. **Shark warriors** swim out of it, straight past him and up toward the girls, and his eyes light up orange.
- The shark warriors are new designs: a shark's head with a jaw that opens, rows of teeth and red eyes, a dorsal fin, fins on the forearms, and dark armour with glowing red seams. One carries a trident.
- Two of them climb out onto the deck and the girls scream and back into the corner. Emerson comes out of the water after them, flips over a shark, and lands between the sharks and the girls: "Back off."
- He catches the first one's jaws in his bare hands and drains it until it falls apart.
- He slips the second one's trident, rips it away and roundhouses the shark back into the pool, then slams the trident into the tiles.
- The third flies out of the deep end at the girls. He meets it in mid-air with a spinning kick, time stops, and the camera goes round them.
- Then a **kraken** rises out of the pool: a huge mottled head with burning eyes and eight tentacles. One tentacle slams down right in front of the girls, and he punches it away.
- He looks at the diving board... "...Watch this." Off the springboard into a flying uppercut between its eyes. It bursts in a tower of ink and water, and the whirlpool closes.
- His fists burn as he fights, and every big hit lands with a flash and a split-second freeze.

## v251 — New player: Emerson, with KNOCKOUT and a cutscene at the pool that turns into a fight
**Emerson** (from his photo): tallish and strong, messy brown hair that sticks up in wet spikes, a navy shirt. 100 at everything. He's in Custom Random online (and, like the other custom players, never handed out in normal Random).

**His ability, KNOCKOUT** (at 80% stamina, with the cutscene; H skips it):
- Every PERFECT he hits (ultra and mega count too) steals 6% of the other player's stamina and gives him 4%. In the match, a stream of embers pulls out of the other player and into him.
- Above 70% stamina he plays at 140 at everything (movement 120). So the steals keep him there.
- A MEGA PERFECT sets off **OVERDRIVE** for 6 seconds: 155 at everything, movement 130. A callout shows, and there's fire and steam round him.

**The cutscene (about 35 s):**
- An indoor pool. Emerson is up on the springboard, and three friends cheer from the side (one filming on her phone). He flexes. "Watch this."
- A run, a bounce, and a perfect pike dive in slow motion. The girls hold up 10, 10, 10.
- He climbs out, takes a bow... slips on the wet tiles and goes in backwards with a huge splash. The cards flip to 2, 1, 0.
- Underwater, his heartbeat slows. The water turns black, red eyes open in the dark round him, then his own eyes light orange.
- He bursts out of the pool onto the deck ("round two"), the lights fail, and shadow fighters climb out of the black water.
- He catches the first one's punch and drains it dry, and a roundhouse kick sends the second flying into the pool. The third jumps him from behind: a spinning kick in mid-air, then time stops and the camera goes round them both.
- A giant rises out of the pool. He looks at it, looks at the diving board... "...Watch this." He runs along the board, bounces off the end, and launches into a flying uppercut to its jaw. It bursts into smoke and a tower of water.
- He backflips onto the end of the board and lands hard, and stands up in OVERDRIVE: fire round him, steam off his wet skin. The girls hold up 10, 10, 10 again. He shakes the water out of his hair, and play goes on.

Online matches need the new version on both screens (the online version number went up).

## v250 — The game's website is now on Netlify; invite links fixed
- Online matches now run at **night-session2.netlify.app** (GitHub Pages is blocked at school). The game updates there on its own whenever a new version is pushed.
- On the Claude game page, the "Online matches run on the game's website" note now links to the Netlify site.
- Invite links now point at whichever site you're playing on. Before, they always pointed at the old GitHub site, even when you hosted from somewhere else.

## v249 — Victor's Jackpot rebuilt as a casino that rises out of the court, a stronger Jackpot, and new moments in every cutscene
**Victor's cutscene, rebuilt (about 33 s, H skips):**
- He grins and riffles a deck of cards from one hand to the other in an arc, then flicks one at you: the 7 of diamonds spins at the camera and fills the screen.
- The stadium lights go out bank by bank; one spotlight on him. He holds up a gold coin ("Let's see how lucky I am.") and flips it up into the dark in slow motion; the camera follows it to the top, where it hangs.
- A roulette wheel spreads out of the court under his feet, poker chips burst up and rain down, neon signs flicker on round the court (LUCKY 7, ALL IN, JACKPOT), and a giant slot machine rises out of the ground beyond the net.
- "All in." Over his shoulder he raises his fist and yanks it down; the machine's lever drops and the reels spin. 7... 7... the last reel stops one short on the diamond (his heart nearly stops), then clicks on to the 7.
- JACKPOT: fireworks over the machine, a geyser of coins from the tray, chips everywhere, and he celebrates with both arms up and a fist pump.
- The coin falls back into his hand, he puts his shades on, and he flicks the coin straight at the camera. It tumbles and lands face-on, a gold 7 filling the screen, then a white flash and play goes on.

**Victor's Jackpot, stronger:**
- 120 at everything once it's on (was 110).
- The 7 comes up more often (28% a reel; the others 18% each).
- 777 JACKPOT: MEGA PERFECT and a golden ball 35% quicker (was 25%). Cherries: MEGA, 20% quicker (was 12%).
- Stars: ULTRA and his next 5 shots never worse than PERFECT (was 3). Diamonds: ULTRA and +30 to everything for 8 shots (was +20 for 6).
- A pair: one step better (never worse than PERFECT) and now 6% quicker too.
- No match earns a lucky coin, and 3 coins (was 5) make the next spin a JACKPOT. The coin meter shows 3 slots.

**The other cutscenes:**
- **Sungye:** stones lift off the court and hang in the air round his head. As his eyes light, time stops: the stones and the embers freeze mid-air in silence, with a high ringing. With the scream every stone is blown outwards. After the scream he walks slowly out of the storm towards the camera, his arms still out.
- **Jehan:** he walks out onto the endless court as the lines run to the horizon. In the sky beside the eclipse, a constellation draws itself star by star: a racket, strings and all, swinging at the eclipse like a ball. It flares when it's complete.
- **Edwin:** at the end he walks towards the camera with the Shadow Titan behind him. The Titan takes one huge step after him, and when its foot comes down the court shakes, with a shockwave and a ring of smoke.
- **Ansh and Saayan:** after the summoning they walk forward together, side by side, towards the camera.

## v248 — Cutscenes: people walk and run like people, and hold their phones properly
**Walking and running.** In cutscenes, people walked and ran with the match's tennis footwork: split-steps, shuffles, a crouch. At a walk that looked like a strange shuffle.
- They now use a real stride:
  - The hips swing each leg through, and the knee bends as the leg comes forward and straightens to land.
  - The foot pushes off behind.
  - The hips rise and fall, sway and twist a little, and the arms swing against the legs.
- The stride keeps pace with the distance covered, so the feet don't slide, and it works walking backwards too.
- At speed it becomes a run: longer strides, knees driving higher, arms bent and pumping, leaning forward.
- **Ansh's chase:** Ansh runs (and staggers) and Saayan walks after him with it.
- **Sungye:** walks from his bench out onto the court with it.
- **Edwin's cutscene:** Sungye steps back from the Titan with it.

**Holding the phone.** The phone stood upright, 9 cm off the side of the hand, with the arm raised by the face.
- Now it lies in the palm with its screen up to his eyes, the fingers round its top edge.
- **Sungye on the bench:** the hand is turned palm-up under it in front of his chest, his head down over it. His other hand rests palm-down on his knee.
- **Edwin, standing:** his elbow is in at his side and the phone is in front of his chest.
- From his own eyes (Sungye's shot looking down at the phone) you see the lit screen in his palm.
- The glow round the phone is smaller, no longer a big pink disc.

## v247 — Cutscenes online for both players (skip by vote), proper poses, bigger cutscenes, Victor's new Jackpot
**Online cutscenes:**
- When a custom player's power switches on in an online match (Sungye, Jehan, Victor, Edwin), **both players see the cutscene**. It plays a moment after the current point ends, because a ball frozen mid-flight on two screens would come apart. The power itself switches on straight away.
- **Skipping:** H (or a tap) votes to skip. The bar shows "Vote to skip · 0/2", then "1/2", and it skips once both players have voted. Otherwise it plays out on both screens together.
- The match stands still on both screens while it plays, and the connection keeps going both ways so nobody gets dropped.
- Each cutscene now works with either player as the hero, so the other player's cutscene plays correctly on your screen.
- Everything both players' cutscenes draw is compiled when the online match starts.

**Poses fixed:**
- In cutscenes, players now stand naturally: upright, legs straight, arms relaxed, racket hanging at their side.
- Before, the match's ready crouch was left on, so the free hand kept reaching for the racket's throat (with the racket held up, that put a hand over the face).
- Sungye sits with his forearms on his thighs, and his racket is put down for his whole cutscene. Jehan does his gesture with his free hand. Victor holds the coin in his fingers and pulls the lever with his free hand.
- Edwin stands properly once he gets up with his phone, and Sungye stands still in Edwin's cutscene once the rally freezes.
- **Sungye's build:** a flatter chest, so no pecs show through his shirt.

**Cutscene upgrades:**
- **Sungye:**
  - A dolly zoom on his face at "...the worst?".
  - Lightning strikes down from the sky into him as the stadium lights burst, and again through the scream.
  - Speed lines rush in on the scream. Bigger stones swirl round him.
  - His hair lights up violet from within when his eyes do, and it keeps a faint glow in the match.
- **Jehan:**
  - Stars rush into the single point of light before the domain opens.
  - He rises off the ground in his domain.
  - Rings of light lock round his opponent's ankles while their legs get heavy.
- **Victor:**
  - A near miss: the last reel stops one short, on the diamond. The heartbeat slows, and it clicks on to the 7.
  - The spotlights all swing onto him after the jackpot.
  - He catches the coin and puts on gold-framed shades, which he keeps for the match.
- **Edwin:** speed lines on the phone's summon tap and on the Titan's roar.

**Victor's Jackpot, reworked.** Every shot still spins three reels, but each three of a kind now has its own power:
- **7 7 7 JACKPOT:** MEGA PERFECT, and the ball turns gold and flies 25% quicker.
- **Cherries · Cherry Bomb:** MEGA PERFECT, 12% quicker.
- **Bells · Ring the Bell:** ULTRA PERFECT, and his stamina back to full.
- **Stars · Lucky Streak:** ULTRA PERFECT, and his next 3 shots are never worse than PERFECT.
- **Diamonds:** ULTRA PERFECT, and +20 to every rating for his next 6 shots.
- **A pair:** one step better, never worse than PERFECT.
- **No match:** a lucky coin. The 5th coin makes the next spin a guaranteed JACKPOT.

The reels panel shows each result's name and a row of five lucky coins.

## v246 — Sungye, Jehan and Victor join (each with a cutscene), and Custom Random online
**Three new players**, each with an original cutscene at 80% stamina (H skips it). They play offline 1v1 and in Custom Random.

**Sungye · Breaking Point** (about 34 s)
- **Look:** from his photos: Korean, tall, an average build, straight black hair with a fringe, a sage-green top and grey shorts.
- **Stats:** forehand and backhand 110, everything else 90.
- **Cutscene:**
  - A changeover. He sits on his bench, gets his breath back and takes out his phone.
  - It buzzes: Cate, 1 new message. He opens the chat, she's typing... "Sungye your the worst".
  - A long, silent close-up ("...the worst?") as the heartbeat climbs. The phone screen cracks in his grip.
  - Stones lift off the court around him. He stands and walks out with red embers round him.
  - His fists close and lightning crawls over him ("You want the worst..."). Slow orbit, white-hot, the stadium lights burst one by one ("I'll show you the worst.").
  - His eyes light violet. He screams: a column of violet light into the sky, two shockwaves, the court cracks.
  - Hero shot and title.
- **Ability:** a little more reach, movement 120, and every other rating goes up 5 every time he hits the ball, up to 170. He keeps a violet aura with small arcs of lightning.

**Jehan · Endless Court** (about 28 s)
- **Look:** from his photo: South Asian, tall, an average build, wavy black hair, a white collared shirt.
- **Stats:** 110 at everything.
- **Cutscene:**
  - His opponent's big forehand comes at him in slow motion; he's calm ("Every rally out here... ends on my terms.").
  - The world stops with the ball hanging over the net, drained of colour.
  - He holds out his open hand and closes it ("Welcome to my domain."). Black, one point of light.
  - A sphere of night pours out of him and swallows the stadium.
  - The court floats in space: its lines glow and run on to the horizon, tennis balls orbit like moons, an eclipse rises over the far baseline.
  - His opponent looks round as the light drains out of their legs ("In here, the longer you run... the heavier you get.").
  - Rings of light turn round him and his eyes light up. Title, then the night folds back into him.
- **Ability:** forehand 160, 120 at everything else, every shot (serves too) PERFECT or better, and his opponent slows 1.5% for every second the rally lasts (never below 30%). Motes of starlight drift round him.

**Victor · Jackpot** (about 29 s, my own idea)
- **Look:** from his photo: Asian, shorter and a bit skinnier, short black hair, a white t-shirt.
- **Stats:** 100 at everything; 110 after the Jackpot (the doc said both).
- **Cutscene:**
  - He grins and takes out a gold coin ("Let's see how lucky I am."). He flips it; it spins up into the night in slow motion and hangs at the top as the lights go out.
  - A giant slot machine lights up in the sky over the court: bulbs chasing, spotlights sweeping.
  - The reels spin; he pulls the lever. 7... 7... the last reel ticks slower and slower... 7.
  - JACKPOT: a gold flash, a fanfare, and coins pour out of the sky. The coin drops back into his hand and his eyes turn gold.
- **Ability:** every shot (serves too) spins three reels, shown above the court. A pair makes it PERFECT or better (one step up if it was already PERFECT). Three of a kind makes it MEGA PERFECT. Gold sparkles round him.

**Custom Random** (online): a new 1v1 queue of its own under Random match, "Find custom match". It only hands out Saayan, Edwin, Sungye, Jehan and Victor.
- Regular Random still only hands out the pros, so none of the custom characters are in it.
- Online, a match can't stop for a cutscene, so powers switch on at 80% stamina with a flash and their after-effects. Both screens show it. Edwin's Shadow Titan works online too.
- Saayan's summon stays offline only.

**Lag:**
- Everything the new cutscenes draw is built and compiled at the start of that player's matches. A test confirms no new shader programs are compiled during the cutscene or after it.
- Jehan's night sky is painted once on the graphics card when the match starts, so the costly part isn't recalculated every frame.

**Tests:**
- All three cutscenes play through, and the match carries on with the power on.
- Whole matches with each of them: the stats match the independent tally.
- Online Custom Random: two screens get paired with custom characters, and a power switched on on one screen shows on the other (Victor, Edwin, Sungye checked).
- The frame-time probe at High graphics: one frame of about 50 ms as a cutscene starts (under the white flash), nothing else.

## v245 — Edwin's summoning: Tele-Goon, slower and more cinematic (about 31 s, H skips)
- **The app:** the phone app is now called "Tele-Goon", with a purple icon.
- **The phone, slower:**
  - He takes it out slowly.
  - The screen pushes in and moves with his unsteady hand, and buzzes at each tap. There are pauses between taps: open the app, the chat list, tap search.
  - Cut to his face lit by the screen as the heartbeat races.
  - Back to his recent searches; his finger hovers over "Summon Shadow Titan" and taps.
  - Silence, the screen bleeds red, then red floods out of the phone over the whole screen and it cracks.
- **The summoning:**
  - "Rise... Shadow Titan." with smoke pouring from the phone.
  - From high above, the stadium lights die in three hard steps (thud, red strobe, shake) while the pool of darkness spreads and flickers.
  - A dolly zoom on the eyes opening just above the pool, with a growl.
  - The Titan rises in slow motion, with a shockwave and a ring of smoke as it breaks free.
  - It roars: lens punch, screen pulse, heavy shake, a fire burst from its shoulders, and the letterbox bars tighten.
  - The long lens from behind Sungye with the title, the orbit, Edwin's eyes turning red, then back to the match.
- **Tests:** the cutscene plays and skips cleanly, the stats still match the independent tally, and the smoke test passes.

## v244 — Edwin summons the SHADOW TITAN (replaces the Warden), through his phone
**The Shadow Titan** is an original giant of black smoke and fire, about 4.5 m tall:
- a hulking dark body that pours away into smoke below the waist, with spiked shoulders and long arms ending in clawed fists;
- cracks of fire across its chest and arms and a burning heart;
- a small head with two burning red eyes, a slit of fire for a mouth and flame-tipped horns.

Smoke rolls off it and fire licks up from its shoulders, horns and arms. These are two new particle systems with soft points that fade in and out, and they fade near the camera.

**The cutscene** runs about 26 s; H skips it.
1. The rally against Sungye and his shot of his life, Edwin's lunge and fall, and the freeze with his eyes (all as in v242).
2. "Sungye... I can't beat you alone."
3. He gets up: "This treasure will fix that." He takes out his phone.
4. **The phone screen, full size:** an original chat app, "Courier".
   - Home screen, then he taps Courier and its chat list opens.
   - He taps search: tabs, RECENT SEARCHES ("how to beat sungye", "sungye tennis weaknesses", "Summon Shadow Titan") and the keyboard.
   - He taps "Summon Shadow Titan". The screen bleeds red ("SHADOW TITAN · summoning…"), glitches, then cracks to black.
5. The phone in his hand glowing red, black smoke pouring out of it: "Rise... Shadow Titan."
6. From high above, a pool of darkness spreads across the court. The stadium lights die, the light turns red, and a rumble builds.
7. At ground level, two burning eyes open just above the black pool, with a growl.
8. A wide, low shot: the Titan rises out of the pool behind Edwin, throws its arms wide and roars. Fire bursts from its shoulders; boom, flash, shake.
9. A long lens from behind Sungye, who backs away: the giant towering over Edwin, with "SHADOW TITAN has risen".
10. The camera swings round them. Edwin's eyes turn red, and a white flash returns to the match.

**In the match:**
- It stands beside the court on Edwin's half: 7.4 m out, beyond the doubles alley, level with the service line, at 0.6 scale.
- Its smoke is small, light and drifts away from the court, and the cutscene's smoke is cleared when play resumes. It's in view but never in front of the court or the players (checked from the match camera).
- Edwin plays at 150 (movement 110) with red eyes, as before.

**Phone searches:** the user asked for two joke porn-site entries; I left those out because Edwin is a real person. Telegram's own look and logo aren't copied.

**Tests:** the cutscene plays and skips cleanly, the stats still match the independent tally, and the smoke tests pass.

## v243 — Edwin's look, from his photos
- **Hair:** a dirty-blonde mop with a fringe down to the brows, ending in uneven strands and a little longer on one side. It covers the tops of the ears, and there's no cap. This is a new hairstyle, 'mop'.
- **Face and skin:** fair peachy skin, a long oval face, normal eyes until he summons (then red).
- **Build:** skinnier (slim shape 2.4; thinner arms, legs and chest) and taller (1.08, a touch over Zverev and Medvedev).

## v242 — Edwin and the Warden; Ansh's summoning reworked; summoned Ansh at 75

### Summoned Ansh: 75 at everything
He still plays at the top CPU level. Texts updated.

### Ansh's cutscene: a real summoning at the end
After the snow chase and Saayan's line, the ending borrows the camera language of the summoning clip the user sent (reference only):
- An extreme close-up of Saayan's eyes, with soft bokeh lights.
- His hands come together (boom).
- Cut to black, silence, one point of light with lines rushing into it, and a flare.
- A cocoon of light round the kneeling Ansh swells and bursts into fragments; the colour floods back.
- From low in front of Saayan: Ansh standing behind him, rays of gold light fanning overhead and sparks rising, with "ANSH has joined the fight".
- A close-up of Saayan, then back to the match. About 20 s; H skips.

### New character: Edwin
- **Look:** skinny, narrow-shouldered, fair, a longer oval face, a black cap, a green shirt. He swings like Zverev.
- **Ratings:** serve 100, forehand 130, backhand 120, volley 100, everything else 95.
- **Ability, "The Warden":** at 80% stamina a cutscene plays (offline singles). Afterwards he plays at 150 at everything (movement 110), his eyes glow red, and the Warden stands beside him for the rest of the match.

**The cutscene (about 20 s, H skips):**
1. The court goes dark: a cinematic rally between Edwin and Sungye, "the one who beat him", with real swings, ball and sounds.
2. Sungye winds up in slow motion and hits the shot of his life: flash, shockwave, shake.
3. Edwin lunges and barely gets it back with a weak pop-up, then goes down on his knees.
4. Everything freezes, with the ball hanging in the air and the colour drained.
5. His eyes under the cap: "Sungye... I can't beat you alone."
6. He rises and raises his treasure, an old tennis ball glowing red: "This treasure will fix that. Rise... Warden." His hand closes on it.
7. Black, a red point of light and rushing lines.
8. A red cocoon swells behind him and bursts.
9. Low and back-lit: the Warden towering behind Edwin, red rays and embers, with "THE WARDEN has been summoned".
10. His eyes glowing red.

**The Warden:** an original design, a 3.4 m hooded stone colossus with a red visor slit, bronze pauldrons, a glowing core and sigil, a long cloak, and a giant racket held point-down like a greatsword. In the match it stands just outside the court level with Edwin, breathing, with embers rising.

**Sungye:** appears only in the cutscene. Athletic, black hair, navy shirt; swings like Djokovic.

### Fixes along the way
- Low graphics merged anything shown during the start-of-match warm-up into the stadium and hid the originals. Cutscene objects are now kept out of that.
- Edwin's eyes stay a separate mesh so they can turn red.
- Spark particles are screen-sized, so none blow up in front of the camera.
- The eye glow is compiled at match start.
- Edwin is now allowed in saved settings.

### Tests
- **Headless:** with the Warden Edwin won 10/12 against Insane, without it 7/12.
- **Browser:** both cutscenes run and skip cleanly, and every stat matches the independent tally.
- **High graphics probe:** no hitches.
- **Online and doubles:** smoke tests pass.

## v241 — Online: on the same Wi-Fi, always Direct · same Wi-Fi
- **How it detects it:** each game asks a STUN server (the same ones the direct link already uses) for its public internet address and shares it with the other device. Devices on the same Wi-Fi share one public address; an IPv6 address is compared by its network part.
- **What happens on a match:**
  - The match always uses Direct · same Wi-Fi, whatever either player picked, in friend and random matches alike.
  - Both screens say "You're on the same Wi-Fi, so this match connects directly" and show that option selected.
  - The microphone question that helps a same-Wi-Fi link is asked, and a direct link is tried straight away.
- **Otherwise:** the host's pick decides, as in v240.
- **Where it can be wrong:** phones on mobile data can share an address through their carrier, so they'd be treated as the same Wi-Fi. The direct link would still be tried and the relay would carry the match if it fails.
- **Tested:** two instances given the same address both switched to same Wi-Fi (host had picked Relay, friend Different Wi-Fi). With different addresses, the host's pick was used.

## v240 — Online: the host's connection pick decides
- **Host's pick wins:** in a match with a friend, the game connects the way the **host** picked on the Online screen (Direct · same Wi-Fi, Direct · different Wi-Fi, or Relay). Before, the two picks were combined: Relay if either picked it, same Wi-Fi if either did.
- **What the friend sees:**
  - When they join, their Connection menu switches to show the host's pick, with "Set by the host for this match".
  - A toast says, for example, "Connection: Direct · same Wi-Fi - the host's pick".
  - Their own buttons are dimmed; tapping one says the host picks.
  - Their own pick comes back when they leave.
- **Host changes in the lobby:** if the host changes the pick before the match starts, the friend's screen updates.
- **Random matches:** these still combine both picks as before.
- **Tested:** two game instances, host same-Wi-Fi with friend on Relay, then host Relay with friend same-Wi-Fi. Both used the host's pick and the matches started.

## v239 — Freeze fix and a more intense cutscene in a snowy forest

### Lag fixed: freezing every 1–2 seconds
**Cause (introduced in v233):**
- At load, the game sculpts every roster player's body in a background worker.
- Saayan's build made that worker run out of stack and crash.
- The game then fell back to sculpting all 17 bodies on its own thread: about 0.6 s each, with 0.7 s gaps. That's a half-second freeze every ~1.3 s, well into a match.

**Fix:**
- Only ultra-low graphics uses those sculpted bodies; Low and High use the MakeHuman ones. So only ultra-low prebuilds them now.
- A failed worker no longer falls back onto the game thread.
- Any background sculpting waits until no match is being played.

**Measured on High graphics:** worst frame 29 ms with 0 spikes in 30 s, including the summon and 2v1. Before: 18 half-second freezes in 30 s.

### Cutscene (about 16 s, H skips)
**The setting:** it's off the court now, in a snowbound forest of bare dark trees with deep snow and thick pale fog. The set is built far from the stadium and compiled at match start.

**The shots:**
1. Wide behind Saayan as Ansh sprints off between the trees: "you can run".
2. In front of Ansh as he runs, looking back over his shoulder: "but you can't hide".
3. BOOM: a tight close-up of Saayan walking: "i am right behind you".
4. Tracking shot: Ansh slows, staggers and goes down on his knees in slow motion. BOOM, a shake and a flash as he hits the snow.
5. At snow level, Saayan's feet walk into frame beside him.
6. Looking up from the ground at Saayan standing over him: "nowhere left to go".
7. Close on Ansh looking up.
8. Over Saayan's shoulder as he holds out his hand and says his line.
9. Ansh takes it and stands. BOOM: a gold shockwave blows the snow away, the colour comes back and "ANSH has joined the fight" appears. A white flash returns to the match.

**Intensity:**
- A heartbeat that quickens through the chase and turns slow and heavy in the stand-off, with the vignette pulsing in time.
- Wind, heavier wind-blown snow, and booms with camera shake on the hard cuts.
- Captions slam in.
- Saayan walks calmly with his racket held low.

## v238 — New summon cutscene: the snow chase
Modelled on the chase edit the user sent (used as reference only). It's about 15 s, H skips it, and play resumes exactly where it froze.

**The look**
- The match freezes and the world goes cold: thick pale fog, falling snow, desaturated colour, flat light.
- Captions are in a glowing style with original text.

**The shots**
1. Wide and low behind Saayan: Ansh sprints away across the back of the court while Saayan walks calmly after him ("you can run").
2. Close on Saayan's face as he walks ("i am right behind you").
3. Tracking shot: Ansh slows, staggers and drops to his knees, hunched and panting.
4. Low shot: Saayan walks in and stops over him ("nowhere left to go").
5. Close on Ansh turning round and looking up.
6. Over Saayan's shoulder as he holds out his hand. The dialogue box reads: "Ansh, stop scamming and join me at my side and fight with me."
7. Ansh reaches up, takes his hand and stands. A gold burst brings the colour back, and the title reads "ANSH has joined the fight".

A white flash returns to the match.

**How it works**
- The players run and walk on the game's own gait along a path.
- The kneel, slump, look-up, reaches, calm walk and arm swing are laid over their finished poses.

**Fixes**
- The cutscene starts in the strike's impact freeze, so it now resets time to full speed and restores it afterwards.
- Nobody reacts to the frozen ball, and the ball is hidden.
- The snow and the new effects are pre-compiled at match start, so there's no stall.

## v237 — Ansh: bindi and square glasses
- **Bindi:** a small red bindi on Ansh's forehead, centred between and just above his brows. It's placed on the surface of his own head shape.
- **Glasses:** his glasses now have square frames (were round).

## v236 — Summoned Ansh is 120 at everything
- **Ratings:** when Saayan summons him, Ansh plays at 120 in every stat, the same as Saayan. His own card still says 1.
- **CPU level:** he plays at the top CPU level (Insane) while summoned.
- **Texts:** the ability, the character info and the cutscene's title line ("Powered up · 120 at everything") are updated.
- **Checks:** 15 headless 2v1 matches against Insane with no errors; the smoke test is clean.

## v235 — Smarter Ansh, a new summoning cutscene, no lag spike, summon at 90%
- **Summon at 90% stamina:** Saayan's ability now triggers at 90% (was 75%). Ability and character texts are updated.
- **Smarter summoned Ansh:**
  - He plays at Hard-AI level with modestly better ratings (serve 65, fh 68, bh 65, net 72, speed 80) while summoned.
  - He takes overheads, moves up for lobs, and covers his half more readily.
  - Tested headless over 25 matches: 360–430 overheads per batch, no errors.
- **New cutscene (about 8.4 s, H skips):**
  - The stadium lights dim and typed subtitles appear.
  - Saayan raises his racket to the sky in a gold aura.
  - Wide shot: the gold circle opens, a lightning bolt strikes with a white flash, a shockwave rolls out and the camera shakes.
  - Ansh rises in a fainter column of light as the camera circles.
  - A low hero shot with the "ANSH has been summoned" title slamming in beside him, then lights up and back to play.
- **Lag spike fixed (high graphics):**
  - Ansh's model and every summon/cutscene effect are compiled at the start of Saayan matches: shown under the court for a few frames, then hidden. Nothing new reaches the GPU mid-match.
  - The cutscene only changes light intensities, so no shader rebuilds.
- **Ansh's hair:** fixed a bald patch on his crown. The heavy-brow setting was lifting the top of the skull through the hair; it now stays on the brow.
- **Checks:** stats still match the independent tally in 2v1, and the skip and smoke tests pass.

## v234: Ansh actually plays; the summon is a cutscene
- **The user's request:** "ansh doesn't even hit the ball bro fix the cpu". Also: the summon should happen on its own at 75% stamina as "an epic cut scene, an animated cut scene", skippable with H.
- **Ansh hitting:**
  - **Measured:** with a human-style Saayan he hit 9 balls in a whole set, against 253 for Saayan. The partner rule (whoever has more time) gives the human a head start, and his speed of 1 took 28% off his running.
  - **The taker rule:** in 2 v 1 Ansh takes balls coming to his half, and volleys he can cut off at the net, whenever he can get there (unless Saayan is clearly better placed). Saayan takes the rest.
  - **Movement:** at full speed, reading the ball like the Medium CPU. His shots still use his ratings of 1.
  - **Result:** 57–81 hits a set. When he hits the last shot of a point, his side wins it 147 times to 49. Against Insane (AI-driven Saayan), Saayan won 23 of 23 finished matches with the summon, against 13 of 28 without.
- **Cutscene (`CUT`):**
  - **Trigger:** the summon happens on its own the moment Saayan drops to 75%. The match freezes mid-shot.
  - **Timeline (7.2 s):**
    - letterbox bars and a dark gold vignette; the camera pushes in on Saayan ("Saayan is running low…");
    - it circles him as gold sparks rise around him ("…he calls for backup");
    - at 3.0 s a wide shot as the gold circle opens; at 3.3 s the column of light lands with a white flash and a camera shake;
    - Ansh rises out of the ground (3.4–5.3 s) as the camera circles up;
    - a close-up with the title "2 v 1 — ANSH — has been summoned — Rated 1 at everything", with crowd sounds;
    - the camera eases back to the game view.
  - **Skipping:** H (or a tap) skips it; other keys do nothing during it.
  - **During it:** the HUD and name tags are hidden.
  - **Afterwards:** play goes on from the frozen moment with Ansh ready.
  - The summon button and the H-to-summon key are gone.
- **Checked:**
  - In the browser: the cutscene plays on its own (shots captured at each beat), H skips it, and the match then plays on 2 v 1.
  - The stat tally is exact.
  - Smoke tests for singles and doubles.
- **Backup:** `/home/claude/tennis/index_v233.html`.

## v233: New player Saayan, who summons Ansh (press H)
- **The user's request:**
  - Saayan, "a handsome Indian man, who is fit and strong", 120 in every stat.
  - His ability: at 75% stamina he summons Ansh as a CPU partner, so it becomes 2 v 1 (Ansh with his own stats). "Much more handsome than Ansh."
  - Then: "press H to summon Ansh, and there's a summoning animation".
- **Profile:** `saayan`, 120 at everything, right-handed with a two-handed backhand, Sinner's stroke style. First in the roster.
- **Look:**
  - warm brown skin (0xa36d47), a strong defined jaw and chin, straight nose, neat brows, light designer stubble;
  - swept-back black hair;
  - an athletic, muscular build (muscle shape at its 1.6 top);
  - a black kit with gold trim, white shorts.
- **Summon:**
  - Stamina is per point in this game, so the summon unlocks the first time Saayan drops to 75% in a rally. A toast appears, plus a pulsing gold "H · Summon Ansh" button, which can also be tapped.
  - Pressing H at any time after that, mid-rally included, summons Ansh for the rest of the match.
  - Ansh plays on Saayan's side as a CPU (Easy-level AI, his own ratings of 1). He comes up at the net on the other half from Saayan and plays the doubles formation and taker logic. Saayan serves and receives every point.
  - Not available online or in practice.
- **Animation (`summonFx`):**
  - a gold ring and disc open on the court, with a rotating outer ring;
  - a column of light comes down and sparks spiral up;
  - Ansh rises out of the ground over 1.1 s, and can't move or hit until he is up.
- **Engine:** 3 players supported with `pairOn(team)`. The helpers that assumed 2 or 4 players now handle a team of one or two: oppOf, openLx, incomingTo, AI shot choice, the partner guard, the re-take, pickTaker, the post-shot rotation, recovery and AI movement.
- **UI:**
  - Name tags and shot names use each player's short name.
  - The end title reads "Saayan & Ansh win".
  - Replays of points from before the summon hide Ansh.
- **Checked:**
  - 80 headless 2 v 1 matches (Hard and Insane), with the summon at random moments: no errors, and no point ever stalled (some rallies of 50+ shots).
  - In the browser: H shows the button, then 3 players play out a full match. The stat tally matches exactly, with Ansh's shots counted for Saayan's side.
  - The rise was measured frame by frame (−1.95 m up to 0 in about 1 s).
  - Smoke tests for Saayan, normal singles and doubles; 40 AI-vs-AI singles finish; menu layout is fine.
- **Backup:** `/home/claude/tennis/index_v232.html`.

## v232: Performance rating, fitted from 2,400 matches
- **The user's request:** "the performance rating needs to be calculated better, do a lot of work".
- **Method:**
  - The game engine was run headless in Node (`/tmp/claude-0/rate/run.js`), with player 1's human-only paths switched off in that copy so the AI plays both sides.
  - CPU players of known level (the 25-level ladder, random levels each side, a mix of match lengths) played about 2,400 whole matches. Every stat was kept.
  - Each level maps onto the rating scale: L1 3.0, L6 (Medium) 5.0, L12 (Hard) 6.5, L19 (Insane) 8.0, L25 9.3.
  - Weights were fitted by non-negative least squares with fixed signs, cross-validated with whole matches kept in one fold.
  - The game's own code was then checked on 500 new matches.
- **Findings:**
  - Servers win only about 49% of points in this game (v229 assumed 58%).
  - Winners per point mostly marked playing style: a human-style test bot that never aims hits few winners and was docked about 1.1 points for it. Leaving winners and errors out of the fit made it more accurate (0.870 against 0.861), so they are now a small fixed per-shot term (±3 × rate per shot hit).
  - Opponent strength matters a lot: +0.74 per rating point of the opponent.
  - Online (no known opponent) timing is the most telling stat.
- **Against the CPU:**
  - + 2.92 × (serve points won − 49%) + 2.80 × (return points won − 51%)
  - + 0.86 × pressure (counted in full from 8)
  - − 0.49 × (timing − 2.6)
  - + 4.76 × (PERFECT+ − 71%)
  - + 3 × (winners per shot − 0.14) − 3 × (errors per shot − 0.04)
  - + 0.74 × (opponent rating − 6.5); the CPU's rating is known (Easy 3, Medium 5, Hard 6.5, Insane 8), and the CPU's own rating uses yours as its opponent's
  - serve terms set by hand: + 2 × aces − 3 × double faults per point served + 0.6 × (first serves in − 90%)
- **Online fit:**
  - spw 0.93, rpw 0.83, pressure 0.59, timing 1.28, PERFECT+ 7.55.
- **Then:**
  - length scaling × (0.27 + 0.19 ln points), fitted;
  - a stretch of 1.2;
  - + 0.2 for the win;
  - held to 1–10.
- **Holdout (500 unseen matches):**
  - **You vs the CPU:** correlation with true level 0.87, mean error 0.76. The v229 formula on the same matches: 0.62 and 1.64.
  - **The CPU's side:** 0.93 / 0.56.
  - **Online:** 0.67 / 1.15.
  - A human-style bot beating Hard 6–3 rates 6.6 (the CPU 5.2).
- **Backup:** `/home/claude/tennis/index_v231.html`.

## v231: Ansh: a taller oval face, lighter skin
- **The user's request:** "his face is more like an oval shape and taller, and his skin is still lighter".
- **Face:**
  - the oval head shape in full (`mh.oval` 1, round and rect 0);
  - a longer chin (1.16) and narrower jaw (0.9), nose 1.06.
- **Head shapes:** a strong head-shape setting (past 0.45, which is the most anyone else gets) now works only on the face below the eyes. The hair is fitted to the usual skull, and the bigger oval skull came out through it as a bald crown.
- **Skin:** 0x986446 → 0xab7752.
- **Checked:** close-up renders; smoke match as Ansh.
- **Backup:** `/home/claude/tennis/index_v230.html`.

## v230: Ansh: thick uni-brow-ish brows, glasses, lighter skin
- **The user's request:** thicker eyebrows, "a uni brow ish", skin a bit lighter, and glasses.
- **Brows:** painted at 1.9 thickness. A new `face.uni` option adds a thinner bridge from each inner end toward the middle, so the brows just about meet. The 3D brow-ridge shape is held at 0.35 (`look.mh.brow`); at full strength it pushed the forehead and skull out through the hair (a bald crown).
- **Skin:** 0x7a4c30 → 0x986446.
- **Glasses:** new `look.glasses` (`mhGlasses`):
  - two thin round dark frames in front of the eyes, with faint clear lenses;
  - a bridge over the nose and arms back to the ears;
  - attached to the head so they move with it.
  
  They are drawn on the normal 3D players; the ultra-low-graphics simple bodies have none.
- **Slim shape:** past the usual 1.3, the slim body shape now stays off the head and neck.
- **Checked:** close-up renders at normal graphics; smoke match as Ansh.
- **Backup:** `/home/claude/tennis/index_v229.html`.

## v229: Ansh much skinnier; a more accurate performance rating
- **Ansh:** the user asked for him "a lot more skinny" and for a red dot on his forehead. Skinnier: the slim body shape is at 3.2 (everyone else is capped at 1.3; `build.thin` now overrides it per player), with arms, legs, chest and waist all narrower. The red dot was declined again: a bindi on a real friend's character that is also rated worst at everything, on a public game, reads as mocking his background.
- **Performance rating** (the user asked for "even more accurate"):
  - **Serve and return points:** judged separately instead of by the share of all points. +3.6 × (serve points won − 58%) and +3.6 × (return points won − 42%), so holding serve easily and breaking often both count, whoever served more.
  - **Pressure:** new, + 1.6 × (pressure points won − half). Pressure points are break, set and match points as the scoreboard called them; they count in full from 8.
  - **Short matches:** pulled toward 6.3 (in full from 30 points).
  - **Opposition:** your side against the CPU gets Easy −0.4, Medium −0.15, Hard +0.1, Insane +0.35.
  - **Unchanged:** timing, % perfect+, winners − errors, aces and double faults, first serve %, and +0.3 for the win.
  - **New stats tracked:** `svWon`, `prP` and `prW`. They match an independent tally in bot matches (one singles and two doubles).
- **Backup:** `/home/claude/tennis/index_v228.html`.

## v228: Even divider lines on the match report
- **The user's request:** "make sure all bars are equally as dark". Every divider on the report is now one shade (`--rule`, rgba(160,185,230,.12)): under the names, between rows, under the rating and above the longest rally. Previously the rows used .08 and the others were brighter at .18 and .2.
- **Backup:** `/home/claude/tennis/index_v227.html`.

## v227: Match report without the bars
- **The user's request:** "i dont like the dumb bar/white filled in bar ... keep it sophisticated". The bars under each stat are gone; each row is just the two numbers and the label, with an even rhythm and hairline dividers. There is a slightly stronger rule under the rating, and a rule above the longest-rally line.
- **Short screens:** tightened at 720 px tall so the buttons stay in view.
- **Checked:** 1280×720 and 390×844.
- **Backup:** `/home/claude/tennis/index_v226.html`.

## v226: The match report toned down
- **The user's request:** "make it less colorful/flashy but still keep it looking sophisticated". The layout and stats from v225 are unchanged.
- **Nearly monochrome:** the leader is in bright white, bold; the other side is quiet grey. There are no player colour keys.
- **Bars:** hairline (2 px), with the leader's bar white and the other faint.
- **Rating:** a plain large number with a small "/10" instead of coloured badges.
- **Grades:** plain uppercase text with the ±ms beside or under it, instead of coloured chips.
- **Longest rally:** a quiet tracked line instead of a pill.
- **Replay buttons:** on the report they are neutral outlines instead of yellow. Rematch keeps the game's usual yellow, as the one action button.
- **Checked:** screenshots at 1280×720 and 390×844; the stat tally passes.
- **Backup:** `/home/claude/tennis/index_v225.html`.

## v225: The match report restyled as a broadcast stats card
- **The user's request:** "this font and design looks bad", about the v224 sheet. The stats, their order, the counting and the leader logic are unchanged; only the look changed.
- **Top of the card:** each name with a colour key (yours optic yellow, theirs sky blue) and "Leads N of 14" under it. The name leading more stats is bright and bold; the other is dimmed.
- **Each stat:** the two numbers sit at the edges with the label in the middle, and a two-sided bar runs out from the centre underneath. The bar shows the share of the two for counts, out of 100 for percentages, and out of 10 for the rating. The leader's number and bar are in their colour; the other side is dimmed grey.
- **Performance rating:** coloured badges (green 8.5+, lime 7.5+, yellow 6.5+, orange 5.5+, red below). The leader's badge is full strength with a white ring.
- **Quality rows:** grade chips in the in-game grade colours (MEGA pink, ULTRA gold, PERFECT optic, GOOD blue, early/late amber, too early/late red), filled for the leader and outlined for the other, with the ±ms beside or under them.
- **Longest rally:** a pill at the bottom.
- **Fit:**
  - Below 860 px tall the card tightens, and the replay buttons get smaller.
  - Below 760 px the set score goes beside the title.
  - Checked with the real fonts at 1280×720 (all buttons in view), 1366×768 and 390×844 (scrolls, as before).
- **Checked:** stat tally re-run (doubles) passes; online host and guest sheets are the same.
- **Backup:** `/home/claude/tennis/index_v224.html`.

## v224: The match report, rebuilt and verified
- **The user's request:** fix stats that weren't counted properly, and rebuild the end-of-match sheet to the user's plan:
  - Performance rating (mostly from the stats; a win counts for a little);
  - points won, aces, double faults, winners and errors;
  - first serve %;
  - average serve, return and shot quality, shown as a grade;
  - % of shots perfect or above;
  - perfect, ultra perfect and mega perfect shots;
  - longest rally at the bottom.
  
  The leader of each row is in bold, and so is the name of whoever leads more rows. Fastest serve is no longer shown.
- **Bugs found and fixed:**
  - **Perfect shots overlap:** "Perfect shots" counted every ULTRA and MEGA shot too, so the three rows overlapped. Each row now counts exactly its own grade; `perfect` still means perfect-or-better internally.
  - **Online phantom counts:** the online dry-run strike puts back a shallow copy of the stats, and stats first created mid-strike (`ultra`, `mega`) survived it as phantom counts. Every stat is now created at zero in `mkStats`, and `lastStat` was added to the restored fields.
  - **Online late shots:** when the host had to play a guest's shot from their button press (`resolveHold`) and the real shot then arrived late (`netStrikeLate`), the stats kept the stand-in's timing grade. The stand-in is now taken out and the real shot counted in its place (`statShot` with k = -1 / +1).
- **New tracking:**
  - **Counting in one place:** `statShot` counts every shot, in or out (k = ±1).
  - **First serves:** `fsA` / `fsIn` are decided where the serve lands; lets are not counted.
  - **Points served:** `svPts`.
  - **Timing scale:** `tierPos` places each shot on one timing scale through the grade windows (0–1 MEGA … 5–6 TOO EARLY/LATE). The boundaries are exactly qualOf's, so serves, volleys and online drops average fairly.
  - **Timing sums:** kept for all shots (q*), serves only (s*) and returns of serve only (r*), with how many off-PERFECT shots were early or late.
  - **Abilities:** the timing is taken after ability overrides of the grade, rounded to 3 places (as the online host sends it).
  - **Online:** `tp` was added to the shot fields sent online.
- **Average quality:** the floor of the average place on the scale, read as a grade. Off PERFECT it says early or late by majority. Under it is the millisecond equivalent ("Perfect ±29 ms"), so it is clear why one of two PERFECTs is in bold.
- **Performance rating (0–10):**
  - start at 6.3;
  - + 7 × (points share − 0.5)
  - + 0.55 × (2.6 − average timing)
  - + 1.5 × (perfect-or-better share − 0.5)
  - + 3 × (winners − errors) per point
  - + 3 × aces and − 4 × double faults per point served
  - + 1.2 × (first serves in − 0.6)
  - + 0.3 for the win;
  - held to 1–10.
- **Checked:**
  - **Bot matches with an independent tally:** a bot with a human-like timing spread played full matches against the CPU at fast-forward (four singles, Sinner / Djokovic / Alcaraz, and two doubles). Every point and shot was tallied independently from the game's own events (H.strike / H.call / H.pointEnd). Every stat matched in every match.
  - **Online:** host and guest pages over the real link code. Both sheets are identical, and the guest's own grades as seen on the guest equal what the host counted for them.
  - **Screens:** the end screen at 1280×720 (fits with the buttons in view) and 390×844.
  - **Other:** smoke matches in singles and doubles, and the menu overlap check.
- **Backup:** `/home/claude/tennis/index_v223.html`.

## v223: Wawrinka's backhand: a tight finish
- **The user's request:** "the actual swing is good, its just what he does with his body afterwards which is terrible, also its to[o] loose". Everything up to the finish (the 0.68 key) is unchanged.
- **What was loose in v222:**
  - both arms flung wide;
  - the racket dropped down to dangle by his side;
  - the hips squared up over feet still set for the shot, so the knees caved in and the torso twisted.
- **Now he HOLDS the finish:**
  - the arm stays up and out with the racket in line;
  - the free arm stays back;
  - the hips stay with the closed stance (hy 0.16–0.18).
- **Recovery:** it all folds straight back into the ready stance in front of him through the normal one-hander recovery, with no drop to the side and no arms spread.
- **Smoothness (random feeds):** total racket turn after contact is 170–185° (v222: about 545°, v220: about 220°). Contact-frame spikes are 25–26° (v220: 25–27°).
- **Checked:** NaN scan clean; smoke match clean.
- **Backup:** `/home/claude/tennis/index_v222.html`.

## v222: Wawrinka's backhand, second pass
- **The user's request:** "wawarinkas backhand still needs alot of work". This time each phase of the stroke was lined up against the Rotterdam TV-camera clip (15 fps crops of two backhands) and filmed in-game from the same angle.
- **What was still wrong in v221:**
  - The takeback turned the shoulders about 130°, so his right shoulder pointed at the back fence, and the left elbow stuck up by his head.
  - Just after contact the arm went straight up overhead.
  - At the finish the elbow bent to 90° with the racket stood up, like a waiter's tray.
  - The body stayed upright.
  - After the finish the racket went straight back up in front of him to the ready position.
- **Takeback:**
  - shoulders about 95° (sy 1.6/1.72) and hips about 52°;
  - hands at chest height with the racket stood up in front of the left shoulder and both elbows down.
- **Into the ball:** leans forward (sp up to 0.4 at contact), with a closed step (fR [-0.18, 0.42], fL [-0.3, -0.24]).
- **After contact:**
  - The arm extends forward along the line first, with the racket pointing at the target.
  - It then sweeps up and out to the right with the arm straight and the racket in line with it.
  - The right shoulder rises (tl 0.08–0.12) and the free arm goes down and back.
  - Both arms then spread wide.
- **Recovery:** the racket drops down by his right side before he goes back to ready, as in the clip. The free arm hangs by his side; it first looked like a hand on the hip, then reached behind his back for the racket, and both were fixed.
- **Smoothness (random feeds, versus v220):**
  - The contact-frame turn is 27–28° (was 25–27°).
  - The return has no spikes over 22°.
  - The worst turn before contact is 25–30° (was 24°).
  - Total rotation after contact is higher, because the racket now drops to the side and comes back.
- **Checked:** NaN scan clean; smoke match clean.
- **Backup:** `/home/claude/tennis/index_v221.html`.

## v221: Wawrinka and Zverev backhands reworked from video
- **The user's request:** fix Wawrinka's and Zverev's body movement and swings, using four uploaded clips (reference only; no frames are in the game):
  - a Wawrinka backhand filmed from behind;
  - the Wawrinka–Medvedev Rotterdam rally on the TV camera;
  - Zverev's backhand practice;
  - the Medvedev–Zverev AO semi rally (Zverev at the bottom, with the headband).
- **What the clips showed:** the rally footage is almost all backhands, so that is where the changes are.
- **Wawrinka's one-handed backhand:**
  - **Takeback:** the racket tilts back over the left shoulder instead of standing straight up beside his head (waitUp bh 0.3).
  - **Lunge:** he sits deeper into it, with crouch 0.19–0.22 through the drop and contact, and a longer closed step (fR 0.38).
  - **Finish:** the arm is thrown up and OUT to the right, straight at about 45°, the left arm flung back low and the chest opening to the net. Then both arms spread wide. It used to end with the arm straight up over his head like a raised hand.
  - **Forehand:** unchanged. A takeback tweak was tried and reverted because it made the racket turn less smooth.
- **Zverev's two-handed backhand:**
  - **Takeback:** compact, with the racket standing up beside the left hip and the hands lower (waitUp bh 0.4). The long straight-armed takeback pointed at the back fence is gone.
  - **Finish:** his own `wrap.bh`, with both hands up by the right side of his head and the racket hanging down behind it. It used to stop at the shoulder with the racket stood up beside it.
  - **Ready stance:** crouch 0.18 → 0.15, so less of a squat.
- **Zverev's forehand:** his own `wrap.fh`, wrapping round the neck with the racket behind his head (d [-0.35, 0.2, -0.91]).
- **Checked:**
  - Filmed waist-height feeds from the back and side cameras, and compared against the clips.
  - Racket smoothness on random feeds, compared with v220:
    - Zverev's backhand after-contact spikes went from 2 per stroke to 0, and his worst turn before contact went from 28° to 26°.
    - Wawrinka's backhand before contact went from 24° to 19° per frame worst, with 11 frames over 15° instead of 19. Its contact-frame turn is 27–29° (was 25–27°).
    - Both forehands are the same as before.
  - NaN scan clean; smoke matches clean.
- **Backup:** `/home/claude/tennis/index_v220.html`.

## v220: Ansh at the top of the player list
- **The user's request:** "move him to the top on top of federer". Ansh is now first in the roster, so he comes first in the Players list and in the arrow order. The default player is still Federer.
- **Backup:** `/home/claude/tennis/index_v219.html`.

## v219: New player, Ansh
- **The user's request:** add Ansh: Indian, darkish brown skin, a moustache and no other facial hair, skinny, rated 1 in every stat, no special moves. The user first asked for a red dot on his forehead, then dropped it ("dont put that"), so there is none.
- **Profile:** `ansh`, right-handed with a two-handed backhand, every rating 1, no ability. He plays the generic CPU swing style. Speed 1 gives about half normal running speed (the rating scale bottoms out at -7).
- **Look:**
  - skin `0x7a4c30`, short black hair;
  - a skinny build (arms, legs, chest and waist about 0.8–0.86);
  - a red shirt with white trim, navy shorts.
- **New face option `mous`:** a moustache on its own, wider than the mouth, curving down to tapered tips. It is drawn in both face paths: the painted head texture (the one in use) and the body shader.
- **Where he appears:** the roster (before Custom), so singles, Challenges and online code matches. He is left out of the random online player pool and the doubles CPU pool.
- **Checked:** close-up face renders and a smoke match as Ansh, with no errors.
- **Backup:** `/home/claude/tennis/index_v218.html`.

## v218: Online message removed
- **The user's request:** "nvm remove that message". The game is back to v216 (the v217 online message and checkbox are gone).
- **Backup of v217:** `/home/claude/tennis/index_v217.html`.

## v217: One-time message before online play
- **The user's request:** the first time someone opens Online, show a message they have to agree to before playing. After they click Next it never shows again.
- **The message:** "I have nerfed dropshots to the ground, hopefully this will make you use your brain instead of sitting behind the baseline spamming drop shots like a fat butt."
- **How it works:**
  - The box "I agree Saayan is better than Ansh at tennis" must be ticked before Next turns on.
  - Next saves `settings.nerfOk = 1`, so it is stored per device and browser, and then opens the Online screen.
  - From then on, Online opens straight away.
  - Back or Escape returns to the menu without agreeing, so the message shows again next time.
  - Invite links (`?code=`) go through the message first too. The code stays filled in.
- **Checked:** at 1280×720 and 390×844. Next stays disabled until the box is ticked; Escape works; after a reload Online skips the message.
- **Backup:** `/home/claude/tennis/index_v216.html`.

## v216: Faster "Try again" after a lost Challenges point
- **The user's request:** "for the challenges when u lose a point the time between that and the menu to restart takes to long decrease the time alot".
- **What changed** (lost Challenges points only):
  - The dead time after the point drops from 2.7 s to 0.75 s.
  - The delayed "POINT LOST" callout is skipped, since the end screen already says it.
  - The extra 1.6 s wait before the end screen drops to 0.2 s.
- **Result:** about 1 s from the point ending to the Try again menu, down from about 4.3 s. Measured about 4× faster in a headless test.
- **Not changed:** winning a level keeps the normal celebration timing, and normal matches are untouched.
- **Backup:** `/home/claude/tennis/index_v215.html`.

## v215: "Change player or match settings" is a big button
- **The user's request:** "keep the ui the same, but increase the size of change player or match settings so they can see it". (A console-style redesign was started and dropped at the user's request; it is kept at `/home/claude/tennis/index_v215_console.html`, unpublished.)
- **On the home screen** the small text link under Play match is now a full-width button:
  - outlined in the accent colour;
  - 18 px bold capitals with an arrow;
  - it fills when hovered or focused.
- **Checked:** at 1280×720 and on a phone; nothing else changed.
- **Backup:** `/home/claude/tennis/index_v214.html`.

## v214: A clearer menu, and Challenges (25 levels: win one point off the CPU)
- **The user's request:** "make the ui much much much better, make sure it isnt confusing. I also want you to add something called 'Challenges' where theres 25 levels of cpu and your goal is to win a point off the cpu, in every level the cpu will serve, once u win the point youll be able to go to the next level, each level the cpu gets more difficult".

### The menu: two clear screens instead of one crowded one
- **Before:** one screen held the 15-player list, the ratings card, three rows of match options, Play and six other modes. Medvedev and Custom were cut off the bottom of the list.
- **Home** (what you see first):
  - your player, big, in 3D (‹ › or arrow keys still change player);
  - one large **Play match** button, with exactly what it starts written under it (e.g. "vs CPU · Medium · Best of 3 · Hard court") and a link to change any of it;
  - the **Challenges** card with your progress;
  - **More ways to play**, each tile saying what it is: Online (Play a friend), Practice (Ball machine), Doubles (2 v 2), Epics (Classic finals), Tutorial (Learn to play), Rallies (Saved replays).
- **Player & match** (from "Change player or match settings"):
  - the full roster (all 15 now fit on a 720-high screen), the ratings card and Opponent / Length / Court;
  - **Back** and **Play match** side by side;
  - Escape goes back.
- **Checked:** at 15 screen sizes from 1920×1080 down to small phones, both ways round: nothing overlaps (two overlaps left over from v158 are gone too). Screenshots at desktop, tablet, phone and landscape phone.

### Challenges
- **25 levels, one point each.** The CPU always serves; win the point and the next level opens. Progress is saved (`settings.chal`), and cleared levels can be replayed.
- **The level screen:** a 5×5 grid (cleared, next and locked levels), the chosen level's CPU (how it plays, its serve, forehand, backhand and movement), Back and Play. Arrow keys move through the grid; Escape goes back.
- **After the point:**
  - win: "Level N cleared", what the next level's CPU is like, and **Next level**;
  - lose: "Point lost" and **Try again**;
  - **All levels** returns to the grid (quitting mid-point does too).
  - One point has no match report and no highlight reel.
- **How the CPU gets harder** (in the sim: `chalDiff`, `chalStats`; `AID` uses it for the CPU in a challenge):
  - **How it plays** moves along the Easy → Medium → Hard → Insane curve:
    - level 1 is Easy, 6 Medium, 12 Hard, 19 Insane;
    - levels 20-25 go a step past Insane: quicker to the ball and to react, tighter timing, fewer errors, more attacking, a better read of the court, and finding the pass and the lob more.
  - **Its ratings climb every level:**
    - serve 72 → 140;
    - forehand 74 → 138;
    - backhand 72 → 132;
    - volley 66 → 124;
    - slice 70 → 126;
    - drop shot 66 → 120;
    - movement 84 → 118.
- **Tested** with a bot (12 points each at levels 1, 13 and 25):
  - the CPU's serves averaged about 115 km/h at level 1, 172 at 13 and 190 at 25;
  - the win path: "Level 1 cleared" → Next level → level 2 starts with the CPU serving, progress saved;
  - quitting mid-point returns to the grid with the right level picked.

### Checks
- Syntax.
- NaN scan.
- Smoke matches, singles and doubles.
- Online singles (the Online button moved to Home).
- Backup: `/home/claude/tennis/index_v213.html`.

## v213: The Wimbledon 2008 epic's court all green
- **The user's request:** "remove these like peach/yellow spots off the court for the federer and nadal epic it should be all green".
- **Removed:** the bare-earth patches painted behind each baseline on the Wimbledon 2008 epic's grass (`VENUES.wim.court.noWear`; the wear layer is hidden on that venue).
- **Unchanged:** every other court, including ordinary grass.
- **Checked:** filmed from the game's camera, before and after.
- **Checks:** syntax; smoke match.
- **Backup:** `/home/claude/tennis/index_v212.html`.

## v212: Sinner's backhand back to v210's
- **The user's request:** "revert back sinners backhand to what it was in v210".
- **The game is v210's again:** v211's changes were only to Sinner's backhand (closed stance, low take-back, lighter crouch, back foot swinging round), so all of v211 is undone.
- **Checks:** smoke match (Sinner).
- **Backup of v211:** `/home/claude/tennis/index_v211.html`.

## v211: Sinner's backhand from the practice video
- **The user's request:** "use the world no 1 jannik sinner practice to further edit sinner swing animations/body movement", then "leave nadal alone" (Nadal is as in v210).
- **How:** the practice video's first backhand (30 fps, filmed at court level from behind) set beside the game's Sinner filmed from just behind him, phase by phase.

### What was different
- **The stance:** he sets up with the left foot back and the right foot stepping across toward the ball (a closed stance). The game had him square, feet level, in a deep sumo squat.
- **The take-back:** low behind him, the racket head pointing back and down, the hands by his left hip. The game held the racket up behind him with the head standing up, partly from the wait-on-the-ball lift.
- **The knees:** bent, but not as deep as v209 had them.
- **After contact:** his back (left) foot comes off the court and swings round as he turns through. The game's feet stayed planted.

### Fixes (Sinner's backhand only)
- Closed stance: left foot back, right foot forward toward the ball (`fL`/`fR` at the start of the stroke).
- Take-back racket pointing back and down; the wait-on-the-ball lift cut to 15% for his backhand (`waitUp: { bh: 0.15 }`).
- Crouch eased from v209's (`cr` 0.2-0.25, was 0.24-0.32).
- The back foot lifts and swings round after contact (`airR`, `hlR`), and he lands a little more open.
- The swing after contact is as in v209: aiming it higher straight after the ball flicked the racket 26-31° in a frame on every drill ball, so that was put back.

### Measured (the backhand drill, 6 balls)
- After contact: one frame over 22° in 6 strokes, besides one ball's two frames at 27°, which v210 also had.
- Before contact: the quickest frame is 21° (v210: 17°).

### Checks
- Syntax.
- NaN scan (Sinner, Djokovic, Nadal).
- Smoke matches, singles and doubles.
- Online singles.
- Backup: `/home/claude/tennis/index_v210.html`.

## v210: Nadal's forehand from the court-level clip (Indian Wells 2022)
- **The user's request:** "use this video to help u fix nadals forehand" (Nadal against Kyrgios, Indian Wells 2022, filmed at court level from behind).
- **How:** the close-up forehand at the start of the clip (30 fps) set beside the game's Nadal, filmed from just behind him, phase by phase:
  - the ready stance;
  - the take-back (frames 33-41);
  - the drop (45-53);
  - contact (~56);
  - over the head (59-65);
  - back to his hitting side (67-73).

### What was wrong (v209)
- **The take-back:** the hand was up by his head with the elbow raised level with it, the forearm lying out flat to the side and the racket leaning out. In the clip the hand is at shoulder height in front of his left shoulder, the elbow below it, the racket up.
- **Over his head:** the arm went straight up, like a hand raised in class, the racket standing on top. In the clip the elbow is bent and out to his hitting side, the forearm across just above his head, and the racket lies behind his head toward the far side.
- **His stance** was wider than in the clip.

### Fixes (`STYLE_DEFS.rafa.keys.fh`)
- **The take-back:** the hand ~0.2 m lower and in front, the elbow pointing down.
- **Over the head:**
  - the hand just over his head, not reaching up;
  - the elbow out to his hitting side;
  - the racket flatter across behind his head.
- **The stance** is a little narrower.
- **His hand is kept in front of his own shoulder on the way up** (`clrLasso`). It was the one finish left out of that (v195). On a low ball his hand came up right past the shoulder, the elbow flipped across, and the racket turned 60-100° in a frame.

### Measured (racket's quickest frame)
| | v209 | v210 |
|---|---|---|
| The drill (6 balls): after contact | 22-41° | 22-38° |
| The drill: before contact | 23° | 18° |
| A low ball (0.76 m): after contact | 45-65° | 31-43° |
| Waist-to-chest ball: before contact | 10° | 10° |

### Checks
- Syntax.
- NaN scan (Nadal, Sinner, Alcaraz, Federer).
- Smoke matches, singles and doubles.
- Online singles.
- Backup: `/home/claude/tennis/index_v209.html`.

## v209: Sinner's forehand and backhand from the user's clips
- **The user's request:** "work on improving sinners forehand and backhand swing animations/other stuff with his body stuff based off this video" (an AO rally against Djokovic, from the broadcast camera behind), then a Tennis TV practice video "to help u patch up sinners forheand/backhand even more".
- **How:** each stroke in the clips was found and cropped (AO: forehands at frames 71, 193, 255, 437, 509; backhands at 135, 315, 369, 25 fps; practice: three backhands). The game's Sinner was filmed from its own camera on matching balls and set beside them phase by phase. No video frames are in the game.

### Forehand
- **What was wrong:**
  - In the clip both hands take the racket up beside his right shoulder, the left hand on the throat. The game held it low and flat behind him from the start.
  - In the clip he stands on a wide, low, open-stance base. The game's stance was narrow and upright.
  - After contact the racket went up within two frames. In the clip it stays low and goes on through the ball for about a fifth of a second, then comes across his chest and up over the left shoulder, and down his back.
    - The cause: after contact the stroke is re-timed by how far it travels (fast first, slowing), and the low part of his finish was a small share of that.
- **Now** (`STYLE_DEFS.sin.keys.fh` rebuilt):
  - **Take-back:** two hands, the racket up beside the right shoulder; the left hand then lets go and points at the ball; the racket drops behind his hip.
  - **Base:** lower and wider (`cr` 0.2-0.24), the weight on the outside leg.
  - **Through the ball:** low and out to the side, then across in front of his chest, up over the left shoulder and down his back.
  - **Two new per-player settings:**
    - `postLin`: how much of the finish plays at its keys' own pace rather than re-timed by distance (Sinner's forehand 0.35);
    - `wrapS`: when the over-the-shoulder finish blends in (his forehand from 0.66, not 0.5).
  - **Measured (waist-high feed):** after contact the racket head stays at 1.1-1.3 m for about six frames (the clip: about seven at 60 fps), moving 0.5 down to 0.3 m a frame; it used to be at 1.5 m within three frames.

### Backhand
- **What was wrong:**
  - The take-back racket stood straight up beside his left shoulder. In both clips it is low behind him, the head down by the knee.
    - The cause: the game's rule holding a take-back racket at least 70° off the forearm stood it up.
  - His legs were fairly straight.
- **Now:**
  - Sinner's backhand take-back may run within 20° of the forearm (`cock: { bh: 20 }`), so the racket goes low and back.
  - The knees are bent more (`cr` 0.24-0.28).
  - The finish ends up behind his right shoulder, as in the practice video (his own `wrap.bh`).
  - **Racket's quickest frame before contact:** 13-16° on the waist-high feed (was 22°). On the drill, frames over 15° came down from 45 to 18.

### Measured (the drill, 6 balls each, v208 → v209)
| | v208 | v209 |
|---|---|---|
| Forehand: quickest frame after contact | 24-39° | 22-34° |
| Forehand: quickest frame before contact | 26° | 27° |
| Backhand: frames over 22° after contact | 2 | 0 |
| Backhand: frames over 15° before contact | 45 | 18 |

### Checks
- Syntax.
- NaN scan (Sinner, Nadal, Alcaraz, Federer, Djokovic).
- Smoke matches, singles (Sinner) and doubles.
- Online singles.
- Every other player is unchanged: the new settings are Sinner's only.
- Backup: `/home/claude/tennis/index_v208.html`.

## v208: Drop test removed; online play 4% faster on your feet
- **The user's requests:** "remove drop test", then "make the movement in online play 4% faster".
- **Drop test is gone** (the menu button, the mode and its readout). The online drop-shot nerf stays as in v207: PERFECT ±18 ms, ULTRA ±3.6 ms, MEGA ±0.9 ms; short of MEGA a drop keeps 55% of its touch and bounces higher.
- **Online, everyone runs 4% faster** (`NET_RUN`): your player, your friend's and the CPU players in online doubles. Offline play is unchanged.
  - Measured (Federer): top speed 6.11 → 6.35 m/s online; 6.11 offline as before.
- **Checks:**
  - Syntax.
  - Smoke matches, singles and doubles.
  - Online singles.
- **Backup:** `/home/claude/tennis/index_v207.html`.

## v207: Online drop shots a step harder to time
- **The user's request:** "make it a bit more harder an hen the nerf is done".
- **Drop shots online and in Drop test only:**

  | Grade | Before | Now |
  |---|---|---|
  | PERFECT | ±25 ms | ±18 ms |
  | ULTRA | ±5 ms | ±3.6 ms |
  | MEGA | ±1.25 ms | ±0.9 ms |

- GOOD (±95 ms) and EARLY/LATE (±160 ms) are as before. Offline play and every other shot keep ±45 / ±9 / ±2.25 ms.
- **The nerf otherwise as in v205:** short of MEGA, a drop keeps 55% of its touch and bounces higher.
- **Checks:** syntax; Drop test with a bot (no errors).
- **Backup:** `/home/claude/tennis/index_v206.html`.

## v206: "Drop test" in the menu: the ball machine with online drop-shot rules
- **The user's request:** "make some little like thing 'online dropshot test' in the menu where i can test it", then "its not a drill bro just make a ball machine to feed me balls so i can test the dropshot".
- **A new Drop test button** with the other modes ("Online drop shots"): the ball machine, as in Practice, but your drop shots follow online play's rules (v205):
  - PERFECT ±25 ms, ULTRA ±5 ms, MEGA ±1.25 ms;
  - anything short of MEGA is weaker.
- **Each of your drop shots says how it was timed and where it lands**, e.g. "Drop · PERFECT · lands 3.6 m past the net".
- **Practice and the CPU matches are unchanged.**
- **The menu:** the seven mode buttons fit on one row on desktops; on phones Drop test takes its own row.
- **Tested** (a bot hitting drop shots off the machine as Alcaraz):
  - MEGA landed 1.4 m past the net;
  - ULTRA 2.6-3.1 m;
  - PERFECT 3.4-3.8 m.
- **Menu layout** checked at 15 screen sizes: no new overlaps.
- **Checks:**
  - Syntax.
  - Smoke matches, singles and doubles.
  - Online singles.
- **Backup:** `/home/claude/tennis/index_v205.html`.

## v205: Online drop shots nerfed; Nadal's forehand: the take-back by his head and the lasso as one loop
- **The user's requests** (on v204): "u ruined nadals forehand even more, use the video to help you it should look exacly like that". Then, for online play only: remove the drop-shot marker; make PERFECT / ULTRA / MEGA drop shots a lot harder to hit (drop shots only); nerf every drop shot short of MEGA ("make it bounce higher or something"). CPU play stays as it was. Alcaraz's forehand: "leave it alone its ok".

### Online drop shots (online matches only: `cfg.net`; offline play and every other shot unchanged)
- **The marker is gone:** no pink ring, "DROP SHOT" tag, "Drop shot!" toast or hint (`dropAlert`). The ordinary yellow landing guide is as for any shot.
- **Tighter timing for drop shots:**

  | Grade | Before / offline | Online drop shot |
  |---|---|---|
  | MEGA | ±2.25 ms | ±1.25 ms |
  | ULTRA | ±9 ms | ±5 ms |
  | PERFECT | ±45 ms | ±25 ms |
  | GOOD / EARLY-LATE | ±95 / ±160 ms | unchanged |

- **Weaker unless MEGA:** a non-MEGA drop keeps 55% of its touch, and it bounces a little higher (`dEv` +0.12). A MEGA drop is as before. How often it catches the tape is as before.
- **Measured** (Alcaraz, drop rating 105, 60 drops per row, from mid-court; metres past the net):

  | | First bounce, offline | First bounce, online | Second bounce, offline | Second bounce, online | Bounce height, offline / online |
  |---|---|---|---|---|---|
  | MEGA | 1.9 | 1.9 | 2.8 | 2.9 | 0.36 / 0.36 m |
  | ULTRA | 1.8-2.0 | 3.2-3.4 | 2.8-3.1 | 5.6-5.8 | 0.39 / 0.50 m |
  | PERFECT | 3.3 | 4.1 | 5.7 | 7.6 | 0.41 / 0.55 m |
  | GOOD | 3.1 | 4.4 | 5.5 | 8.2 | 0.42 / 0.57 m |

  - The second bounce comes 1.8-1.9 s after the strike in both; online it is several metres nearer a player at the baseline.

### Nadal's forehand (filmed from the game's camera, next to the clip phase by phase)
- **What was wrong (v204):**
  - After contact his arm went straight up and stayed there: the racket held up over his head like a trophy for the whole second half of the swing (v203's finish). In the clip the hand is over his head for only a fifth of a second (frames 71-76). The racket then swings round behind his head to his hitting side at head height (77-81), and up beside his head (82-84).
  - His take-back hand sat just under the shoulder with the racket out to the side. In the clip it is up by his ear, the racket standing up.
- **Now:**
  - **The lasso is one loop** (keys 0.67-1): up over his head and across behind it to the far shoulder, round behind his head to his hitting side with the racket out, then up beside his head.
  - **Behind his head the racket stays angled up**, not flat. Flat, the wrist had to bend past its stop with the forearm straight up, and the racket flicked 32-47° in a frame as it went round.
  - **It finishes standing up beside his head.** Pointing a little back, the way back to the ready stance crossed the forearm's line and flicked 30-33°.
  - **The ride lets go over a quarter of a second** on the way back, not at once (`rideRet: false` now eases out).
  - **The take-back hand is up by his head** (wrist ~0.14 m higher).
  - v204's low drop, earlier forward swing and weight on the outside leg are kept.
- **Measured** (racket's quickest frame, the drill's high balls / a waist-high feed): after contact 22-31° (v203: 24-26°, v204: 22-28°); no frame over 22° on the way back. Before contact up to 17° (v204: 10°, v203: 19°).

### Checks
- Syntax.
- NaN scan (Nadal, Alcaraz, Federer, Djokovic, Sinner).
- Smoke matches, singles (Nadal) and doubles (Alcaraz).
- Online singles.
- Backup: `/home/claude/tennis/index_v204.html`.

## v204: Nadal's and Alcaraz's forehands: the racket drops below the ball, and they load the outside leg
- **The user's report** (on v203): "nadals forehand and alcaraz forehand still really suck fix them".

### What was wrong (filmed from behind on a waist-to-chest-high ball, phase by phase next to the two clips)
- **No drop.** In both clips the racket falls well below the ball before the swing up, the head down by the knee and the hand by the hip, close to the body (Nadal frames 60-66, Alcaraz 372-376). In the game the hand stayed up at the shoulder and the racket swept round level, out to the side.
  - The keys did drop (hand ~1 m), but the lift toward the ball's height was eased in from the take-back on. On a chest-high ball that kept the whole drop 0.3-0.5 m up.
- **Too fast.** In the clips it is about 0.4 s from the top of the take-back to contact. The game's forward swing set off 0.26 s out, so the drop went by in about five frames.
- **A sumo squat.** Both knees bent evenly. In the clips they load the outside leg (Nadal's left, Alcaraz's right) and drive off it.
- **Nadal's take-back:** the racket stood straight up over his head like a torch; in the clip it tips back over the shoulder. His arm also stuck straight out to the side at the top of the drop.

### Fixes (Nadal and Alcaraz forehands only)
- **The drop keeps its own depth** (`slotLow` 0.4): before the swing up, the lift toward the ball is only as much as would leave the racket more than 0.4 m below it. The rest comes in over the swing up into contact (s 0.30-0.42).
- **The forward swing sets off earlier** (`FWD_T`: Nadal 0.38 s, Alcaraz 0.36 s before contact, was 0.26), with the take-back loop and the CPU's set-up moved earlier to match.
- **Weight on the outside leg** through the take-back and drop (`px` 0.16-0.2, was 0.06-0.08), moving across through contact.
- **The drop comes down by the hip**, close to the body, with the elbow coming down under it (Nadal's 0.27/0.35 keys, Alcaraz's 0.31/0.36).
- **Nadal's take-back racket tips back** over the shoulder; his hand stays nearer his head at the start of the drop.

### Measured (racket's turn per frame)
| | v203 | v204 |
|---|---|---|
| Nadal: quickest frame before contact (waist-to-chest ball) | 19° (9 frames over 15°) | 10° (none) |
| Alcaraz: the same | 15° (3 frames over 15°) | 9° (none) |
| Nadal: quickest frame before contact, the drill (6 balls) | - | 12° |
| After contact (the drill, low and waist-high feeds) | 22-31° Nadal, 38-46° Alcaraz through contact | 22-33° Nadal, 33-42° Alcaraz: about the same |

- The finishes are as in v203.

### Checks
- Syntax.
- NaN scan (Nadal, Alcaraz, Federer, Djokovic, Sinner).
- Smoke matches, singles (Nadal) and doubles (Alcaraz).
- Online singles.
- Backup: `/home/claude/tennis/index_v203.html`.

## v203: Nadal's lasso goes up over his head
- **The user's report** (on v202): "nadals still isnt going over the shoulder bro the racket is staying in front of him fix it".

### What was wrong (filmed from the game's camera, next to the AO clip)
- **In the clip:** about a fifth of a second after contact his hand is up above his head, and the racket lies flat across behind it, out past the far shoulder (frames 71-76). It then comes back round to his hitting side and up.
- **In the game:** the hand came back down to shoulder height on the hitting side, with the racket hanging down beside him. From the game's camera it never went over the shoulder at all.

### Fixes
- **The end of his lasso is rebuilt** (`STYLE_DEFS.rafa.keys.fh`, keys 0.7-1):
  - the hand goes on up above his head (1.9-1.97 m);
  - the racket lies flat across behind his head, pointing past the far shoulder;
  - the elbow is up and out in front.
- **The way back:** from there, the racket was held on the forearm's line into the way back, then let go in one frame: a 40° flick on some high balls. Nadal's racket no longer rides the forearm once the stroke is over (`rideRet: false`).

### Measured (racket's turn per frame after contact)
| | New finish, before the way-back fix | v203 |
|---|---|---|
| The drill (6 balls, mostly high): frames over 22° on the way back | 2 of 6 strokes, up to 41° | none |
| Waist-high / low / Federer's feed: quickest frame after 0.46 of the swing | 22° at most | 22° at most |

- On the drill, v202's end of the lasso traced 349-365° of racket turn after contact; v203 traces 324-373°.

- **Filmed** from the game's camera: up over his head, the racket across behind it, then back up beside his head, as in the clip.
- **Federer and Alcaraz:** unchanged.

### Checks
- Syntax.
- NaN scan (Nadal, Federer, Alcaraz).
- Smoke matches, singles and doubles.
- Online singles through the relay.
- Backup: `/home/claude/tennis/index_v202b.html`.

## v202: Nadal's and Alcaraz's grips: no more twisted wrists in the take-back and drop
- **The user's report** (on v201): "nadal is gripping the racket horribly and its not fluid like the video is it should look exactly like the video to the grip as well", then "alcaraz is also gripping it weirdly fix it for him as well".

### What was wrong (filmed close up beside the hand, and from behind next to the clip)
- **The wrist wrung round:** through the drop the face the stroke asked for had the hand turned 150-180° round on the forearm (Nadal) and 110-125° (Alcaraz).
  - From close up the wrist's skin wrung like a sweet wrapper.
  - The fist sat hooked over the handle, the racket hanging down on the palm side.
  - It then turned back 100-170° in the few frames into contact.
- **Nadal's drop:** his elbow pointed down, so his hand sat above it with the racket hanging below. The wrist folded right over: a hook. In the clip his elbow is up at shoulder height in the drop, and the forearm hangs with the racket head down behind the hand.

### Fixes
- **The hand's turn on the forearm is capped before contact** (`twistPre`, `twCap: 1.6` rad, ~92°, Nadal and Alcaraz).
  - The strings turn about the handle instead, with the racket's aim kept, carried on from frame to frame at no more than ~25 rad/s.
  - It fades out over 0.33-0.40 of the swing, so the strike's face is the stroke's own.
- **Their drops are led by the elbow:** it's up and out (`rp`) from the start of the drop through the forward swing, the forearm hanging below it as in the clip.
- **Nadal's racket runs nearer the forearm** through the take-back (`cock` 18°, was 35°), with the butt in his palm, as in the clip.
- **Alcaraz's forehand take-back** may run within 25° of the forearm (`cock` per stroke now: `{ fh: 25 }`, was 70). His backhand is unchanged.

### Measured (the fixed waist-high-to-shoulder feed; the hand's turn on the forearm through the drop, s 0.26-0.33)
| | v201 | v202 |
|---|---|---|
| Nadal: hand's turn on the forearm in the drop | 167-180° | 93-99° while capped, back to the stroke's own by contact |
| Alcaraz: the same | 109-125° | 80-99° |
| Nadal: racket's quickest frame before contact | 20° | 19-20° |
| Nadal: after contact, quickest frame (fixed feed) | 33° | 23-27° |
| Alcaraz: before contact / through contact | 15° / 41-44° | 15° / 44° |

- **Filmed beside the hand:** no wrung wrist on either in the drop. Nadal's elbow is up with the racket head dropping behind him, as in the clip.

### Checks
- Syntax.
- NaN scan (Nadal, Alcaraz, Federer, Sinner, Djokovic).
- Smoke matches, singles and doubles.
- Online singles through the relay.
- Sinner traces as before.
- Backup: `/home/claude/tennis/index_v201.html`.

## v201: Nadal's and Alcaraz's new forehands cleaned up
- **The user's report** (on v200): the new swings looked worse, "nothing like the videos", the arms "discombobulate" (especially Nadal and Federer), and Alcaraz's forehand and backhand looked mixed up. They chose to keep the new swings and fix them, not go back to v199.

### What was wrong (filmed from the game's own camera, in rallies; v200 had been checked mostly from behind, on fixed feeds)
- **Nadal, waiting on the ball:** his elbow was level with his hand and the racket was stood up over his head, like a torch.
- **Nadal's finish:**
  - In the rally the drill's balls go straight down the court, so he played the finish round the far shoulder, not the lasso. His arms bunched in front of his chest with the racket across his face.
  - On high balls (1.8 m) his lasso's way back to the stance jerked the racket 28-40° a frame, three or four frames running. The racket ended level out beside his head, so the hand had to turn half round to get back, and the hand's twist limits fought over it.
- **Alcaraz, waiting:** both hands held the racket up in front of his face, which reads as a backhand.
- **Alcaraz's finish:** the racket pointed back over his right shoulder, which reads as a backhand's finish too.

### Fixes
- **Nadal:**
  - **Waiting:** his hand sits a little lower and his elbow well below it (`rp` down). His left arm is out across at the ball.
  - **The lasso whichever way the ball goes,** as in the clip (`altCrossK: 0`). The finish round the far shoulder is now only for low balls he lifts.
  - **The lasso ends** with the racket up and out beside his head (as at the end of the clip), not level. From there the way back to the stance is shorter.
- **The strings' turn about the handle** (`twistFace`, riding players) eases back at no more than ~6° a frame once it isn't needed. Before, it came back at up to ~28° a frame.
- **Alcaraz:**
  - **Waiting:** the racket is up beside his right shoulder, his left arm out across at the ball, and his shoulders a little less turned.
  - **His wrap round the neck** points the racket straight back behind his head, then down behind his shoulders.

### Measured (racket's turn per frame after contact)
| | v200 | v201 |
|---|---|---|
| Nadal, the drill: frames over 22° on the way back to the stance | 2-6 a stroke, up to 40° | 0-3, up to 28° |
| Nadal, low ball: after contact | 35-36° at most | 36° at most, none on the way back |
| Alcaraz, the drill | 43-45° through contact | 41-43° through contact |
| Federer, waist-high feed | unchanged | unchanged |

- **Federer** wasn't changed this time: from the game's camera his swing traced as in v200.
- **Other players:** unchanged (Sinner traced the same).

### Checks
- Syntax.
- NaN scan (Nadal, Federer, Alcaraz, Sinner, Djokovic).
- Smoke matches, singles and doubles.
- Online singles through the relay.
- Backup: `/home/claude/tennis/index_v200.html`.

## v200: Nadal's, Federer's and Alcaraz's forehands rebuilt from the user's videos
- **The user's report** (on v199): "nadals forehand and federers forehand still need massive work". Asked how, they sent a clip to follow: Nadal at the Australian Open, filmed from behind ("make it like this and make sure its smooth"). Then clips of Federer (an inside-out forehand, filmed from the stands behind him) and Alcaraz (a practice short, from behind): "Fix alcaraz and federers general forehand swing animations in the game in accordance to these videos after nadals".
- **How:** each clip was taken frame by frame, the player's crop tracked through it (by his shirt or shorts). The game's swing was filmed from the camera behind the player (`back2`) and set beside the clip phase for phase. The keys were then changed and refilmed until the two matched, and the racket's turn per frame was measured.
  - No pose-estimation model could be fetched here, so the matching is by eye, phase by phase.
  - No video frames are in the game; the clips were only a reference.

### Nadal (the clip: three forehands, 25 fps)
- **What the game had wrong:**
  - Waiting on the ball, his arm went up with the elbow above the shoulder. In the clip the elbow stays at shoulder height, out to the side, and the hand is by his ear with the racket stood up.
  - The drop came late and shallow. In the clip the head tips back, then drops behind him below the hand.
  - After a waist-high ball (and most other balls the drill feeds) the finish went round the far shoulder, not his lasso. In the clip it's the lasso: the arm up over his head, the racket over the top, then down beside his head on the hitting side with the racket level, pointing out.
  - The finish came too fast: over his head an eighth of a second after contact. In the clip it's a third of a second.
- **Now** (`STYLE_DEFS.rafa.keys.fh`, rebuilt):
  - **The take-back:** the hand by his ear, the elbow out at shoulder height, the racket stood up. The off arm is out across in front. The stance is wider.
  - **The drop and the strike:** the head tips back, then drops behind the hand; the strike is out to the side with the arm straight.
  - **The lasso:** the arm up over his head, then down beside his head with the racket level, pointing out on his hitting side.
  - **When it's the lasso** (`altW`): it's his usual finish now, flat drives too. He finishes round the far shoulder only on the low balls he lifts (below ~0.75 m) and down the line (`altCross`, as before).
  - **Pace:** his forehand's finish runs at 0.75 of the usual pace (`finK`).
  - **The ride:** the racket may lie up to ~85° off the forearm in it (`rideMax`; 60 for Federer), so it can lie level beside his head with the forearm up.

### Federer (the clip: an inside-out forehand from behind, 30 fps)
- **What the game had wrong:**
  - The take-back held the racket up at head height. In the clip it goes back at chest height, tip toward the net, the left arm straight out at the ball.
  - In the finish his elbow was up above his shoulder, out to the side. In the clip the hand is in front of his left shoulder at shoulder height, the elbow up in front at the chest, and the racket behind the left shoulder.
- **Now:**
  - **The take-back:** the racket back at chest height, tip toward the net. The head then drops under the hand, down past his hip with the tip at the court, and lags back into the swing.
  - **The finish:** his wrap moves down to the shoulder, with the elbow forward (`wrap.fh`).
- **The way back from it:** the racket had swung 35° in one frame about 10 frames after the swing. There the stroke's racket comes all but along his forearm, and which way round the forearm the riding racket was turned (v199) flipped from one side to the other. It's now turned at no more than ~20° a frame wherever that is ill-defined (`cockRacket`, riding).

### Alcaraz (the clip: from behind, 30 fps)
- **What the game had wrong:**
  - He squatted deep and wide. In the clip it's a moderate knee bend.
  - In the take-back the arm was stretched out to the side with the racket high and far out. In the clip both hands take the racket up beside his right shoulder, head up, the elbow in.
  - His finish went over the far shoulder, pointing up. In the clip his arm wraps round his neck: the hand by the left ear, the elbow up in front, the racket behind his head pointing back over the right shoulder, then dropping behind.
- **Now:**
  - Those keys rebuilt (`STYLE_DEFS.alc.keys.fh`).
  - His own wrap (`wrap.fh`, the racket behind his head).
  - Two keys just after contact, so the racket goes up before it goes across.

### Measured (the drill, a high ball, a waist-high and a low fixed feed; racket's turn per frame)
| | v199 | v200 |
|---|---|---|
| Nadal: quickest frame after 0.46 of the swing, low ball (0.76 m) | 39° | 35-36° |
| Nadal: after contact, racket's total turn, drill / low ball | 352-381° / 330-337° | 320-382° / 319-327° |
| Nadal: quickest frame before contact | 27° | 20° |
| Federer: after contact, total turn, drill / waist-high | 458-546° / 435-456° | 443-453° / 431-449° |
| Federer: frames over 22° after 0.46 of the swing, waist-high | 1-2 a stroke | 0-2, none on the way back* |
| Alcaraz: quickest frame through contact | 42-49° | 43-45° |
| Alcaraz: after contact, total turn | 335-366° | 409-445° (the wrap goes round his neck) |

\* A first try at the new finish jumped 35° on the way back; fixed as above.

- Every other player traces as before (Sinner, Djokovic and Kyrgios checked).

### Checks
- Syntax.
- NaN scan (11 players).
- Smoke matches, singles and doubles.
- Online singles through the relay; online doubles.
- Backup: `/home/claude/tennis/index_v199.html`.

## v199: Federer's and Nadal's forehands: the take-back, the swing into the ball and the follow-through
- **The user's report:** "federer and nadals forehand still look horrible". Asked what looks worst, they picked the take-back / racket angle, the swing into the ball, and the follow-through.

### What was wrong (filmed from the game's camera, beside and behind, in rallies and in a shadow-swing lab, and measured)
- **Federer's take-back:**
  - In the unit turn the racket leaned across in front of his face.
  - At the top it stood straight up out of his fist, the head 1.8 m up, then lay flat behind his head (a halo) and went down across his back.
  - v196's 70-degree least angle off the forearm did most of that. His take-back is drawn with the racket nearly along his forearm, so which way round the forearm it was pushed was all but arbitrary.
- **Federer's follow-through:** through the wiper the racket stood straight up in front of his face, then pointed up into the air beside his head at the finish.
  - The finish's racket aim was drawn without the arm. Through the wiper it pointed back over his left shoulder while his forearm still pointed at the net: 111-139 degrees off it.
  - The wrist hit its stop, and the hand's limits after the strike held it. The racket as drawn ended up 55-64 degrees off its aim, the wrist limit holding it back by up to 150 degrees.
  - The face asked for ~170 degrees of twist on the forearm. The stop after the strike (v186, 110 degrees) turned the hand round its own length instead, which swung the racket's aim off with it.
- **Nadal's take-back:** his arm was held out straight to the side with the racket in line with it (the take-back reach at 92% of the arm), a "T".
- **On high balls** (the forehand drill feeds a lot at 1.8 m) both raised the hand above the head through the take-back. That's unchanged here: it's the high-ball set-up.
- **Sources** for how the real strokes go: John Yandell on Federer's backswing (tennisplayer.net): the racket "on edge" at the top, its tip "tilted forward toward the opponent" and low, the hand at about shoulder level; the face closing as it starts down. Nadal (The Tennis Bros): a high take-back with the face closed, the strings "toward the ground and his opponent", the racket dropped well below the ball, the lasso finish over the hitting side.

### Fixes (Federer and Nadal only; every other player is as before)
- **Federer's take-back:** at the top the racket tilts forward at his right shoulder, tip toward the net, on edge. It then goes back round the outside, the face closing, and drops behind him face down ("pat the dog"); the drop and the slot are his own as before.
  - His least angle off the forearm is 35 degrees (`cock`), not 70, and his strings aren't turned for the hand's sake (`gripFace: false`): his take-back is drawn with the racket off the forearm.
- **Nadal's wait:** waiting on the ball he held the racket stood straight up over his head, like a torch. The wait's lift (`waitUp`) is 0.2 of the usual for his forehand, and his unit turn's hand sits ~17 cm lower (wrist 1.45 m, was 1.62).
- **Nadal's take-back:** the high take-back with the arm bent (reach 60%, `tbFh`), the head up and tipped forward, the face closed; up and back as the loop starts, then the deep drop. Least angle 35 degrees.
- **Their follow-throughs ride the forearm** (`ride`):
  - From 0.43 to 0.50 of the swing on, the racket is held no more than ~60 degrees off the forearm's line, as a relaxed wrist carries it round with the arm.
  - The strings turn about the handle, the racket's aim kept, to keep the hand's twist on the forearm within ~100 degrees of contact (`twistFace`), instead of the hand being turned round its own length.
  - While riding, the wrist's turn after the strike may be ~21 degrees a frame (was 9) and the twist stop is ~150 (was 110); with the strings turned, neither is reached.
  - The elbow's bend plane may turn ~2.2 times as fast through the follow-through, so the elbow comes up in front within ~10 frames of contact. At the usual rate it lagged, came round underneath, and the forearm pointed up.
  - The strings' turn is carried on from frame to frame, by at most ~30 rad/s, and is the least that keeps the hand within the limit. Taken afresh each frame, the least turn went to one side of the limit, then the other (156 degrees in a frame). Measured afresh about contact, the twist also flipped from +180 to -180 as it passed round. Both made the racket jump 37-43 degrees in a frame in Federer's finish and way back.
  - It's worked out after the push that keeps the racket out of the body. That push turned the racket after the face was set, so the twist came out up to 80 degrees off.
  - Once the hand's twist is held back, it catches up at that rate until it's there. Before, it was let go within ~57 degrees and the rest came at once: Nadal's racket rolled 36 degrees in a frame in his finish.
  - Eased out over the way back to the stance.
- **Federer's finish** (`wrap`): the racket wraps round his left shoulder with the head behind it, a little below level (it pointed 26 degrees up).

### Measured (Federer: the forehand drill, high balls, and a fixed waist-high feed; Nadal: the drill and a fixed feed)
| | v198 | v199 |
|---|---|---|
| Federer: racket off the forearm, through the wiper and finish (median) | 39-80° | 25-34° |
| Federer: the racket's quickest frame after 0.46 of the swing | 22-30°* | 23-30° |
| Federer: the racket's quickest frame before contact | 17-20° | 17-20° |
| Federer: after contact, racket's total turn, waist-high feed | 425° | 435-456° |
| Federer: after contact, racket's total turn, drill | 356-395° | 458-546° |
| Nadal: after contact, racket's total turn, fixed feed / drill | - | 332-334° / 352-381° |

\* Before this round's twist fixes, v199's first tries jumped 37-43° in a frame there.

- Federer's turn after contact is larger because the wrap goes round the shoulder, not stopping up in front of the face. It's smooth: no frame after 0.46 of the swing is over 31°.
- He no longer finishes "over the shoulder" by the old test: the head sits behind his left shoulder, a little below level.
- **Filmed** from the game's camera and from behind:
  - Federer: the racket up at the right shoulder tipped toward the net, the drop, contact out in front, the wrap round the left shoulder.
  - Nadal: the racket held up beside his head (not over it), the drop, the lasso finish.

### Checks
- Syntax.
- NaN scan (11 players).
- Smoke matches, singles and doubles.
- Online singles through the relay; online doubles.
- Every other player is as before: all changes are in Federer's and Nadal's styles or gated on riding.
- Backup: `/home/claude/tennis/index_v198.html`.

## v198: Federer holds his racket higher up the handle
- **The user's report:** "federers grip is to low on the racket for his forehand".
- **Filmed close up beside and behind the hand:** through the forward swing the heel of his hand still sat on the butt cap, with ~7 cm of grip showing above the fist (v166 had moved it up 3 cm).
- **Now 6 cm up the handle** (`choke` 0.03 → 0.06, his style only; every stroke, since a player's hand doesn't slide between them): about 3 cm of grip shows under the heel of his hand through the swing, and his index finger reaches the top of the grip.
  - The strings still meet the ball: the contact pass lines them up as before.
  - His left hand on the throat in the ready stance moves with the racket.
- **Checks:** syntax; NaN scan (Federer): none, no errors; a smoke match as Federer: no errors.
- **Backup:** `/home/claude/tennis/index_v197.html`.

## v197: Medvedev nerfed: movement 90, forehand 90, serve 100
- **The user's request:** "medvedevs movement nerf to 90, forehand to 90, serve to 100".
- **Ratings** (`PROFILES.med`): movement 102 → 90, forehand 98 → 90, serve 106 → 100. Backhand (118), volley (76), slice (80) and drop shot (82) unchanged.
- **His player card** shows the new numbers: "A big, flat first serve (100) … an odd-looking forehand (90) … Returns from 4 m behind the baseline; long reach, but not quick about the court (90)."
- **Unchanged:** his ability, "Deep wall": from 2 m or more behind the baseline his forehand and backhand both still play at 118, and his returns of serve are never worse than GOOD.
- **Checks:** syntax; a smoke match as Medvedev: no errors.
- **Backup:** `/home/claude/tennis/index_v196.html`.

## v196: The racket stands off the forearm the way players hold it
- **The user's report** (on v195): "the rackets are angeled weirdly (like federer's forehand) and sometimes to low on their arm, make it look like real life tennis professional.."

### What was wrong (measured on 8 players' drills, then filmed close up beside the hand)
- **The racket ran on from the forearm in a straight line, like a sword.** Real players hold it cocked through the take-back, the drop and into the ball: the head up, the wrist laid back, an "L" between forearm and racket.
  - Federer's forehand: 23 degrees off the forearm's line through the take-back (74% of frames under 30), 33 through the loop. Filmed beside the hand, the racket carried on up past his head in line with his arm.
  - Backhand loops: 24 degrees (71% of frames under 30).
- **Two causes:**
  - Where a stroke's racket swaps sides of the forearm (most forehand drops, most backhand loops), its path passes along the forearm's line.
  - Elsewhere the stroke asked for the racket well off the forearm, but with the strings facing as asked the hand would have had to bend 60-80 degrees off the forearm. The wrist's stop held it back, and the racket fell back toward the forearm's line. Kyrgios's forehand drop asked for 83-133 degrees and was drawn at 36-43.

### Fixes
- **Held off the forearm** (`cockMin`, `cockRacket`): from the take-back to the start of the forward swing the racket stays at least ~70 degrees off the forearm's line; 50 in the ready stance.
  - A soft floor, eased over ~5 degrees.
  - Let go over 0.28-0.40 of the swing (contact is at 0.42), so the strike and the finish are the stroke's own.
  - Not in the serve, the smash or the tweener.
  - No further off it than ~100 degrees while held: Kyrgios's and Sinner's drops asked for 110-130, and the hand folded back at right angles to the forearm.
  - The held angle eases in (~4 degrees a frame) and out (~12), so a stroke starting right after the last one, or a serve taking over from the ready stance, doesn't jump it.
- **The strings turn about the handle for the hand's sake** (`gripFace`): as far as it takes for the hand to be bent no more than ~35 degrees off the forearm. Forehands and one-handers, before contact. A forearm turns a racket's face over; a wrist bent that far doesn't hold one.
- **Round the forearm, not through it.** Where the stroke's racket passes along the forearm's line, a racket held off it has to go round the forearm instead, as a forearm turns it.
  - The way round is the stroke's own: its turn about the forearm, frame by frame, the short way. It counts for less the nearer the stroke's racket is to the forearm's line, where which side it is on means little.
  - At most ~20 degrees a frame (~40 as it is let go, so none of it is left by contact).
  - The first tries took the side afresh each frame, or held it and let go at once: the racket swung round the arm 60-146 degrees in a frame. Through Federer's wait, with the stroke's racket all but along his forearm, the side wandered a full turn and the racket spun round the arm.
- **Two-handers:** the top hand stays on the handle (7 cm from the wrist to it, as before).

### Measured (8 players, 3 of each stroke)
| | v195 | v196 |
|---|---|---|
| Forehand: racket off the forearm, take-back / loop / forward swing (median) | 54 / 39 / 60° | 70 / 73 / 91° |
| Forehand: frames under 30°, take-back / loop | 10% / 6% | 0 / 0 |
| Federer's forehand: take-back / loop | 23 / 33° | 70 / 70° |
| Backhand: take-back / loop / forward swing | 36 / 24 / 49° | 67 / 67 / 54° |
| Backhand: frames under 30°, take-back / loop / forward swing | 32% / 71% / 16% | 0 / 0 / 8% |
| Racket's quickest frame before the forward swing (to 0.36; per stroke, median / worst) | 13 / 24° | 21 / 36°* |
| Racket's quickest frame up to contact (median / worst) | 26 / 43° | 27 / 43° |
| After contact: racket's total turn, forehands / two-handers (median) | 285 / 224° | 287 / 227° |
| Finish over the shoulder | 39 of 41 | 40 of 41 |

\* The going round the forearm, ~20 degrees a frame, smooth. The worst is Nadal's backhand starting straight after the last one (24 in v195).

- **Filmed beside the hand:**
  - Federer's forehand: the racket stands up from the fist through the take-back, then lies back behind the hand into the forward swing; contact and the finish as before.
  - Kyrgios's forehand: the wrist laid back, the racket pointing back over the shoulder.

### Checks
- Syntax.
- NaN scan (11 players): none, no errors.
- Smoke matches, singles and doubles: no errors.
- Online singles through the relay (70 ms each way): no errors, no resets. Online doubles: live on both screens, no errors.
- Backup: `/home/claude/tennis/index_v195.html`.

## v195: The finish shows over the shoulder, the racket sits in the hand naturally, and it doesn't thrash about
- **The user's report** (on v194): "the racket is gripped weird and doesent look like how the players do irl now, its also not clearly shown above the shoulder it stilll looks weird", then "and also the racket is like going crazzy when u swing its like moving vigorously".

### What v194 got wrong (filmed from the game's own camera and from behind, and measured)
- **Over the wrong shoulder, seen from the game's camera.** v194 pointed the racket "behind the chest". With the chest turned 60-80 degrees round at the finish, behind it is out to the racket side. From behind, the forehand's racket lay behind the head pointing right, then went straight up over the head on the way back.
- **The grip:** to point it there, the wrist was bent 90-113 degrees off the forearm in most forehands. v193: 46-61.
- **Thrashing:** after contact the racket turned through about 40% more than in v193 (forehands: 384 degrees against 273, median), faster (25 degrees in its quickest frame against 19), and its head moved up to 0.4-0.7 m a frame.
  - The finish was pulled in over a quarter of the swing, dragging the hand across 50% faster than the stroke's own.
  - v194's wrist limit just after contact held the wiper back, and it then caught up halfway through.
- **One-frame flips, there before v194 too.** Some forehands flipped the racket 60-104 degrees in a single frame: Kyrgios's and Shelton's (v193 too), and Nadal's. Coming across, the wrist passed within 6-14 cm of its own shoulder. With the arm folded flat there, the elbow flipped from under the arm to over it, and the racket went with it.

### Fixes
- **The forehand's finish, up and over the far shoulder:**
  - The hand comes round to the far ear, the elbow up and out in front (`WRAP.fh.rp`, as `frontElbow` has it).
  - The racket carries on along the forearm's line, up and back out over the far shoulder: the butt toward the net, the head up behind the shoulder (`WRAP.fh.d`, in the player's own frame).
  - Seen from behind, the racket head is up over the left shoulder (a right-hander's).
  - A flat drive's racket finishes lower, a high ball's flatter, a low ball's brush up higher.
- **The way back from it** goes round the same side (`WRAP_VIA`), not over the head.
- **Two-handers:** the hands finish by the racket shoulder with the racket up and back over it, at about 45 degrees.
  - v194's extra bend for the bottom wrist is gone (it was bent to 98 degrees).
- **Calmer:**
  - The finish comes in over 0.5-0.8 of the swing (v194: 0.5-0.74). Two-handers: 0.48-0.72 (v194: 0.48-0.69).
  - A forehand's way back starts at 0.85 (was 0.83), so the finish is held a moment.
  - The wrist limit after contact starts at 0.47 for every stroke, as the stroke's own wiper does: no early hold and no catch-up.
- **The hand never passes right by its own shoulder** (`clearShoulder`, and again on the solved wrist). On a forehand coming across, the wrist is kept 0.3 m or more out from the racket shoulder by bringing it out in front of it.
  - Pushed straight away from the shoulder instead, a path that ran close to it swung round it (90 degrees in a frame).
  - Not on Nadal's lasso, the reverse forehand on the run or Sampras's running finish: their hand goes up by its own shoulder.

### Measured (the same drills; 14 players, 3 of each stroke)
| | v193 (8 players) | v194 | v195 |
|---|---|---|---|
| Forehand: racket's turn after contact (median) | 273° | 384° | 274° |
| Forehand: its quickest frame (median) | 19° | 25° | 20° |
| Forehand: racket against the forearm (median / median of each stroke's most) | 38° / 56° | 59° / 108° | 37° / 60° |
| Forehand: worst single frame | 105° (Shelton) | 95° | 37° (Sinner, just after contact) |
| Two-hander: racket's turn after contact (median) | 211° | 289° | 250° |
| Racket head up over the far shoulder at the finish | none: across the chest, then the hip | none: behind the head, toward the racket side | 71 of 76 strokes* |

\* Not counted: Wawrinka's one-handed backhand (above and behind his head, his own); two of Zverev's forehands, with the racket head level with the top of the shoulder.

- **Filmed from the game's camera** (Djokovic): the forehand's racket goes up and back over his left shoulder; the two-hander's goes up over his right.

### Checks
- Syntax.
- NaN scan (11 players): none, no errors.
- Smoke matches, singles and doubles: no errors.
- Online singles through the relay (70 ms each way): no errors or freezes. Online doubles: strikes, serves and score agree on both screens, no freezes.
- Backup: `/home/claude/tennis/index_v194.html`.

## v194: Forehands and two-handers follow through over the shoulder, and the wrist stops flicking after the hit
- **The user's report:** "often times the swing animations dont follow through over the shoulder, they're way to loose, they don't look cohesive an like real life, and the wrist acts weird after u hit the shot bro fix everything"

### What was wrong (measured on 8 players' drills, then filmed)
- **No forehand finished over the shoulder: 0 of 20.** The finishes were drawn in the court's frame, with the racket "back" toward the fence. By then the shoulders have turned 55-80 degrees to the side, and in their frame that put the hand in front of the racket shoulder and the racket lying along the shoulder line, below it, past the far side. On film: across the front of the chest, then sinking to the left hip.
  - On a high ball the racket first stood straight up above the head, then flopped over.
- **Two-handers ended with the racket standing straight up beside the head.** The bottom wrist was held to the one-handed stop, so the racket couldn't lie back over the shoulder. Alcaraz, Sinner, Djokovic and Zverev often ended with it still in front.
- **Zverev's forehand pointed at the net, then hung down by the knee** (and others' could too). The reverse finish on the run was blended half and half with the normal one: half over the left shoulder, half over the right.
- **The wrist flicked after the hit.** Just after contact the wiper was done by the wrist alone: the racket turned on the forearm 30-43 degrees a frame for three frames, with the arm nearly still. Later there were flicks of up to 20-30 degrees a frame.

### Fixes
- **Over the shoulder (`wrapFin`, `WRAP`),** for forehands and two-handed backhands. From halfway through the swing to its finish, the target is set in the chest's own frame as it is turned, so the finish is over the shoulder however far round the body goes.
  - **Forehand:** the hand comes round to the far shoulder at about ear height, and the racket goes back over that shoulder and down behind it.
  - **Two-hander:** the hands go to the racket shoulder and the racket goes back over it. The racket elbow comes under the hands as they come round; held out to the side, it stood the racket up.
  - Low balls finish a little higher, flat drives a little lower and more level, high balls level.
  - Not on one-handed backhands, the reverse forehand on the run, Nadal's lasso, or Sampras's running forehand. Those finishes stay their own.
  - Two-handers start a touch sooner (0.48 to 0.69 of the swing), and their way back starts at 0.8 (was 0.78). Zverev's and Alcaraz's long reach along the line left no time to get over.
- **The two-hander's bottom wrist bends back further in the finish:** the soft stop moves from 60-79 degrees to 67-98, as a real bottom wrist is cocked back there. It eases back over about 0.4 s.
- **The reverse forehand on the run:** only when flat out, from 3.4 m/s and all of it by 4.6 (it was from 2.8, all by 4.4). It's also either one finish or the other, hardly ever half of each.
- **No wrist flicks after the hit.** From just after contact until the racket is back in front, the hand turns on the forearm by at most ~9 degrees a frame. For the first few frames after a forehand's contact the limit is ~18; two-handers' limit starts at 0.47, since the racket has to come up and over sooner.

### Measured (same drills, 8 players, before → after)
| | v193 | v194 |
|---|---|---|
| Forehands finishing over the shoulder | 0 of 20 | 19 of 20 (Medvedev's one other just short) |
| Two-handers finishing over the shoulder | 13 of 20, the racket stood up | 17 of 17, the hands at the racket shoulder |
| Forehand: worst wrist flick in a stroke (median of strokes) | 17° a frame (most 31) | 13° (most 15) |
| Forehand: drawn racket against the stroke's aim after contact (median) | 12° (aim across the chest; Zverev's glitch 166°) | 28° (aim over the shoulder) |

- **All 14 players** (fh and bh drills): every forehand and two-hander over the shoulder. The one-handers are as before: Federer's and Sampras's high finish, Wawrinka's above and behind the head.
- **Filmed:**
  - Alcaraz's and Zverev's forehands: the hand by the left ear, the elbow up in front, the racket behind the head and shoulder.
  - Djokovic's and Sinner's two-handers: the hands by the right side of the head, the racket back over the right shoulder.

### Checks
- Syntax.
- NaN scan (11 players): none, no errors.
- Smoke matches, singles and doubles: no errors.
- Online singles through the relay (70 ms each way): no errors, no freezes, as v193.
- Online doubles: strikes, serves and score agree on both screens, no freezes.
- Backup: `/home/claude/tennis/index_v193.html`.

## v193: Pick Direct or Relay for online play, and Direct on the same Wi-Fi works far more often
- **The user's requests:** "make it so it tries harder to connect via direct vs relay"; "when me and my friend were playing together it connect via relay instead of direct so fix it thanks"; "we were the same wifi". Then: "actually make an option to do direct vs relay when queueing online play, and specify which one to pick if same wifi and seperate wifi, do this for all multiplayer modes".

### Why two devices on one Wi-Fi got the relay
- **Browsers keep a device's address on the Wi-Fi from web pages.** A direct link is offered under a made-up name (an mDNS ".local" name), and the other device has to look it up on the Wi-Fi. Many Wi-Fi networks block that look-up. With no address, and no way back in through the router, the match goes through the relay.
- **A page that may use the microphone is given the real address instead,** plus a TCP route. Measured in the test browser:
  - without the mic allowed, the only route offered was the made-up name;
  - with it allowed, the real address and a TCP route;
  - in Chrome the permission alone is enough, even with the mic off.
  - The test browser's own auto-accept of the question doesn't count as allowed; a real "Allow" does.
- **A Wi-Fi that keeps devices from reaching each other at all** (school Wi-Fi usually does) is beyond any of this. A phone's hotspot that both join is the way there.

### The choice
- **On the Online screen, a Connection choice for every kind of match:** hosting (1v1 and all three 2v2 formats), joining by code, and random matches. Remembered (`settings.onCx`). Under it, what the picked one does and when to pick it:
  - **Direct · same Wi-Fi:** "Pick this when you're both on the same Wi-Fi." Your browser asks to use the microphone: that's only so it can share this device's address on the Wi-Fi, and nothing is recorded. School Wi-Fi usually blocks it; a phone's hotspot works instead.
  - **Direct · different Wi-Fi** (the default): "Pick this when you're on different Wi-Fi (each at home, say)." A direct link over the internet; if it can't be made, the match goes through the relay.
  - **Relay:** "Pick this if Direct won't connect (school and work Wi-Fi often blocks it)." Always connects, but laggier.

### What each one does
- **Direct · same Wi-Fi:**
  - The mic is asked for as you press Create match, Join or Find match, so the browser's own question comes with your press.
  - Chrome: the permission is enough, and the mic is switched off at once. Safari and Firefox share the address only while the mic is on, so there it's on for each of the first three tries at a direct link (14 s at most each), and off as soon as you're linked.
  - Once it's allowed, a new try at the direct link starts at once.
  - The host waits up to 9 s for the direct link before starting (4.2 s otherwise).
  - **Only one of the two needs to pick it:** one real address is enough for the link.
- **Direct · different Wi-Fi:** as before, but it tries again sooner: at most 10 s apart (up to 30 s before), and 2.5 s after a failed try (5 s).
- **Relay:** no direct link is tried at all; the match goes straight onto the relay. A random match still finds its opponent through PeerJS's server, but nothing is sent over that link.
- **Each game tells the other what it picked** (presence `cx`). If either picks Relay, the match uses the relay; if either picks same Wi-Fi, the host waits the longer time.
  - The messages say so: "Playing through the relay, as you picked", or "Your friend picked Relay: playing through the relay".
  - The match report says what each of you picked, and why there was no direct link.
- **The tip 15 s into a relay match** now names the choice ("Next time pick Direct · same Wi-Fi on the Online screen"). If same Wi-Fi was already picked, it says this Wi-Fi keeps devices apart, and suggests a hotspot.
- **v193's first idea, a "Get a direct link" button under the score, was dropped** for the choice on the Online screen.

### Tested
Two games on a "same Wi-Fi" that blocks the look-up of the made-up names (a test switch, `?nomdns`), in a browser set up like a real one. No STUN or TURN server can be reached from the test machine, so only an address on the network itself can make a direct link. 25 s of each match:

| Picks (host / friend) | Route |
|---|---|
| Different Wi-Fi / Different Wi-Fi | relay all the way, as before on such a Wi-Fi |
| **Same Wi-Fi / Different Wi-Fi** | **direct from 1 s into the match**: the host offered its real address |
| **Different Wi-Fi / Same Wi-Fi** | **direct from 1 s in**: the friend offered its real address |
| Relay / Same Wi-Fi | relay; no direct link tried by either; both told why |
| Different / Different, look-ups working | direct from 1 s in, as before |

- Random matches can't be tested here (they need PeerJS's server).
- **Regressions on the default pick (Direct · different Wi-Fi):**
  - relay at 70 ms each way: as v192 (back to back: the friend's view of the host's shots at 1.04× median against 1.05×, no glitch stretches);
  - a direct link on one Wi-Fi: direct all the way, as before;
  - online doubles over the relay (each + CPU): strikes, serves and score agree on both screens, no freezes;
  - offline singles and doubles: no errors.

### Checks
- Syntax. The Online screen at 1366×768 and on a phone (390 px).
- Backup: `/home/claude/tennis/index_v192.html`.

## v192: Online on school Wi-Fi: steadier through the relay, and the game says why it lags
- **The user's report:** "multiplayer is currenrlt laaging even if we are same WIFI FIX IT!"
  - Their answers: the box by the score says "Relay · … ms"; the lag is all four of the ball speeding up and slowing down, freezes then jumps, players teleporting and keys reacting late; they play on school Wi-Fi; "one of us, but sometimes its both of us to".

### What was going on
- **Not a new bug.** The two-screen tests, v189 (before v190's online changes) against v191, came out the same or better on a direct link on one Wi-Fi (3 ms each way, 8 ms jitter), and on a relay at 35 and 70 ms each way.
- **School Wi-Fi keeps devices on it from reaching each other,** so two players side by side get no direct link, and the match goes through a public relay server across the internet. School networks often let only port 443 through, and of the game's four relay servers only one is on it.
- **One relay server means one connection: one TCP stream.** An update lost on the way holds up every update behind it until it's sent again, and on a busy network that's many times a minute. Two servers covered each other's hold-ups; one can't.
- **Measured on a school-like relay** (80 ms each way, 40 ms jitter, the stream held up for 150–450 ms every 4–10 s; 90 s, three runs):
  - stretches of the ball drawn under 0.7× or over 1.4× its pace: 27–38 on the host's screen, 18–31 on the friend's;
  - the ball jumping a metre or more in a frame: 9–12 and 6–10;
  - the friend's picture delay grew to 115–125 ms (45–58 on a steady relay).

### Fixes
- **A second connection to the relay server** when it's the only one both games can reach (`mqLane`). It carries its own copy of every update on topics of its own, so neither connection gets both copies. A hold-up on one is covered by the other, as two servers already cover each other's.
  - Only for match updates; set-up messages go as before.
  - Not when hosting two or more friends (as for a second server: that many copies is a lot to send).
  - With two or more servers reachable, nothing changes.
- **A strike that comes in late no longer jumps the ball** (on both screens). The ball, waiting at the striker's racket, used to appear a metre or so out of it in one frame. It's now drawn leaving the racket, one frame's flight along its new path, and catching up with its true flight over about a tenth of a second.
  - Only forward along the new flight, so it can't be drawn running into the racket and back out (the v167/v169 problem).
  - Drawing only: the game uses the true position.
- **The game says why a match is laggy.** On the relay 15 s into a match, once a page, between points: "Your devices couldn't link directly, so this match goes through a relay server: that's the lag. School and work Wi-Fi usually blocks direct links. Join both devices to a phone's hotspot, or play on home Wi-Fi, for a smooth match." Shown in a new readable toast style (`#toast.long`).
  - The match report's line for no direct link now names school and work Wi-Fi, and the hotspot.

### Measured (same tests, the new version)
- **School-like relay** (two runs):
  - stretches under 0.7× or over 1.4×: host 27–38 → 5–15, friend 18–31 → 0–1;
  - the ball jumping a metre or more: host 9–12 → 0–2, friend 6–10 → 3–5;
  - the friend's picture delay: 115–125 → 74–78 ms;
  - the friend's view of the host's shots: 95th percentile pace 1.41–1.43× → 1.32–1.33×, but the median a little quicker (1.09–1.10× → 1.15–1.22×): steadier, a touch faster on average.
- **Relay, 70 ms each way, 20 ms jitter:** the friend's ball jumps 10 → 1, the host's shots on their screen 1.13× → 1.09× (median).
- **Relay, 35 ms each way:** jumps 4 and 4 → 0 and 0.
- **Direct link on one Wi-Fi:** as before; the friend's ball jumps 5 → 1.
- **Two relay servers:** the second connection isn't used, as intended.

### Can't be fixed from the game
- **School Wi-Fi blocking direct links.** A phone's hotspot both devices join (where that's allowed), or home Wi-Fi, gets a direct link: on one Wi-Fi that's about 10–20 ms, against a relay across the country.
- **A free relay server nearer California on port 443:** none found. The free TURN servers found all need an account now: Metered's Open Relay since 2023, and Cloudflare's is paid by the gigabyte.

### Checks
- Syntax. Offline smoke (singles and doubles). Online doubles over the relay (each + CPU). The drop-shot marker on the friend's screen. The tip's look at 1280×720 and on a phone.
- Backup: `/home/claude/tennis/index_v191.html`.

## v191: Online drop shots are marked where they land
- **The user's request:** "drop shots are to op in online play, for online play can u add a marker for where the ball is going to land or something so they know its a dropshot".

### Why they were too strong
- **Measured** on two screens over the relay: the yellow landing guide already came up 50–80 ms after every strike, drop shots included. But it looks the same for every shot, and a drop is disguised as a drive until it's struck, so nothing said "this one's short".
- A drop bounced 1.1–1.5 s after it was struck, 1.5–4.4 m from the net. From the baseline, only a quick start gets there before the second bounce.

### The marker
- **When the other side plays a drop shot** (online only), the spot where it will bounce gets:
  - a pink ring with a pink disc inside and a ripple running out of it, in place of the yellow guide;
  - a **DROP SHOT** tag over it;
  - a "Drop shot!" toast, and for the first two drops a hint: sprint for the pink ring.
- **It shows within a frame or two of the strike:** 10–33 ms on the host's screen and 12–16 ms on the friend's, for every drop in the tests (about 30, over a relay).
- It follows the ball as its landing spot is worked out again in flight, fades as the ball bounces, and goes the moment the ball is struck again or the point ends.
- No marker for a drop that won't clear the net.
- **Nothing hides the ring:**
  - Your timing meter floats over your head, so when you're a few metres short of the ring it sits right over it. While it does, its dark panel goes see-through; the timing bar stays as it is.
  - The tag steps aside when the meter would cover it, and once you're at the ring; the ring stays.
- **Doubles:** both players on the receiving side see it, and drops played by CPU players are marked too.
- Offline play is unchanged.

## v190: Online doubles, even serves online, and a quicker relay
- **The user's request:** "add doubles online, also fix how in multiplayer the serves are much faster for one of the people playing, and improve relay ping". Asked which kind of online doubles, the user answered "do all of these".

### Online doubles: all three kinds
- **Host a match** now has a format picker:
  - **1v1**, as before.
  - **2v2 · each + CPU:** you and a CPU partner against your friend and theirs.
  - **2v2 · team up:** you and your friend against two CPU players.
  - **2v2 · 4 people:** up to three friends join with your code.
    - The 1st to join plays against you, the 2nd with you, the 3rd with the 1st.
    - CPU players take any spot left open.
    - The host sees who is in and presses **Start match**.
- **Everyone plays their own player**, with their own custom ratings if they built one. The CPU players are pros, all different, and none of them anyone is already playing.
- **Each person plays from the near end** with their partner beside them. A friend on the far side sees the match turned round; a friend on the host's side sees it as the host does.
- **A friend who leaves mid-match:** the CPU plays their player and the match carries on, as long as anyone else is still in.
- **How it works:**
  - The host has a room per friend. A friend joining with the code is pointed to the next open room if the first is taken (`CODE`, `CODE-2`, `CODE-3`).
  - The game's online code now handles any of the other three players being a person: their moves, swings, strikes, serves, how long the ball waits for each of them, and how late each one's strikes land.
  - On every screen the ball runs ahead to *your* racket only when the ball is yours to take. Whoever strikes next, if not you, is met at the picture's pace; that includes your partner.
- **Tested** with up to four screens over the relay and over direct links. Strikes, score and positions agree on every screen, and every player serves. A friend leaving mid-match hands their player to the CPU. Offline doubles and 1v1 play as before.

### Serves look the same pace for both players
- **Measured** on two screens over a slow relay (340 ms round trip): the host's serves reached the friend at **1.4 times their real pace**. They covered the distance to the bounce in 0.23 s instead of 0.33 s. The friend's own serves floated out at 0.6 times.
  - The cause: to get the friend's return to the host on time, the friend's screen ran the incoming ball ahead of the host's pictures. A serve is such a short flight that this catching up showed as a much faster serve.
- **Now an incoming serve is run in at no more than 1.18 times its pace** (1.07 at a 130 ms round trip; it was 1.09 there).
  - The return then lands a little later at the host. The host's own serve is drawn slower to make room for it, as the friend's own serve already was.
  - Returns of serve now have their own lateness figures, kept apart from the rally's.
- Serve speeds themselves were always the same for both (184 km/h median each); only how they were drawn differed.

### Relay ping
- **Four public relay servers**, in different parts of the world: EMQX (global), HiveMQ (Frankfurt), Eclipse (Virginia, on port 443, which more school and work networks allow) and EMQX Asia (Shanghai).
  - Each game measures how quickly each server answers it, every 2 s, and the two games swap their figures.
  - The match goes through the two servers with the quickest way through for the pair of them. It used to be the first two whatever: a server on another continent from both players could cost 300 ms and more.
- **The connections are made once per page and shared by every room.** They open as the online menu opens, so they're ready by the time you host or join.
- **The ping shown is the connection's own round trip.** It used to include up to 30-40 ms of the games waiting for their next update.
- **About a fifth smaller updates:**
  - each effect is repeated for 0.9 s instead of 1.6;
  - match stats are sent only when they change.
- Tested with a fast, a slow and an unreachable server: the match went through the fast one, the slow one was used only for the first seconds, and the unreachable one was left alone.

### Also
- **The friend who joined saw the serve hint at the start of a match** ("Hold Space to toss…") while the host was serving. They now get the hint for receiving.

## v189: The racket held firmly - both hands stay on it, the arm carries it
- **The user's request:** "the swings are way to loose and sometimes the rackets like detach from the arm fix it, the rackets justg are to loose to FIX IT".
- **Filmed and measured first** (every frame at 60 fps, close-ups of the hands; tools in `/tmp/claude-0/film/x15/`):
  - **The top hand let go on every two-handed backhand.** Through contact and into the follow-through the swing took the racket 10-30 cm further out than the free arm can reach. The racket arm just went straight, and the top hand came off the handle for 3-10 frames, hanging in the air beside it, 5-18 cm away. That was every two-hander: Alcaraz, Djokovic, Sinner, Zverev, Murray, Fritz, Medvedev and Shelton (v186 the same). On the way back to the stance, Kyrgios's and del Potro's free hand reached for the racket and missed it for over a second.
  - **The top hand's fist was turned off the handle** by up to 36 degrees through the fast part of the swing. Its turn was worked out from where the shoulder was the frame before.
  - **The racket hand flopped on the end of the arm:**
    - Through most forehand and two-hander take-backs the wrist sat bent at, or near, its stop (~79 degrees).
    - Into the forward swing the forearm was all but still while the racket turned over on the end of it, 25-31 degrees a frame (the swing asked for 15-18).

### Both hands stay on the racket
- **The racket stays where the top hand can hold it** (section 8, before the free arm is solved). As far as the free arm is short of the grip (eased in over the last 5 cm of its reach), the racket comes in toward that shoulder:
  - the racket arm is solved again to its wrist moved in by that much;
  - the racket hand keeps its turn in the world, so the racket only slides;
  - where keeping that turn would bend the wrist past its stop (or further than it was), the bend eases into at most ~9 degrees more and the racket turns that little bit with the arm (a hard stop there first switched in and out, turning the hand 45 degrees in a frame);
  - the grip point is then found again on the moved racket.
- **Only for a hand that is holding on** (its grip weight 0.6-0.95, eased). A hand hovering by the racket, half let go - Shelton's forehand take-back, the free hand coming back to the racket after a serve - doesn't pull it in.
- **The top hand's fist turned from where the shoulder is now** (it was turned from last frame's shoulder: up to 36 degrees off the handle through the swing).

### The arm carries the racket in the take-back
- **The elbow helps hold the racket** (before the racket arm is solved). With the hand where the swing puts it, the elbow can sit anywhere on a circle round the shoulder-wrist line, and each stroke's pole picks one point. That point often left the forearm pointing well off the way the racket hand had to point.
- **Now, in the take-back and between strokes,** the elbow turns round that line by at most ~40 degrees, to where the hand is least bent off the forearm and least turned round on it:
  - the search covers 17 turns of the elbow;
  - bends count only past ~35 degrees, turns on the forearm only past ~80;
  - a little pull back to the stroke's own elbow, and toward last frame's choice;
  - eased in as the arm bends (a straight arm's elbow turning round its own line changes nothing);
  - on a spring, never faster than ~2.5 degrees a frame.
- **Out of the take-back it goes back to the stroke's own elbow by the swing's clock** over the forward swing's first few frames (s 0.15-0.22), so none of it is left by contact. The finish is the stroke's own too.
- **Not in the serve, the smash, the tweener, or a celebration or slump.**

### Tried and dropped
- **The elbow helping on through the forward swing:** the racket caught up at the strike, and the kink in the head's speed at contact was up to two and a half times as big (forehands 0.27 to 0.46-0.67). Fading it out just before contact (s 0.27-0.36), or holding its turn steady through contact, kinked it too (0.36, 0.59).
- **The elbow helping through the finish:** where the wrist ran out of bend, the hand turned round on the forearm 41-48 degrees in a frame (Shelton's backhand).
- **The elbow helping through the serve's wind-up:** the racket's flick up behind the back was no better (Alcaraz's wind-up head speed 29 to 30-33 m/s, Djokovic 33 to 34-36), and turning it on through contact jolted the elbow.
- **Weighing only the wrist's bend when picking the elbow:** the hand turned round further on the forearm instead. Over 150 degrees in 19% of forehand forward-swing frames, against v188's 7%.
- **A lower wrist stop** (easing in from 52 degrees to a stop at 68, instead of 60 and 79): the racket missed its line by more through the forward swing and caught up at contact. The contact kink was half as big again (0.27 to 0.59), the swings jerkier (J 0.17 to 0.20), and the serve's wind-up flick faster.
- **A cap on how fast the wrist turns** (no faster than the swing asks, a little to catch up, free through contact): in the forehand's loop the hand is asked to turn ~20 degrees a frame anyway, so it changed little. A first version froze the hand where it was: a slerp toward itself, caught in the numbers before anything went out.
- **Twist bones down the forearm** (its skin shared out among three bones turning a third, two thirds and all of the hand's turn), so a big turn of the hand would read as the forearm turning instead of the wrist wringing. The hand's turn on the forearm goes right round, through half a turn, once or twice in most backhands and serves. The forearm would have had to jump, or wring a whole extra turn, each time.

### Kept as it was
- **The wrist's stop** (from ~60 degrees into ~79), now named (`WR_S0`, `WR_S1`) with what was tried.
- **The serve**, but for the free hand taking the racket back in its finish: the racket comes in at most 3.6 cm there.

### Measured (v188 → v189; the same drill balls)
- **The top hand on the handle, where it is meant to be holding on**: the closest its palm comes to the handle; two backhands each, from the take-back to well back in the stance.

  | | v188 | v189 |
  |---|---|---|
  | Alcaraz | 10.2 cm (12 frames over 2 cm) | 0.7 cm (0) |
  | Djokovic | 11.9 cm (13) | 0.5 cm (0) |
  | Sinner | 10.2 cm (9) | 0.2 cm (0) |
  | Zverev | 16.2 cm (15) | 0.6 cm (0) |
  | Fritz | 17.8 cm (16) | 0.4 cm (0) |
  | Murray | 10.4 cm (8) | 0.3 cm (0) |
  | Medvedev | 11.4 cm (12) | 0.7 cm (0) |
  | Shelton | 6.2 cm (6) | 0.7 cm (0) |
  | Kyrgios | 11.7 cm (76) | 0.7 cm (0) |
  | del Potro | 6.3 cm (37) | 0.3 cm (0) |
  | Sampras | 2.7 cm (2) | 0.7 cm (0) |
  | Nadal, Wawrinka, Federer | 0.5-1.0 cm (0) | 0.6-0.9 cm (0) |

  - **Where the racket comes in:**
    - Two-handers: at most 15-24 cm, over ~8-10 frames around contact and the early follow-through.
    - Kyrgios, del Potro, Fritz and Sampras also as the free hand takes the racket back on the way to the stance (in v188 it reached for the racket and missed for over a second there).
    - Alcaraz's volleys: at most 7 cm, in the take-back; his shorter arms only just reached before.
  - **Elsewhere it hardly moves:** forehands not at all; serves at most 3.6 cm, in the finish as the free hand takes the racket back.
- **The racket wrist's bend in the take-back** (median / 90th percentile; Alcaraz, Federer, Shelton, Zverev, Djokovic and Nadal): forehands 54/73 → 45/70 degrees, backhands 63/76 → 56/76; on the way back to the stance 33 → 29 (forehands), 48 → 40 (backhands). The forward swing, contact and finish are the stroke's own, as before.
- **Everything else as v188** (the v188 drill set, 14 players, three of each: `x13/rep.py n9 q9`, in `/tmp/claude-0/film/x15/rep_n9_q9.txt`):

  | | v188 | v189 |
  |---|---|---|
  | Smoothness of the racket's swing (J, forehands and backhands, 84 strokes) | 0.214 | 0.216 |
  | Head-speed kink at contact (forehands / backhands) | 0.32 / 0.15 | 0.29 / 0.17 |
  | Slowest head speed into the forward swing (forehands / backhands) | 1.28 / 1.02 m/s | 1.15 / 1.03 m/s |

  - Serves and smashes: no change (wind-up, drop, way back and J the same).
  - Volleys: J 0.034 → 0.031.
  - **Roll about the handle after the strike:**
    - Forehands as before (6 or less on 36 of 42, worst 22).
    - Backhands: 6 or less on 34 of 42 (v188: 39), the worst 15 (was 16). Alcaraz's turns 11 degrees for a frame just after contact, where the racket comes in for the top hand.
  - **The hand's twist on the forearm after the strike:** two-handers' finishes now reach 118-134 degrees for a few frames, past v186's ~110. As the racket comes in, it keeps its turn while the forearm under it moves.

### Checks
- Syntax (both scripts).
- NaN scan (Sinner, Djokovic, Nadal, Federer, Zverev, Kyrgios, Sampras, Medvedev, Alcaraz, Shelton, Wawrinka): none.
- Smoke matches, singles (Alcaraz) and doubles (Zverev): no errors.
- Two-screen online test (Alcaraz against Zverev, 60 ms each way + 20 ms jitter, 50 s): no errors, 34 and 29 strikes. Alcaraz's charge runs 117, 128, 140 on both screens.
- Close-ups filmed before and after: Zverev's and Kyrgios's backhands, Djokovic's, Alcaraz's and Zverev's forehands.
- Backup: `/home/claude/tennis/index_v188.html`.

### What's left
- **Into the forward swing** the forehand's racket still turns over on the end of a near-still forearm for a few frames, the wrist at its stop. Everything tried there (above) made the strike jerkier.
- **The serve's wind-up flick** where the racket swings up behind the back (as v188).

## v188: Smoother, more natural swings and serves
- **The user's request:** "fix the animations they dont look smooth bro and human like bro". Asked which ones, they answered "Swings, Serve".
- **Filmed and measured first** (Alcaraz, Federer, Sinner, Shelton; every frame at 60 fps; new tools in `/tmp/claude-0/film/x13/`):
  - **The serve:**
    - **The wind-up:** the racket went to the trophy in a sixth of a second, the head flung round at ~30 m/s.
    - **The trophy:** it then stood frozen there for about 17 frames before the drop.
    - **The drop:** the racket stopped and started again, the head losing ~20 m/s and regaining it before contact.
    - **The follow-through:** it slowed to a few m/s, then sped up again.
    - **The way back to the stance:** over in a tenth of a second, the racket swung up from the left hip at ~22 m/s.
  - **Forehands and backhands:**
    - **Into the forward swing:** the takeback's loop eased to a stop at the back just as the forward swing set off.
    - **Going backwards:** the forward swing's re-timing then started from further back along the path. For a few frames the racket went backwards, stopped (0.1-0.4 m/s), and set off again.
    - **The body at the switch:** the shoulders snapped back ~10 degrees in a tenth of a second, and the knees came up.
    - **Through contact:** the swing's pace was taken down by up to a third in the last two frames before the ball, then back up at the strike.

### The serve
- **One even clock from the toss to the strike** (`animOne`):
  - It reaches 0.57 at the ideal strike time, so contact (0.6) follows a frame after the strike.
  - A late strike finds it creeping on toward contact.
  - It no longer runs to the trophy at 2.4 a second and waits there.
  - The serve's look-ahead now gets this clock's own speed (`a.pace`).
- **Re-timed by distance** (`buildSrvWarp`, like the groundstrokes' tables). It measures the racket head, both hands and the body; the largest of those moves counts, plus a little of the rest (summed, the head still burst through where it swings round the hand).
  - **The wind-up** starts gently and swings the racket down past the leg and up behind the back. It slows into the trophy and passes through it at a quarter of its average pace instead of stopping.
  - **The drop and the swing up** gather speed into the ball.
  - **The follow-through** slows all the way to the finish.
  - The trophy stays at 0.4 and contact at 0.6.
- **The follow-through at 1.35 a second** (was 1.7), on from the toss's own pace (~1.1) without a jump to half as fast again two frames before contact.
- **The way back to the stance** plays out at its own pace: the groundstrokes' "tail", slower for a serve, ~0.45 s.

### Forehands and backhands
- **The takeback's loop runs at an even pace** (`loopS`), a little quicker toward the end, and is still moving as the forward swing sets off.
  - The same curve is in the sim (`createSim`) and in the online replay of the friend's swing (`netRemModel`).
- **The loop spreads over the whole wait** up to each player's `prepCap` (`prepKeyS`), instead of reaching it early and holding it. That was Kyrgios, Nadal's backhand and the CPU.
- **The forward swing's table starts where the loop ends** (`buildWarp`: at clock 0.15, at the player's `prepCap`).
  - It leaves the loop at the loop's own speed, then speeds up into the ball. The racket no longer goes back along its path at the start.
  - **After contact the timing is exactly v187's.** The finish speed is worked out as before, and the run into contact is shaped to reach it.
- **The kinetic chain unwinds from where the forward swing really starts** (s 0.15), not from 0:
  - the set-up's fuller turn;
  - the coil;
  - the weight on the back leg;
  - the knees' load.
  All were written for a forward swing starting at 0.
- **Loading into the shot** (`addLoad`, on top of the coil): over the last half second before the forward swing:
  - the knees sink a little further;
  - the shoulders and hips wind a touch more;
  - the free hand comes down toward the ball.
  The forward swing unwinds it by s 0.32.
- **The pace into contact eases off at most 3 a second** (was 10), so it no longer dips into the ball and jumps at the strike.

### Tried and dropped
- **Re-timing the stroke after contact as well,** from the loop's new start. Zverev's forehand finish, where the wrist is asked to fold right back (~150 degrees), drifted into a different give-way, and the racket rolled 60-95 degrees about its handle in a frame (v187: 6). The finish now keeps v187's timing exactly; Zverev is back to 6.
- **A loop that held back at first and sped up at the end** (to meet the forward swing at its full pace): it kept the racket still for longer at the start of the wait.
- **Pointing the serve's wind-up racket more back than down,** to ease the wrist where it swings up behind the back. The wrist was asked to bend further, not less, and the flick there stayed.
- **On the way:** the loop's curve was first defined only in the 3D script, where the sim can't see it, and every frame of a takeback errored. It was caught by the console check before anything went out.

### Measured (v187 → v188; the same drill balls, three each)
- **The switch into the forward swing** (slowest head speed from 6 frames before to 6 after):
  - Forehands: 0.27 → 1.28 m/s (median 0.20 → 1.32).
  - Backhands: 0.13 → 1.02 m/s.
  - By player, forehands: from 0.1-0.4 to 0.8-2.0 m/s for 13 of 14 (Zverev 1.1 → 1.9).
  - By player, backhands: 0.0-0.2 → 0.8-1.7 m/s for 10 of 14. The one-handers stay low: Wawrinka 0.5, Sampras 0.4, Shelton 0.3, Medvedev 0.2.
- **At the switch** (Federer's forehand, Alcaraz's backhand): the shoulders build smoothly into the swing (0, 0.7, 2.2, 3.9, 4.4 degrees a frame). They used to jump to 3.8 and fall back to 2.4. The head keeps moving (1.8-2.4 m/s; was 0.1-0.3).
- **Frames all but still** in the last 0.45 s before the forward swing: forehands 5.9 → 4.5, backhands 9.0 → 8.3.
- **Smoothness of the racket's swing** (J, 84 strokes): 0.219 → 0.214; catches 100 → 89; bumps 14 → 15.
- **Roll about the handle after the strike** (most in a frame):
  - Forehands: 6 or less on 36 of 42 (v187: 35); the worst 22 (was 49, Kyrgios).
  - Backhands: as before (39 of 42; worst 16, was 15).
  - Volleys and overheads: as before.
- **The hand's twist on the forearm** after the strike: within ~119 degrees (v187 118).
- **The wrist's bend:** within 100 degrees, as before.
  - Serves released on time: within 68-73 degrees after the strike, as v187.
  - With the strike 0.1 s early, up to 94 degrees (v187: 79).
- **Serves** (Alcaraz, Federer, Sampras, Shelton, Zverev; released on time):

  | | v187 | v188 |
  |---|---|---|
  | Trophy reached after the toss | 0.17 s | 0.35 s |
  | Frames under 3 m/s before the strike | 5-7 | 1-3 |
  | Head speed lost and regained in the drop | 20.9 m/s | 5.5 m/s |
  | Regained after contact (follow-through and way back) | 20.4 m/s | 9.3 m/s |
  | Fastest on the way back to the stance | 23.2 m/s | 9.8 m/s |
  | Jerk of the head speed (J) | 0.41 | 0.30 |

  - Roll about the handle: 6 degrees a frame or less, all of them.
    - With the strike 0.1 s early (the old test bot), Zverev's rolls 10 degrees for a frame or two in the finish.

### What's left
- **Where the serve's racket swings up behind the back,** the wrist is asked to bend ~135 degrees. It gives way there with a flick of the head: up to ~30 m/s for 2-3 frames.
- **Two-handers' finishes** still bend the wrist to its stop. The racket slows for a few frames there while the arms carry on.

### Checks
- Syntax (both scripts).
- NaN scan (Sinner, Djokovic, Nadal, Federer, Zverev, Kyrgios, Sampras, Medvedev, Alcaraz, Shelton, Wawrinka): none.
- Smoke matches, singles (Alcaraz) and doubles (Zverev): no errors.
- Two-screen online test (Alcaraz against Zverev, 60 ms each way + 20 ms jitter, 50 s): no errors, 26 strikes each side. Alcaraz's charge runs 117, 128, 140 on both screens.
- Backup: `/home/claude/tennis/index_v187.html`.

## v187: Alcaraz: shorter arms and a thicker racket frame
- **The user's request:** "for alcaraz make his arm less long and the racket a little more thick".
- **Arms 8% shorter** (`build.armLen: 0.92`, upper arm and forearm alike: 0.595 → 0.547 m to the wrist, before his height scale). In his sleeveless top they read long, bare from the shoulder.
  - **A player's own arm length is new** (every other player stays at 1):
    - **The rig:** the arm bones are made that long (`makeModel`; the model carries `uL`/`fL`).
    - **The arm IK and the reach:** both arms are solved at those lengths, and the reach limit scales with them.
    - **The wristband** sits at the new wrist.
  - **The body:** the MakeHuman body is bound in the A-pose, arms hanging out along known lines from the shoulders.
    - Each arm vertex moves with the bones it hangs from (`mhArmLength`): the upper arm and forearm are squeezed along their length toward the shoulder and the new elbow, and the hand is carried up with the wrist.
    - The light sculpted body (Ultra low) is sculpted at the same lengths.
  - **Filmed** (front, side and three-quarter, against v186): the hands hang at the hip instead of below it. No bunching at the elbow or wrist.
- **The racket frame 30% thicker in the beam** (`rkThick: 1.3`): the head's ring, its dark accent and bumper, the throat's arms, the bridge and the neck. The strings and the grip are unchanged, so it meets the ball exactly as before.
- **Measured** (Alcaraz's drills on the same balls, v186 → v187):
  - **Smoothness (J):**
    - Forehands: 0.29/0.23/0.23 → 0.25/0.24/0.25.
    - Backhands: 0.22/0.16/0.16 → 0.21/0.18/0.17.
    - Volleys: unchanged.
  - **Roll about the handle:** 6° a frame or less, except two backhands at 10°.
    - With shorter arms his two-hander's finish bends the wrist to its 100° allowance (v186 91-95°), so the roll cap holds back a little less there.
  - **The hand's twist on the forearm** after the strike: still within ~110°.
  - **Racket in the body:** none (one frame in the head on a forehand, as before).
  - **The strings' distance to the ball at the hit, against the CPU** (median): 0.23 → 0.24 m.
- **Checks:**
  - Syntax.
  - NaN scan (Alcaraz, Sinner, Shelton): none.
  - Smoke matches as Alcaraz, singles and doubles: no errors.
  - Two-screen online test (Alcaraz against Alcaraz): no errors.
- **Backup:** `/home/claude/tennis/index_v186.html`.

## v186: The hand no longer turns the racket round after a shot
- **The user's request** (on v185): "by racket spin i mean after u swung at a shot, the character would like spin his racket 360 with his hand remove that".
- **What it was:** after the strike, the hand turned on the forearm (about its own length, as a forearm turns it) as far as the stroke's racket pose asked. The wrist limit (v153) leaves that twist free, because this rig's resting twist isn't anatomical neutral. Where the finish and the way back asked for the racket to come round, the hand went right round with it.
- **Measured** (new: `/tmp/claude-0/film/x11/tw.py`, the twist in the hand's own rotation on the forearm, from the strike to the end of the way back):

  | Stroke | v184 | v185 | v186 |
  |---|---|---|---|
  | Wawrinka's forehand | 435-445° | 174-196° | 111-118° |
  | Federer's forehand (worst of 3) | 201° | 191° | 111° |
  | Federer's serve | +217° / -155° | +79° / -165° | +79° / -111° |
  | Alcaraz's forehand | -162° / +66° | -32° / +80° | -32° / +80° |

  - v185's roll cap slowed the turn but didn't stop it.
  - Kyrgios's forehand finish asks for 1.5 turns (530°). His wrist is folded right back there, and its give-way swings round.
- **Now:** from the strike to 0.9 s after the swing, the hand's twist on the forearm stays within ~110° either way of how it was turned at contact.
  - **Asked for more, it stops there,** however far round the pose goes, and comes back with the pose when the pose comes back.
  - **The roll cap (v185)** never turns the hand past that stop either.
  - **Afterwards** what it was held off by is eased away, at most 4° a frame, so nothing jumps (checked to 1.7 s after the swing).
- **A serve bug found on the way:** the last serve's contact point stayed set through the next serve. The contact pass and the head's look aimed at it, and the v185 roll cap held the racket's roll to 6° a frame through the whole swing of every serve after the first. It is now cleared as each serve starts (`cp: undefined`).
- **Tried and dropped:**
  - **A window that opened up slowly after the swing:** it was still partly closed in the next takeback and flicked the racket at contact (50-68° a frame).
  - **Easing back by the whole twist of the frame:** that held the hand back through the next takeback as well.
  - **Following the pose round into the window again once it had gone a whole turn:** it flicked the hand back 51° in a frame (Kyrgios).
  - **Centring the window on the frame before contact:** through contact the hand turns up to ~65° a frame, so the window was off by that much. It now centres on the strike frame itself.
  - **Giving the roll cap 15° more twist** (to 126°): Wawrinka's forehand rolled 12-13° a frame instead of 16-17, and del Potro's and Federer's 6, but Shelton's backhand went to 13.
- **Measured** (v186; drills on the same balls, 3 strokes per player and stroke):
  - **The hand's twist on the forearm from contact, at most:** forehands 118° (median 110), backhands 112°, serves 116°, overheads 106°, volleys 110°.
  - **Roll about the handle, most in a frame:**
    - Forehands: 6° or less on 36 of 42. Wawrinka 16-17° for 2-3 frames as the way back starts; del Potro's first 15°; Federer's third 10°; Kyrgios 22° and 49° (his folded-wrist finish; v185 6 and 47).
    - Backhands: 6° or less on 41 of 42 (Shelton's first 15°, as in v185).
    - Serves, volleys, overheads: 6° or less, all of them.
  - **Smoothness (J)** v184 → v185 → v186:
    - Forehands and backhands: 0.223 → 0.225 → 0.227.
    - Serves: 0.435 → 0.459 (v184 → v186).
    - Overheads: 0.367 → 0.346.
    - Backhand volleys: 0.22-0.42 → 0.15-0.29, and the wrist no longer catches up.
  - **The wrist's bend:** within 100°, as v185.
  - **Racket in the body** (forehand and backhand drills): 30 → 26 frames against v184; in the head 20 → 6.
- **What's left:**
  - Where the stop and the roll cap pull against each other, the racket rolls 10-17° a frame for 2-3 frames (Wawrinka, del Potro and Federer forehands).
  - Kyrgios's folded-wrist forehand finish: one frame of 49°.
- **Checks:**
  - Syntax.
  - NaN scan (Sinner, Djokovic, Nadal, Federer, Zverev, Kyrgios, Sampras, Medvedev, Alcaraz, Shelton, Wawrinka): none.
  - Smoke matches, singles (Wawrinka) and doubles: no errors.
  - Two-screen online test (Federer against Wawrinka): no errors.
    - The racket's aim turning 40°+ in a frame: 0.7-1.3 per 1000 frames.
    - The strings' distance to the ball at the hit, median: 0.18-0.69 m, as before.
- **Backup:** `/home/claude/tennis/index_v185.html`.

## v185: The racket no longer spins in the hand after the strike; Alcaraz's forehand charge
- **The user's requests:**
  - "remove the spinning of the racket after u strike a ball".
  - "change alcaraz ability to be more of a forehand charge, kinda, so like the first forehand you hit is 117, and then 2nd forehand is 128, and then the third forhand is 140, and then on the 4th forehand it goes back down to 117".

### The racket spinning after the strike
- **Measured first** (new: `/tmp/claude-0/film/x10/roll.py`): the racket's roll about its own handle, frame by frame, from the strike to the end of the way back. This is the spin, with the racket's swing taken out: the face is carried along by the smallest turn of the handle.
  - v184: up to 47° in a frame on forehands (Alcaraz 47, Zverev 40, Kyrgios 38, Wawrinka 35), 39° on backhands (Shelton) and 65° on serves (Shelton). 200-420° of roll in all after each forehand.
- **Two causes:**
  1. **The stroke paths.** The strings' facing in the finish poses turns over 100-300° after contact, in bursts. Alcaraz's forehand: up to 50° per 0.02 of the swing; Wawrinka's forehand 124; the CPU's backhand 114.
  2. **The wrist.** Where a finish asks the wrist to fold back further than it can, the hand gives way along the shortest turn. As the arm moves, that turn's axis swings about and the racket spins round its handle (Zverev's forehand finish: up to 57° a frame).
- **Now** (shared code: every player, every stroke, both screens online):
  - **The face asked for** turns about the racket's handle by at most ~4° a frame from the strike on, easing toward where the stroke wants it (`twistLimit`). Up to contact the face goes exactly where the stroke puts it, so the strings still meet the ball square. It is handed back over a sixth of a second once the swing and the way back are done.
  - **The racket as drawn** turns about its own handle by at most ~6° a frame beyond what its swing carries it round, from the strike to 0.9 s after the swing. This is done after the arm and wrist are posed, by turning the hand about the handle. It is let go of over about half a second as the next takeback starts, so the racket never jumps back.
  - **The wrist:** the hold-back never bends it past ~100°, or past what it was already. Two-handers' finishes now bend it to 83-95° for a few frames; the wrist's own stop is ~80°.
  - **Left-handers:** the turn is made in the hand's own frame, mirrored. At first it turned the wrong way for Nadal and Shelton.
- **Tried and dropped:**
  - **Turning the hand to keep the strings facing as asked in the wrist's deep fold.** Zverev's forehand went down to 17-25° a frame, but two-handers' finishes jumped (Alcaraz's backhand 47° a frame, Murray's 45).
  - **Holding the racket back whatever the wrist does.** The wrist bent up to 128-162° in Zverev's finish without the face limit, and 147° in one of Kyrgios's with it.
  - **Holding back only as far as the wrist's own stop (~80°).** Spins got through: 35-54° a frame on Zverev's and Kyrgios's finishes, 11-24 on two-handers'.
  - **Holding the hand still on the forearm in the deep fold.** It fell 150° behind and the wrist bent past 100° for 20 frames.
  - **Holding the hand's turn about its own length in the deep fold.** The wrist stayed within 82°, but the racket then kept turning for most of a second to catch up (283° in one Kyrgios forehand).
- **Measured** (v184 → v185; drills on the same balls, 3 strokes per player and stroke; roll about the handle from the strike to the end of the way back):

  | Strokes | Most roll in a frame | Median of that | Total roll, median |
  |---|---|---|---|
  | Forehands (14 players) | 7-47° → 4-6° (40 of 42) | 21 → 6 | 241 → 160° |
  | Backhands (14 players) | 6-39° → 5-6° (41 of 42) | 20 → 6 | 249 → 237° |
  | Serves (Alcaraz, Federer, Shelton, Zverev, Sampras) | 28-65° → 6° | 55 → 6 | 401 → 214° |
  | Overheads (Federer, Shelton, Medvedev) | 27-31° → 6° | 28 → 6 | 320 → 90° |
  | Backhand volleys (Alcaraz, Djokovic, Sinner) | 12-26° → 4-6° | 14 → 6 | 201 → 177° |
  | Forehand volleys (same) | 1-9° → 1-3° | 7 → 2 | 53 → 25° |

  - **By player, forehands** (v184 → v185, most in a frame): Alcaraz 45-47 → 6; Wawrinka 34-35 → 6; Medvedev 23-24 → 5-6; Fritz 26-29 → 5-6; Shelton 24-27 → 6; Federer 18-25 → 6; Nadal 18-22 → 6; Zverev 25-40 → 6-12.
  - **The wrist** (bend as drawn): forehands within 80° but for Zverev's second (100°, 4 frames), Kyrgios's second (100°, 3 frames), Federer's third (87°), and Fritz's and Kyrgios's first (82°). Most two-handers' backhand finishes go to 81-100° for a few frames (Djokovic 87-90, Sinner 87-91, Alcaraz 91-95, Kyrgios 93-98, Shelton 91-100); Nadal's and the one-handers' stay within 79°. All serves, volleys and overheads stay within 79°.
  - **Smoothness of the racket's swing** (J, as in v184):
    - Forehands and backhands: 0.223 → 0.225; one-frame bumps 12 → 15 in 84 strokes; frames where the wrist catches up 86 → 61.
    - Serves: 0.436 → 0.428. Overheads: 0.367 → 0.347.
    - Backhand volleys: 0.33-0.42 → 0.16-0.30, and the wrist no longer catches up at the end. Forehand volleys unchanged.
  - **Racket in the body** (the forehand and backhand drills, 84 strokes): 30 → 12 frames; in the head 20 → 9.
- **Filmed** (racket camera, every frame from the strike; Alcaraz's and Zverev's forehands, Murray's backhand, against v184): the face used to flip over two or three times through the wrap. Now it stays edge-on through the wrap and turns over slowly as the racket comes round.
- **What's left:**
  - **Kyrgios's forehand on one of the drill balls** (his second): one frame with 47° of roll and a 76° flick of the racket's aim in the finish (v184: 38° and 40°). That finish folds his wrist right back, and the wrist's give-way is chaotic there. Holding the racket back in that frame would bend the wrist past 100°.
  - **One frame each over 6°:** Zverev's second forehand (12°) and Shelton's first backhand (15°, was 39). The wrist is at the 100° allowance in both.
  - **Two-handers' finishes:** the wrist bends past its stop (81-100°) for a few frames while the racket is held back.

### Alcaraz: forehand charge
- **"Forehand charge"** replaces "Fresh legs fire" (140 at full stamina, fading to 93).
- Every forehand he strikes on his forehand rating moves the charge on: **117, then 128, then 140, then back to 117**. That is drives, lobs and returns on the forehand side; volleys, slices, drop shots and tweeners leave it alone.
- The count carries on through the match (between points too) and starts again at 117 in a new match.
- **The ★ by his name** shows when the next forehand is the 140 one. There is no pop-up: it comes round every third forehand.
- For your player only, like every ability. A CPU Alcaraz plays at 117.
- **Online:** the count is your own screen's. It is kept through the dry run of your strike (`dryStrike`) and carried with the strike when it is made (the strike's `mega` array).
- **Tested:**
  - **Forehand drill, 8 forehands:** 117, 128, 140, 117, 128, 140, 117, 128. The ★ is on before each 140 one.
  - **Mixed drill:** backhands play at 95 and leave the count alone.
  - **Online, Alcaraz against Alcaraz** (two screens, 60 ms each way + 20 ms jitter, 50 s):
    - Both screens: forehands went 117, 128, 140, 117, 128, 140, ...
    - Slices (80), volleys (90), drop shots (105) and backhands (95) left the count where it was.
    - On the friend's screen the count was right after every strike: the dry run of the strike didn't move it, and the strike as made did.

### Checks
- Syntax.
- NaN scan (Sinner, Djokovic, Nadal, Federer, Zverev, Kyrgios, Sampras, Medvedev, Alcaraz, Shelton): none.
- Smoke matches as Alcaraz, singles and doubles: no errors.
- **Two-screen online tests** (Alcaraz against Alcaraz; Federer against Federer): no errors.
  - The racket's aim turning 40°+ in a frame, and the strings' distance to the ball at the hit, are in the same range as v184 (they vary from run to run).
  - The roll cap runs in the same pose code for the friend's player, so it applies on both screens.
- **New tools** (`/tmp/claude-0/film/x11/`):
  - `whip2r.py` / `run1r.sh`: drill traces that also record the cap's hold-back and the wrist bend before and after it.
  - `sa.py`: the wrist bend. `off.py`: the hold-back.
  - `final.sh` / `final_rep.py`: this version's checks and their summary.
  - `smoke.py`: smoke matches that log Alcaraz's charge. `alcnet.py`: the online test, logging it on both screens.
  - `sheet.py`: frame strips.
- **Backup:** `/home/claude/tennis/index_v184.html`.

## v184: Smoother swings: no more snaps in the forward swing, at contact or in the drop
- **The user's request:** "can you improve making the swing animations much more smooth, its like weird and cracky and not fluid bro".
- **Measured first** (new tools in `/tmp/claude-0/film/x10/`):
  - `crk.py`: per stroke, how unevenly the racket turns frame to frame. J is the sum of the second differences of its turn per frame over the total turn; lower is smoother. It also lists bumps (a one-frame spike or stall in the turn) and frames where the racket outruns its own target (the wrist catching up).
  - `fr.py` / `stg.py`: frame by frame, the racket's turn at each stage of the pose builder: the stroke path, the kinetic chain, the shot variants, the reach, the crossfade, the springs, and the final racket.
  - `run1.sh`: every player's drills (forehand, backhand, serve, volleys, overheads) on identical balls. `sum.py` compares two versions.
  - `hit3.py`: where the strings' centre is against the contact point, the frame before the strike and the strike frame.
  - `body.py`: frames with the racket inside the body.
- **What was cracky, and the fixes** (shared code, so every player gets them):
  - **A snap of 45-65° at contact on every forehand and backhand.**
    - Between 0.22 and 0.42 of the swing, the racket's aim came from a lagged copy of the stroke that left out the lead the rest of the target has. At 0.42 it switched back in one frame.
    - The racket also froze for a frame at 0.22, where the lag started from a standstill.
    - **Now** the lag eases in and out (`sin²`, at most 0.022 mid-window) and keeps the lead.
  - **The racket stopping dead at the bottom of the drop and shooting off the other way** (most forehands; the overhead's drop behind the head too).
    - The authored path turns round in one frame there: the racket points down, then back up nearly the way it came.
    - **Now** the racket's aim in the drop is averaged over a short stretch of the swing either side (`racketAimAt`: 5 samples, ±0.03 at most, widest mid-window, none at the ends). It slows into the turn and speeds out of it.
  - **The wrist snapping the racket 40-67° in a frame** as the forward swing came out of the drop.
    - **The old way:** where the pose asks for more bend than a wrist has, the hand rolls round at a limited rate (v168). Back within reach, the rate jumped to 60 a second and what it was behind was made up in one frame.
    - **Now:**
      - The limit eases down as the bend deepens (1.55-1.85 rad), instead of switching at 1.75.
      - What is behind is made up on a curve: the way the hand is asked to turn, plus a share of what is left each frame (quicker through contact).
      - Asked to fold right back (over ~120°), it rolls only slowly. Before, the racket spun round the wrist at 12-16° a frame through two-handers' finishes while the arms were all but still.
  - **A hitch right at contact:** in the last two frames before the ball, the swing's pace dropped by a third, then went straight back up at the strike.
    - **Now** slowing down is spread over a few frames; speeding up is still taken at once.
    - The forward swing is aimed to be a lead's worth short of the contact pose as the ball arrives (`fwdRate / 40`): with the racket's aim led, timed to 0.42 it met the ball a frame early.
    - The late-swing catch-up now starts below 0.37 (was 0.4).
    - A swing waiting for a late ball eases into its hold instead of stopping dead at it.
  - **The serve slammed into the trophy position** at full speed and stopped there. It now eases in over the last 0.06 of the swing.
  - **The body's own timing curves** were straight-line ramps or sines that started and stopped in one frame: the hips' opening, the weight shift, the legs' load and drive. They are now eased (`smooth`, `sin²`).
- **Tried and dropped:**
  - **Taking the lead off the racket before contact and putting it back on after:** contact as before, but the forehands got bumpier again (J 0.28). The racket's aim and the hand fell out of step, and the wrist zigzagged.
  - **A racket drop that gathers pace from the serve's trophy position:** the serve was then further behind at an early release, and the catch-up was bigger.
  - **A catch-up that waited for the gap to close exactly:** near a straight wrist the way round is noise, so it never closed. The racket drifted 2-3° a frame for half a second after every serve. It now counts as caught up once what is left would move the hand under a degree or so.
- **Measured** (v183 → v184; drills on the same balls, 3 strokes per player and stroke):
  - **J, all 14 players:**
    - Forehands and backhands: 0.356 → 0.223.
    - Serves: 0.424 → 0.390.
    - Overheads (6 players): 0.484 → 0.349.
    - Forehand volleys: 0.19 → 0.16. Backhand volleys: unchanged (0.35).
  - **One-frame bumps:**
    - Forehands and backhands: 50 → 12 in 84 strokes.
    - Serves: 8 → 3.
    - Overheads: 22 → 1.
  - **The fastest racket turn in a frame:**
    - Forehands: 39-67° → 23-43°. Nadal's 67 → 31; Djokovic's 51 → 25; Sinner's 56 → 38; Fritz's 61 → 36.
    - Backhands: 26-51° → 22-33°.
    - Overheads: up to 73° → 26°.
  - **Frames where the racket outruns its target** (the wrist catching up), forehands and backhands: 131 → 86.
  - **Contact, Sinner, Djokovic, Federer and Nadal** (forehand and backhand, 22 strokes; how far the strings' centre is past the contact point along its swing):
    - The frame before the strike: median +0.09 m → -0.17 m.
    - The strike frame: +0.55 → +0.28 m.
    - The ball is now met between the two frames; it used to be met with the racket already past it.
  - **Matches against the CPU** (8 matches, about 60,000 frames): racket turning 40°+ in a frame 237 → 108; racket in the head 152 → 139; strings flipping in a frame 48 → 47.
    - Racket-in-body counts vary from run to run (184-311 against 247).
    - On the same balls they are unchanged: a drill's forehands and backhands, takeback included, 0-13 frames per player in both versions. The CPU's forehands in the same match: 29 → 27.
  - **Online** (two screens, 60 ms each way + 20 ms jitter, 50 s):
    - Racket turning 40°+ per 1000 frames: 4.8 / 8.6 / 7.7 / 4.2 → 2.4 / 0.3 / 0.3 / 3.1 (host's own / host's view of the friend / friend's own / friend's view of the host).
    - The strings' distance to the ball at the hit, median: 0.39 / 0.73 / 0.51 / 0.44 → 0.22 / 0.81 / 0.21 / 0.24 m.
- **What's left:**
  - Where a stroke's authored pose asks for more wrist bend than a wrist has, the racket still moves with the forearm instead of where the pose puts it. This is smooth now, with no snap. It shows in Zverev's, Kyrgios's and Fritz's follow-throughs, in Sinner's drop, and at the end of backhand volleys.
  - The serve's swing up to the ball is still a very fast whip, up to 58° a frame.
- **Checks:**
  - Syntax.
  - NaN scan (Sinner, Djokovic, Nadal, Federer, Zverev, Kyrgios, Sampras, Medvedev).
  - Smoke matches: singles and doubles.
  - Two-screen online test.
  - Sinner's forehand and Djokovic's backhand filmed against v183.
- **Backup:** `/home/claude/tennis/index_v183.html`.

## v183: A forehand down the line follows through, not up
- **The user's request:** "sinners down the line forehand is bugged and looks weird, he should ollow through not like point his racket up fix this for whoever else it applies to".
- **What was wrong:**
  - Running out wide toward the forehand at more than 2.8 m/s, Sinner, Djokovic, Murray, Alcaraz and Zverev play the reverse forehand (v160). The racket goes straight up on the racket side and finishes pointing up beside the head.
  - It came with the run alone, wherever the ball went. Running toward the forehand with nothing else held, the aim follows the run, so the ball goes down the line. That is the shot that got it most.
  - The reverse finish is a pull across the court. Down the line, the racket should follow through toward the target.
  - **The same, for two more players:**
    - **Nadal's lasso:** the racket over his head on the hitting side.
    - **Sampras's running forehand:** the racket up by his right ear.
- **Now:**
  - **At the strike, the game works out how far across the court the ball goes** (`a.cross`):
    - 0 for a ball hit straight or down the line;
    - 1 from about 14° across, away from the side it was struck on (crosscourt from the forehand corner).
  - **The reverse forehand** (`altCross: 'alt'`): is taken only as far as the ball goes across. Down the line, these players play their usual finish round the far shoulder.
  - **Nadal** (`altCross: 'main'`): down the line, his finish goes round the far shoulder. That finish already came on his flat drives and low balls. Crosscourt he still plays the lasso.
  - **Sampras** (`runFin`): his running finish also scales with how far across the ball goes.
  - **No pop at contact:** the finish is decided at once at the strike, not eased in over a tenth of a second. The two finishes are the same stroke until after contact. Easing it in would have shown part of the racket going up first.
  - **Online:** the across value goes with the stroke to the other screen (`NET_AK`). It is also kept in the host's model of the friend's swing through the strike (`netRemModel`).
- **Measured** (3 forehands each, the practice forehand drill, the run toward the forehand set to 4.5 m/s at contact; racket angle above level; the hand's height):
  - **Sinner, down the line:**
    - v182: the reverse finish in full. The racket was up to +83°, and at the finish still +19–22° with the hand at 1.66–1.70 m beside his head.
    - v183: no reverse finish. At most +57–59° just after contact (the usual brush up), then -11 to -13° round the far shoulder, the hand at 1.48–1.50 m.
    - That is frame for frame his standing forehand (within 1° a frame). The same when the run is also felt through the takeback (no pop at the strike: the racket's turn at 0.42 is 41° a frame against 39°).
  - **At a sprint, down the line and crosscourt** (crosscourt as in v182; a ball hit only a little across gets part of the running finish):

    | Player | Finish down the line | Finish crosscourt |
    |---|---|---|
    | Djokovic | -6 to -7°, hand 1.50–1.52 m | +16 to +21°, hand 1.63–1.66 m |
    | Murray | -1 to -2°, hand 1.47–1.49 m | +16 to +22°, hand 1.65–1.69 m |
    | Alcaraz | -15 to -17°, hand 1.38–1.40 m | +18 to +20°, hand 1.59–1.61 m |
    | Zverev | -16 to -33°, hand 1.45–1.47 m | +14 to +19°, hand 1.70–1.74 m |
    | Sampras | +6 to +8°, hand 1.55–1.58 m | by the right ear, +50 to +62°, hand 1.66–1.67 m |

  - **Nadal, standing:**
    - Down the line, round the far shoulder: -6 to -8° with the hand at 1.51–1.53 m. v182 played the lasso: -34 to -36° with the hand at 1.61–1.64 m, over his head.
    - Crosscourt: identical to v182.
  - **Standing forehands** (no run): identical to v182, both directions.
  - **Filmed on High** (side and behind):
    - Sinner, Nadal and Sampras down the line on the run.
    - v182: the racket stood up beside the head through the whole finish.
    - v183: it comes across and wraps round the far shoulder.
- **The test tool, fixed** (`/tmp/claude-0/film/x9/whip2.py`, `__AIMK`):
  - The aim key is now pressed during play only.
  - Before, it was held from the menu, where the arrow keys change the player, so some runs loaded a different player.
- **Checks:**
  - Syntax.
  - NaN scan (Sinner, Djokovic, Nadal, Sampras).
  - Smoke matches: singles and doubles.
- **Backup:** `/home/claude/tennis/index_v182.html`.

## v182: Federer's high forehand finishes high, and the two-handed backhands come back in one movement
- **The user's request:** "when federer has to hit a forehand over the shoulder it looks really bad fix it, also sinner and djokovics backhand animation should look much more smooth like it used to, should be a fluid motion, fix it".
- **Measured first** (new tools in `/tmp/claude-0/film/x9/`):
  - `prof.py`: per frame, the racket's turn, the hand's and the racket tip's speed and heights.
  - `an2.py`: pauses and separate pushes on the way back, and how long it takes.
  - `dfilm.sh`: whole-swing snapshots on High.
  - `sheet.py`: frame strips of two versions side by side.
  - High balls come from fixed feeds (`whip.py` with `PATCHJSON=/tmp/claude-0/fedfh/det/patch2.json` and `FEEDS`), struck at 2.0–2.2 m.
- **Federer's forehand above the shoulder:**
  - **What was wrong:**
    - After contact his hand dropped half a metre in a tenth of the swing (1.88 → 1.35 m). The reach that lifts the hand to a high ball let go straight after the strike.
    - The racket first stood straight up above his head: the stroke's brush up came on top of a hand already up at the ball.
    - It then chopped down to his left hip. The elbow was left up above the hand (1.47–1.58 m against 1.35 m), and the racket hung down (tip at 0.96 m).
  - **Now** (`hiFin`, Federer only; it phases in from a ball at the shoulder, 1.45 m, and is in full from 1.85 m, so lower balls are played exactly as before):
    - **The hand comes across in front of his face** and finishes by his left shoulder, a little under half a metre below the ball. It is never lower than the stroke's own height.
    - **The racket comes through level:** the brush up is taken out after contact.
    - **It finishes round his left shoulder:** the hand further round to the left, the elbow in front below it, the racket down behind the shoulder.
  - **Tried and dropped:**
    - **Keeping the hand at the ball's height** (it came down only 38 cm by the finish): the arm was raised nearly straight up and the forearm pointed up. The wrist couldn't lay the racket level, so it stood up above his head, 20–40° off its aim.
    - **Raising the elbow after contact:** it hardly rose, and the wrist hit its stop.
    - **Finishing with the hand in front of his face:** the racket couldn't point back past his head. It was pushed out of it by 12–15° and forced up over it.
  - **Measured** (the same three balls at 2.0–2.2 m, v181 → v182):
    - Hand at s 0.6: 1.54 → 1.72–1.76 m.
    - **At the finish:**
      - hand 1.35 → 1.55–1.57 m;
      - elbow above the hand (1.53–1.56 m) → below it (1.47–1.49 m);
      - racket tip 0.98–1.02 → 1.20–1.23 m: down behind the shoulder, not hanging by the hip.
    - Straight after contact the racket stands at most 36° above level (was 39–41°).
    - No push out of the head and no wrist stops.
  - **Balls at the shoulder (1.66 m):** the finish is at the same height (1.35–1.38 m). The racket is level a little sooner after contact (+9° at s 0.57–0.61, was +24–31°).
  - **Lower balls:** 1.32 and 1.40 m trace exactly as in v181. At 1.51 m the racket is at most 20° off its aim, was 24°.
  - **Not changed:** the moment of contact. The racket's fastest turn (60–75° in a frame) is there on every forehand. Letting the high-ball hold go earlier made it worse (86°), so that was dropped.
- **The two-handed backhand's way back** (`retPath`, every two-hander):
  - **What was wrong** (v175–v181):
    - After the follow-through the racket sat out beside the head for about half a second, then came down in two pushes. It was done 36–38 frames after the finish began. v173 took 23–25, but its racket stood up over the head on the way, which v175 fixed.
    - **The way back started late:** at 0.83 on the body's clock, while the follow-through had reached its finish at about 0.78, so it sat still for about 7 frames first.
    - **It started slowly:** on smoothstep, from a standstill.
    - **The springs trailed it:** they loosened from 72 to 20 as it began, and trailed the path by a tenth of a second.
    - **The elbow led on its own** (over the first 40% of the way), so the racket turned in two pushes.
    - **It fought the end of the swing:** it kept following the stroke's last stretch, still wrapping the racket back over the shoulder, while pulling it forward. The two all but cancelled.
  - **Now:**
    - It starts as the follow-through reaches its finish (`RET_S0` 0.78), from the pose reached then.
    - It takes 0.38 s (was 0.56), on a curve whose speed peaks a third of the way (`retEase`).
    - The springs follow it closely (`RET_W` 34).
    - The elbow comes round over 70% of the way (`RET_LP`).
    - Nadal's takes 0.48 s (`retD`): his racket turns furthest, about 230°.
  - **Measured** (the backhand drill on the normal body, 3 backhands each; "settled" is frames after the stroke ends until the racket turns under 2° a frame for good; "fastest turn" is in degrees a frame):

    | Player | Settled v181 | Settled v182 | Fastest turn v181 | Fastest turn v182 |
    |---|---|---|---|---|
    | Djokovic | 30–32 | 15–16 | 11.7–11.9 | 19.7–20.0 |
    | Sinner | 30–32 | 15–16 | 11.4–11.8 | 19.3–20.1 |
    | Zverev | 31–32 | 15–16 | 10.6–10.8 | 15.1–15.7 |
    | Murray | 30–32 | 14–15 | 10.0–10.5 | 14.0–14.7 |
    | Alcaraz | 32–33 | 15–16 | 8.3 | 11.9–12.3 |
    | Medvedev | 32 | 16 | 11.2 | 16.3–16.9 |
    | Shelton | 32–33 | 15–16 | 8.3–8.4 | 11.8–14.6 |
    | Fritz | 31–32 | 15–16 | 10.1–10.9 | 15.1–16.9 |
    | Kyrgios | 32–33 | 17 | 14.5–14.7 | 22.3–23.2 |
    | Nadal | 33 | 20 | 14.5–15.8 | 21.2–22.8 |

    - Djokovic and Sinner: done 20–21 frames after the finish (v181: 36–38, v173: 23–25), in one push.
    - The racket never goes over the head, for any player. v173 had it 0.23–0.30 m above the head.
    - No wrist stops (Murray had one).
    - The push out of the body is unchanged.
    - Nadal's racket is steeper than 70° for 2 frames as it comes past.
    - Much of the fastest turn is the strings rolling over (the racket turning about its handle), not the head moving. On Kyrgios's backhand the head turns only 6–8° a frame at that moment.
  - **Tried and dropped:**
    - **Turning the strings on a later curve than the racket's aim:** the racket has to roll 110–165° about its handle between the backhand finish and the stance. Timed apart from the aim, the two fell out of step: the wrist hit its stop and Nadal's racket went over his head again.
    - **A longer way back for Kyrgios:** it didn't lower his peak, which is the strings rolling over.
- **Checks:**
  - Syntax.
  - NaN scan (Medvedev, Djokovic, Shelton).
  - Smoke matches: singles and doubles.
  - Every two-hander's backhand traced against v181.
  - Federer's high forehands and Djokovic's and Sinner's backhands filmed on High.
- **Backup:** `/home/claude/tennis/index_v181.html`.

## v181: Online: a slow relay server can't hold the match up any more, and the match report says how you were connected
- **The user's report** (on v180): "i dont know what we have to do to fix it, it got 5x worse, what can we do.....? please fix it".
  - Their answers: the two players are in the same house on the same Wi-Fi; the ping number went up; not sure whether the box said Direct or Relay.
- **What was going on** (most likely):
  - Two devices on the same Wi-Fi should link directly, with a round trip of 10–20 ms. 150–330 ms means they couldn't reach each other, and the match went out to a server and back.
  - When a direct link can't be made, WebRTC goes through a TURN relay server: here PeerJS's free ones. A 2026 write-up calls them "free, shared, rate-limited" ([andrastornai.com](https://andrastornai.com/2026/06/27/peerjs-public-turn-relay/)), and PeerJS's maintainers said in 2024 that they had only ever run them on a best-effort basis ([peerjs#1182](https://www.github.com/peers/peerjs/issues/1182)). The first one listed is "eu-0".
  - The game used a WebRTC link whenever it was up, however slow, and the message relay (EMQX and HiveMQ) went quiet.
  - **v178 and v180 both put PeerJS's US server first for this player** (v178 by time zone, v180 by whichever answered first), and both times the user said it got worse. Nothing else they changed touches the route this match took.
- **Fixes:**
  - **v180's server race is gone:** the TURN order is v177's again.
  - **A link that goes through a TURN server has the message relay carry the match alongside it** (`netDualLink` send, `viaTurn`). Every update goes both ways, and the other game uses whichever copy gets there first and drops the later one, as it already did for the two relay servers.
    - A link is only taken as truly direct once the browser says so (`pairTurn`, `turnD`/`turnP` start as unknown), and it is asked again every 4 s (`turnWatch`), since the connection can move to a better route.
    - A truly direct link is used alone, as before.
  - **Updates coming both ways at once count as one route on the friend's clock** (`netArrive`, `R.mix`, route `'m'`). The friend's clock is taken afresh when the route changes (v172); without this it would have been reset every time the quicker copy switched sides.
  - **The ping box says "TURN"** when the link goes through a TURN server.
  - **The online match report has connection lines** (`netCxLines`):
    - how the games were linked, the round trip (median, and the usual worst), and how many times updates were held up for 0.4 s or more;
    - when there was no direct link, why: this device or the friend's didn't offer one (a browser setting, an extension or a school or work device), the same network but the devices couldn't reach each other (with what to try), or the two networks block one. It compares the two devices' internet addresses to tell "same network", and never shows them;
    - which way the updates got there first, and how far behind the other copies were.
    - The same lines are in the ping box's tooltip.
- **Measured** (two-screen tests, `/tmp/claude-0/net/lagtest6.py`: `DCLAG`/`DCJIT` slow the direct link, `FORCETURN=1` has it reported as a TURN link):
  - **This user's case,** a TURN link 150 ms each way (30 ms jitter) and the relay 40 ms each way (15 ms jitter), v180 → v181:
    - The friend's round trip: 340 → 122 ms.
    - The friend's own shots: drawn at 0.75× → 0.97× of their pace, crawling on 52% → 1.4% of frames.
    - The host's view of the friend's shots: rushing on 62% → 0.7% of frames. Ball jumps on the host's screen: 16 → 7.
    - 98–99% of updates came by the relay first; the TURN copies were 117 ms behind.
  - **A TURN link quicker than the relay** (40 against 120 ms): the round trip is 118 ms in both versions.
  - **Both ways equally uneven** (75 ms each way, 40 ms jitter on each): first copies split 46/54, no freezes, no clock resets.
  - **The relay stalling** (250–500 ms every 2–5 s) with a TURN link at 100 ms: held up 0 times on either screen, no freezes.
  - **Unchanged:**
    - A true direct link (30 ms): the friend's view 45 ms behind, a 34 ms round trip, the relay quiet.
    - Relay only (75 ms, 30 ms jitter): 74 ms behind, a 200 ms round trip.
- **Kept from v179–v180:** the busy guard (`NET_BUF`) and the smooth catch-up after a hiccup (`netRemBody`): neither changes the route.
- **What would fix it for good:** a direct link, which on one Wi-Fi is about 10–20 ms. If the report says "same network, but your devices couldn't reach each other": both devices on the main Wi-Fi (not a guest network), no VPN, and not a school-managed laptop. Failing that, a TURN server near them (for example Cloudflare's, which needs a free account).
- **Checks:**
  - Syntax.
  - NaN scan (Medvedev, Djokovic, Shelton).
  - Smoke matches: singles and doubles.
  - Plan scan: 0 tweeners for balls below 2.45 m.
  - The ping box and the match report filmed on both screens.
- **Backup:** `/home/claude/tennis/index_v180.html`.

## v180: Online: the nearer TURN server, and no teleporting after a hiccup
- **The user's report:** "its never that both people lag, always only one person lags fix it".
  - The one who lags is whoever joins with the code; in a random match it's also always one player.
  - What it looks like: the ball speeds up and slows down, the picture freezes then jumps, the other player teleports, and keys react late.
- **Why it's always the one who joins:**
  - The host's game plays the match. The friend's game draws the host's match as it arrives over the connection, so the whole round trip (150–330 ms in the user's games) shows up on the friend's screen.
  - The friend's game waits a little for each update, to smooth out uneven arrivals, so the other player is drawn slightly in the past.
  - The host's shots are sped up on the friend's screen, and the friend's own shots slowed down. This lets the friend hit the ball in time, and lets the hit reach the host in time.
  - When updates are held up, the friend's picture runs out and stalls, then catches up.
- **The nearer TURN server** (`netTurnRace`, run when you open Online):
  - When two networks block a direct link, the match goes through a TURN relay server, and the browser takes the first one listed whenever both work. PeerJS's European server was always first. Two players in the Americas had every message cross the Atlantic and back twice: a round trip of 300 ms or so.
  - Now each server (Europe and US) is asked for a relay address straight away, and the one that answers first, the nearer, goes first in the list.
  - If neither answers (a network that blocks them), the order stays as it was. The test connections are closed after 6 s at most.
  - This replaces v178's time-zone guess, which was rolled back in v179.
- **The other player after a hiccup** (`netRemBody`):
  - Updates held up for a third of a second or so, then arriving all at once, used to leave a gap of more than 1.5 m between where the other player was drawn and where they really were. The player then jumped there.
  - Now a gap of up to 4 m is closed quickly but smoothly, in about a fifth of a second. Only a new point, or a gap of more than 4 m, is still taken at once.
- **Measured** (two-screen tests through a local relay):
  - **With hold-ups** (100 ms each way, 30 ms jitter, updates held up for 250–500 ms every 2–5 s):
    - The host's view of the friend's player: teleports 1.0 a minute → 0; quick speed changes 2.0 → 5.0 a minute (the catch-ups); ball jumps 20 → 15.
    - The friend's view of the host's player: no jerks or teleports in either version (the friend charges the net, the host stays back); 3 freezes in both. The same code draws the host's player on the friend's screen.
  - **Ordinary links, unchanged:**
    - Direct link, 30 ms each way: the friend's view is 45 ms behind (v179: 45–49), with no freezes.
    - Relay, 75 ms each way with 30 ms jitter: 74 ms behind (v179: 74–81), with no freezes. No player jerks or teleports on either screen.
  - **TURN race** (a stand-in for the two servers, `/tmp/claude-0/net/turnrace.py`):
    - US answering first (60 ms against 190 ms): US first.
    - Europe first: unchanged.
    - Neither answers: unchanged.
    - The test connections were closed every time.
  - **The friend charging the net online** (relay 75 ms each way): against slices, 30 volleys and no tweeners (v178: 32 volleys, no tweeners). Against lobs over a player 2.5 m from the net, tweener plans still come up (13–15, v178: 16–18).
- **Can't be fixed from the game:** with the host's game playing the match, a 150–330 ms round trip always shows on the friend's screen: the host's shots come faster, their own go slower, and hold-ups freeze the picture. A direct link, or a relay nearer to both players, is what brings it down. The scoreboard says "Direct" or "Relay" next to the ping.
- **Checks:**
  - Syntax.
  - Plan scans: 0 tweeners for balls below 2.45 m of 360, and lobs over the head get 26 overheads of 28 (the same as v177 and v178).
  - NaN scan (Medvedev, Djokovic, Shelton).
  - Smoke matches: singles and doubles.
- **Backup:** `/home/claude/tennis/index_v179.html`.

## v179: v178's online changes rolled back; a busy connection skips updates instead of queueing them
- **The user's report** (on v178): "BRO THE LAG IS EVEN WORSE FIX IT!!!"
- **Rolled back to v177's connection code:**
  - the route choice (each route timed twice a second, the match switching to the quickest) and the third relay server (Eclipse, Virginia);
  - 50 updates a second on a direct link, and the friend's shorter wait (33 ms) to match;
  - updates timed by when they came in;
  - the nearer TURN server guessed from the time zone (`NET_TURN`);
  - the ping from the route pings.
- **Why v178 was likely worse on real networks** (the two-screen tests didn't show it): a 33 ms wait leaves no room for a late update; switching routes could put the match on a jittery relay; 50 updates a second can swamp a weak connection; a time-zone guess can put the farther TURN server first.
- **Kept:** v178's volley fix (a tweener only for a ball that goes over your head).
- **New: a busy connection skips updates** (`NET_BUF`, 4000 bytes, about two updates):
  - A match update isn't sent while the connection is still sending more than that. This covers the relay servers' websockets, our own direct link and PeerJS's.
  - Each update carries the whole match, so the next one replaces a skipped one. Before, a slow connection queued them all, and the friend's view fell further and further behind.
  - Set-up messages are never skipped.
- **Measured** (two-screen tests, `/tmp/claude-0/net/lagtest5.py`):
  - Direct link, 30 ms each way: the friend's view is 45–49 ms behind, with no freezes.
  - Relay, 75 ms each way with 30 ms jitter: 74–81 ms behind (v177: 80–81), with 0–1 freezes.
- **Backup:** `/home/claude/tennis/index_v178.html`.

## v178: Online: the quickest route, a truer ping, and volleys instead of tweeners
- **The user's report:** "fix multiplayer it is still laggy and the ping is bad … the lowest it was was 150 and the highest was 333, also when you come to volley in multiplayer it makes you hit a tweener for some reason even when they didn't lob you".
- **Tweeners when coming in to volley** (`computePlan`, all modes, online and against the CPU):
  - **What was wrong:**
    - A volley spot was only looked for inside 6.5 m of the net.
    - Coming in from further back, any ball that would land behind you was a "lob" if you couldn't get back behind it. But a ball can only land behind you if it reaches you in the air.
    - With a tweener planned, the strike at your racket (`crossingCheck`) is switched off, and the plan stuck for that ball. So holding the shot button played a tweener as a waist-high drive or slice went past.
    - A scan of 360 test balls (`/tmp/claude-0/net/planscan.py`) found 48 tweener plans. Every one was for a ball that passed the player between 0.2 and 1.5 m high.
  - **Now:**
    - A tweener is only planned for a ball that goes over your head: above 2.45 m as it passes you, before it bounces.
    - Any other ball you can't get back behind in time is volleyed where it reaches your racket, from mid-court as well (up to 9.6 m from the net).
    - From nearer the baseline, it is left to bounce and played as before.
  - **Measured:**
    - The 360 balls: 0 tweener plans for balls below 2.45 m (was 48). 38 became volleys at 7–9 m from the net and 10 are played after the bounce at 10–11 m. 28 balls that had a groundstroke planned behind the player at 8–9 m, and 16 half-volleys planned behind him at 7 m, are now volleys too.
    - Online, the friend charging the net against slices, through a relay 75 ms each way: 23 volleys, 11 put-aways and 1 block volley, no tweeners.
    - Lobs over a net rusher still give tweener plans as before (18–20, was 18–21).
- **The route:**
  - **What was wrong:**
    - When two networks block a direct link, the browser uses a TURN relay server, and it takes the first one listed when both work. The European one was listed first.
    - Two players in the Americas had every message cross the Atlantic and back twice: a round trip of about 300 ms.
    - The game also always used a direct link when it was up, however slow it was.
  - **Now:**
    - **The nearer TURN server goes first,** judged by the time zone (`NET_TURN`: UTC-2:30 to UTC-11 is the Americas).
    - **Each route is timed separately, twice a second** (`netDualLink`: `pingIn`, `RT`):
      - a tiny ping goes through each route (our own direct link, PeerJS's link, and each relay server) and is answered at once through the same route;
      - the match goes by whichever is quickest (`choose`). The relay has to be clearly quicker than a direct link, and a change of route needs a clear gain.
    - **A third relay server:** Eclipse's in Virginia, next to EMQX's in Oregon and HiveMQ's in Frankfurt. Updates go only through servers within 25% + 40 ms of the quickest (`relaySend`); a far-away one gets only the pings.
    - **On a truly direct link both games send 50 updates a second instead of 30** (`netSendIv`). The friend's game sizes its wait to the host's send interval (`s.iv`).
    - **Updates are timed by when they came in, not by the frame that read them.** That frame added up to 16 ms of false unevenness on both sides, and the other player was shown that much further behind.
  - **Measured** (the two-screen tests, `/tmp/claude-0/net/nettw.py` and `lagtest5.py`):
    - A direct link slowed to 120 ms each way against a relay at 40 ms each way: the match moved to the relay (round trip 83 ms against 253 ms).
    - On a direct link, the friend's view of the match is 33 ms behind (was 45–49).
    - Through a relay 75 ms each way with jitter, the friend's view is 70–75 ms behind (was 74–81). Ball and player smoothness are unchanged.
- **The ping on the scoreboard** is now the connection's own round trip on the route in use, from those pings. It used to include both games' frames and send intervals: the same relay connection read 182 ms before and 154 ms now. The tooltip shows the direct and relay times side by side.
- **Can't be fixed from the game:** two networks that block any direct link (some phone, school and work networks, or two strict home routers) still go through a relay server. It is now the quickest one, and the scoreboard says "Relay".
- **Checks:**
  - Syntax.
  - NaN scan (Medvedev, Djokovic, Shelton).
  - Smoke matches: singles and doubles.
  - Online tests: direct, relay only, relay with jitter, a slow direct link, and PeerJS present with its server unreachable.
- **Backup:** `/home/claude/tennis/index_v177.html`.

## v177: Medvedev's strokes redrawn to look like his
- **The user's report:** "bro these animatins are not medvedev fix it".
- **What was wrong:** v176's strokes were built from the right sources, but they came out in the same shapes as everyone else's. The racket stood straight up by his head while he waited, which read as Del Potro. The backhand had straight arms, a racket head as high as anyone's, and an ordinary stance. Most of what makes Medvedev look odd had been smoothed out.
- **New sources** (coaching breakdowns, text only, no photos):
  - Rick Macci: "helicopter backswings", "crosses his legs", "gangly".
  - The Tennisplayer forum on John Yandell's high-speed clips: the "longest possible moment arm with excessive extension back behind him", Del Potro's high takeback "melded with a WTA-style forehand", "massive lag in the wrist", contact close to the body, little extension.
  - Hugh Clarke: on the two-hander "both elbows are bent … he would rarely hit with a straight right arm"; a shorter swing than the forehand; the back leg acts as a brake.
  - Tennisgear: the backhand is "produced with a scooping motion".
  - Earlier sources still apply: Mouratoglou, playtennis.sg, Prodigymaker, Last Word on Sports.
- **Forehand** (`STYLE_DEFS.med.keys.fh`):
  - While he waits: the racket goes out round him flat at head height, the "helicopter". The arm is long, the elbow up level with the shoulder and the face shut. The left arm is bent across the chest, not stretched out.
  - At the top, the arm is all but straight out behind him at shoulder height, with the racket in line with it pointing at the back fence: the longest lever on tour.
  - A deep loop down his back and a big lag, then a flat slap with the arm bent.
  - After the shot, the arm wraps tight round his neck. The hand ends by his left ear with the elbow up in front of his face, and the racket hangs down his back.
  - The left arm is flung out, and the right leg swings through and crosses in front of the left.
  - Settings: a fully extended takeback (`reach` tb 0.98), a bent arm at contact (ct 0.84) and a short extension (ex 0.8). The racket is no longer stood up while he waits (`waitUp` 0.15), and the high finish uses `frontElbow` [-0.1, 0.9, 0.42]. There is a small hop (`drive` 0.04), and `hiLag` is 1.5.
- **Backhand** (`keys.bh`):
  - A very closed stance: the right foot steps right across the left, so his legs cross. Split grip.
  - A low takeback with the racket hanging below the hands, its tip down at the back fence ("five o'clock").
  - A scooping, flat swing up through the ball, with both elbows bent at contact, leaning in, the front shoulder dipped.
  - A full, high finish with the hands by his right ear. The back leg stays back as a brake instead of stepping through.
  - `bhOut` 0 (met level with the front hip).
- **Serve:** simpler and more upright.
  - Next to no knee bend (0.26 → 0.10) and hardly leaves the ground (jump 0.13 → 0.05).
  - The racket is already dropping past his leg as the ball leaves his hand.
  - He lands on the left foot (0.76 → 0.62 into the court) with the right leg kicking up behind (0.24 → 0.40).
- **Ready stance:** wider (feet 0.37 to each side, was 0.31), straighter legs (crouch 0.13 → 0.09), and leaning further forward (0.12 → 0.15).
- **Measured against v176** on the same balls, normal body, normal and low feeds:
  - **Forehand:**
    - Hand at the top of the takeback: 0.56–0.59 m behind him (was 0.47).
    - Elbow in the finish: 0.25–0.30 m above the shoulder (was 0.14–0.24).
    - Fastest racket turn through contact: 44–62 degrees a frame (v176: 42–62).
    - Wrist at its stop: 0–2 frames, all before contact. v176 had 11 after contact on one high ball.
  - **Backhand:**
    - Racket tip at the takeback: 0.57–1.18 m high (was 1.35–1.61), so the head now hangs below the hands.
    - Right elbow at contact: 106–160° (was 161–174°, all but straight).
    - Hands in the finish: 1.51–1.63 m high (was 1.41–1.54).
    - Fastest turn: 35–43 (was 39–46). Wrist at its stop: never.
  - **The way back after both strokes:** never steeper than 70°, tip never above his head, fastest turn 10.1–12.7 degrees a frame, settled in 29–32 frames, no wrist at its stop, no push out of the body.
- **Tried and dropped:**
  - Holding the racket straight up above his head while he waits (v176's look, and a first try at this version): it read as Del Potro.
  - Letting the racket drop before the toss goes up: the ball would have left a hand that was still on its way down.
  - Contact closer to the body with almost no extension: it flicked the racket round at contact (up to 99 degrees a frame on balls at chest height). Contact and the start of the follow-through are v176's.
- **Checks:**
  - Syntax.
  - NaN scan (Medvedev, Djokovic, Shelton).
  - Smoke matches: singles as Medvedev, and doubles with him as your partner.
  - Filmed on High from behind and the side (the forehand, backhand and serve, with the held takeback), next to v176 on the same balls.
  - Only Medvedev's lines differ from v176. No errors.
- **Build:** `x7/addmed.py` now carries the new keys (it can also take them from a file while tuning).
- **Backup:** `/home/claude/tennis/index_v176.html`.

## v176: Daniil Medvedev joins the roster
- **The user's request:** "add daniel medvedev, make sure his animations match him in real life, you can choose the stats and the special abilituy".
- **Sources** (coaching breakdowns and reports; text only, no photos):
  - Patrick Mouratoglou on his forehand: "his elbow goes extremely high at the level of his shoulders and his hand goes extremely far back"; contact "in front of his left knee"; after the shot the arm "twists around his neck" and the right leg comes through in front of the left.
  - playtennis.sg breakdown:
    - Forehand: semi-western grip; the left hand lets go early and the left arm stays out; open or semi-open stance; racket lag; contact taken high, so it's flat.
    - Backhand: closed stance, split grip, the racket tip at "five o'clock" in the backswing, "little to none of the racket flip", a full follow-through.
    - Serve: slides into a pinpoint stance, tossing arm fully extended, lands on the left foot.
  - Tennisplayer forum: a large backswing, contact late and close to the body, limited extension.
  - Ubitennis (ATP Finals tracking): returns from about 4–5.5 m behind the baseline against first serves (up to about 7 m), about 2.7 m against second serves.
- **Ratings:** serve 106, forehand 98, backhand 118, volley 76, slice 80, drop shot 82, movement 102.
  - Flags: `flatBh` (as Zverev), a new `flatFh` (his forehand flies a little flatter too: 0.04 m less net clearance, gravity −0.7), `retDeep: [3.6, 2.2]`, `rallyDeep: 1.2`.
- **Special ability, "Deep wall":** from 2 m or more behind the baseline:
  - his forehand and backhand both play at 118;
  - his returns of serve are never worse than GOOD (as Shelton's overheads).
  - The ★ by his name shows when it is on (`abilityActive`); there is no toast, since it goes on and off as he moves.
  - Code: `behindBase(h)` (metres behind his own baseline), in `statFor`, `abilityActive` and `doStrike`.
- **Where he stands:**
  - In singles, receiving: 3.6 m behind the baseline against a first serve, 2.2 m against a second (`setupServe`). You can step in from there.
  - The CPU playing him recovers 1.2 m deeper between shots. Doubles positions are unchanged.
- **Animations** (`STYLE_DEFS.med`, 1.98 m, long levers, a tall, upright base):
  - **Forehand:**
    - The left hand lets go early and the left arm points at the ball.
    - A huge, high takeback: the elbow up level with the shoulder, the hand far back, the racket head up and back with the face shut. A first try stood the racket straight up above his head; it now tips back behind him.
    - A deep drop and lag. Contact flat, in front of the left knee, fairly close to the body, with little extension.
    - The arm then wraps round his neck, the elbow high (`frontElbow` with a high finish), and the right leg swings through in front.
    - `hiLag` keeps the racket level in the drop on a ball at the shoulder.
  - **Backhand:**
    - Closed stance and a split grip (`gp` 0.17).
    - A long, low backswing that points the racket head at the back fence.
    - Flat through contact, a long push out along the line, then high over the right shoulder.
    - The follow-through goes round the right side with the hands still out in front. A first try pointed the racket back over the shoulder too early: the wrist was held at its stop for 6–12 frames, and it is now 0–1.
  - **Serve:** pinpoint stance, the tossing arm stretched up, a spring up from the knees, a full reach to contact, the racket across the body, landing on the front foot (`serveKeys` stance 1).
  - **Overhead:** his own (`ohKeysFor`). Volleys, slice and drop shot are the common ones.
  - **Routine at the line:** three bounces.
  - **Celebration:** muted. On the big points he conducts the crowd, both arms up and lifting; after an ordinary point, next to nothing.
- **Look** (generic face, no likeness): 1.98 m (height 1.07) and the leanest build in the game; fair skin, short dark-brown hair, next to no stubble. Green shirt with white trim, white shorts, a dark navy frame.
- **Everywhere he appears:**
  - the roster (15th, before Custom) and the saved-settings checks;
  - the doubles pool;
  - the online random-match pool;
  - the player card;
  - `RITUALS`, `CELEBS`, `LAG_EASE`, `LOOKS` and `PLAYER_INFO`.
- **Measured,** forehand and backhand drills, normal and low feeds, 3 strokes each:
  - **The way back from the finish:** never steeper than 70°, tip never above his head, fastest turn 9.6–11.1 degrees a frame, no wrist held at its stop, no push out of the body.
  - **Through the swing:**
    - No wrist held at its stop on the backhand.
    - Through the follow-through his racket is 48–72° from where the swing aims it at worst (Djokovic: 53–70°).
    - On high-ball forehands the drop is still held back by the wrist, as for the other players.
  - Receiving in a match: z 15.48 m against first serves, 14.09 m against second serves; ★ on.
- **Checks:**
  - Syntax.
  - NaN scan (Medvedev, Djokovic, Shelton).
  - Smoke matches: singles as Medvedev, and doubles with him as your partner.
  - Filmed from behind and the side on High: forehand, backhand, serve, both celebrations, the look next to Zverev.
  - The menu card at 1280×720 and 1440×900.
  - Djokovic's backhand and Sinner's forehand trace exactly as in v175.
  - No errors.
- **Backup:** `/home/claude/tennis/index_v175.html`.

## v175: Two-handed backhands come back over the shoulder, not up over the head
- **The user's report:** "fix novaks backhand, after he finishes swingng his racket makes this real weird animation, same with like alot of the characters it starts moving in a buggy motion".
- **Measured first, now on the body the game uses on High and Low graphics.** The tracer had been running on Ultra low, whose simpler hands hold the racket in line with the forearm. The normal hands hold it at an angle in the fist (about 43°), and that is where most of the wrist trouble below shows. Tools (all in `/tmp/claude-0/film/`):
  - `whip.py` with `DET=1` runs the drills on a clock that starts with the drill, so two versions get the same balls. It now also logs the swing's target and the way back's clock (`GFX=0` for the normal body).
  - `x5/an.py <trace>` per stroke:
    - frames with the racket steeper than 70°;
    - how far the tip goes above the head;
    - the fastest turn and the biggest change in turn speed;
    - how long it takes to settle;
    - how far the racket is from where the swing aims it;
    - frames with the wrist at its stop;
    - the push out of the body.
  - `x5/suite.sh` runs a set of players and strokes; `x5/cmp.py` compares two versions.
- **What was wrong:**
  - **After every two-hander's backhand, the racket stood straight up above the head.**
    - From the finish over the right shoulder (racket pointing back) to the ready stance (racket up in front), the shortest way round is straight over the top.
    - The racket's springs steered through "up", slowed to a stop there, then went on. v174's looser springs made the stop longer.
    - Result: 10–13 frames (about a fifth of a second) with the racket steeper than 70°, its tip 0.2–0.3 m above the head.
    - Djokovic, Sinner, Zverev, Murray, Fritz and Shelton; Nadal less.
  - **In the finish, the wrist was often held at its stop.** The racket rolled round the wrist, then flicked back as it came free.
    - The two-hander's elbow was pointed forward and down, almost along the line from the shoulder to the hands. By the finish the hands are right by the shoulder, so where the elbow went was all but undefined.
    - On a high ball it swung up and out level with the hands, and the forearm pointed back across the face. The hand couldn't hold the racket over the shoulder from there.
    - Fritz on a high ball: the racket swung down to waist height out to his left, then back up, at 40 degrees a frame.
    - Frames with the wrist at its stop, in 3 backhands: Murray 28, Shelton 27, Fritz 22, Nadal 19, Djokovic 14.
- **Fixes** (two-handed backhands only; forehands, one-handers and every other stroke end as before):
  - **The way back is a path of its own** (`retPath`), on its own clock: 0.56 s from the end of the follow-through.
    - The racket comes over the shoulder it finished on, out to that side of the head and a little forward, then down to the front. It never stands up over the head.
    - The hands and the body move evenly. The elbow comes round to its place early in the move.
    - The springs follow the path closely and only smooth it.
    - The swing hands over to the stance without the crossfade, which held the racket still for a few frames. If the player is running, the carry is blended in over 0.15 s.
  - **In the finish the hitting elbow hangs under the hands**: its direction goes from forward and down to down and a little forward.
  - **Kyrgios's finish goes over the shoulder** like the other two-handers'. It pointed straight back by his ear, where the wrist couldn't hold it.
  - **Del Potro's compact two-hander**, which stops round the shoulder, keeps the old way back.
- **Measured (v174 → v175),** 3 backhands each in the drill on the normal body, worst of the 3:
  - **Djokovic:**
    - Racket steeper than 70°: 12 → 0 frames. Tip above the head: 0.29 → 0 m.
    - Fastest turn: 15.8 → 11.8 degrees a frame.
    - Wrist at its stop: 14 → 0 frames. Pushed out of the body: 5.9 → 0 degrees.
  - **Sinner:** steeper than 70° 13 → 0; tip above the head 0.28 → 0 m; fastest turn 16.0 → 11.7; wrist at its stop 7 → 0; push 13.7 → 0.
  - **Zverev:** 13 → 0; 0.27 → 0 m; 16.4 → 10.6; 10 → 0; push 15.7 → 3.8.
  - **Murray:** 13 → 0; 0.26 → 0 m; 17.1 → 10.6; wrist at its stop 28 → 1.
  - **Shelton:** 8 → 0; 0.24 → 0 m; 29.2 → 8.4; 27 → 0; push 13.5 → 4.0.
  - **Fritz:** 11 → 0; 0.26 → 0 m; 40.6 → 10.6; 22 → 0; push 16.1 → 0.8.
  - **Nadal:** 4 → 0; 0.15 → 0 m; fastest turn 14.4 → 15.8; wrist at its stop 19 → 0; push 17.4 → 0.3.
  - **Kyrgios:** tip above the head 0.19 → 0 m; wrist at its stop 11 → 0; push 12.1 → 0.
  - **The CPU's style** (the custom player): fastest turn 25.3 → 15.7; tip above the head 0.18 → 0 m; push 8.4 → 0.
  - **Low feeds** (Djokovic, Sinner, Nadal, Shelton, Alcaraz): the same.
  - **Settling:** the way back now settles 32–33 frames after the stroke. v174 took 26–45, much of it a slow drift at the end.
  - **Unchanged frame for frame:** forehands, the one-handers' backhands and Del Potro's.
- **Tried and dropped:**
  - A way back round the hitting side at shoulder height (the first try at v175): the wrist couldn't hold the racket there on two-handers.
  - Turning the racket about its own line to wherever the wrist holds it most easily: it spun the racket round in the hand.
  - The hands dropping ahead of the racket, or the elbow staying where it was: the elbow swung up level with the hands and the racket hung down.
- **Checks:**
  - Syntax.
  - Smoke tests (Djokovic, Sinner). NaN scan (Djokovic, Sinner, Nadal, Shelton, Fritz, Kyrgios, custom, Alcaraz, Federer).
  - Filmed on High from behind and the side: Djokovic, Sinner, and Fritz on a high ball.
  - No errors.
- **Backup:** `/home/claude/tennis/index_v174.html`.

## v174: Nadal's and Sinner's swings no longer whip about after the ball
- **The user's report:** "both nadals forehand is like to whippy it looks buggy, and sinners forehand is weird to fi xit bro its whippy to it like makes a weird motion after the swing bro", then "and sinners backhand as well".
- **Measured first.** A new tracer (`/tmp/claude-0/film/whip.py`, with `whipan.py`, `cmpwhip.py` and `clear.py`) logs the racket and arm every frame from the swing through the way back to the ready stance. It records:
  - how far the racket turns each frame;
  - how high the hand and the racket go;
  - how hard the game pushes the racket out of the player's own head or body;
  - when the wrist is held at its limit and catches up.

  It ran in the forehand and backhand drills, with normal and low feeds, for Nadal (both finishes), Sinner, Djokovic, Alcaraz and Federer.
- **What made them whippy:**
  - **On a high ball** (shoulder high, which is common in a match), the lift that put the strings on the ball stayed on top of the swing's own rise to the finish. The arm shot straight up overhead, then whipped the racket down to the finish.
    - Sinner's hand reached 1.8–2 m.
    - Nadal's lasso put his wrist two metres up, the racket 2.7 m.
  - **After the finish, the racket swung 140–180 degrees back to the ready stance at 15–18 degrees a frame.** It was a second whip after the shot: straight up over the head on Sinner's backhand, round over the top on Nadal's lasso.
  - **Sinner's forehand stood the racket straight up halfway through the follow-through, then tipped it 92 degrees over in a tenth of the swing.** His wrap then went back over the top of his head. The game pushed it out of his head by 33–50 degrees, in jumps of up to 16 degrees a frame: a stop, then a flick.
  - **Where the wrist was asked to bend further than it can, the racket rolled round it, then caught up at up to 57 degrees a frame:**
    - Sinner on a low ball he scooped;
    - Nadal after a very high one;
    - Federer's wrap.
  - **Nadal's flat-drive finish** (round the far shoulder) was lowered a second time by the flat-shot variant. It ended round his hips, the racket level across his waist.
- **Fixes:**
  - **High balls** (every player): after the strike the hand goes on across at about the height it met the ball. It rises only as far as the finish's own height.
  - **The way back to the ready stance after a groundstroke** (every player):
    - The hand and the racket's aim move on looser springs, together.
    - The elbow, shoulders and hips keep their own pace.
  - **After the strike, the push that keeps the racket out of the body grows by at most about 6 degrees a frame.** The wrist's roll and catch-up are held to about 12 degrees a frame.
  - **Sinner's forehand:**
    - The racket comes round to the wrap in two even arcs (about 77 and 79 degrees).
    - His hand crosses to his left shoulder before the racket goes back, so the wrap passes beside his head, not over it.
  - **Nadal:**
    - The lasso is a touch lower: his hand tops out 10 cm lower, no longer up past his head like a serve.
    - His flat-drive finish ends round the shoulder again.
- **Measured (v173 → v174),** medians over 3–4 strokes per case in the drills:
  - **Sinner's forehand:**
    - Hand at the top of the follow-through: 1.79 → 1.57 m. Racket: 2.33 → 1.94 m.
    - Pushed out of his head: 33–50 degrees → never.
    - Frames turning over 20 degrees late in the swing: 7 in 4 strokes → 0. On low balls, 3 → 0.
  - **Sinner's backhand:**
    - The way back: 17.4 → 13.1 degrees a frame at its fastest (low balls: 17.6 → 12.3).
    - Hands at the top: 1.62 → 1.46 m.
  - **Nadal's lasso:**
    - Hand at the top: 2.0 → 1.8 m. Racket: 2.7 → 2.4 m.
    - The way back: 17.6 → 10.6 degrees a frame (low balls: 17.9 → 11.1).
    - No frames turning over 20 degrees late in the swing, before or after.
  - **Nadal's flat drive:**
    - Finish: hand 1.27 → 1.44 m, racket head 0.94 → 1.25 m (hips → shoulder).
    - The way back: 12.2 → 8.9 degrees a frame.
  - **The others:**
    - The way back: Djokovic's backhand 17.1 → 12.6, Alcaraz's forehand 16.3 → 10.1, his backhand 13.7 → 7.5.
    - Late flicks: Djokovic 5 → 1, Federer 9 → 0.
- **Checks:**
  - Syntax.
  - Smoke tests (Sinner, Nadal). NaN scan (Sinner, Nadal, Federer, Djokovic, Alcaraz).
  - Every stroke above traced frame by frame, and filmed from the side and from behind.
  - No errors.
- **Backup:** `/home/claude/tennis/index_v173.html`.

## v173: Alcaraz holds and swings his racket like Alcaraz
- **The user's report:** "alcraz grips the racket to low, and alcaraz racket is also angled weirdly fix it bro look at his animation in real life".
- **What was wrong (filmed first, against how he plays):**
  - **Everyone's grip was too long.** The handle was drawn a third longer than a real one, with a dark 8 cm stick above it. The hand sat at the bottom of a pole, about 20 cm below the frame. It showed most on a bright racket like his.
  - **On every two-handed backhand, the top hand sat a hand's width up the handle from the bottom one.** Its place was drawn for the old, longer handle. That includes the ready stance.
  - **His forehand, set and waiting for the ball:** the racket stood straight up in front of his face with both hands on it. The racket head was half a metre in front of his head, toward the net, and his left hand was half on the throat.
  - **Through his takeback and the drop,** his left arm was cocked straight up beside his head, bent at 80°, like a waiter's.
  - **Running to a forehand with the shot charged,** it was the same: the racket up in front of his face, both hands on it. The run showed a third of the way from the ready stance to his high takeback.
- **Fixes:**
  - **The racket:**
    - The grip is a real racket's length: room for both hands of a two-hander and no more.
    - A thin band of tape finishes it, then a short neck in the frame's colour where the throat's two arms split.
    - The head and the strings are where they were, so the racket meets the ball exactly as before.
  - **Two-handers:** the top hand sits right above the bottom one. A hand on the throat is where it was.
  - **His forehand, set:**
    - The racket is up beside and behind his right shoulder, hand about shoulder high, elbow bent under it, the head tipped back.
    - His left arm is out across at the ball. It stays out straight through the takeback and the drop and comes in as he uncoils.
  - **His forehand, running with the shot charged:**
    - He is half turned, with the racket carried at his right hip, head up and back.
    - His free hand is off the racket and pumping with his stride.
    - The full takeback builds as he sets.
  - **His drop shot** keeps its disguise, his forehand takeback. His free arm now comes in as the face opens. It used to stay out until the strike and then flick across in a few frames.
  - The rest of his forehand (the drop, contact, the wiper finish over the left shoulder), his backhand and his serve are as they were.
- **Measured (v172 → v173),** his forehand from the side, the same low feed:
  - **Set and waiting:**
    - The racket head went from 0.5 m in front of his head to 0.35 m behind it and 0.35 m above it.
    - His left hand went from half on the racket to off it. His left elbow opened from 76–95° to 120–145°, at shoulder height.
  - **Takeback and drop:** his left elbow went from 79–82° to 173–174°, almost straight, at shoulder height.
  - **Running:**
    - The racket head went from 0.3–0.4 m in front of his head, with both hands on, to 0.4–0.6 m behind it.
    - His free hand is off the racket.
- **Checks:**
  - Syntax.
  - Smoke test (Alcaraz). NaN scan (Alcaraz, Djokovic).
  - Filmed from the side and from behind:
    - his forehand: set, running to it, and running with the ball still far off;
    - his drop shot, backhand, serve and ready stance;
    - close-ups of the grip on the forehand and backhand.
  - The other players change only in their grip and two-handers' top hand.
  - No errors.
- **Backup:** `/home/claude/tennis/index_v172.html`.

## v172: online play: a direct connection far more often, and the game says when it can't get one
- **The user's report:** "some games it lags horribly some times it doesent i odnt know the issue (for multiplayer)".
- **Why it changed from match to match:**
  - **Every match has two routes between the two games:**
    - **direct** (WebRTC), the fast one;
    - **a relay**: a free public message server (MQTT) that both games log into, often far from both players. Two or three times slower, and over one connection, so a message held up holds up every one behind it.
  - **The direct route needed PeerJS's free server to introduce the two devices.** When that server was slow or down, now and then and with no sign of it, the whole match ran through the relay.
  - **The scoreboard was meant to say "relay" in those matches and never did:** it asked the wrong part of the game. So there was no telling a relay match from a direct one.
- **Measured.** A new test (`/tmp/claude-0/net/lagtest4.py <html> <relay one-way ms> <secs> <tag>`, with `broker.py`, a local stand-in for the relay) plays bot against bot through the game's real connection code. Env:
  - `BJIT` jitter; `BSTALL` hiccups;
  - `SIGDROP` holds up setting up a direct link;
  - `PEERJS=1` serves the PeerJS library, its server unreachable as when it's down;
  - `QS=&nop2p` forces the relay.

  A match through a relay 120 ms each way with occasional hiccups, as it went whenever PeerJS's server failed, over 40 s:
  - 25 stretches of the ball at under 0.7× or over 1.4× on the host's screen; 20 on the friend's.
  - The friend's shots ran over 1.3× for 16% of the time on the host's screen; the host's shots for 23% on the friend's.
- **Fixes:**
  - **The two games set up a direct link of their own, through the relay**, as soon as they find each other there. It doesn't need PeerJS's server.
    - The friend's game asks, the host's answers, and both pass on the ways they can be reached.
    - The link's channel drops a late message rather than waiting for it: every message carries the whole state.
    - Not up within 12 s, it is tried again, less often each time (up to every 30 s). If it drops during a match, the relay carries on and it is tried again.
    - PeerJS's direct link is still tried as well. Whichever is up carries the match, and the relay stays connected as a backup.
  - **The host waits up to 3 s more for a direct link being set up** before starting, rather than starting on the relay and changing over during the first point.
  - **When the route changes, the friend's game takes its clock afresh from the new route.** The relay and a direct link differ by a tenth of a second or more. Crept towards, everything was drawn too early or late for a second or two.
  - **The scoreboard says the route**: "Direct · 45 ms" or "Relay · 280 ms". A direct link that has to go through a TURN relay server, because the two networks block a direct connection, also says "Relay".
  - **A message says when a match starts on the relay, falls back to it, or gets the direct link.** It stays up 2.5–4.5 s and isn't overwritten by the quick gameplay messages.
  - **Each game tells the other how smoothly it runs** (frames per second). If either device holds under 40 fps for 3 s, a message says so once a match, since that also makes a match jumpy for both players.
- **Measured (v171 → v172):** the same match, with PeerJS's server unreachable:
  - Route: relay throughout → direct throughout (the host waited for it).
  - Stretches under 0.7× or over 1.4×: host 25 → 0, friend 20 → 0.
  - Drawn pace: host 0.99× / 1.00×, friend 0.98× / 1.04×.
  - With the direct link held up for 12 s, the match started on the relay with a message, changed to direct 11 s in on both screens, and said so.
- **What's left:**
  - **Two networks that block a direct connection between them** (some school, work and phone networks, or two very strict home routers) still play through a relay. Now the scoreboard and a message say so.
  - **Two players far apart** have a slow direct link; the scoreboard shows the round trip.
- **Checks:**
  - Syntax.
  - Smoke test (Nadal).
  - Online runs through the real connection code: direct, relay only, relay with hiccups, the direct link held up, PeerJS present with its server unreachable.
  - The simulated-connection run at 60 ms as before.
  - No errors.
- **Backup:** `/home/claude/tennis/index_v171.html`.

## v171: online play: the other player no longer jerks about, your feet don't freeze, and connection hiccups cost less
- **The user's request:** "there is to much lag in the multiplayer it got worse bro can you fix it".
- **Measured first.** A new two-screen test (`/tmp/claude-0/net/lagtest3.py <html> <one-way ms> <secs> <tag>`, env `JIT`, `BURST`, `MISS`, `DBG`) plays bot against bot. On each screen it counts what reads as lag:
  - the ball drawn slower or quicker than its own pace (frames under 0.75× or over 1.3×, and 0.12 s stretches under 0.7× or over 1.4×), freezes and jumps;
  - both players as drawn: one-frame stops, jerks (changes of speed quicker than a runner can make) and teleports;
  - frames you push a key and your own player doesn't move.
  - `BURST` adds Wi-Fi-like stalls (80–220 ms, every 1.5–3 s); `MISS` has the friend let some balls go by.
- **What had got worse since v168** (60 ms each way + 20 ms jitter unless said):
  - **On the host's screen, the friend's player jerked three to five times a second** (v168: about 16 a minute; v170: 57–275). Since v169 they are drawn from their own updates, on a clock that slows, waits and catches up with the ball as drawn, and switches between that and their stream.
  - **On the friend's screen, your own player stopped dead the moment you let go of a shot**, and your keys did nothing until the ball came: 5–15% of the frames you were pushing a key, 20–50 jerks a minute.
  - **On the friend's screen, a late picture of the host's shot made the ball flick back and forth** by up to a metre every frame near the host's racket.
  - **The first serve of a match raced to the friend at 1.5–1.6×.** Their clock started the match up to a second behind, and the pictures bunched while both games set the match up had the players shown a quarter of a second late for the first few seconds.
  - **On the host's screen, a ball the friend let go by** (a winner, one going out) **stopped at their racket for about a fifth of a second**, then went on at three quarters of its pace. On the friend's screen it stopped, or was pulled back, as it went past them.
  - **A few late strikes** (a hiccup in the connection) **had the host's shots drawn at 0.6× and the friend's at up to 1.6×** for several shots after.
  - **The friend's own serve left their racket at 0.3× for a tenth of a second.**
  - Rarely: on the host's screen the ball flew on past the friend and jumped back up to 14 m when their strike came in.
- **Fixes, the players:**
  - **The other player is followed smoothly on both screens:** no faster in a change of speed than a quick runner's steps, on a curve that keeps their speed from frame to frame. A new point, or a gap of more than 1.5 m, is taken at once.
  - **Your own player is planted, not stopped, when you let go of a shot.** They slow to a stop along the way they were running, as quickly as their own steps would. The strike sent ahead to the host is worked out with you where the plant takes you.
    - Let go up to about a quarter of a second early and it is still sent ahead (a sixth before).
- **Fixes, the friend's screen:**
  - **Waiting for a late picture, the ball stays where it was flown to.** It used to be drawn back at the picture.
  - **Flown on past the newest picture towards the host, it eases off only in the last moment before their racket.** Your own shot is no longer flown on past their racket when their pictures stall.
  - **Well short of the newest picture, the clock may catch up again.** Since v170 it was held to the pictures' pace.
  - **The start of a match:** the first 2.5 s of pictures count for no more than 110 ms of unevenness, and are then dropped. While a serve is awaited, a clock left behind is put straight onto its mark.
  - **The first few balls of a match:** how far ahead of the ball your strikes usually go starts at 60 ms, and the lead at the host's racket starts from the first few pictures. Both used to start at none.
  - **A ball that has gone by you unplayed is no longer hurried** to the back fence at the pace it came in at.
  - **Your own serve comes back over its whole flight at about 0.75×**, rather than 0.3× for a tenth of a second and 0.8× after.
  - The lead at the host's racket is taken over 6 s, with 10 ms to spare (it was 3 s and 6).
- **Fixes, the host's screen:**
  - **A ball the friend hasn't pressed for flies on by.** If a last-moment press does strike it on their screen, the flight is taken back to their strike, as for any strike that comes in after the ball has gone by.
  - **A ball gone by the friend without a stroke catches up gently.**
  - **How far behind the ball is drawn is capped at about half a round trip and a little (0.1–0.25 s).** It was up to 0.45 s. It now takes 7 in 10 of the last 12 strikes (it was 3 in 4 of the last 9), and starts from 50 ms.
    - **The pace limits are 0.72–1× for your shots** (0.6 before) **and up to 1.45× for theirs** (1.6 before).
  - **Swinging at a ball, the friend is allowed a little more reach** before the ball is let fly on past them. The host's copy of them is a moment behind them.
  - **A strike that comes in after the ball we draw has passed it takes the drawn ball back to the strike** (the step eased away). It used to stay on the new flight, already far out of their racket.
- **Measured (v170 → v171):**
  - **Jerks, at 60 ms:**
    - The friend's player on the host's screen: 57–275 a minute → 0.
    - The host's player on the friend's screen, with stalls: 12–18 → 0.
  - **Your own player (the friend), at 60 ms:**
    - Pushing a key and not moving: 4.7–15% of those frames → 0.6–1.6%.
    - Jerks: 23–51 a minute → 0.
  - **Stretches of the ball under 0.7× or over 1.4×**, at 60 ms without stalls:
    - Host: 0–27 per 100 s → 0–1.
    - Friend: 3 (the first serve) → 0.
  - **Drawn pace, medians at 60 ms:** host own shot 0.98×, friend's 1.05×; friend own 0.96×, host's 1.05×.
  - **At 25 ms:** host 0.99×/1.00×, friend 0.98×/1.03×, no stretches.
  - **A friend letting 3 in 10 balls go:** the ball stopping at their racket on the host's screen, 7–9 times in 90 s → 0.
  - **With stalls:** about the same few stretches as v170 (a stall of a fifth of a second still stops the ball for a moment somewhere), but no flicker and no jerks.
- **What's left:**
  - **At 120 ms each way and more,** each exchange still costs about a round trip (300 ms). Fast shots run up to 1.4× on the friend's screen and the host's own shots down to 0.7×.
  - **The friend's serve is drawn at about 0.75× on their screen.**
  - **A stall in the connection** still slows or stops the ball for a moment.
- **Checks:**
  - Syntax.
  - Smoke tests (Federer, Nadal) and NaN scan (Federer, Nadal).
  - Online runs at 25, 60 (with and without stalls, and with balls let go) and 120 ms: no errors.
  - Swing scan at 60 ms: phase 0.42–0.43 at every hit on both screens; strings 0.19–0.40 m from the ball at their closest, as in v170.
- **Backup:** `/home/claude/tennis/index_v170.html`.

## v170: online play: less of the friend's slow-down and speed-up
- **The user's request:** "OK DO WHATS NEXT" (after v169: cut what each exchange still costs on the friend's screen).
- **What was left (v169):** on the friend's screen, the ball had to meet the host's racket exactly as the host's player was shown. That picture is drawn a moment behind the host's game (the delay that smooths uneven arrivals: about 60–90 ms). Every flight still ran that much quick to the friend and slow away from them, even on a fast connection.
- **Fixes:**
  - **The host sends a picture the moment it strikes the ball**, as well as every 32 ms. Waiting for the next regular one cost the friend up to 32 ms more.
  - **On the friend's screen, the host's player is drawn on the ball's clock** from just before their racket reaches the ball until just after their strike, and through their serve. Elsewhere it is drawn with the rest of the picture.
    - Their swing and the ball meet wherever the two are.
    - The ball can now meet their racket as far ahead of the rest of the picture as nine in ten pictures arrive (about 35–50 ms). It is never so far ahead that the picture of their strike can't be in.
    - It moves on from the newest picture smoothly. Those arrive in steps, and drawn straight from them their player stood still between steps.
  - **The host's hits and the ball's sounds play as the drawn ball reaches them.** They used to come with the picture, a moment behind.
  - **The ball is flown on past the newest picture until it nears the host's contact plane.** The plane is placed where the host is by then, from the newest picture run on at their speed; it used to stop flying 1.2 m out.
  - **Near the newest picture the ball eases off instead of stopping dead.** A picture a moment late used to freeze the ball at the host's racket for up to 50 ms.
- **Measured.** This is how far each flight puts the ball behind (+) or ahead (−) of the game's own, median per flight, v169 → v170:
  - **25 ms + 8 ms jitter:**
    - Friend: own shot +59 → +24 ms; host's shot −65 → −29 ms.
    - Host: own shot +10 → +12 ms; friend's shot −21 → −20 ms.
  - **60 ms + 20 ms jitter:**
    - Friend: own shot +87 → +49 ms; host's shot −84 → −49 ms.
    - Host: own shot +58 → +48 ms; friend's shot −60 → −47 ms.
    - Drawn speed against true speed (medians), friend: the host's shot 1.03×, their own 0.90–0.93×. Host: own 0.98×.
  - **120 ms + 40 ms jitter:**
    - Friend: own shot +164 → +152 ms; host's shot −160 → −148 ms.
    - Host: own shot +172 → +151 ms; friend's shot −202 → −188 ms.
  - **Swings** (60 and 120 ms): on the friend's screen, the host's player is at phase 0.43–0.44 at their hits, strings 0.34–0.36 m from the ball at their closest. That is as in v169 and as against the CPU.
  - No freezes; the ball waited for a late picture on 0 frames in 45 s at 60 ms (10 before the soft approach).
- **What's left:**
  - **At 120 ms and more** each exchange still costs about 0.15 s on each screen. That's what a 300 ms round trip costs.
  - **A ball the friend lets go by**, which the host holds at their racket for a moment, can still jump on the friend's screen.
- **Checks:**
  - Syntax.
  - Smoke test (Nadal).
  - Online runs at 25, 60 and 120 ms, and a many-point run with misses and both players serving: no errors, no freezes.
- **Backup:** `/home/claude/tennis/index_v169.html`.

## v169: online play: the friend's swing meets the ball, their serve and takeback fixed, the ball much nearer true pace
- **The user's request:** "Can you keep fixing the multiplayer it still seems slow and not up to highest quality, or quality like when u play aganist cpu also animations break in multiplayer please keep fixing it".
- **Measured first.** A new two-screen test (`/tmp/claude-0/net/animnet.py <html> <one-way ms> <secs> <tag> [solo]`, env `JIT`; report `animrep.py`) plays bot against bot over a simulated connection, or one bot against the CPU for comparison. Every frame, for both players on both screens, it runs v168's swing checks (racket turning, strings flipping, racket-head jerks, phase jumps, stalls). It also records, at every hit as drawn, how far the strings are from the ball and how far through the swing the player is, and where the ball was struck relative to the striker's body.
- **What was wrong (v168, 60 ms each way + 20 ms jitter):**
  - **On the host's screen, the friend swung too early.** Their swing was the host's own copy, timed on the game's ball, which runs ahead of the drawn ball by what the connection costs. Their racket reached the ball, waited, then swung on through while the ball was still metres short.
    - As the drawn ball came off their racket, their swing was already well into the follow-through: phase 0.67 against 0.42 at contact.
    - The strings came no closer than 0.76 m to the ball. Against the CPU it is 0.2–0.3 m.
  - **On the host's screen, every hit (the host's and the friend's) was smoothed like a correction:** the ball ran on into the racket and was pulled back out.
  - **The friend's hit sound came up to a fifth of a second early on the host's screen**, and the ball was drawn leaving the strings while it was still metres away.
  - **The friend's own serve didn't move on their own screen.** The host's pictures overwrote their serve motion on the first frame. The toss went up from a player standing still, and the whole serve was played in the tenth of a second after they struck it.
  - **The friend's takeback flickered between forehand and backhand** several times a second, starting again from the beginning each time. The host's copy of their plan for the ball, which carries no forehand-or-backhand choice, overwrote their own every frame.
  - **The friend struck the ball late on their own screen.** Their strike was checked once a frame, so the ball had gone on up to half a metre or more past their contact point.
    - It was struck a third of a metre in front of them (median; as little as 5 cm) instead of 0.6 m, behind their racket.
  - **The friend never played a tweener:** the check for it never ran on their screen.
  - **On the friend's screen, the host's player stalled at the end of every swing** until the next picture came in.
  - **The ball's pace:** each exchange cost the host's screen about 0.1 s of slowing and catching up, and the friend's about 0.15 s.
- **Fixes, the friend's swing on the host's screen:**
  - **The friend sends their own swing** with every update (about 30 a second): how far through it they are, the match time it belongs to, and their own plan for the ball.
  - **The host draws them with it.** It is played back as their position is, a little behind, by how unevenly updates arrive.
    - From a moment before the ball reaches them until a moment after they strike it, it is locked to the match time of the ball as the host draws it.
    - Their body (where they were on their track then), their swing and the spot they planned stay together.
  - **When the drawn ball is ahead of their stream** (now usual, see below), their racket is brought round from their newest picture. The takeback and forward swing are paced to the ball's arrival, at the moment they struck it once that is in, then on through the strike until the stream catches up.
    - Steps between the two are eased out over a few frames.
    - Holding their newest picture still until the next one came in had turned the swing round in steps.
  - **The friend's hit is seen and heard on the host's screen** when the drawn ball reaches their racket. Bounces now play when the drawn ball reaches them, not after a fixed delay.
  - **The players are drawn against the ball as drawn** on the host: where it is, whether it is coming to them, when it arrives.
  - **No hit is smoothed on the host's screen** any more, the host's or the friend's.
- **Fixes, the friend's own screen:**
  - **Their serve motion is theirs from the press.**
  - **Their plan for the ball is their own,** worked out against their ball and their position, so the takeback no longer flickers.
    - Their plans are timed on the clock their ball runs on. A tweener's or an overhead's timing used to run early by the gap.
  - **Their strike is made where the ball crosses their contact plane between frames,** as against the CPU: 0.6 m in front.
  - **Tweeners are struck** on their screen.
  - **A swing by the host's player runs on at its own pace** to its end, or until the next one starts.
- **Fixes, the ball's pace:**
  - **The friend's strike goes to the host the moment they let go.** The ball's flight to their racket is already known: nothing but their swing changes it.
    - The strike is worked out then, without being made. It is played on their screen when the ball reaches their contact plane, just as it would have been.
    - From letting go until then they are set: their feet stay put, so the ball is struck where it was worked out.
    - Let go more than about a sixth of a second early, or hold through the ball, and the strike is made at the plane as before.
    - The host has it about a tenth of a second sooner, so its own shots no longer have to be drawn slowed to make room for it.
  - **Half of the time gained goes back to the friend's screen.** Their ball runs that much less quick to them and less slow away, so the two screens still share what the connection costs.
  - **The host told the friend about their own strike twice:** once as it came in and again as it was played. Their screen played it twice: a second hit sound, and the ball drawn back towards their racket for a frame. Now it tells them once.
- **Measured, animation** (60 ms + 20 ms jitter, v168 → v169; a match against the CPU for comparison: phase 0.42–0.44 at the hit, strings 0.21–0.31 m from the ball at their closest):
  - **The friend's swing on the host's screen:**
    - Phase at the hit: 0.67 → 0.43.
    - Strings to ball at their closest: 0.76 m → 0.20 m.
  - **The friend's own player:**
    - Ball struck in front of the body: 0.33 m (as little as 5 cm) → 0.57–0.60 m. Against the CPU: 0.58 m.
    - Serve: 27 phase jumps a 2.5-minute run → none.
    - Takeback flips: about every few frames → 1 in 280 takeback frames.
  - **The host's player on the friend's screen:** end-of-swing stalls 13 → about 1 a run. The serve's pause at the trophy position is still there, as against the CPU.
  - The same at 25 ms and 120 ms: phase 0.42–0.44 at every hit on both screens.
- **Measured, the ball's pace.** This is how far each flight puts the ball behind (+) or ahead (−) of the game's own, median per flight; the friend's bot now plays the way a person would, so the rallies differ.
  - **60 ms + 20 ms jitter (v168 → v169):**
    - Host: own shot +99 → +58 ms; friend's shot −127 → −60 ms.
    - Friend: own shot +146 → +87 ms; host's shot −148 → −84 ms.
    - Drawn speed against true speed (medians): host own 0.90–0.91× → 0.98×; friend's view of the host's shot 1.17× → 1.05×.
  - **120 ms + 40 ms jitter (v167 → v169):**
    - Host: own shot +262 → +172 ms; friend's shot −296 → −202 ms.
    - Friend: own shot +197 → +164 ms; host's shot −186 → −160 ms.
  - **25 ms + 8 ms jitter (v167 → v169):**
    - Host: own shot +53 → +10 ms; friend's shot −94 → −21 ms.
    - Friend: own shot +85 → +59 ms; host's shot −85 → −65 ms.
  - No freezes at any of them.
- **What's left:**
  - **The friend still sees each exchange cost about the host's picture delay** (60–90 ms), even at low latency.
  - **At 120 ms and more,** releasing a tenth of a second ahead no longer covers the trip, so the host still slows its shots a little.
  - **One correction of the friend's ball** (3.5 m, eased) turned up in about ten minutes of testing.
- **Checks:**
  - Syntax.
  - NaN scan: Federer, Nadal, Djokovic, Alcaraz, Sinner.
  - Smoke tests (Federer, Nadal) and High graphics smoke (Djokovic).
  - Online runs at 25, 60 and 120 ms, and a many-point run with misses and both players serving: no errors, no freezes.
- **Backup:** `/home/claude/tennis/index_v168_pre_mp.html`.

## v168: buggy swings fixed: racket flips, the smash snap, the racket through the body
- **The user's request:** "bro somme of these e swing animations are buggy fix them".
- **Measured first.** A new scan (`/tmp/claude-0/swing/scan.py <html> <out.json> <players...>`, env `PSECS`, `MSECS`) runs every player through the practice drills and a match against the CPU on a fast clock. Every frame, for both players, it logs:
  - how far the racket turns and its strings rotate in a frame;
  - how fast the racket head and hand move;
  - any part of the racket inside the torso or the head;
  - the elbow's bend direction flipping;
  - the free hand inside the body.

  `rep.py` and `cmp2.py` rank the results per player and stroke. `probe.py` / `probe2.py` log one stroke frame by frame. `/tmp/claude-0/film/strip.py` films every frame of a stroke (env `WHO=1` for the opponent, `PREP=1` for the takeback).
- **What was wrong (v167):**
  - **The strings spun round in a frame.** A swing aims the racket and its face separately, and the face was never kept square to the racket. Many touches tilt the racket's aim without turning the face (the "stand the racket up" while waiting, the high-ball lag, lob and low-volley set-ups), so the two could end up 150–170° apart. "Across the racket" was then all but undefined.
    - The CPU opponent's forehand takeback flipped its face 130–160° in a frame, about 350 times in a 3-minute match.
    - Its backhand flipped about 250 times.
  - **Every smash snapped.** The racket drop asks the racket to point straight down while the forearm points up, a 135–170° bend no wrist can make. The wrist limit picked which side to give way on afresh each frame, so the racket jumped from one side of the forearm to the other (~150° in one frame). It then hung down in front of the body, through the torso. The same thing happened in some backhand and serve finishes.
  - **The racket went through the body and the head.** Between strokes the racket's aim is blended straight from pose to pose: the ready position (racket up in front) into a takeback, a finish back to ready. With the hands by the body, the head swept through the chest or the face.
    - The worst cases: Fritz, Sinner, Murray, Wawrinka, Shelton and Zverev forehand takebacks; Alcaraz, Sampras, Fritz and Nadal through the head.
  - **Pinned at its limit, the hand rolled round the wrist:** half a turn in a few frames (the CPU's forehand takeback, wrapped finishes).
- **Fixes**, all in the shared animation code, so every player gets them:
  - **The face is kept square to the racket:** in the swing's target and again after the springs. Where the two line up, it holds the way it faced and turns on slowly.
  - **The strings turn about the racket at a sane rate:** freely while their aim is clear, barely while it isn't.
  - **The wrist gives way the way it was already going.** Asked for a bend it can't make, the hand rolls round the wrist only so fast: the further past the limit, the slower.
    - Back within reach, it makes up what it is still behind quickly but smoothly. A first try switched straight back, and the CPU's serve flicked round in its follow-through.
    - It is freer for the few frames through contact, where the racket really does whip round.
  - **The racket never goes through its own player.** After the arm is placed, whatever of the racket would be inside the torso or the head is turned out round it, by as much as it would be in. The push is kept from frame to frame, eases off, and is topped up only as much as needed.
    - The push fades away as the hand comes right against the body; a first try switched it off at a set distance, and the racket snapped back into the chest.
    - The racket's throat gets a slimmer clearance than its head.
- **The smash now** loops smoothly behind the head and up to the ball. It used to snap from the trophy straight down in front of the body. Its poses are unchanged: a deeper "back-scratch" drop was tried and dropped, because the arm doesn't get there from these keyframes.
- **Measured.** Every player, practice drills and a 3-minute match each (~380,000 frames, both players), the same scan on v167 and v168:
  - Strings flipping 90°+ in a frame: 941 → 29 (the CPU opponent 715 → 15).
  - Racket turning 90°+ in a frame: 318 → 45. What's left is mostly the CPU serve's whip from the racket drop up to the ball, which was there before.
  - Smash racket turns of 40°+ a frame: 347 → 42 (the worst from ~150° to ~60°).
  - Racket 8 cm+ inside the head: 227 → 46.
  - Racket 8 cm+ inside the body: 557 → 162. What's left is takeback starts with the hands right against the belly.
  - Big jerks of the racket head (its speed changing by 30 m/s+ in a frame): 1543 → 676 (the smash 438 → 67, forehand takebacks 273 → 4).
  - The push that keeps the racket out of the body carries over from frame to frame and eases off. Worked out afresh each frame, it jumped about (30, 19, 8, 15 degrees on four frames through the CPU's forehand finish) and the racket juddered.
- **Filmed before and after:**
  - **The CPU's forehand finish** now wraps up over and behind the head. It used to go through the head and lie across the neck.
  - **The smash** loops behind the head and up to the ball. It used to snap straight down in front of the body.
  - **Sinner's takeback** passes out by the right shoulder instead of across the face.
- **Unchanged:** Federer's forehand and Djokovic's two-handed backhand match frame for frame.
- **Checks:**
  - NaN scan: all 13 players.
  - Smoke tests (Federer, Nadal) and High graphics (Djokovic).
  - An online run: no errors, no freezes.
- **Backup:** `/home/claude/tennis/index_v167_pre_swing.html`.

## v167: online play: no more ball braking after a hit, no more stops at the friend's racket
- **The user's request:** "bro fix the multiplayer their is lag like when I hit a ball my it like slows down, and then same on my friends part just fix the wierd slowness/lag in multiplayer".
- **Measured first.** A new two-screen test (`/tmp/claude-0/net/lagtest2.py <html> <one-way ms> <secs> <tag>`, env `JIT`, `MISS`) plays bot against bot over a simulated connection. It measures how fast the ball is drawn compared with how fast it really flies, split by whose shot it is and which half it's on. It also counts freezes, jumps and the host's waits at the friend's racket.
- **What was wrong (v166, 60 ms each way + 20 ms jitter):**
  - **The friend's clock never caught up.** It aimed to have the ball a whole round trip and more ahead by the time it reached them, starting from that far behind. So:
    - The opponent's shot raced over the far half (median 1.75×, up to 1.9×).
    - Their own shot left the racket fast (up to 1.7×), then braked to 0.6–0.8× over the net.
    - Even so, every strike was about 0.19 s short of that target, so each one reached the host about 0.2 s late.
  - **The host slowed its own shots on the far half only** to cover those late strikes. The ball sat at the 0.5× floor there most of the time.
  - **The host stopped the ball where its copy of the friend met it**, but on their own screen the friend had met it a moment earlier or later. The ball crawled into the racket, waited, then hopped up to about a metre when the strike landed.
  - **A lob the friend was running back under was stopped again and again:** four waits of half a second in mid-air for one ball.
  - **On the friend's screen, the opponent's strike was eased away like a correction**, so the ball ran on into their racket and was pulled back out, every shot.
- **Fixes:**
  - **The friend's clock:**
    - The ball now meets their racket about level with the host's game, not a round trip ahead. Their strike reaches the host a one-way trip late, which the host covers.
    - The cost of the connection (about a round trip per exchange) is now split about evenly between the two screens. It used to fall almost all on the friend.
    - Each flight runs at one steady pace from racket to racket: a touch slow for your own shot, a touch quick for the opponent's. The pace changes only on a strike, where the ball changes speed anyway, so nothing brakes or surges in mid-air.
    - The last quarter-second before your racket keeps the pace the ball came in at.
  - **The host's ball:**
    - The slowing is spread evenly over the whole flight to the friend, and the catch-up evenly over the flight back. It used to be all on the far half.
    - The host's lateness margin now comes from three-in-four of the friend's recent strikes, so one very late strike no longer slows the next few shots right down.
    - It keeps its pace until it reaches the friend's stroke.
    - When a point ends, the drawn ball catches up gently instead of jumping.
  - **The friend's strike:**
    - The recorded flight is carried on, or taken back, to where they actually struck the ball and eased onto it, so the ball runs straight into their stroke.
    - The host waits only for a ball the friend can reach, and only once per shot.
    - A strike that comes in after the ball has gone by is played from the moment it was made.
    - If the friend met the ball later than the host's copy of them did, the ball flies on to them instead of standing still.
  - **The opponent's hit on the friend's screen:** no longer smoothed like a correction, so no rubber band.
  - **The friend's serve:** timed from when the host actually began its copy of the toss, read from the host's pictures.
    - Testing found that the new clock had put it about 60 ms out. A fast serve then flew on into the back fence on the friend's screen while the host had it coming back (a 39 m jump).
- **Measured** (v166 → v167). "Own" is your shot on your screen; "opp" is theirs.
  - **60 ms + 20 ms jitter:**
    - **Host:**
      - Own far half: 0.59× (median 0.50) → 0.89× (median 0.91).
      - Own near half: 0.95× → 0.85×.
      - Opp far half: 1.25× (p95 1.6) → 1.11×.
    - **Friend:**
      - Own near half: 1.14× (p95 1.71) → 0.91×.
      - Own far half: 0.76× → 0.91×.
      - Opp far half: 1.52× (median 1.75) → 1.19×.
      - Opp near half: 1.06× → 1.26× (median 1.17).
    - **Other:**
      - Host freezes: 1 → 0.
      - Jumps: host 13 → 2, friend 25 → 5. What's left are the serve's first frame and the opponent's hit.
      - Longest host wait: 367 ms → 233 ms.
      - Friend's strike vs. target: 180–200 ms short → within ±22 ms.
  - **25 ms + 8 ms jitter:**
    - Host own far half: 0.77× (p5 0.5) → about 0.9×.
    - Friend opp far half: 1.58× (median 1.78) → about 1.12×.
    - Friend jumps: 21 → 4.
  - **120 ms + 40 ms jitter:**
    - Host freeze: 533 ms → none.
    - Longest wait: 750 ms → 250 ms.
    - Friend jumps: 31 (up to 6.6 m) → 9 (up to 1.5 m).
    - Host own ~0.70–0.77× and friend opp ~1.3–1.4× steady. That's what a ~300 ms round trip costs on a fast shot.
- **What's left:**
  - Each exchange still costs about a round trip, so on a slower connection shots run a little slow on your own screen and a little quick on the other.
  - The friend's own serve is a steady ~0.75× on their screen, because the host times the serve.
  - Short volley exchanges at high latency see larger, but steady, speed changes.
- **Checks:**
  - Syntax.
  - Single-player smoke tests (Federer, Nadal) and High graphics smoke (Djokovic).
  - Online runs at 25, 60 and 120 ms, and a many-points run with both players serving: no errors.
- **Backup:** `/home/claude/tennis/index_v166_pre_net.html`.

## v166: Federer's forehand: racket lower, grip higher up the handle
- **The user's request:** "Federer's forehand is gripped weirdly, like his hand is gripped so low on the racket, and the racket goes too high. Fix it to look like Federer."
- **The ball:** the user also reported it invisible, then said "i can see the ball now just fix the federer issues".
  - It could not be reproduced: matches in High, Low and Ultra low, practice, the night courts and the Federer vs Nadal epic all drew it. The ball code had not changed since v104.
  - A safety check was drafted and not shipped, because the user asked to fix only Federer. It drew the ball alone at the start of each match, read the pixels back, and switched to a simpler material if the ball wasn't there. Nothing about the ball changed in this version.
- **What was wrong (v165):**
  - In the wait and the takeback the racket stood almost straight up out of the fist like a torch. The head sat 1.75–1.9 m up and the tip above his head.
  - The hand sat at the very bottom of a long handle. The racket's grip point is 6–7 cm from the butt with 16 cm of handle above it, so a lot of white grip showed above the fist.
  - After contact the racket went up vertical over his head before coming across.
- **Fixes:**
  - **Grip:** Federer holds the racket 3 cm further up the handle. A new style setting, `choke`, slides the racket back through the fist toward its butt, so less handle shows and the head sits that much closer to the hand. The contact pass still lines the strings up with the ball.
  - **Wait and unit turn:**
    - The racket is tilted about 45° toward the net and out, not stood up.
    - The face is shut toward the court.
    - The hand is at chest height (1.20 m, was 1.26).
  - **Takeback:**
    - The racket leans out and back at about 45° (it was nearly vertical), with the hand at shoulder height (1.28 m, was 1.36).
    - The loop is the same from there on: tips back, pat the dog, slot, lag, contact.
  - **Follow-through:**
    - After contact the racket goes out through the ball (tip 26° up, was 34°).
    - The wiper comes across at head height (hand 1.22 m, was 1.28).
    - It finishes over the left shoulder a few centimetres lower (hand 1.42–1.44 m, was 1.47–1.5).
- **Measured:** racket head heights, shadow swing in the lab:
  - Wait: 1.52 m (was 1.74).
  - Takeback: 1.62–1.68 m (was 1.85–1.89).
  - Wiper: 1.48–1.52 m (was 1.67–1.78).
- **Checks:** NaN scan for Federer; match smoke test; same-ball before/after film from behind and from the side (`/tmp/claude-0/fedfh/federer_forehand_v166.png`).
- **Backup:** `/home/claude/tennis/index_v165.html`.

## v165: Federer's forehand rebuilt: racket up behind the shoulder, a real loop, no hanging racket
- **The user's request:** "work on federers forheand as pretty as possible". This replaces the earlier rule to leave Federer's forehand alone. The v155 rework the user turned down (`index_v155.html`) was looked at and not reused.
- **Filmed first.** Two new tools:
  - **Shadow-swing lab** (`/tmp/claude-0/fedfh/tools/lab.py`): runs the footwork drill with no ball, holds the takeback, then swings at nothing (env `LABRATE`). It films from behind, the side and the front, and logs the racket direction the swing asked for next to the one the arm produced.
  - **In-game film** (`/tmp/claude-0/film/film7.py`): adds the real game camera, a closer camera behind, the asked/actual racket and the free hand's grip. Fixed feeds (`FEEDS` plus `PATCHJSON=/tmp/claude-0/fedfh/det/patch2.json`) give before and after the same balls.
- **What was wrong in v164:**
  - **Waiting for the ball:** the racket stood straight up in front of his face with the left hand still on the throat, like a raised sword.
  - **Takeback:** the takeback reach locked the arm straight (90% of its length), so the racket pointed straight out to the side at chest height. From behind, both arms stuck out to the right like wings.
  - **The loop:** the racket hung straight down by the hip with the strings to the net, then flipped up into contact.
    - Measured cause: the hand ran ahead of the elbow while the racket was meant to point back. The wrist can't lay back that far, so the racket was forced to hang down.
    - Through the takeback and loop the racket was 25–30° off the direction the swing gave it.
  - **High balls:** with the hand raised to a ball at the shoulder, the forearm points up and a tip aimed back and down was out of reach. The racket swung straight up over the hand and back in a frame: up to 100–160° of turn in one frame on balls above 1.8 m, the head moving 1.2 m.
- **The new forehand** (as in the coaching breakdowns):
  - **Unit turn and wait:**
    - The racket is up behind the right shoulder, tip tilted toward the net, face shut, elbow bent and down.
    - The left hand lets go and the left arm points straight across at the ball.
    - The waiting "stand the racket up" lift is cut to 30% for his forehand only (`waitUp` can now be set per stroke).
  - **Takeback:**
    - The elbow stays bent: takeback reach 0.62 for the forehand only (`tbFh`). His slice, drop shot and volleys keep 0.9.
    - The arm goes back and the racket tips over behind him.
  - **"Pat the dog":** the racket comes down behind him with the face to the court.
  - **The slot:**
    - The racket drops below the hand, pointing back at the fence, with the elbow leading. The elbow directions are set in the chest's frame, forward of the body.
    - It then whips round the hand into contact.
    - The lag key's ease toward contact drops from 30% to 12%.
  - **High balls:** the racket is kept level behind him in the slot on a ball at the shoulder (`hiLag`, his forehand only).
  - **Unchanged:** contact, extension, wiper and the finish over the left shoulder with the left hand catching the throat.
  - **Measured** in-game, same balls before and after, per frame at 60 fps:
    - **Ball at 2.0 m:** the biggest racket turn in a frame through the drop went from 162° to 27°. The head's biggest move in a frame went from 1.24 m to 0.51 m.
    - **Ball at 1.3 m:** the biggest turn in a frame through the drop went from 36–44° to 16–17°. The whip into contact stays at 42–54° a frame.
    - **Racket direction:** through the takeback and loop it is now within 2–12° of the swing (was 25–30° off). The last two or three frames before contact are still held back by the wrist.
- **Tried and dropped:** turning the racket face about its own axis to give the wrist more room (no gain).
- **Checks:**
  - NaN scan: all 13 players.
  - Smoke tests (Federer, Djokovic).
  - High smoke: chain on, no errors.
  - Federer's backhand, slice, drop shot and volleys are untouched.
- **Before/after image:** `/tmp/claude-0/fedfh/federer_forehand_before_after.png`.
- **Backup:** `/home/claude/tennis/index_v164_pre_fedfh.html`.

## v164: Inside-out forehands and backhands fixed; volleys set to the ball and punched; more graphics
- **The user's request:** "Can u keep improving the graphics and fix inside out shots looking weird like the animation, if i hit a inside out forehand it will either hit a backhand or the animation will look really weird same with an inside out backhand, i want the graphics to be as good as some of those top tennis games, also the volley animations are really bad and look weird".
- **Inside-out shots: reproduced first.** New harness `/tmp/claude-0/io/io.py` runs practice backhand-side feeds (or forehand-side feeds) with a bot that runs round the ball and aims crosscourt. It logs every frame (plan wing, stroke kind and phase, assist, lateral offset), every strike (kind, wing switched at the strike), and films from behind and the side.
  - **Before:** with the shot button held early, 2 of 7 inside-out forehands came out as backhands, and 3 of 7 inside-out backhands as forehands. Some strikes switched wing at contact (a backhand takeback swung as a forehand).
- **Causes:**
  - For a human player the side (forehand or backhand) came from the plan, judged from where they stood at that instant. With hysteresis, it stayed a backhand until they were past the ball.
  - Holding the shot button within 1.4 m of that spot made the assist take over: it slid the player back to the backhand spot (or the forehand one) whatever the stick did, and planted them there.
  - The takeback couldn't change wing in the last 0.45 s.
  - Running round the backhand at speed also triggered the running finishes meant for chasing a ball down (reverse forehand, Sampras's finish, the hop-step).
  - A lob that was an overhead from the planned spot was prepared as an overhead while the player stood back and volleyed it.
- **Fixes:**
  - The side is judged from where you will come to rest. Your current run is carried to a stop (v|v|/2a at 24 m/s²), so running round the ball is a forehand (or backhand) once you can't stop short of its line.
  - The assist no longer overrules the stick:
    - Steering away from its spot before you're set, you go where you steer.
    - At or past the spot and still pushing across the ball's line, with time to get round, it lets you go. It then helps you to the other wing's spot.
  - The takeback can change wing until 0.3 s before contact. The forward swing starts at 0.26.
  - Running finishes and the run-in open stance use only the speed toward the side the ball is struck on (`a.runSide`).
  - For you, an overhead is prepared only if the ball will cross your contact plane above about 1.6 m (1.45–1.75 m with hysteresis).
- **After:** 9 of 9 inside-out forehands and 9 of 9 inside-out backhands, with no wing switches at the strike. Ordinary backhands (8/8), Nadal's forehands (7/7) and balls at the body behave as before.
- **Volleys: filmed first** (Djokovic, Federer, Alcaraz, Shelton, Nadal, Sampras):
  - The racket was always set up high beside the head, the head about 1.75 m up, whatever was coming.
  - Just before contact it chopped down half a metre to a ball at the waist.
  - It then swung back up through the finish.
- **Volley fixes:**
  - The racket is set at the ball's height from the takeback on. The height correction is 0.85 in the set-up, then 1 at contact, held through the punch to s 0.72, then let go. It used to be 0.22 until the forward swing.
  - Low volleys bend the knees (up to 0.17) and open the face, with the racket head toward level and the hand a touch higher so the strings stay on the ball.
  - The punch is short and stays at the ball's height.
  - **Measured:** set position 0.93–1.0 m (was 1.21–1.27), racket head 1.44–1.5 m (was 1.72–1.77). The finish stays at the ball (head 1.11–1.18 m, was rising to 1.5 m).
- **Graphics (High):**
  - **Players' clothes:** soft folds in shirts and shorts. Two layers of smooth noise on the body's rest pose (creases hanging down, gathered round the waist), applied as a bump on top of the fabric weave, so they stay on the cloth as the body moves.
  - **Skin:** a touch more sheen.
  - **Light off the court:** the light coming up off the court takes the court's colour (blue on hard courts, red-brown on clay, green on grass).
  - **Menu depth of field:** on retina screens the background blur is now as strong as on ordinary ones. It uses one more halving at over 1000 px tall.
  - **Menu rim light:** the player is lit from behind a little more (rim ×1.9), so they stand out from the stands.
- **Checks:**
  - NaN scan: all 13 players in every drill.
  - Smoke tests.
  - High smoke with surfaces and venues switched mid-match: no errors, chain on.
  - Volleys filmed for six players.
- **Backup:** `/home/claude/tennis/index_v163_pre_io.html`.

## v163: High graphics, much better: a packed crowd, a post-processing chain, crisper light
- **The user's request:** "now improve the graphics of the game massively for high graphic mode i want it to be so much beter, dont add any trails and whatnot to the balls or outlines to the balls, leave that aone for now". The ball is untouched. Low and Ultra low are unchanged.
- **Measured first:** a new screenshot harness (`/tmp/claude-0/gfx/gshot.py`) films a real match in High from the broadcast camera and from close, wide, head, net and sky cameras, on every court and venue (env `SURF`, `VENUE`, `DSF=2` for retina). It also exposes test hooks `window.__post`, `window.__crowdHD`, `window.__nightLook(surface, venue)` and `window.__netShadow`. The old High looked clean but flat: a painted wallpaper crowd, ambient-heavy lighting with faint shadows, no contact shading, a flat sky.
- **Post-processing chain** (`POST`, High only, when the browser has WebGL 2 with float render targets; otherwise the old path, with its CSS vignette):
  - The scene renders exactly as before (each sample tone-mapped and graded by its own shaders), but into a 4x-multisampled target with a depth texture. A 4K frame uses 2x.
  - An HDR version was tried first and dropped. Sun glints in the environment map reached 7,900× white and bloomed into halos round the players. Blending in linear light also made the court's scuff and wear decals 2–3 times stronger.
  - **Ambient occlusion** from depth alone, at half resolution with a depth-aware blur: 12 samples, 0.55 m radius. It adds contact shadow under feet, round the chair, benches and posts, in folds, and between rows. Depth reads are snapped to texel centres; reads between texels had made horizontal bands across the court.
  - **Bloom:** a 13-tap chain down to 1/32 resolution and back up, with a soft threshold near white.
  - **Aerial haze** on the far stands.
  - A light **sharpen**, limited so edges don't ring.
  - A **warm/cool grade:** sunlit highlights a shade warmer, shadows a shade cooler.
  - The **lens vignette** moves into the shader. A fine **dither** removes banding.
  - **Depth of field in the menu:** the stadium behind the player falls softly out of focus.
- **Light balance** (applied over each court's and venue's own lights during the frame):
  - Day: sun ×1.85, sky ×0.42, fill ×0.55, rim ×1.15, exposure ×0.93.
  - Indoor and night have gentler versions.
  - The result is crisper shadows and more shape on the players.
  - Sun shadows are 4096 on a desktop (was 2048).
- **A real crowd:**
  - Every seat of both tiers of the four stands (17,500) can hold a spectator: an upright card turned to the camera.
  - The cards come from a drawn atlas of 32 people, each drawn facing the court and turned three-quarters, with arms down and arms up.
  - The view is chosen by camera angle and cross-fades over a few degrees, so the side stands watch the court, not the camera.
  - Rows overlap like terracing. The crowd is lit by the sun and sky, and the lower body sits in the shade of the row in front.
  - Brightness varies from person to person. People shift slightly in their seats.
  - After a point, the applause sets the stands moving: the bigger the applause, the more people jump up clapping over their heads.
  - The risers keep only the seats. Venue palettes (Miami, Roland Garros hats) and their fills follow.
  - It is one draw call.
- **Sky:** a gradient from zenith to a hazy horizon, a glow round the sun, and cumulus on a flat layer seen in perspective, lit on the sun side and grey underneath.
- **Court relief:** a normal map of acrylic sand grain for hard and indoor courts, and granules with drag-mat furrows for clay. Grass keeps its stripes, because its texture spans the whole court.
- **The net's shadow** lies on the court along the sun's rays (mesh and tape). It follows the sun per venue.
- **Hair:** in High the hairline fades over a wider band with alpha-to-coverage, instead of a cut edge.
- **Adaptive quality:** when frames run slow (over 24 ms for 2 s), occlusion goes first, then bloom, then resolution (×1.25, shadows 2048), then resolution ×1. Phones and tablets start without occlusion and with 2048 shadows.
- **Checks:**
  - Rendering smoke runs in High (surfaces and venues switched mid-match), Low, Ultra low, and High without the chain. All had no errors, no frame errors, and the chain stayed on.
  - Switching High → Low → Ultra low → High in-game rebuilds cleanly.
  - Standard smoke tests pass.
  - Cost in software GL: 336 ms a frame against 287 (+17%) for everything above. Extra boot work is about 0.25 s (sky about 0.1 s).
- **Backup:** `/home/claude/tennis/index_v162_pre_gfx.html`.

## v162: Movement steadier, no more jelly
- **The user's request:** "fix the movement it still looks like jelly".
- **Measured first** (new footwork recorder `/tmp/claude-0/mv6/mv6.py`: a scripted WASD run through the footwork drill, or a practice rally, every frame logging hips, knees, feet, chest, head; analysers `an6.py`, `an6b.py`, `an6c.py`). Planted feet were not sliding any more (0.3 cm/s). The jelly was the rest of the body:
  - **The trunk sloshed on the hips.** The momentum lean tipped the upper body 8° to one side and back on every short move (0.026 rad per frame), and pitched it between 4° and 24° forward on every start and stop.
  - **The body twisted on every short move.** A half-metre side step touches 3 m/s for a moment, enough to turn the hips 20° toward it and straight back.
  - **The feet arrived after the body.** It stops in a quarter of a second, and the legs found out once it had: they kept stepping 0.2–0.45 s after every stop (1–2 steps), with the hips up to 30 cm off the middle of the feet. That is the slippery look.
  - **A bounce at every stop.** The last stride's bob lifted the hips 2–3 cm as the body stopped, then they sank 4 cm into the stance.
- **Fixes (animation only; movement speed and control unchanged):**
  - Momentum lean about halved (roll ±0.14 → ±0.065 rad, its fastest change 0.026 → 0.009 rad per frame; pitch range 0.07–0.41 → 0.10–0.34), on a slightly smoother acceleration signal.
  - The neck takes out the sideways lean, so the head stays level.
  - The hips turn into a run only once the player has been running about a fifth of a second (`Mo.runT`); quick moves are side shuffles facing the net. Braking, the hips turn back toward the net (target cut by up to 75%, a quicker spring), so the player plants facing it instead of stopping side-on and pivoting on the spot.
  - **Braking is seen coming** (`updateFeet`): the slowing is read from the velocity, and the rest point is worked out (v²/2a). For the short stops that make up most of a rally, the stance is set there, the stopping steps are timed to land as the body arrives, and the second foot may leave once the first is a third of the way. Sprint stops keep their plant and recovery steps: sending a foot 0.8 m ahead made a lunge that dropped the hips 20 cm in three frames.
  - On a quick move the foot on that side steps first (an open step) instead of the far foot closing in under the body.
  - No stride bob while braking; the hips sink up to 3 cm to take the stop.
- **Results** (Djokovic, same WASD script): feet done 0.03–0.15 s after a quick stop (was 0.20–0.22), hips 5–6 cm off the middle of the feet at the stop (was 11–14), head height range 8 cm (was 14), torso roll range halved. Same for Shelton and Zverev. In a practice rally: hips gliding over planted feet 0.18 → 0.08 m/s, sharp hip jolts 15 → 7, torso roll −0.14…0.05 → ±0.04.
- **Strokes: the hips lurched over planted feet** (the "legs stretch whenever I hit a forehand"). Logged per frame in practice rallies (`mv7.py`/`mv8.py` add the ball, the planned spot, the contact point, the reach target and the hip offsets; `an6d.py` per stroke, `an6e.py` steps that go nowhere): mid-swing, with both feet planted, the hips slid 25–35 cm in about four frames (up to 6.8 m/s). The reach correction was aimed at the *planned* contact spot (where the computer would have stood), not at the ball's path past this player: a player off that spot had the reach aimed 1–6 m away (clamped to 0.7 m sideways, 0.5 m forward/back), and when the ball was struck, or the plan was redone mid-swing, the target jumped to the real ball and the hips swung across.
  - The reach is now aimed at where the ball will cross the player's contact plane (`crossPointExact`, worked out from the ball's flight with the same cached look-ahead as `timeToCrossExact`), the point every ball is struck at, so the target runs on continuously into contact. A tweener still chases its own spot.
  - **The body goes over to a far ball with its feet.** Half the distance (up to 32 cm sideways, 14 cm forward/back) is set from the set-up on, eased in over about a third of a second. The stance moves with it so the feet step across, and the hands move with it so the stroke keeps its shape. It is held through the shot and let go at the end of the finish. Running into the ball (over 1.4 m/s), only a small lean around contact goes to the hips.
  - The near foot's extra lunge now only for very wide balls (over 30 cm beyond the stance shift's reach).
  - The stretched-leg checks in `updateFeet` measure from where the hips really are (with their offset), not from the middle of the body.
  - The hips' sideways and forward travel run on softer springs through a swing (the weight transfer from the back leg to the front was a 1.5–1.8 m/s flick at contact).
  - A groundstroke's leg drive rises and lands over a few frames more (Shelton's rose 4.5–5.5 cm a frame off planted feet, 6–9 g, worst on quick or late swings). Serves and smashes keep their quick leap.
  - **Shelton's two-hander stays on the court:** it rose 21 cm, like his jumping forehand (`driveBh` 0.035, key lifts halved). The forehand keeps its jump.
- **Results** (practice rallies): Djokovic's hips moving over planted feet during swings max 6.8 → 0.9 m/s (90th percentile 1.7 → 0.75); straight-leg frames 4 → 0; vertical jolts over 20 m/s² 28 → 4. Nadal max 2.2–3.6 → 1.1 m/s. Shelton 2.0 → 1.0 m/s, forehand takeoff 53–59 → 25–44 m/s², backhand rise 21 → 15 cm. No steps that go nowhere; a few more real adjustment steps (44 → 50–58 a rally). Footwork without a ball unchanged. NaN scan 13/13 clean, smoke 4/4.
- **Backups:** `/home/claude/tennis/index_v161_pre_jelly.html`, `/home/claude/tennis/index_v162_pre_reach.html`.

## v161: Sampras volleys like the serve-and-volleyer he was; whole-roster checks
- **The user's request (continued):** "go through each character and make their animations as good as possible compared to their character in real life" (batches 2 and 3: Sinner, Alcaraz, Zverev, Shelton, Fritz, Kyrgios, Del Potro, Sampras, Federer).
- **Sampras:** shares Federer's classic volleys (the racket set early beside the head with the wrist laid back, a short punch that moves with the step in, the racket held at the target for a beat, `keepTiming`) instead of the generic ones.
- **Checked for every player, no further changes needed:** backhand finishes (hands over the right shoulder, racket back; one-handers' wings; Wawrinka's new finish), overheads (Djokovic, Shelton filmed), the common slice (Djokovic filmed), serves (all 13), ready stances (all 13).
- **Smoothness:** dense per-frame scan of forehand and backhand follow-throughs for all 13 players (`popscan.sh`, `popan.py`). Djokovic's v159 forehand had a racket flip of 0.7–1.0 m in one frame at s ≈ 0.75 (the elbow falling out of the wrap); v160 peaks at 0.47 m/frame, at contact, where the racket is fastest.
- **NaN scan** of every player through every practice drill (`nanscan.py`): a mid-line comment while adding Sampras's `keepTiming` had commented out the rest of his style line (reach, split, bounce, drive), which made his pose NaN and the model vanish. Caught before publishing; the scan is now part of the checks.
- **Alternate finishes:** the weight is now taken fresh on every new stroke, including one that only starts at the strike (late, at s 0.3); it used to ease over from the previous stroke's value.
- Federer untouched.

## v160: Forehand finishes fixed for nine players; Nadal's two finishes; reverse forehands on the run; Wawrinka's own backhand
- **The user's request:** "go through each character and make their animations as good as possible compared to their character in real life" (batch 1 of 3: Nadal, Djokovic, Murray, Wawrinka; the forehand-finish fix covers nine players).
- **Filmed:** forehand ×3, backhand ×3 and a serve for all 13 players in practice, from behind (broadcast angle) and the side; every change refilmed (tools: `/tmp/claude-0/film/film5.py`, `fbatch.sh`, `sheet5.py`).
- **Forehand finishes (Djokovic, Murray, Zverev, Sinner, Fritz, Shelton, Wawrinka, Sampras, Del Potro):** the elbow now comes round in front and finishes up at chin height pointing at the target, with the racket head behind the left shoulder. New `frontElbow()`: the elbow pole for each key after contact is given on the court and turned into the chest's frame with that key's shoulder turn. Before, with the chest turned 60–80° at the finish, the old pole `[0, 0.35, 1]` pointed along the shoulder-to-hand line, so the elbow fell out to the left or dropped: the arm folded down against the chest, and on some shots the racket hung by the left knee (Djokovic, Zverev, Sinner) or lay across the back of the neck (Fritz, Sampras). Measured at the finish on every filmed shot: elbow −0.02 to +0.16 m above and +0.17 to +0.28 m in front of the hand (was −0.27 to +0.25 and −0.27 to +0.28).
- **Fritz:** finish hand back by the left ear, elbow up at head height in front (his high-elbow finish). **Shelton:** finish racket behind the far shoulder instead of hanging straight down his back.
- **Nadal:** two forehand finishes. The lasso over the head on high topspin balls (most of them) and the conventional finish round the far shoulder on flat drives and on low balls (below ~0.95 m, full at 0.7 m). His back leg now swings up and round through the shot (his existing leg drive already lifts him; no extra lift).
- **Reverse forehand on the run (Djokovic, Murray, Sinner, Alcaraz, Zverev):** running into a forehand (from 2.8 m/s, full at 4.4 m/s) the racket finishes up over the hitting shoulder instead of across the body.
- **Wawrinka's backhand:** his own finish instead of a copy of Federer's held wings. The chest opens to the net, the arm carries on up past his head with the racket up and behind it, the left arm flung back low and the back leg off the court.
- **Ready stances** (filmed for all 13; they all held the racket the same way): Nadal lower and wider with the racket upright in front; Kyrgios's racket held low with the head tipped forward; Sampras and Del Potro hold it lower with the head forward; Murray crouched with the head up.
- **Set-early racket hold** (`waitUp`, was only Shelton's): Fritz 0.25 (back and low, tip at the fence), Kyrgios 0.4, Murray 0.5, instead of everyone standing the racket up by the head while waiting.
- **Engine:** `alt` (a second post-contact path per stroke, sharing the stroke up to contact) and `altW(kind, ballHeight, flat, runSpeed)`. The weight is decided from the planned contact (then the real one) and the current run speed, eased on a spring, and read inside `sampleStroke` (`ALT_W`), so the look-ahead and stroke-change blends use it too. Remote players get it from the synced `anim`.
- Federer's forehand untouched; serves filmed for all 13 and left as they are.
- **Backup:** `/home/claude/tennis/index_v159_pre_real.html`.

## v159: Animation pass for every player except Federer and Alcaraz
- **The user's request:** "spend more time fixing each player's animations except Alcaraz and Federer, work hard overnight".
- **Filmed:** forehand and backhand for all 11 players in matches (side and front, 13 phases each), serves for all 11 in serve practice.
- **Forehands** (Djokovic, Sinner, Kyrgios, Zverev, Murray): the 0.54 key now drives toward the target (rt [0.3, 0.45, 0.84], hand lower and further forward); a new 0.63 key crosses in front of the face (rt [−0.5, 0.62, 0.6]) so the slerp to the wrap no longer passes through vertical. Murray's 0.72/1 keys wrap over the left shoulder (the racket stood vertical over his head); Kyrgios's and Djokovic's finishes raised from waist to shoulder; Zverev's no longer ends with the hand over his head and the racket flat. Shelton's forehand finish raised to the shoulder. (Racket height right after contact still follows the ball's contact-height correction on high balls.)
- **Nadal forehand:** new 0.62/0.74/0.87/1 keys: the whip carries over the head and the racket drops behind the hitting shoulder, then relaxes (it froze straight up for the second half).
- **One-handers** (Wawrinka, Sampras): finishes re-authored like Federer's v152 — arm long, out and up at ~45° with the chest closed (sy ~0.8), left arm back, then relaxing (Wawrinka's hand ended at 1.95 m straight up).
- **Two-handers** (Nadal, Djokovic, Sinner, Kyrgios, Del Potro, Zverev, Murray, Fritz, Shelton): elbow pole forward (`rp` [0.25, −0.35, 1]) on the late keys; finish hand pulled over the right shoulder (rh x ≥ 0.3, y ≥ 1.46, z 0.1) — the racket stood straight up.
- **Serves:** all 11 filmed after the v152/v153 shared changes; trophy, drop, extension and follow-through read correctly for every player, so no further serve changes.
- **Checks:** smoke test, 0 errors, all 13 players; online test at 80 ms + 40 ms jitter unchanged (0 freezes).
- **Backup:** `/home/claude/tennis/index_v158_pre_elbows.html`.

## v158: Menu fits every screen; feet snap under the body at each new point
- **The user's report:** "the Play Match button is overlapping with some stuff; when you start a point the player's legs are slippery like jelly, off to the side".
- **Menu:** overlap checker across 15 viewports (1920×1080 → 360×740, plus phones held sideways). 1024–1180 px desktops: setup row spans the full width with Play and modes below (Play covered the Court buttons). Phones: the pinned Play bar's height is measured into `--goH` and `#menu` ends above it (the card and setup slid under it); solid bar background. Small phones sideways (≤ 760 px): setup in two rows, Play on one line. Result: no overlaps at any size (the one remaining hit at 844×390 is the card's own scroll area).
- **Point start:** a new point moves both players instantly, but feet were only reset for jumps over 2.4 m, so shorter repositioning left the feet behind (legs splayed, then sliding/stepping across). Now any body jump faster than running (> max(0.35, 14·dt + 0.15) m in a frame) snaps both feet to the stance and resets the hip/stride/lean springs and gait. Measured over 40 s of points: feet-centre offset from the hips avg 16 → 4 cm, max 82 → 30 cm; foot travel 4.5 → 2.1 cm/frame.
- **Backup:** `/home/claude/tennis/index_v157_pre_night.html`.

## v157: "Play this epic" buttons visible again
- **The user's report:** "now the UI is bugged".
- **Cause:** the main menu's layout rule `.go{display:contents}` (v137) also matched the epic cards' buttons (`class="cta go"`), so they had no box or background — just faint dark text clipped at the card's bottom.
- **Fix:** the epic button uses its own class `epic-go` (CSS and focus selector updated). Checked at 1280×720 and 390×844; the AO 2017 epic still starts.

## v156: New epic — Federer vs Nadal, Australian Open 2017 final
- **The user's request:** "add Federer vs Nadal AO 2017 to the tennis epics".
- **Epic `ao17`:** final, Rod Laver Arena, 29 January 2017; `len: 6` (best of 5, advantage fifth set — the AO had no final-set tiebreak until 2019); `swap: true`, `winner: 'fed'`; story: both back from injury, Federer 17th seed, 3 h 38 min, Nadal led 3–1 in the fifth, Federer won the last five games, 18th major sealed on a Hawk-Eye challenge; real score 6–4, 3–6, 6–1, 3–6, 6–3.
- **Venue `VENUES.ao17`:** night, blue court (inner 0x2a62b4, outer 0x3d82c8), navy walls with "AUSTRALIAN OPEN" / "MELBOURNE 2017", Rod Laver Arena boards, light-blue ball kids; no sponsor brands.
- **Kits `EPIC_KITS.ao17`:** Federer white with black trim and shorts; Nadal volt green with black shorts (approximate).
- **Backup:** `/home/claude/tennis/index_v154_pre_ao17.html`.

## v155 (reverted): Federer forehand rework undone
- The user asked to go back to the forehand from before "improve the forehands even more for Federer". The live game is again v154 (`/home/claude/tennis/index_v154_pre_fedfh.html`, same as `index_v154.html`); repo commit 780e7b7 reverts v155 (3097285). The v155 attempt is kept at `/home/claude/tennis/index_v155.html`.

## v154: Legs no longer jelly — knees track over the toes
- **The user's request:** "fix the movement and the legs moving like jelly, make it more normal".
- **Cause (from close-up leg films, front and side, 30 consecutive frames):** the leg IK pole was fixed in the pelvis frame (`(side·0.3, 0, 1)` in `Mo.body`), so whenever the hips yawed (strokes, runs turned across the court) the knees pointed away from the feet — caving in, crossing, flipping between bowed and knock-kneed.
- **Fix:** the knee pole is now 75% the foot's toe direction (root yaw + `aL`/`aR`, plus the outward `kneeOut`) and 25% the hips' forward, expressed in the pelvis frame. Front-view films: legs stay under the hips with the knees over the toes, no crossing.
- **Ready bounce:** height × 0.55 (was × 1.15 of `st.bounce`), idle sway 0.003 — the knees no longer pump continuously between shots.
- **Tools:** `/tmp/claude-0/mv/mvl.py` (leg close-ups, 30 consecutive frames); `jm.py` adds knee direction/bend measures (noisy).
- **Backup:** `/home/claude/tennis/index_v153_pre_legs.html`.

## v153: Natural grip — real wrist limits; serve and overhead racket drop
- **The user's request:** "the players grip the racket so weirdly in their serve and overhead — fix it for a normal tennis player".
- **Cause:** `orientRacketHand` set the hand bone purely from the racket direction (`rt`/`rn`), so the wrist bent to whatever that took. Measured hand-to-forearm bend (swing from rest): serve racket drop 139–161°, forehand slot 114–122°, follow-throughs ~90°.
- **Fix:** new `wristLimit(q)` after `orientRacketHand` (both passes, including the contact correction): swing–twist split about the hand's long axis; the bend eases from 60° into a hard stop near 79° (`soft(a, 1.05, 1.38)` rad). The forearm twist is left free (this rig's resting twist isn't anatomical neutral; limiting it pinned the forearm). Measured after: serve ≤ 79°, overhead ≤ 79°, forehand ≤ 78°.
- **Serve and overhead racket drop re-authored:** hand behind the shoulder (rh [0.3, 1.5, −0.24] / [0.3, 1.52, −0.22]) with the elbow up (`rp` [1, 0.9, −0.1]), so the racket hangs down the back with a laid-back wrist.
- **Tools:** `/tmp/claude-0/film/film3.py` adds close-up hand views (`hs`, `hb`) and logs wrist swing/twist.
- **Backup:** `/home/claude/tennis/index_v152_pre_grip.html`.

## v152: Federer, Zverev and Fritz backhands; serves and overheads per player
- **The user's request:** "Federer's backhand needs work; work on Fritz and Zverev (specifically Zverev's backhand); overhead and serve animations need work, matched to each character".
- **Federer one-hander:** the finish froze for the last 40% with the chest swinging open. New keys 0.72/0.84/0.93/1: chest stays closed (sy 1.22–1.24), arm keeps travelling out and up until the racket points up and back, then relaxes (arm lowers, elbow softens, left arm drops).
- **Zverev two-hander:** filmed, arms shot straight up and he finished with his hands behind his head. Now 0.53/0.64 keys extend along the line, 0.76/0.88/1 wrap round the right shoulder at shoulder height (rh y ≈ 1.37, tip pointing back).
- **Fritz two-hander:** same fix (0.66/0.8/1 keys). Fritz forehand checked, unchanged.
- **Serves (`serveKeys`, all players):** start stance about shoulder width (`fL0`/`fR0`, was a lunge); contact key 0.6 has legs extended (cr −0.07), shoulder cartwheel (tl −0.3), more lift (leap × 1.15), arm nearly vertical (rh y 2.22 + leap × 0.3). Measured contact hand 1.99 → 2.05 m with the arm steeper. Per-player stance/toss/knee/leap/land/kick unchanged.
- **Overheads:** shared `oh` follow-through snaps down by 0.57–0.66 with the chest folding (sp up to 0.28), then holds; new `ohKeysFor({ leap, fold, wind })` gives every player their own overhead (Shelton 1.5/1.3, Alcaraz and Sampras 1.4, Kyrgios 1.25, Federer 0.8/0.9 smoothest, Del Potro 0.85).
- **Tools:** `/tmp/claude-0/film/film2.py` samples serves and overheads around contact (`window.__TH`).
- **Backup:** `/home/claude/tennis/index_v151_pre_v152.html`.

## v151: Online timing fix; Alcaraz forehand and backhand; Federer's polo look
- **The user's request:** "continue fixing the multiplayer lag a lot, make Federer more aesthetically pleasing, improve Alcaraz's forehand and other janky animations".
- **Online root cause:** the guest clock sync `NET.off` = max(s.w − now) maps to the host's time MINUS the quickest one-way delivery, so the guest's lead must be a full round trip (+ jitter) to beat the host; v147–v150 used rtt/2 + 30 and every guest strike reached the host late (measured lateEst capped at 0.3 s at 130 ms one-way).
  - Guest: `ahead` = rtt + max(20, 0.8·(delay − 40)) (≤ 520 ms); far-half catch-up up to 1.7×; on your half with the opponent's ball incoming the clock runs at exactly real time (whatever isn't caught up is left to the host).
  - Host: `lateEst` samples up to 0.5 s, `Lt` ≤ 0.45 s, slowdown only while the drawn ball is on the far half (rate floor 0.5); catch-up after the friend's strike done before the net (≤ 1.9×).
  - Measured, 130 ms + 60 ms jitter: host ball pauses 7–9 → 1–3 per minute; ball speed deviation on each player's own half ≈ 0.01–0.05 on both screens.
- **All players:** after contact the height correction fades with width 0.13 (was 0.22), so the racket brushes up from low balls instead of sweeping across the waist.
- **Alcaraz forehand:** less crouch (cr 0.2), left arm extended at the ball, contact further in front (rh z 0.68) with straight arm (ct 0.97), lower post-contact path (0.5 key), finish with elbow up (`rp`).
- **Alcaraz two-hander:** 0.6 key pushes out along the line (rh [0.02,1.2,0.84]) — the hands used to shoot straight up.
- **Federer look:** new `print: 3` polo (navy placket with buttons and edges, faint pique), navy collar/cuffs/sole (`collar: 0x1e2a46`), black frame.
- **Backup:** `/home/claude/tennis/index_v150_pre_v151.html`.

## v150: No more jelly movement (everywhere); online ball at true speed near you
- **The user's request:** "the movement in general is jelly — and 1v1s don't play like against the CPU, it's really laggy".
- **Planted feet slid:** the toe-drag rule in `updateFeet` pulled a planted foot along behind the body whenever the other foot was in the air (measured 30 cm/s average, 2–3 m/s while it happened). Now when a planted foot gets 0.40 m (0.46 standing) past its hip it pushes off into its next step (a gait stride with a brief flight when running, else a quick step). Measured: planted-foot slide 30 → 0.5 cm/s; pelvis bob 4.4 → 3.9; straight planted legs while moving 13.4% → 12.0%.
- **Camera:** two stacked first-order lags (focus 5/s, camera 3.2/s, ~0.5 s trail) replaced by a fast focus (12/s) and a critically damped spring (w 7 player cam, 4.5 TV) led by the player's velocity.
- **Online, joiner:** catch-up moved to the far half (`wOf` ramps over 45% of the span for incoming, outgoing eases only past 45%); on your half with the opponent's ball incoming the clock runs at exactly real time (±45 ms deadband). Ball speed deviation on your half 0.27 → 0.01.
- **Online, both:** guest lead `ahead` = rtt/2 + max(30, 10 + 0.8·(delay−40)); host display allowance `Lt` = lateEst + 1.5·lateDev + 0.02 (≤ 0.3 s).
- **Open:** at 130 ms + 60 ms jitter the host still sees ~100 ms ball pauses at the joiner's racket a few times a minute (under investigation).
- **Tests:** `/tmp/claude-0/jelly/jm.py <html> <player> <secs>` (foot slide, bob, sway, straight legs); `lagtest.py` gains `nearDev`.
- **Backup:** `/home/claude/tennis/index_v149_pre_v150.html`.

## v149: Smooth (not jelly) players online
- **The user's request:** "multiplayer is still so buggy, so laggy — and fix the movement, it looks so jelly".
- **Cause:** on the host, the joiner's player chased an extrapolated guess (`followRemote`: target = last position + velocity × up to 0.3 s, exponential smoothing, velocity from position deltas), so every stop and turn overshot and sprang back. Also `netRoom` kept only the newest message per frame, so bunched deliveries lost snapshots, and the joiner drew straight lines between sparse snapshots; the joiner's clock sync jumped forward on each fast delivery.
- **Host:** `R.inbox` keeps every message in order; `netTrackIn` timestamps the joiner's samples on their clock (`g.tm` + quickest delivery), `netTrackOut` plays them back a jitter's-worth late (`NET.gD` = p90 spread + 14 ms, 20–200 ms) on a Hermite curve matching velocities; brief easing extrapolation only if nothing newer. `followRemote` now follows exactly.
- **Joiner:** `netGuestRx` processes every queued snapshot (`netGuestRx1`); `netApplyPl0` uses Hermite interpolation between snapshots (`hT`); players carry on briefly (`NET.exT`, ≤0.12 s, easing) when a snapshot is late; `NET.off` rises gently instead of jumping.
- **Measured** (rms acceleration of the drawn remote player, own local movement ≈ 8): host's view of joiner 23 → 9–11; joiner's view of host 10–12 → 10–11 with 40–80 ms jitter.
- **Test switch:** `?netjit=ms` (uneven delivery with 5% spikes of 3×); `JIT=` env in `lagtest.py`; offline running checked unchanged.
- **Backup:** `/home/claude/tennis/index_v148_pre_jelly.html`.

## v148: Federer's forehand, backhand and volleys; Alcaraz's 2026 look
- **The user's request:** "make Federer's forehand, backhand and volley animations more satisfying, and make Alcaraz look more like Alcaraz".
- **Federer forehand:** after contact the racket extends out toward the target (0.5 key, tip up ~45°) instead of shooting straight up; the wiper comes across at head height (0.58); the finish has the elbow up in front of the chin, hand by the left ear, racket head behind the left shoulder (it used to hang by the left hip), left hand on the throat, chest only just past square (sy 1.1, was 1.35); elbow direction via `rp`.
- **Federer one-hander:** measured, the old finish folded the arm (elbow below the hand, forearm and racket straight up). Now the arm stays long: out along the line (0.6 key), then finishing ~45° up toward the target with the left arm back (0.72–1 keys).
- **Federer volleys (own `vfh`/`vbh`):** early high set with the wrist laid back, short punch with the step in, a held "stick" toward the target (0.56–0.76), then back to ready. `keepTiming: ['vfh','vbh']` skips `buildWarp` re-pacing for these (it squeezed the hold out).
- **Finish hold:** Federer's fh/bh/volley finishes run at 0.84× (`finK` in the strike code).
- **Alcaraz look (no facial likeness):** arm 1.16, fore 1.1, leg 1.16, chest 1.12; skin 0xcf9870; brows 1.4; sleeveless white top with a new `print: 2` diagonal green sweep edged in black (shader branch `uPrint > 1.5`), black shorts and trim, green sole.
- **Tools:** `/tmp/claude-0/film/film.py <html> <player> <out> <kinds> <count> [prac:fh|prac:bh|prac:net]` (fake clock, pauses at stroke phases, side and front views, logs hand/shoulder/elbow), `sheet2.py` contact sheets; `/tmp/claude-0/look/look.py` (front/three-quarter/side/face renders, gfx 1).
- **Backup:** `/home/claude/tennis/index_v147_pre_fedalc.html`.

## v147: Smoother online play for both players (protocol v5)
- **The user's request:** "multiplayer is still laggy for at least one person — when someone hosts, the person who isn't hosting lags; in random queue one of the two lags".
- **Joiner's own movement is local:** the guest runs `updatePlayer` for its own player (`gvSelf`) and sends position/velocity (`g.px/pz/vx/vz`, `g.pe`, `g.as`); the host follows it (`followRemote`, keyed by point epoch `S.pe`). Host's copy within 0.02 m (median) vs 0.2–0.38 m before.
- **Host's drawn ball never stops at the joiner's racket:** flight recorded on its own clock (`bRec`, `S.bt`, `S.bh`); `hostDisp` draws it slightly behind (up to `S.lateEst`, max 0.22 s) and catches up on the way back; bounce sounds delayed to match. At 140 ms: freezes 26 → 1, jumps 29 → 1.
- **Joiner's ball:** strikes/bounces between snapshots drawn via `gvTurn`; ball runs ahead by rtt/2 + 30 ms (was a full rtt); correction easing up to 14 m.
- **Held swing as the ball goes by:** guest sends `pass` so the host doesn't hold.
- **Ping on the scoreboard:** `netPingTick` (green/amber/red, "relay").
- **Tests:** `/tmp/claude-0/lag/lagtest.py <html> <one-way ms> <secs>`; `smoke.py`.
- **Backups:** `index_v146.html`, `index_v146_pre_selfmove.html`.

## v146: Federer's forehand and backhand finishes; Shelton's backhand
- Federer forehand finish round the left side; one-hander out at 45° with the wings (both refined again in v148); Shelton two-hander lower and wider with a push along the line.
- **Backup:** `index_v145_pre_fedshe.html`.

## v145: No stretched legs while running; Alcaraz forehand and backhand rebuilt
- Shorter ground contacts with a flight phase, lower hips (`runCr`), toe push-off; `keepSides` off for sideways sprints. Alcaraz: lower base, forehand wiper with wrap, backhand push along the line (`bhOut` 0.04).

## v144: Overheads look like overheads (all players)
## v143: Shelton's overheads are struck with a 95 volley rating
## v142: Online netcode rebuilt (protocol v4)
- Guest strikes and serves on its own screen (`gvStrike`, `gvToss`, `gvServe` → `g.sk`; host `netStrikeApply`, `netServeApply`, `netStrikeLate`); guest ball clock `GV.tau`; host smoothing `HBS`.
## v141: Online matches connect through a relay when a direct link can't (PeerJS + EMQX/HiveMQ MQTT; `?netrelay=`, `?nop2p`)
## v140: Zverev's backhand rebuilt; every backhand struck away from the body
## v139: No stretched legs when getting into position; Shelton look reworked
## v138: Menu polish
## v137: New menu layout (revert: `index_v136_oldui.html`, git d9ff2dd)
## v136: Shelton's animations reworked after live filming
## v135: Ben Shelton (left-handed; serve 120, forehand 110, backhand 85, volley 75, slice 75, drop 70, movement 85; "Overhead hammer")
## v134: More human movement
## v133: Real heights and builds; new hair
## v132: Smoother, less stretchy movement and strikes
## v131: Real running gait
## v130: Fritz's strokes rebuilt
## v129: Taylor Fritz (serve 115, forehand 105, backhand 95, movement 75, others 80; "Serve plus one")
## v128: Racket keeps its grip angle
## v127: Real racket grips
## v126: Realistic human player bodies (MakeHuman; credits in CREDITS.md)
## v125: Indoor hard court without sun glare
## v124–v116: Hit sound work ("Tennis-Ball-Hit" by kletton97, CC0 1.0, credited in CREDITS.md)
## v115–v89: Earlier gameplay, animation, online and graphics work (see the archive)
