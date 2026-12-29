<div align="center">

# Anexy New Year Models

**A set of 9 festive 3D models for Minecraft Bedrock Edition**

Decorate your hub, spawn or survival world with a Christmas tree, Santa, a sleigh full of gifts and garlands that glow in the dark.

<img src="preview/scene.png" width="860" alt="New Year scene with a Christmas tree, street lamps, a snowman, gifts and garlands">

[Models](#models) · [Features](#features) · [Installation](#installation) · [Usage](#usage) · [License](#license)

</div>

---

## Models

<table>
  <tr>
    <td align="center" width="33%"><img src="preview/tree.png" width="260" alt="Christmas tree"><br><b>Christmas Tree</b><br><code>anexy:xmas_tree</code></td>
    <td align="center" width="33%"><img src="preview/santa.png" width="260" alt="Santa"><br><b>Santa</b><br><code>anexy:xmas_santa</code></td>
    <td align="center" width="33%"><img src="preview/deer.png" width="260" alt="Reindeer"><br><b>Reindeer</b><br><code>anexy:xmas_deer</code></td>
  </tr>
  <tr>
    <td align="center"><img src="preview/sleigh.png" width="260" alt="Sleigh"><br><b>Sleigh</b><br><code>anexy:xmas_sleigh</code></td>
    <td align="center"><img src="preview/snowman.png" width="260" alt="Snowman"><br><b>Snowman</b><br><code>anexy:xmas_snowman</code></td>
    <td align="center"><img src="preview/gifts.png" width="260" alt="Gifts"><br><b>Gifts</b><br><code>anexy:xmas_gifts</code></td>
  </tr>
  <tr>
    <td align="center"><img src="preview/canes.png" width="260" alt="Candy canes"><br><b>Candy Canes</b><br><code>anexy:xmas_canes</code></td>
    <td align="center"><img src="preview/lamp.png" width="260" alt="Street lamp"><br><b>Street Lamp</b><br><code>anexy:xmas_lamp</code></td>
    <td align="center"><img src="preview/garland.png" width="260" alt="Garland"><br><b>Garland</b><br><code>anexy:xmas_lights</code></td>
  </tr>
</table>

## Features

- **Glowing lights.** The tree, the street lamp, the garland and the reindeer's nose are made to shine at night, including with Vibrant Visuals.
- **Subtle animations.** The star on the tree spins, the garland blinks, and Santa, the reindeer and the snowman move their heads.
- **Adjustable garland.** Set the length from 2 to 24 blocks and the height of the far end.
- **Made for decoration.** The models stay in place and cannot be pushed or damaged.
- **Vanilla-friendly style.** Blocky shapes and pixel textures that fit the look of the game.

## Installation

Requires Minecraft Bedrock Edition **1.21.30** or newer.

1. Download the repository: **Code → Download ZIP**, then unpack it.
2. Copy `resource_pack` to the `resource_packs` folder of your game or server.
3. Copy `behavior_pack` to the `behavior_packs` folder.
4. Enable both packs in your world. They work only together.

## Usage

The commands require operator permissions or cheats enabled.

**Place a model.** The number `90` is the direction it faces:

```
/summon anexy:xmas_tree ~ ~ ~ 90 0
```

**Remove the nearest model:**

```
/event entity @e[type=anexy:xmas_tree,c=1] anexy:remove
```

Replace `anexy:xmas_tree` with the ID of any model above.

### Garland settings

| Event | Range | Meaning |
|---|---|---|
| `anexy:l<number>` | `l4` to `l48` | Length in half blocks: `l20` is 10 blocks |
| `anexy:m<number>` | `m0` to `m48` | Height of the far end in half blocks: `m24` is level, `m28` is 2 blocks higher |

```
/event entity @e[type=anexy:xmas_lights,c=1] anexy:l20
/event entity @e[type=anexy:xmas_lights,c=1] anexy:m28
```

## Project structure

```
resource_pack/    models, textures, animations
behavior_pack/    entities
preview/          images for this page
```

## License

Copyright © 2026 **dennyomi**.

- **Allowed:** free use and changes for your own worlds and servers.
- **Not allowed:** selling the files, re-uploading them elsewhere or claiming them as your own work. Please share the link to this page instead.

See [LICENSE](LICENSE) for the full terms.
