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
| Object Name | Description | Components | Prefab? |
|-------------|-------------|------------|---------|
| Player      | Main character controlled by player | Movement, Health, Sprite Renderer | Yes |
| Enemy       | Hostile AI character | AI Script, Collider | Yes |
| Collectible | Item picked up for score/progress | Sprite Renderer, Trigger Collider | No |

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
