Challenges are what makes this plugin interesting. To choose a challenge, use `/challenge` to open the challenge ui.

**Keep in mind:**
Only one of each challenge subtype can be active at once to avoid compatibility issues and code that gets double-executed

# Currently available challenges

- [Random Blocks Full](https://github.com/CiryusMedia/ChallengesNeo/wiki/Challenges#random-blocks-full)
- [Random Blocks Loottable](https://github.com/CiryusMedia/ChallengesNeo/wiki/Challenges#random-blocks-loottable)
- [Random Mobs Full](https://github.com/CiryusMedia/ChallengesNeo/wiki/Challenges#random-mobs-full)
- [Random Mobs Loottable](https://github.com/CiryusMedia/ChallengesNeo/wiki/Challenges#random-mobs-loottable)

## Random Challenges

There are currently two types of random challenges: `Full` and `Loottable`

`Full` challenges randomise everything of their specific type. This means that there is no randomisation pattern (e.g. every grass block drops the same randomised item).

`Loottable` challenges randomise everything of their specific type based on a loottable that gets randomised at plugin startup. This means that the randomisation is pattern based (e.g. every grass block drops the same randomised item)

### Random Blocks Full

Description: `Makes every blockdrop random, not with a pattern, just straight up random.`

Internal name: `RandomBlocksFull`

Display name: `Random Blocks Full`

Type: `random`

Subtype: `randomBlocks`

### Random Blocks Loottable

Description: `Makes every blockdrop random, with a pattern, making it predictably random.`

Internel name: `RandomBlocksLoottable`

Display name: `Random Blocks Loottable`

Type: `random`

Subtype: `randomBlocks`

### Random Mobs Full

Description: `Makes every Mobdrop random, not with a pattern, just straight up random`

Internal name: `RandomMobsFull`

Display name: `Random Mobs Full`

Type: `random`

Subtype: `randomBlocks`

### Random Mobs Loottable

Description: `Makes every Mobdrop random, with a pattern, making it predictably random`

Internal name: `RandomMobsLoottable`

Display name: `Random Mobs Loottable`

Type: `random`

Subtype: `randomBlocks`

## Commands

### /challenge

`/challenge [random] <challenge> [on|off|true|false]`

Used for managing challenges. Without any arguments the challenge ui gets opened. with the first argument, the category, the ui for the category gets opened. The second challenge argument grant access to the state of the challenge. If there isn't a fourth argument to activate or deactivate the challenge, it queries for its current activation state

*Examples*

`/challenge random`
`/challenge random randommobsfull`
`/challenge random randomblocksloottable`

## Permissions

### `challenge.challenges.view`

View the challenge ui

Default permission level: `true` (Everyone has this permission by default)

### `challenge.challenges.change`

Activate or deactivate challenges

Default permission level: `op` (Every operator has the permission)