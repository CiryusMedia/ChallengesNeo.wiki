# Challenges

Challenges are what makes this plugin interesting. To choose a challenge, use `/challenge` to open the challenge ui.

**Keep in mind:**
_Only one of each challenge subtype can be active at once to avoid compatibility issues and code that gets double-executed_

# Currently available challenges

- `Random Blocks Full`
- `Random Blocks Loottable`
- `Random Mobs Full`
- `Random Mobs Loottable`

## Random Challenges

There are currently two types of random challenges: `Full` and `Loottable`
`Full` challenges randomise everything of their specific type. This means that there is no randomisation pattern (e.g. every grass block drops the same randomised item).

`Loottable` challenges randomise everything of their specific type based on a loottable that gets randomised at plugin startup. This means that the randomisation is pattern based (e.g. every grass block drops the same randomised item)

### Random Blocks Full

Description: `Makes every blockdrop random, not with a pattern, just straight up random.`

Interner Name: `RandomBlocksFull`

displayName: `Random Blocks Full`

type: `random`

subType: `randomBlocks`

### Random Blocks Loottable

Description: `Makes every blockdrop random, with a pattern, making it predictably random.`

Interner Name: `RandomBlocksLoottable`

displayName: `Random Blocks Loottable`

type: `random`

subType: `randomBlocks`

### Random Mobs Full

Description: `Makes every Mobdrop random, not with a pattern, just straight up random`

Interner Name: `RandomMobsFull`

displayName: `Random Mobs Full`

type: `random`

subType: `randomBlocks`

### Random Mobs Loottable

Description: `Makes every Mobdrop random, with a pattern, making it predictably random`

Interner Name: `RandomMobsLoottable`

displayName: `Random Mobs Loottable`

type: `random`

subType: `randomBlocks`