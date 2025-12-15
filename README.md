# 🏰 Mage Tower: Rescue the Princess

A 2D action platformer game where you play as a skilled mage on a mission to rescue a princess from an evil tower. Navigate through 4 challenging levels, collect gems, upgrade your abilities, and master the art of fireball magic!

![Game Preview](game/assets/Map1.jpg)

## 🎮 Game Features

- **4 Unique Levels** with distinctive themes and challenges
- **Procedural Level Generation** for enhanced replayability
- **Combat System** with fireball magic and cooldown mechanics
- **Shop System** with significant upgrades (health, fireball speed)
- **Complete Audio System** with level music and sound effects
- **MySQL Database Integration** with user authentication and statistics
- **Professional Sprite Animation** with pixel art aesthetic
- **Heart Collection System** for health restoration
- **Gem Collection** for shop currency
- **Advanced Enemy AI** (basic goblin enemies, minotaurs, barrel generators)

## 🚀 Quick Start

### Prerequisites

Make sure you have the following installed on your computer:

- **Node.js** (version 14 or higher) - [Download here](https://nodejs.org/)
- **MySQL** (version 8.0 or higher) - [Download here](https://dev.mysql.com/downloads/)
- **Git** - [Download here](https://git-scm.com/)
- **Web Browser** (Chrome, Firefox, Safari, or Edge)

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/PaoloZesatiTec/Equipo-1.git
   cd Equipo-1
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Configure MySQL Database:**

   **Option A: Use provided SQL script**
   ```bash
   # Start MySQL service
   mysql -u root -p

   # Create database and tables (run SQL commands from your database configuration - you must configure your passwords in app.js located in servidor and outside)
   CREATE DATABASE mage_tower;
   USE mage_tower;

   # Create user tables as needed for authentication
   ```

   **Option B: The game will automatically create tables when you register for the first time**

4. **Configure Database Connection:**
   - Update database credentials in `app.js` and `Servidor/app.js` if necessary
   - Default connection assumes MySQL running on localhost:3000

5. **Start the Game Server:**
   ```bash
   node app.js
   ```

6. **Open your Browser:**
   - Navigate to `http://localhost:3000`
   - You should see the login/registration screen

## 🎯 How to Play

### Getting Started

1. **Create Account**: Register with username and password
2. **Log In**: Use your credentials to access the game
3. **Start Game**: Click "Start Game" from the main menu

### Controls

| Key | Action |
|-------|--------|
| `A` / `D` | Move left/right |
| `W` / `S` | Climb/descend stairs |
| `Space` | Jump |
| `E` | Launch Fireball |
| `P` | Pause game |
| `Q` | Exit to menu (when paused) |

### Shop Controls
| Key | Action |
|-------|--------|
| `W` / `S` | Navigate shop items |
| `Space` | Purchase/Continue |

### Game Mechanics

#### Combat System
- **Fireball Magic**: Your primary attack with a cooldown timer
- **Cooldown**: 10 seconds (reducible to 7 seconds with upgrades)
- **Targets**: Enemies, barrels, and destructible objects

#### Health System
- **Starting Lives**: 2 lives
- **Maximum Lives**: 5 lives (with upgrades)
- **Invulnerability**: 2-second grace period after taking damage
- **Heart Collection**: Restore 1 life (only when health is missing)

#### Currency and Upgrades
- **Gems**: Collect gems throughout levels for shop currency
- **Shop Access**: Available after dying before respawning
- **Upgrade Types**:
  - **Life Upgrade Level 1**: Increase maximum lives to 3 (Cost: gems)
  - **Life Upgrade Level 2**: Increase maximum lives to 4 (Cost: gems)
  - **Life Upgrade Level 3**: Increase maximum lives to 5 (Cost: gems)
  - **Fast Fireball**: Reduce cooldown from 10s to 7s (Cost: gems)
  - **Continue**: Return to Level 1 with current upgrades

### Level Progression

#### Level 1: Forest Realm 🌲
- **Theme**: Natural forest environment
- **Enemies**: Basic enemies and moderate barrel generation
- **Focus**: Learn basic mechanics and movement

#### Level 2: Sky Realm ☁️
- **Theme**: Cloud-filled sky environment
- **Enemies**: Increased difficulty with minotaurs
- **Focus**: Combat mastery and enemy management

#### Level 3: Volcanic Realm 🌋
- **Theme**: Dark volcanic environment
- **Enemies**: High enemy density with challenging patterns
- **Focus**: Advanced platforming and timing

#### Level 4: Final Tower 🏰
- **Theme**: Evil mage tower with molten lava aesthetic
- **Special Hazard**: Rising lava (instant death!)
- **Objective**: Reach the princess to complete the game

### Enemy Types

- **Basic Enemies**: Ground-based goblin enemies - avoid or defeat with fireballs
- **Minotaurs**: Stronger enemies that charge at you when they see you
- **Rolling Barrels**: Projectile hazards that fall from above - jump over them!

### Tips for Success

1. **Collect Everything**: Gems are essential for fireball and life upgrades
2. **Manage Cooldowns**: Time fireball usage strategically
3. **Use Stairs**: Vertical movement is key to avoiding enemies
4. **Save Hearts**: Only collect hearts when lives are missing (otherwise they won't add lives)
5. **Upgrade Wisely**: Life upgrades provide the greatest survival value
6. **Learn Patterns**: Enemy movements are predictable - use this to your advantage
7. **Pause When Needed**: Use P to pause and plan your next move or return to menu

### Audio Experience

The game features a complete audio system:
- **Level Music**: Unique themes for each level that loop seamlessly
- **Sound Effects**: Jump sounds, fireball launches, damage received, and more
- **Dynamic Audio**: Music changes between levels and shop visits
- **Volume Control**: Optimized audio levels for gameplay

## 🛠️ Troubleshooting

### Common Issues

**Game won't start:**
- Ensure Node.js is installed: `node --version`
- Check if port 3000 is available: `lsof -ti:3000`
- Kill any processes on port 3000: `lsof -ti:3000 | xargs kill -9`

**Database connection errors:**
- Verify MySQL is running: `mysql -u root -p`
- Review database credentials in configuration files
- Ensure database exists and is accessible

**Audio not playing:**
- Click anywhere on the page to enable audio (browser requirement)
- Check browser audio settings
- Ensure audio files are present in `game/assets/Music/`

**Performance issues:**
- Close other browser tabs to free memory
- Try a different browser (Chrome recommended)
- Check system resources

### Terminal Commands

```bash
# Start the game
node app.js

# Kill processes on port 3000
lsof -ti:3000 | xargs kill -9

# Check Node.js version
node --version

# Verify MySQL connection
mysql -u root -p
```

## 🏗️ Technical Architecture

### Technology Stack
- **Frontend**: HTML5 Canvas, JavaScript ES6+
- **Backend**: Node.js with Express
- **Database**: MySQL 8.0+
- **Audio**: Web Audio API with MP3 support
- **Graphics**: Canvas 2D with sprite animation system

### Project Structure
```
Equipo-1/
├── game/
│   ├── assets/          # Sprites, audio, backgrounds
│   ├── html/           # Game HTML files
│   └── js/             # Game logic and systems
├── Servidor/           # Server configuration
├── GDD/               # Game Design Document
└── app.js             # Main server file
```

## 🎵 Audio Credits

The game features original music and sound effects:
- Level background music (4 unique tracks)
- Shop music
- Sound effects (jump, fireball, damage, etc.)
- Dynamic audio switching system

## 🚦 Game Status

**Current Version**: Full Functionality ✅
- ✅ 4 complete levels with unique themes
- ✅ Complete combat and upgrade systems
- ✅ Full audio system
- ✅ Database integration with user accounts
- ✅ Professional sprite animations
- ✅ Robust physics and collision detection

## 👥 Development Team

- **Paolo Zesati** - Developer
- **Efren Chavez** - Developer
- **Juan Pablo Narchi** - Developer

## 📄 License

This project was developed for educational purposes.

---

**Ready to rescue the princess? Start your adventure now!** 🏰✨

For technical support or questions, please consult the troubleshooting section or review the Game Design Document in the `GDD/` folder.
