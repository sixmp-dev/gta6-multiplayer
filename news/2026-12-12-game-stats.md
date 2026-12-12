# A little bit of stats: the game client, taken apart

*2026-12-12 · Stats · Rey*

> In our first two days we took the game client fully apart. How many files, scripts, clothes, tuning parts and bones it has, plus a few odd finds.

In our first two days of work we took the game client fully apart. Here is a bit of what we can share.

## Numbers

- **309,316 files** and 1.78 billion objects in the world, 226 million of them blades of grass.
- **746 scripts**, 32.7 million instructions and 299,257 functions in the game code.
- **2,714 character models**, 261 of them animals.
- **65,871 clothing items** and 36,951 ready-made outfits.
- **61,439 tuning parts** across 882 slots. The Banshee alone has 20 factory configurations.
- **112 weapon types** and 3,338 attachment types.
- **1,962 interiors** and 136 race tracks.
- **857 input actions.** GTA V had 361.
- **869 bones** on the main character, hundreds of them in the face. Pedestrians differ even within one model: from 831 to 880 bones.

## Facts

- **The main character has a dedicated clothing slot for pubic hair.** The variant is literally called curly thick full. Chest hair and leg hair get their own slots too.
- **The body settings include a "plastic breasts" slider** and a "muffin" slider for the fat that hangs over the belt.
- **The weight on the character card is not random.** The game shows 200 for lean, 205 for average and 237 for "overweight strong".
- **The AI code has a check for "is this pedestrian sexy"** and a separate flag for "hurried sexy females".
- **Another AI condition: "has it moved since it last pooped".**
- **There is a dedicated spawner for alligators that come to corpses.**
- **Drunkenness with its own profiles**, a hangover sound, sweatiness, hunger and a "toilet state".

The last few items are things that exist in the client code. We have not yet checked whether all of these mechanics actually run in the game.

All of this goes into six.mp multiplayer.

---
Originally published on [https://sixmp.dev/devlog/game-stats](https://sixmp.dev/devlog/game-stats?lang=en)
