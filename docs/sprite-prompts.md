# Headrush sprite sheet prompts for Gemini

Prompts for generating Headrush art with Gemini image generation. Every sheet uses the same style block, grid rules and background colour so the pieces match. All designs are original: no real car brands, logos, game names or existing game art.

## How to use

1. Paste the **Style block** first, then the sheet prompt under it, in one message.
2. Generate the **player car straight frame** first. Attach that image to every later prompt and add: *"Match the art style, outline weight and palette of the attached image exactly."*
3. If the grid drifts, ask for one row at a time, then assemble the rows.
4. Slice and clean up after export (see **After export**).

### Style block (prepend to every prompt)

```
Style: 16-bit era arcade pixel art for a pseudo-3D racing game, original design.
1980s sunset synthwave palette: hot pink #FF3D8B, sun gold #FFC94A, deep night purple #1B0B3A,
cyan #38E1FF, sand #F3C773, rumble red #E8274B, ocean blue #2A7FD0. About 32 colours total.
Crisp hard pixels, no blur, no anti-aliasing, no gradients inside sprites except simple 2–3 step dithering.
1-pixel dark purple (#1B0B3A) outline on every sprite. Light comes from the setting sun, low and behind the
viewer, so tops and right sides are warm and highlights are gold.
Sprite sheet: an exact, evenly spaced grid, every cell the same size, one sprite centred in each cell,
the sprite's ground contact point at the bottom-centre of the cell, nothing crossing cell borders,
no gridlines, no labels, no text, no numbers, no watermark.
Background: solid flat magenta #FF00FF everywhere outside the sprites (used as a transparency key),
with no shadows or glow bleeding onto it.
```

### Sheet specs at a glance

| Sheet | Aspect | Grid | Cell size at 1024 px |
| --- | --- | --- | --- |
| Player car: steer and pitch | 1:1 | 4 × 4 | 256 × 256 |
| Player car: motion and boost | 1:1 | 4 × 4 | 256 × 256 |
| Player car: crash | 1:1 | 4 × 4 | 256 × 256 |
| Traffic A and B | 1:1 | 4 × 4 | 256 × 256 |
| Roadside props (one per stage) | 1:1 | 4 × 4 | 256 × 256 |
| Animated props | 1:1 | 4 × 4 | 256 × 256 |
| Sky layer (one per stage) | 21:9 | 1 image | full width |
| Far and near parallax (one per stage) | 21:9 | 1 image | full width |
| Effects | 1:1 | 4 × 4 | 256 × 256 |
| UI pieces | 1:1 | 4 × 4 | 256 × 256 |

Right-turn frames are made by mirroring left-turn frames in code, so only left turns are drawn.

## Player car

The player car is the **Headrush Vanta**: an original low wedge-shaped two-seat roadster with an open top, pop-up headlights, a wide rear spoiler, twin round tail lights per side, and a driver with a scarf and a passenger with big hair visible from behind. Body hot pink #FF3D8B, cyan pinstripe along the sides, chrome bumper, black tyres. Always seen from directly behind and slightly above, as in a chase camera.

### Sheet 1: steer and pitch (16 frames)

```
[Style block]
Sprite sheet, 4 columns × 4 rows, 16 frames, 1:1 square image.
Subject: the Headrush Vanta, an original pink open-top wedge roadster with driver and passenger,
seen from behind and slightly above (chase camera).
Columns, left to right: driving straight; slight left turn (car yawed 10° left, front wheels turned);
medium left turn (20°, body rolls right); hard left turn (30°, body rolls right, inner tyres lift slightly).
Row 1: on flat road.
Row 2: driving uphill (car tilted nose-up, we see more of the underside of the rear bumper).
Row 3: driving downhill (car tilted nose-down, we see more of the rear deck and the occupants' heads).
Row 4: braking on flat road (red tail lights bright and glowing, nose dipped, same four steering angles).
Keep the car the same size and position in every cell.
```

### Sheet 2: motion and boost (16 frames)

```
[Style block]
Sprite sheet, 4 columns × 4 rows, 16 frames, 1:1 square image.
Subject: the same Headrush Vanta from behind and slightly above, driving straight.
Row 1: 4-frame wheel-spin loop at speed (tyre tread and rim spokes rotate a quarter turn per frame,
tiny vertical body bob of 1–2 pixels).
Row 2: 4-frame off-road bounce loop (car jolts up and down, small sand clods kicked from rear tyres).
Row 3: 4-frame boost loop (long cyan-and-white exhaust flames from twin pipes, flames flicker longer
and shorter each frame, car squats at the rear, passenger's hair blown back).
Row 4: 4-frame boost loop during a medium left turn (same flames, car yawed 20° left).
```

### Sheet 3: crash (16 frames)

```
[Style block]
Sprite sheet, 4 columns × 4 rows, 16 frames, read left to right, top to bottom as one animation.
Subject: the same Headrush Vanta crashing, seen from the chase camera.
Frames 1–8: a full 360° spin-out in 45° steps (rear, rear-left, left side, front-left, front,
front-right, right side, rear-right), tyre smoke puffs growing around the wheels.
Frames 9–12: the car hops into the air and lands with a bounce, a dust cloud spreading under it.
Frames 13–16: the car settles facing forward again, small grey smoke wisps from the bonnet, occupants
shaking their heads, cartoon dizzy stars above them in the last two frames.
No fire, no injury, light-hearted arcade tone.
```

## Traffic and rival cars

Traffic is seen from behind. Each row is one vehicle. Columns: rear view centred; rear three-quarter view seen from the right (when the car is left of the player); rear view with brake lights on; rear view with left indicator lit. Draw bodies in a neutral mid tone so the game can recolour them, or ask for colour variants in a second pass.

### Traffic sheet A (16 frames)

```
[Style block]
Sprite sheet, 4 columns × 4 rows, 16 frames, 1:1 square image. Original vehicle designs, no brands or logos.
Every vehicle seen from behind and slightly above.
Columns: rear view centred; rear three-quarter view showing the right side; rear view with red brake
lights glowing; rear view with the left orange indicator lit.
Row 1: boxy 1980s two-door hatchback, sky blue.
Row 2: small pickup truck with surfboards in the bed, sunny yellow.
Row 3: rounded delivery van with a blank side panel, white.
Row 4: long two-tone station wagon with wood-effect side panels, mint green.
Vehicles in rows 1, 2 and 4 are the same width as the player car; the van is 20% taller.
```

### Traffic sheet B (16 frames)

```
[Style block]
Sprite sheet, 4 columns × 4 rows, 16 frames, 1:1 square image. Original vehicle designs, no brands,
logos or real police markings.
Same four columns as before: rear centred; rear three-quarter showing right side; brake lights on;
left indicator lit.
Row 1: rival sports coupe with a big rear wing, electric purple with a gold stripe (the AI rival).
Row 2: chunky 4x4 off-roader with a roof light bar and spare wheel on the back, orange.
Row 3: large articulated semi-truck trailer from behind, silver with orange reflector strips,
twice the player car's width and height.
Row 4: sport motorbike with rider in a helmet, cyan and white, half the player car's width.
```

## Roadside props per terrain

The game has 15 stages across 5 legs. They share seven terrain families, so seven prop sheets cover them all. Fill the family name and its prop list from the table into this template. The first props in each list are the ones the game already draws in code, so those replace the current shapes first.

```
[Style block]
Sprite sheet, 4 columns x 4 rows, 16 roadside props for a [FAMILY] racing stage, 1:1 square image.
Props seen from road level, straight on, consistent scale (a palm tree is about 4 car-heights tall),
each with a small dark oval ground shadow at its base. Props, left to right, top to bottom:
[LIST OF 16 PROPS]
```

| Family | Stages | 16 props to list in the prompt |
| --- | --- | --- |
| Coast | Sunset Coast, Sunrise Bay | tall palm tree; palm leaning left; cluster of three palms; low green bush with pink flowers; striped beach umbrella; lifeguard tower; wooden beach shack with a neon glow (no letters); surfboard rack; red-and-white lighthouse; sandstone rock; blank billboard on two legs; yellow chevron turn sign pointing left; wooden fence section; palm-thatch hut; striped buoy on sand; picnic table |
| Desert | Dune Run, Red Canyon, Sandstorm Flats, Sky Mesa | tall three-armed cactus; short barrel cactus; round boulder; red sandstone rock spire; wide flat mesa chunk; boulder pile; dead twisted tree; tumbleweed; old water-pump windmill; small gas station with one pump (no brand); rusty oil pump jack; animal skull on a post; cattle-crossing sign with a cow silhouette; abandoned car shell; wooden telegraph pole; dry desert shrub |
| Forest and lakes | Pine Ridge, Twilight Lakes, Autumn Woods | tall dark pine; pine pair; round orange autumn tree; round red autumn tree; silver birch; mossy grey boulder; granite rock wall section; log pile; small log cabin; wooden boat jetty with a rowboat; reeds and lily pads at a lake edge; wooden rail fence; fallen log; deer-crossing sign; fern bush; old wooden water tower |
| Countryside | Golden Valley | round hay bale; stack of square hay bales; round green tree; round golden tree; wheat field strip; red barn; tall grain silo; white farmhouse; windmill with sails; wooden rail fence; scarecrow; tractor parked at roadside; sunflower clump; wooden fruit stand (no text); water trough; mailbox on a post |
| Snow | Alpine Pass, Glacier Summit | snow-laden pine; tall snowy pine; bare frosted winter tree; snowbank mound; blue ice boulder; ice crystal spire; ski chalet with lit windows; ski lift pylon; snowman with scarf; orange snow pole marker; avalanche sign with a mountain silhouette; snow-covered fence; frozen rock with icicles; parked snowplough; red emergency hut; snowy round tree |
| Night city | Midnight Highway, Neon City | street lamp with orange glow; neon tower with pink and cyan trims; glass office tower slice; neon-trimmed apartment block; billboard with a pink-and-cyan abstract design; palm in a concrete planter; traffic light on a pole (red lit); phone booth; fire hydrant; bus shelter; neon arcade frontage with abstract shapes (no letters); diner with a chrome roof; concrete jersey barrier; highway sound wall section; parked scooter; steel overpass pillar |
| Volcano | Volcano Ridge | black basalt rock; jagged lava rock spire; boulder with glowing orange cracks; small lava pool; steaming vent; charred dead tree; scorched round bush; obsidian crystal cluster; ash-grey rock wall section; volcano warning sign with a smoke-plume silhouette; red-striped barrier; observation hut; geyser rock; cooled lava mound; ember-glowing crevice; fallen burnt log |

Shared pieces for every stage (one extra sheet): checkpoint gate posts and banner, overhead fork sign gantry with blank left and right arrow panels, yellow chevron turn signs pointing left, blank billboard, start gantry with lights, and orange traffic cones.

### Animated props (16 frames)

```
[Style block]
Sprite sheet, 4 columns x 4 rows, four 4-frame looping animations, 1:1 square image.
Row 1: a tumbleweed rolling right, rotating 90° per frame, bouncing slightly.
Row 2: a small waterfall pouring over a mossy rock, water and foam shifting each frame.
Row 3: a neon sign shape (pink palm tree outline in a cyan frame, no letters) flickering:
on, dim, off, on.
Row 4: a small lava pool bubbling, with orange embers rising and fading.
```

## Backgrounds and skies per stage

Each stage has three layers that scroll at different speeds: sky (opaque), far (mountains or skyline) and near (hills, trees or buildings). Every layer must tile seamlessly left to right, so use a 21:9 image and ask for matching edges. That is 45 images for 15 stages; stages in the same family can share a near layer.

```
[Style block, with the background line replaced by the one below]
Background: for the far and near layers, solid flat magenta #FF00FF above the silhouette;
the sky layer is fully opaque.
Wide panoramic background layer for a pseudo-3D racing game, 21:9, tiles seamlessly left to right
(the left and right edges must line up exactly). Horizon line across the bottom edge.
Layer: [SKY | FAR | NEAR]. Stage: [STAGE NAME]. Contents: [LAYER DESCRIPTION].
```

| Leg | Stage | Sky layer | Far layer | Near layer |
| --- | --- | --- | --- | --- |
| 1 | Sunset Coast | big striped setting sun low on the horizon, purple-to-orange sky in 6 dithered bands, pink streak clouds | distant purple headlands and a sea horizon with sun glitter | green coastal hills with tiny palms and white villas |
| 2 | Pine Ridge | clear morning sky, pale blue to peach, low mist bands | snow-capped blue mountain range with jagged peaks | dark green pine treeline |
| 2 | Dune Run | bright midday sky, pale gold to cyan, small white sun | rolling sand dune ridges in three tones | low dunes with ripples and a few cactus silhouettes |
| 3 | Golden Valley | warm late-afternoon sky, gold to soft pink, fluffy clouds | soft green rolling hills with a distant windmill | wheat fields, round trees and hay bales |
| 3 | Twilight Lakes | dusk sky, violet to orange, first stars, pale moon | dark blue hills reflected in a still lake | pine silhouettes along a shoreline |
| 3 | Red Canyon | hot orange sky, burnt red at the horizon, small white sun | red mesa and butte silhouettes in three tones | red boulders and rock fins |
| 4 | Autumn Woods | soft overcast sky, cream to peach, drifting leaves | hazy purple hills | orange and red round-tree treeline |
| 4 | Alpine Pass | crisp blue sky, white clouds, bright sun | sharp white alpine peaks with blue shadows | snowy pines on a slope |
| 4 | Midnight Highway | night sky, deep navy to purple, crescent moon, stars | distant city skyline with lit window dots and red mast lights | dark hills with a row of streetlamp glows |
| 4 | Sandstorm Flats | hazy dust sky, ochre to dull orange, sun as a pale disc | faint mesa silhouettes behind blowing dust | dusty flats with dead shrubs, haze bands |
| 5 | Sunrise Bay | sunrise sky, pink to pale gold, sun just above the sea | calm sea horizon with distant islands | sandy hills with palms and beach huts |
| 5 | Glacier Summit | icy sky, cyan to pale pink, green aurora ribbons | white glacier peaks with blue crevasses | snowfields and ice spires |
| 5 | Neon City | night sky, deep purple to magenta, faint stars, pink horizon glow | dense skyscraper skyline with neon outlines and searchlights | close neon towers and palm silhouettes |
| 5 | Volcano Ridge | smoky dark red sky, ash clouds lit orange from below | erupting volcano cone with a glowing lava stream | black rock ridges with lava cracks and embers |
| 5 | Sky Mesa | deep sunset sky, magenta to gold, huge low sun, long cloud streaks | tall flat-topped mesas in purple silhouette | red rock and cactus silhouettes |

## Effects and UI

### Effects sheet (16 frames)

```
[Style block]
Sprite sheet, 4 columns × 4 rows, four 4-frame looping effects, 1:1 square image.
Row 1: tyre dust puff growing and fading (sand colour), for driving off-road.
Row 2: grey tyre smoke puff growing and fading, for skids and crashes.
Row 3: cartoon impact burst with gold and white sparks, for collisions.
Row 4: cyan boost shockwave ring expanding and fading.
```

Weather and speed overlays: ask separately for *"a seamless 1:1 tile of falling pixel snowflakes on magenta"*, *"a seamless tile of diagonal pixel rain streaks on magenta"* and *"white speed lines radiating from the centre on magenta, 4 frames"*.

### UI sheet (16 pieces)

```
[Style block]
Sprite sheet, 4 columns × 4 rows, 16 UI pieces for a mobile arcade racing game, 1:1 square image.
Chunky chrome-and-neon arcade style with a pink-to-gold gradient fill and a dark purple outline.
Row 1: start lights: three round lamps on a bar in four states (all off, red, red-red, all green).
Row 2: round speedometer dial face with no numbers; dial needle on its own; boost meter empty bar;
boost meter full bar glowing cyan.
Row 3: checkpoint arch over a road (striped posts, banner with no text); chequered finish arch;
gold trophy; checkpoint flag.
Row 4: control icons in white line art on a dark circle: head tilting left and right; chin down
(accelerate); chin up (brake); open mouth (boost).
No letters or numbers anywhere.
```

Text pieces (the HEADRUSH logo, "CHECKPOINT", "TIME UP", digits 0–9) are best set in the game's font in code, because Gemini often misspells text. If you want a painted logo, prompt: *"Chrome-and-neon 80s arcade wordmark reading exactly HEADRUSH, italic, pink-to-gold gradient, sunset reflection, dark purple outline, on solid magenta #FF00FF."* and check the spelling.

## After export

- **Transparency:** Gemini does not output true transparent PNGs, so every sheet uses magenta #FF00FF. Key it out (for example ImageMagick `magick sheet.png -fuzz 12% -transparent "#FF00FF" out.png`), then check edges for pink fringing.
- **Grid:** resize the sheet to an exact multiple of the cell size before slicing (`magick out.png -resize 1024x1024! -crop 4x4@ +repage frame_%02d.png`).
- **Pixel look:** if the output looks soft, downscale by 4× with nearest-neighbour, then upscale back, to snap it to a clean pixel grid.
- **Consistency:** keep using the first car image as a reference attachment, and regenerate any frame that drifts in size or colour instead of fixing it by hand.
- **Mirroring:** right turns, right-side traffic views and right-leaning props are flipped in code, so only one side is drawn.
