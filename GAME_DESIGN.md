# Game Design Document: One Line a Day

## 1. Game Concept
**One Line a Day** is a procedurally generated exploration/survival game where the environment is shaped by cellular automata logic. The title suggests a focus on incremental progress or a world that evolves in "lines" or layers over time. 

### Core Vision
To create an organic, unpredictable world using simple mathematical rules, providing a unique landscape for every play session.

---

## 2. Engineering Architecture

### Technical Stack
- **Language**: Python 3.12+
- **Graphics Library**: `pyray` (Raylib wrapper)
- **Data Structure**: Dictionary-based grid for efficient sparse storage (if needed) or 2D array for fixed bounds.

### Main Components
- **Grid System**: A coordinate-based system where each cell represents a tile (Solid Wall = 1, Fake Wall = 2, Floor = Empty).
- **Generation Engine**: Uses a random seed to initialize the grid and a "smoothing" algorithm to refine it. Includes a post-processing step to add fake walls near real ones.
- **Continuous Movement**: A time-buffered input system allowing players to hold keys for smooth, controlled navigation.

---

## 3. Game Logic & Algorithms

### Fake Walls
- **Logic**: After cave generation, identify floor tiles adjacent to walls.
- **Probability**: 10% chance to convert such a floor tile into a "Fake Wall".
- **Visuals**: Identical to `DARKGRAY` walls.
- **Physics**: Ignored by the player's collision detection.

### The Virus (Enemies)
- **Logic**: A PURPLE square that chases the player.
- **Movement**: Moves toward the player every 0.5 seconds.
- **Multiplication**: Every 10 seconds, each existing Virus square creates a new one at its current position.
- **Constraints**: Enemies are blocked by static walls AND the player's trail. Players can use their trail to trap viruses!
- **Collision**: Touching a virus results in a "CAUGHT BY THE VIRUS!" game over.
The heart of the game is the CA algorithm, commonly used for cave generation in roguelikes.

#### The Process:
1. **Initialization**: Fill the grid with a random distribution of "Alive" (Wall) and "Dead" (Floor) cells (e.g., 45% Wall).
2. **Smoothing (The Evolution)**:
   - For each cell, count its 8 neighbors.
   - **Rule 1**: If a cell is a Wall and has fewer than 4 Wall neighbors, it becomes a Floor (Death).
   - **Rule 2**: If a cell is a Floor and has more than 4 Wall neighbors, it becomes a Wall (Birth).
3. **Iteration**: Repeat the smoothing process 3–5 times to create solid clusters and open spaces.

### Coordinate System
- **TILE_SIZE**: 16x16 pixels.
- **NEIGHBOUR_OFFSET**: A list of relative coordinates to quickly check surrounding cells.

---

## 4. Feature Roadmap

### Phase 1: Foundations (Current)
- [x] Basic window initialization.
- [x] Random grid generation.
- [x] Implement neighbor counting logic.
- [x] Implement smoothing iterations.

### Phase 2: Interactivity
- [x] Keyboard input to trigger smoothing (Spacebar).
- [x] Regeneration shortcut (R key).
- [x] Zoom and Pan camera controls. (Note: World fits on screen for now)

### Phase 3: Gameplay Mechanics
- [x] Character movement within the generated caves.
- [x] Collision detection with "Wall" tiles.
- [x] **The "One Line" Mechanic**: The player leaves a permanent trail. The goal is to connect the start to a distant exit without crossing the trail or hitting walls.
- [x] **Daily Challenge**: Use the current date as a seed for the random generation, ensuring everyone plays the same map today.

---

## 5. Engineering Challenges
- **Performance**: Managing a large grid (60x60 = 3600 tiles) every frame.
- **Connectivity**: Ensuring the generated caves are reachable and not isolated "islands" (requires Flood Fill or similar algorithms).
- **Optimization**: Moving from dictionary lookups to a NumPy array if the grid size increases significantly.
