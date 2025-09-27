# ⚙️ Technical Design Document

## Game Engine, Platform, Other Software
- **Engine**: Godot
- **Platform**: PC (Windows 10+)
- **Other Tools**: Audacity, 

---

## Scene State Diagram
![Scene State Diagram](https://i.gyazo.com/c5d509fb73fd851534612c31060515eb.png)

---

## Game Object / Component Diagrams
![Object/Component Diagram](link-to-diagram.png)

---

## Game Object List
**Player**  
(Prefab)  

**Description**  
Represents the frog, Aro, the main character controlled by the player. Can rotate, grapple cattails, and collect fireflies.  

**Tags**  
Player  

**Required Components**  
- Transform  
- Sprite Renderer  
- Collider  
- PlayerController  
- GrappleTongue  
- HealthSystem  

**Related Game Objects**  
- Parent: n/a  
- Children: n/a  
- Associations: Firefly Collectible, Level Manager, HUD  

**Comments**  
This prefab is used for all levels and is the only direct player-controlled object.  

---

**Rock Tile**  
(Prefab)  

**Description**  
A static obstacle that blocks the player’s path.  

**Tags**  
Obstacle  

**Required Components**  
- Transform  
- Sprite Renderer  
- Collider  

**Related Game Objects**  
- Parent: n/a  
- Children: n/a  
- Associations: TileMap  

**Comments**  
Acts as an immovable barrier. Colliding with it costs the player one heart and restarts the level.  

---

**Water Tile**  
(Prefab)  

**Description**  
River tile that carries the player in a fixed direction at constant speed.  

**Tags**  
Water  

**Required Components**  
- Transform  
- Sprite Renderer  
- WaterCurrent  

**Related Game Objects**  
- Parent: n/a  
- Children: n/a  
- Associations: Player  

**Comments**  
Forms the main puzzle terrain. Direction is defined per tile.  

---

**Cattail Tile**  
(Prefab)  

**Description**  
Anchor object the player can grapple with their tongue.  

**Tags**  
Anchor  

**Required Components**  
- Transform  
- Sprite Renderer  
- GrappleAnchor  

**Related Game Objects**  
- Parent: n/a  
- Children: n/a  
- Associations: Player  

**Comments**  
Allows Aro to swing and redirect his movement vector.  

---

**Whirlpool Tile**  
(Prefab)  

**Description**  
Teleports the player to its paired whirlpool.  

**Tags**  
Portal  

**Required Components**  
- Transform  
- Sprite Renderer  
- WhirlpoolPortal  

**Related Game Objects**  
- Parent: n/a  
- Children: n/a  
- Associations: Player  

**Comments**  
Always comes in pairs, defined per level.  

---

**Goal Tile**  
(Prefab)  

**Description**  
Target tile to complete a level.  

**Tags**  
Goal  

**Required Components**  
- Transform  
- Sprite Renderer  
- GoalTrigger  

**Related Game Objects**  
- Parent: n/a  
- Children: n/a  
- Associations: Level Manager  

**Comments**  
Marks the end of the puzzle. Completion is valid only if fireflies and time conditions are met.  

---

**Firefly Collectible**  
(Prefab)  

**Description**  
Small glowing collectible object, functions like coins in Mario.  

**Tags**  
Collectible  

**Required Components**  
- Transform  
- Sprite Renderer  
- Collider (Trigger)  
- CollectibleBehavior  

**Related Game Objects**  
- Parent: n/a  
- Children: n/a  
- Associations: HUD, Player  

**Comments**  
Adds to the firefly counter when collected. Required for winning the game.  

---

**HUD**  

**Description**  
Heads-up display for timer, hearts, firefly counter, and current level.  

**Tags**  
UI  

**Required Components**  
- HUDController  
- Timer  
- HeartDisplay  
- FireflyCounter  
- LevelText  

**Related Game Objects**  
- Parent: n/a  
- Children: n/a  
- Associations: Game Manager  

**Comments**  
Shown alongside the 16×16 play area in all levels.  

---

**Game Manager**  

**Description**  
Handles overall game logic, state transitions, and win/lose checks.  

**Tags**  
Management  

**Required Components**  
- GameManagerScript  

**Related Game Objects**  
- Parent: n/a  
- Children: n/a  
- Associations: Player, HUD, Menus, Levels  

**Comments**  
Tracks global progress such as fireflies collected, lives, and current level.  

---

**Menus (Main, Settings, Pause, Win, Lose)**  
(Prefabs)  

**Description**  
Handles player navigation between gameplay and non-gameplay screens.  

**Tags**  
SceneManagement  

**Required Components**  
- Canvas  
- MenuController  
- Button Scripts  

**Related Game Objects**  
- Parent: n/a  
- Children: n/a  
- Associations: Game Manager  

**Comments**  
Provide simple navigation functionality.  

---

## Component List and Flowcharts
- **Component Descriptions**:
  - **MovementController**: Handles input and movement. *(Engine provided: Yes/No)*
  - **HealthSystem**: Tracks damage and player health. *(Engine provided: No)*
  - **EnemyAI**: Governs enemy behavior. *(Engine provided: No)*

- **Flowcharts**:
  ![Flowchart Example 1](link-to-flowchart1.png)
  ![Flowchart Example 2](link-to-flowchart2.png)
  ![Flowchart Example 3](link-to-flowchart3.png)

---
