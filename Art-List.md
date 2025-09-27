## Visual Assets

### Player Sprite
**Name:** Player  
**Description:** Main character sprite, a frog named Aro.  
**Type:** 2D Static Image  
**Format:** PNG  
**Comments:** Will have an alternate sprite with its tongue sticking out to signify to the player that it is moving/swinging around.

<img width="256" height="256" alt="frog_idle" src="https://github.com/user-attachments/assets/edd974f5-8177-487a-b426-6643c74f3f09" />


---

### River Tile  
**Name:** RiverDirectionTile  
**Description:** Shows the flow (direction) of the river tiles with a small animation.  
**Type:** 2D Animated Sprite  
**Format:** PNG (Sprite Sheet)  
**Comments:** 8-10 frame animation loop. The direction of the flow is denoted by how the ripples in the animation flow (in the image below, the river tile is flowing to the left). 


<img width="256" height="256" alt="river_flow" src="https://github.com/user-attachments/assets/e3c86cc6-b5a4-4eef-9f6c-7fced0c035b0" />

---

### Obstacle Tile
**Name:** ObstacleTile  
**Description:** The walls that enclose and prohibit movement in the game, denoted by a rock.  
**Type:** 2D Animated Sprite  
**Format:** PNG (Sprite Sheet)  
**Comments:** Slight 5 frame animation loop of the water rippling to give the sprite a sense of animation.


<img width="256" height="256" alt="rock_obs" src="https://github.com/user-attachments/assets/9f1b8dae-c6f4-4e5d-be0d-e401b74c45e5" />

---
### Cattail Tile
**Name:** Cattail Tile  
**Description:** A cattail that the player can grapple around to change direction with.  
**Type:** 2D Static Image  
**Format:** PNG  
**Comments:** N/A


<img width="256" height="256" alt="cattail_obs" src="https://github.com/user-attachments/assets/86f23bc0-e49d-444a-a466-d0ad354008d5" />

---

### Whirlpool Tile  
**Name:** WhirlpoolTile   
**Description:** A 4x4 whirlpool tile that acts as a teleporter to another whirlpool tile.  
**Type:** 2D Animated Sprite  
**Format:** PNG (Sprite Sheet)  
**Comments:** 13 frame animation loop.  


<img width="256" height="256" alt="river_whirlpool" src="https://github.com/user-attachments/assets/2449b6b8-fde3-4f5c-8dc5-4d09bc12cd28" />

---

### Goal Tile 
**Name:** Goal Tile  
**Description:** The tile that represents the level’s exit in the form of a lilypad. The player must reach this tile to complete the stage.  
**Type:** 2D Static Image  
**Format:** PNG  
**Comments:** Marks the end of a level.  

<img width="256" height="256" alt="river_lilypad" src="https://github.com/user-attachments/assets/851211e9-d3d1-4478-92bc-1afda3f56f8b" />


---

### Collectible Item  
**Name:** FlyCollectible  
**Description:** Small glowing collectible object meant to mimic a firefly.  
**Type:** 2D Static Image  
**Format:** PNG  
**Comments:** Largely different color scheme from the other sprites so that it stands out against the background.

<img width="256" height="256" alt="collectible_bug" src="https://github.com/user-attachments/assets/7abac242-ddd8-45da-a346-5ab72a9dce75" />

---

### UI Elements  
**Name:** SideBarIcons  
**Description:** Timer, Hearts, Fireflies, Level.  
**Type:** 2D Static Image  
**Format:** PNG  
**Comments:** Flat and minimal style off to the side of the playable game window.  

![UI](https://i.gyazo.com/93cb8ba7e68a7f6d712efc7559b114bb.png)

---

## Audio Assets

### Main Menu Music  
**Name:** MainTheme  
**Description:** Theme music that plays during the main menu and settings.  
**Type:** Music  
**Format:** MP3, 48.0 kHz, 24-bit, 192kbps  
**Comments:** Should feel calm but inviting.  

---

### Level Music  
**Name:** LevelTheme  
**Description:** Background theme that loops during gameplay.  
**Type:** Music  
**Format:** MP3, 48.0 kHz, 24-bit, 192kbps  
**Comments:** Faster-paced, engaging rhythm.  

---

### Collect Item SFX  
**Name:** CollectGemSFX  
**Description:** Plays when a gem/coin is collected.  
**Type:** SFX  
**Format:** WAV, 48.0 kHz, 24-bit  
**Comments:** Bright “ding” tone.  

---

### Player Movement SFX  
**Name:** PlayerMovementSFX  
**Description:** Plays when the player is moving in the river.  
**Type:** SFX  
**Format:** WAV, 48.0 kHz, 24-bit  
**Comments:** A breeze-like sound that incites movement.  

---

### Player Grapple SFX  
**Name:** PlayerGrappleSFX  
**Description:** Plays when the player grapples onto a totem pole.  
**Type:** SFX  
**Format:** WAV, 48.0 kHz, 24-bit  
**Comments:** A sharp whip sound.  

---

### Player Damage SFX  
**Name:** PlayerHitSFX  
**Description:** Plays when the player takes damage from hitting an obstacle tile.  
**Type:** SFX  
**Format:** WAV, 48.0 kHz, 24-bit  
**Comments:** Sharp sound to indicate pain/hit.  

---

### Player Win SFX  
**Name:** PlayerWinSFX  
**Description:** Plays when the player wins a level.  
**Type:** SFX  
**Format:** WAV, 48.0 kHz, 24-bit  
**Comments:** Happy and uplifting sound.  

---

