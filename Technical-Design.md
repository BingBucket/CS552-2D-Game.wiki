# ⚙️ Technical Design Document

## Game Engine, Platform, Other Software
- **Engine**: Godot
- **Platform**: PC (Windows 10+)
- **Other Software**: Audacity, BeepBox, Krita, libresprite 

---

## Scene State Diagram
![Scene State Diagram](https://i.gyazo.com/c5d509fb73fd851534612c31060515eb.png)

---

## Game Object / Component Diagrams
<img width="2500" height="600" alt="GO_Flowchart" src="https://github.com/user-attachments/assets/45f44fb3-cca1-46a8-9cc3-cfb2e979f485" />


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
- GrappleTongue  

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

**PlayerController**  

**Description**  
Handles player directional input (Up, Down, Left, Right) to rotate Aro. Works with GrappleTongue to determine release vector when grappling.  

**Requirements**  
- Input system  
- Player Game Object  

**Provided by Engine**  
No (custom script).  

**Comments**  
Ensures the player always has control over Aro’s facing direction.  

![PlayerController Flowchart](https://i.gyazo.com/c3dca94085411a8469da44a486cc4c43.png)

---

**GrappleTongue**  

**Description**  
Controls the tongue grapple mechanic. Extends tongue on button press, attaches to cattail if hit, and releases Aro in current facing direction on second press.  

**Requirements**  
- PlayerController  
- Collider (for detecting cattails)  

**Provided by Engine**  
No (custom script).  

**Comments**  
Core mechanic unique to Aro.  

<img width="3000" height="550" alt="tongue flowchart" src="https://github.com/user-attachments/assets/6c38cb36-face-4185-8232-75928e88f03f" />


---

**HealthSystem**  

**Description**  
Tracks the player’s lives (3 hearts). Subtracts a heart on obstacle collision, resets the level if hearts remain, or triggers Lose Menu if hearts = 0.  

**Requirements**  
- Player Game Object  
- Collider for obstacle detection  

**Provided by Engine**  
No (custom script).  

**Comments**  
Controls survival conditions across all levels.  

![HealthSystem Component](https://i.gyazo.com/82818a55d337048f9b67edfd51ab941b.png)

---

**WaterCurrent**  

**Description**  
Applies constant directional force to the player when on a water tile.  

**Requirements**  
- Water Tile Game Object  
- Player detection  

**Provided by Engine**  
No (custom script).  

**Comments**  
Primary environmental mechanic that drives puzzle challenge.  

---

**WhirlpoolPortal**  

**Description**  
Teleports the player to a paired whirlpool tile upon collision.  

**Requirements**  
- Whirlpool Tile Game Object  
- Reference to paired whirlpool  

**Provided by Engine**  
No (custom script).  

**Comments**  
Always defined in pairs, with dependencies configured at level design time.  

---

**CollectibleBehavior**  

**Description**  
Handles firefly collectible logic. Increments counter when player overlaps and removes object from scene.  

**Requirements**  
- Firefly Game Object  
- HUD reference  

**Provided by Engine**  
No (custom script).  

**Comments**  
Fireflies are essential for winning the game.  

---

**HUDController**  

**Description**  
Controls the display of timer, hearts, firefly counter, and level text. Updates HUD values during gameplay.  

**Requirements**  
- HUD Game Object  
- Game Manager data  

**Provided by Engine**  
Partially (UI rendering provided by Godot, logic scripted).  

**Comments**  
Displayed alongside the 16×16 tile grid.  

---

**GameManagerScript**  

**Description**  
Manages overall game state. Tracks current level, total fireflies, lives, and triggers scene transitions (Win/Lose conditions).  

**Requirements**  
- Game Manager Game Object  
- References to Player, HUD, and Menus  

**Provided by Engine**  
No (custom script).  

**Comments**  
Central authority for level flow and win/lose logic.  

---
**Transform**  
(Provided)  

**Description**  
Responsible for containing data and performing operations related to position, rotation, and scale.  

**Requirements**  
n/a  

**Provided by Engine**  
Yes  

**Comments**  
Will be provided by the Game Engine.  

---

**RigidBody2D**  
(Provided)  

**Description**  
Imparts classic mechanics such as forces and velocity.  

**Requirements**  
- Location  
- Spin  

**Provided by Engine**  
Yes  

**Comments**  
Works with both Transform and Collider components.  

---

**Collider**  
(Provided)  

**Description**  
A simple geometry that detects collisions, working with the physics system provided by the game engine.  

**Requirements**  
- Location  

**Provided by Engine**  
Yes  

**Comments**  
Works alongside the Physics System provided by the Game Engine.  

---

**Sprite Renderer**  
(Provided)  

**Description**  
Contains an image that is drawn for a Game Object.  

**Requirements**  
- Location  

**Provided by Engine**  
Yes  

**Comments**  
Includes a “Material” property where a Texture2D is assigned.  

---

**Animator**  
(Provided)  

**Description**  
Contains animated sequences used by Game Objects.  

**Requirements**  
- Location  

**Provided by Engine**  
Yes  

**Comments**  
Used mainly by animations such as the player, enemies, or effects.  

---

**Camera**  
(Provided)  

**Description**  
Acts as the lens through which the world is viewed.  

**Requirements**  
n/a  

**Provided by Engine**  
Yes  

**Comments**  
One camera is typically required per scene.  

---

**GUI Label (Text)**  
(Provided)  

**Description**  
Displays text as a UI element.  

**Requirements**  
n/a  

**Provided by Engine**  
Yes  

**Comments**  
Used in HUD and menus for timers, scores, and labels.  

---

**GUI Image (Image)**  
(Provided)  

**Description**  
Displays an image as a UI element within the Canvas.  

**Requirements**  
- Sprite Asset  

**Provided by Engine**  
Yes  

**Comments**  
Used in HUDs and menus to show graphics.  

---

**Canvas Renderer (Canvas)**  
(Provided)  

**Description**  
Draws UI elements for the Canvas Game Object.  

**Requirements**  
- Render Camera  

**Provided by Engine**  
Yes  

**Comments**  
Handles all 2D UI rendering.  

---

**RectTransform**  
(Provided)  

**Description**  
Used by Canvas objects to control location and scaling of UI elements.  

**Requirements**  
n/a  

**Provided by Engine**  
Yes  

**Comments**  
Fundamental component for positioning UI.  

---

**GUI Button (Button)**  
(Provided)  

**Description**  
Provides a button UI element and clicking functionality.  

**Requirements**  
- On Click  
- Location  

**Provided by Engine**  
Yes  

**Comments**  
The On Click action can be configured to trigger functions in scripts.  

---

**Audio Source**  
(Provided)  

**Description**  
Contains a reference to an audio asset file to be played in the game.  

**Requirements**  
- Audio Asset  

**Provided by Engine**  
Yes  

**Comments**  
Responsible for playing sound effects and music.  

---

**Audio Listener**  
(Provided)  

**Description**  
Acts as the “ear” and combines all audio sources into the final audio output.  

**Requirements**  
n/a  

**Provided by Engine**  
Yes  

**Comments**  
Only one Audio Listener should exist per scene.  

---

**Audio Clip**  
(Provided)  

**Description**  
Container for an audio file to be played by an Audio Source and heard by an Audio Listener.  

**Requirements**  
- Audio Source  
- Audio Listener  

**Provided by Engine**  
Yes  

**Comments**  
Used for both sound effects and music.  

