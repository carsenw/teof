# The Essence of Frequency Documentation

## Proposal for CSC30 Major Project

For this project, I plan to create a music-based dodging game using some music I made in the past. The set of twelve songs I made were built around the idea that the musical elements of tempo and pitch are related because they are both just measures of frequency, and how there's only a finite set of unique ones (because doubling or halving a frequency keeps it the same in a way, only changing the octave). Each song is in a different one of the twelve musical keys, and each one has a different tempo (relitavely evenly spaced by frequency in a similar way to how the keys are). I plan to have my game, The Essence of Frequency, reflect the order and simplicity of these patterns. It will likely also work well with my style of creating games, with simple but funcitonal game mechanics and visuals.

The player will be able to explore a main world area, and play levels from portals in the world. The levels will have the player in a capsule that moves around the level area, having to avoid obstacles/attacks for the duration of the level. Each level will be built around a different song.

## Features List

- [x] Title screen
- [ ] Introduction/opening cutscenes
- Main world area
    - Player
        - [x] Movement
        - [ ] Special movement (slow/fast)?
        - [ ] Smooth player following view?
    - World features
        - [x] Walls
        - [ ] World elements
            - [ ] Gates (opened with level points)
            - [ ] Other elements?
        - [x] World areas
            - [ ] Obstacles
                - [ ] Rewinding on player collision
                - [ ] Hit counter, failing, and checkpoints?
            - [x] Level portals
                - [x] Best score
                - [x] Song info
                - [ ] Level icons?
                - [ ] Portal entering animation?
            - [x] Ambient music
            - [x] Area backgrounds
    - [x] Level completions/points count
    - [x] Background
- Levels
    - Player
        - [x] Movement
        - [ ] Special movement (slow/fast, move with capsule)?
    - Level content
        - [x] Music
        - [x] Capsule movement
            - [x] Background animation
            - [x] View size animation
            - [ ] Additional screen animations?
            - [ ] Tempo changes
            - [ ] Player and/or camera frame of reference?
            - [ ] Different capsule shapes?
        - [x] Obstacles
            - [x] Basic movement
            - [x] Player collision
            - [x] Different obstacle shapes
            - [x] Warning and fading
    - Progress
        - [x] Start animation
        - [x] Progress indicator
        - [x] Completion animation
        - [x] Level Rewinding
        - [x] Hit counter
        - [x] Level Failing
- [x] Pause menu
    - [x] Basic Functions
    - [x] Settings
    - [x] Controls info
- Game data
    - [ ] World area
    - [ ] Levels
    - [ ] Progress saving?

## Testing

### Tester 1 - 2026-06-25

- Suggested adjusting the feel of how the player moves in the capsule, maybe having the capsule move slower
- Initially assumed background shapes could be interacted with, so these shapes should be made less prominent
- Found bug where portal "play level" buttons could be clicked from the pause menu, crashing the game
- Found bug where obstacles spawn wrong if a level is reentered

### Tester 2 - 2026-06-07

- Found problem with loading music when starting game, didn't allow game to start
- Discovered that some combinations of key presses cause unexpected movement
- Initially confused if obstacles were to be avoided or not
- Thought it was possible to make more interesting capsule shapes
- Suggested adding escape key to pause

### Tester 3 - 2026-06-07

- Thought world could be a little more interesting

### Tester 4 - 2026-06-07

- Thought player square model is slightly simple
- Said the game has good potential
- Thought boss battle levels would be cool
- Suggested putting more thought into visual detail
- Thought interesting game mechanics could be added

### Tester 1 - 2026-07-15

- Found that the game is laggy and crashes on Apple devices
- Suggested possibly having the player move with the capsule

### Tester 5 - 2026-07-15

- Thought level was too hard for a beginning level, and would work better for a later level
- Suggested making the player movement less fast, or being able to move at different speeds

### Tester 1 - 2026-08-26

- Found warning time for center of circles in second level was short

### Tester 4 - 2026-08-26

- Suggested adding volume control

### Tester 5 - 2026-08-26

- Suggested adding a way to show players all the controls
- Suggested adding more lines in health bar to show individual lives

### Tester 5 - 2026-10-24

- Agreed with the edit to the first level's lasers
- Suggested a practice mode for levels
- Felt the levels got progressively harder

### Tester 1 - 2026-10-28

- Agreed I should add more warning for a part of the first level
- Suggested I should perfect levels after making them all
- Agreed that a story or theme would add to the game