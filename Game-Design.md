# 📝 Game Design Document

## Overview
- **Game Concept Summary**: When word pollution downstream reaches the garden, one brave frog must journey down the river to investigate whilst navigating its labyrinth-like branches.
- **Theme / Mood**: The game will be casual and focus on solving the puzzles of the river's terrain while testing your timing as the player keeps up with the water's current.
- **Target Audience**: It's a light-hearted puzzle game. It won't require prerequisite knowledge of the narrative or experience with this style of game. It's quick to pick up for newcomers but also something more experienced players might enjoy as they try to pass obstacles faster or more efficiently.

---

## Overall Game Concepts
- **Formal Elements**:
  - **Players:** Single player
  - **Objectives:** The goal is to navigate each stage's board, with or against the current, and reach the goal tile on the other side.
  - **Rules:** Every water tile will have a direction it carries the player in at a constant speed. The player can grapple a cattail object to swing around and access areas without following the current. Some levels may contain a pair of whirlpool tiles that will teleport the player between the two upon contact.
  - **Resources:** The frog, Aro, begins each level with 3 lives (hearts). The player can also collect fireflies scattered through levels.
  - **Conflict:** The player must overcome environmental hazards, mainly rock tiles that block movement, rushing currents that force movement, and a time limit that pressures players to solve the puzzle quickly. Hitting an obstacle causes Aro to lose a heart and restart the level.
  - **Boundaries:** Levels are confined to grid-based puzzle layouts defined by river tiles, rocks, whirlpools, and cattails. The player can only move Aro in four cardinal directions, with no diagonal movement.
  - **Outcome:** A play session ends when either the goal tile is reached (success), the timer runs out (failure), or Aro loses all hearts (failure).

- **Dramatic Elements**:
  - **Challenge:** The player must combine timing-based movement (keeping up with the current and swinging at the right time) with puzzle-solving (finding the correct path through each stage).
  - **Premise:** The frog Aro journeys down the river to find the source of the pollution threatening his garden.
  - **Character:** Aro is represented as a simple 2D sprite frog.
  - **Story:** Each stage represents a deeper section of the river. As Aro progresses, the currents grow faster and the puzzles more complex, leading him closer to discovering the pollution’s origin.
  - **Theme:** The theme is not heavily narrative-driven, but the backdrop of environmental pollution provides context for Aro’s quest.

---

## Game Genre and Related Games
- **Genre**: Puzzle Adventure / Action Puzzle with timing-based movement.
- **Inspirations / Related Games**:
  - Frogger – classic timing-based movement and hazard avoidance.

<div align="center">
  <img src="https://happyhopper.org/images/frogger-game-card.png" alt="Frogger" width="400"/>
</div>

   - Chip’s Challenge – tile-based puzzles with obstacles and movement restrictions.

<div align="center">
  <img src="https://static0.polygonimages.com/wordpress/wp-content/uploads/2025/06/chip-s-challenge-is-free-on-steam.jpg" alt="Chip’s Challenge" width="400"/>
</div>

---

## Gameplay Features and Mechanics

- **Interactions & Rules**:
  - **Player Actions**:  
    - **Directional Input**: The player can press directional keys to rotate Aro (the frog) so that he faces up, down, left, or right. This does not move the frog but changes the orientation for other actions.  
    - **Tongue Grapple**: By pressing a designated button, Aro extends his tongue. If it latches onto a cattail tile, Aro becomes anchored. Pressing the button again releases him, propelling him in the direction he is currently facing, using that vector to launch into the river’s current.  
  - **Limitations**:  
    - **Time Limit**: Each level begins with a countdown timer. If it reaches zero before Aro reaches the goal, the player fails the level.  
    - **Lives (Hearts)**: Aro starts with three hearts. Colliding with an obstacle (e.g., rock tile) costs one heart and resets the level from the start. Losing all hearts results in failure.  
    - **Forced Movement**: Once in the water, Aro is carried by current tiles in their fixed direction at a constant speed, limiting precise control.  
    - **Environmental Boundaries**: Rock tiles and the edges of the map confine the player’s movement to the designed puzzle layout.  

- **Objectives, Conflict & Outcome**:
  - **Winning Conditions**:  
    - Reach the **goal tile** to complete the level.  
    - Collect as many **fireflies** as possible while navigating the stage.  
    - At the end of the five-level sequence, the player must have collected a minimum number of fireflies (e.g., **X total fireflies**) to fully succeed.  
  - **Losing Conditions**:  
    - Running out of **time** before reaching the goal tile.  
    - Losing all **hearts** by colliding with obstacles.  
    - Finishing all levels without the required total number of fireflies.  


***
- **Menus & Interfaces**:
  - **Main Menu**:  
    - A simple title screen with the game logo and three buttons: **Play**, **Settings**, and **Quit**.  
    - The Settings menu will allow players to adjust audio levels and toggle fullscreen/windowed mode.  
    - The interface will be minimal, styled with the same natural/river aesthetic as the game world.  
<div align="center">
  <img width="755" height="463" alt="main_menu" src="https://github.com/user-attachments/assets/1a91da58-fd97-4ffc-b4aa-4076b7030c19" />
</div>


***

  - **In-Game HUD**:  
    - The main play area is a **16x16 tile square grid** where Aro navigates the river.  
    - To the right of this grid, the HUD displays essential information:  
      - **Timer** (remaining time for the level)  
      - **Hearts** (remaining lives)  
      - **Firefly Counter** (fireflies collected)  
      - **Current Level** (e.g., Level 1/5)  
<div align="center">
  <img width="775" height="463" alt="ingame_hud" src="https://github.com/user-attachments/assets/b9f8a1c0-754d-4dbe-bfcb-00217e828940" />
</div>


***

  - **Pause Menu**:  
    - Accessible during gameplay.  
    - Options include: **Resume**, **Restart Level**, **Settings**, and **Quit to Main Menu**.  
<div align="center">
  <img width="775" height="463" alt="pause_menu" src="https://github.com/user-attachments/assets/dda23b38-8bc0-4ebc-9d8b-6fed4c598037" />
</div>
