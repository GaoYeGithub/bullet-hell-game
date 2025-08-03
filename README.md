# Bullet Hell Game

![Game](https://hc-cdn.hel1.your-objectstorage.com/s/v3/317ac278e7125b4f7379e67b6b65df9c74199152_demo.gif)
<img width="644" height="481" alt="boss" src="https://github.com/user-attachments/assets/2272f4da-e635-4403-9ed4-fada293837bd" />


## Overview
Bullet Hell is a fast-paced shooter game where you control a player through waves of enemies. Your goal is to survive as long as possible while scoring points by defeating enemies and not dying.

## How to Play

### Controls
- **Arrow Keys**: Move your player
- **Z Key**: Shoot bullets
- **X Key**: Bomb
	- Clears all enemy bullets on screen
	- Makes player invincible during effect
- **Shift Key**: Focus mode (slower movement, hitbox shown)
- **ESC**: Pause game

### Player
![Player Ship](images/player0.png)
- Health: 2 hits before game over
- Hitbox (visible in focus mode):
  ![Hitbox](images/hitbox.png)

## Enemies

### Common Enemies
| Enemy Type | Image | Health | Points | Spawn Level |
|------------|-------|--------|--------|-------------|
| Type 4 | ![Enemy Type 4](images/fairy4_0.png) | 10 HP | 10 | Level 1 |
| Type 5 | ![Enemy Type 5](images/fairy5_0.png) | 15 HP | 15 | Level 1 |

### Boss Enemies
| Enemy Type | Image | Health | Points | Spawn Level |
|------------|-------|--------|--------|-------------|
| Type 1 | ![Boss Type 1](images/fairy1_0.png) | 35 HP | 30 | Level 2 |
| Type 2 | ![Boss Type 2](images/fairy2_0.png) | 40 HP | 35 | Level 3 |
| Type 3 | ![Boss Type 3](images/fairy3_0.png) | 45 HP | 50 | Level 4 |

## Power-ups & Drops

### Collectible Items
| Item Type | Image | Effect |
|-----------|-------|--------|
| Points (Small) | ![Point Drop](images/drop0.png) | +5 points |
| Points (Large) | ![Large Point](images/drop1.png) | +10 points |
| Extra Life | ![Life Drop](images/drop2.png) | +1 life (max 3) |
| Bomb | ![Bomb Drop](images/drop3.png) | +1 bomb (max 3) |


## Difficulty Progression
- **Level 1** (0-30 seconds): Common enemies only
- **Level 2** (30-60 seconds): Boss Type 1 appears
- **Level 3** (1-2 minutes): Boss Type 2 appears
- **Level 4** (2-5 minutes): Boss Type 3 appears
- **Level 5** (5+ minutes): Maximum difficulty

## Tips!!!
1. Use focus mode (Shift) to navigate through tight bullet patterns
2. Collect point items to increase your score multiplier
3. Save bombs for emergency situations
4. Graze enemy bullets (get close without hitting) for bonus points
5. Defeat bosses quickly to prevent complex bullet patterns
