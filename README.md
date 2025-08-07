# Pacman

A faithful HTML5 Canvas recreation of the classic arcade game Pacman with authentic gameplay mechanics, sound effects, and visual design. Experience the nostalgia of the original 1980s arcade game directly in your modern web browser.

![Pacman](https://img.shields.io/badge/Game-Pacman-yellow)
![HTML5](https://img.shields.io/badge/HTML5-Canvas-orange)
![JavaScript](https://img.shields.io/badge/JavaScript-Game%20Engine-blue)
![Retro](https://img.shields.io/badge/Style-Retro%20Arcade-purple)

## 🎮 Features

### Classic Arcade Gameplay
- **Authentic Pacman mechanics** with pixel-perfect movement
- **Four unique ghosts** with individual AI behaviors
- **Power pellets** that make ghosts vulnerable and eatable
- **Progressive difficulty** as levels advance
- **Score system** with bonus points and extra lives
- **Lives system** with game over mechanics
- **Level progression** with increasing challenge

### Visual & Audio Experience
- **Retro pixel art style** faithful to the original arcade game
- **Smooth canvas-based graphics** with 30 FPS gameplay
- **Authentic sound effects** including opening theme, eating sounds, and death audio
- **Custom arcade font** for authentic visual presentation
- **Ghost animations** with directional eye movement
- **Pacman mouth animation** based on movement direction
- **Screen transitions** and game state indicators

### Advanced Features
- **Intelligent ghost AI** with pathfinding and behavior patterns
- **Collision detection** with precise hitbox calculations
- **Tunnel system** for screen wrapping gameplay
- **Pause functionality** with game state preservation
- **Sound toggle** with persistent settings
- **Browser compatibility** with feature detection
- **Local storage** for settings persistence

### Game Mechanics
- **Dot collection** with progressive level completion
- **Ghost vulnerability states** with timing mechanics
- **Score multipliers** for consecutive ghost captures
- **Extra life rewards** at score milestones
- **Game state management** with smooth transitions
- **Input handling** with keyboard controls

## 🎯 How to Play

### Objective
Navigate Pacman through the maze, eating all dots while avoiding the ghosts. Clear each level by consuming all dots and power pellets.

### Basic Gameplay
1. **Move Pacman** using arrow keys to navigate the maze
2. **Eat dots** to score points and progress through the level
3. **Avoid ghosts** to preserve your lives
4. **Consume power pellets** (large dots) to temporarily make ghosts vulnerable
5. **Chase and eat vulnerable ghosts** for bonus points
6. **Use tunnels** on the sides to escape or pursue ghosts
7. **Complete levels** by eating all dots in the maze

### Scoring System
- **Small Dots**: 10 points each
- **Power Pellets**: 50 points each
- **Vulnerable Ghosts**: 200, 400, 800, 1600 points (consecutive captures)
- **Extra Life**: Awarded at 10,000 points

### Ghost Behavior
- **Blinky (Red)**: Aggressive chaser with fastest speed
- **Pinky (Pink)**: Ambush tactics, targets ahead of Pacman
- **Inky (Cyan)**: Unpredictable movement patterns
- **Clyde (Orange)**: Alternates between chase and retreat

## 🕹 Controls

### Movement Controls
- **↑ Arrow Key**: Move Up
- **↓ Arrow Key**: Move Down
- **← Arrow Key**: Move Left
- **→ Arrow Key**: Move Right

### Game Controls
- **N Key**: Start New Game
- **P Key**: Pause/Resume Game
- **S Key**: Toggle Sound On/Off

### Control Mechanics
- **Direction Queuing**: Input is queued if movement isn't immediately possible
- **Wall Collision**: Pacman stops when hitting walls
- **Smooth Movement**: Fluid animation between maze positions
- **Responsive Input**: Immediate response to direction changes

## 🛠 Installation & Setup

### Browser Requirements
The game requires a modern browser with support for:
- **HTML5 Canvas** for graphics rendering
- **Web Audio API** for sound playback
- **Local Storage** for settings persistence
- **JavaScript ES5+** for game logic

### Supported Browsers
- ✅ **Firefox** 3.6+ (Recommended)
- ✅ **Chrome** 4+
- ✅ **Safari** 4+
- ✅ **Opera** 10+
- ❌ **Internet Explorer** (Not supported)

### Quick Start
1. Download or clone this repository
2. Ensure all files are in the same directory:
   ```
   pacman-game/
   ├── index.html
   ├── pacman.js
   ├── modernizr-1.5.min.js
   ├── BD_Cartoon_Shout-webfont.ttf
   └── audio/
       ├── opening_song.ogg/.mp3
       ├── die.ogg/.mp3
       ├── eatghost.ogg/.mp3
       ├── eatpill.ogg/.mp3
       └── eating.short.ogg/.mp3
   ```
3. Open `index.html` in a supported browser
4. Press **N** to start playing!

### Local Web Server (Recommended)
```bash
# Using Python 3
python -m http.server 8000

# Using Node.js
npx http-server

# Using PHP
php -S localhost:8000
```

Then navigate to `http://localhost:8000`

## 📁 Project Structure

```
pacman-game/
├── index.html                     # Main HTML structure
├── pacman.js                     # Complete game engine
├── modernizr-1.5.min.js          # Browser feature detection
├── BD_Cartoon_Shout-webfont.ttf  # Arcade-style font
└── audio/                        # Sound effects directory
    ├── opening_song.ogg          # Game start theme
    ├── opening_song.mp3          # Game start theme (fallback)
    ├── die.ogg                   # Death sound effect
    ├── die.mp3                   # Death sound effect (fallback)
    ├── eatghost.ogg              # Ghost eating sound
    ├── eatghost.mp3              # Ghost eating sound (fallback)
    ├── eatpill.ogg               # Power pellet sound
    ├── eatpill.mp3               # Power pellet sound (fallback)
    ├── eating.short.ogg          # Dot eating sound
    └── eating.short.mp3          # Dot eating sound (fallback)
```

## 🔧 Technical Implementation

### Game Architecture
The game uses a modular object-oriented architecture:

```javascript
var PACMAN = {
    // Main game controller
    init()          // Initialize game systems
    mainLoop()      // Core game loop (30 FPS)
    keyDown()       // Input handling
    setState()      // Game state management
};

Pacman.User = {
    // Player character controller
    move()          // Movement logic
    draw()          // Rendering
    keyDown()       // Input processing
};

Pacman.Ghost = {
    // AI-controlled enemies
    move()          // AI pathfinding
    draw()          // Ghost rendering
    makeEatable()   // Vulnerability state
};

Pacman.Map = {
    // Maze layout and collision
    draw()          // Maze rendering
    isWallSpace()   // Collision detection
    block()         // Tile type checking
};

Pacman.Audio = {
    // Sound system
    load()          // Audio loading
    play()          // Sound playback
    pause()         // Audio pause/resume
};
```

### Key Technologies

#### HTML5 Canvas Rendering
- **2D Context**: All graphics rendered using Canvas 2D API
- **Smooth Animation**: 30 FPS game loop with requestAnimationFrame
- **Sprite System**: Character and maze rendering with pixel-perfect positioning
- **Dynamic Sizing**: Responsive canvas sizing based on container

#### Game State Management
- **Finite State Machine**: Clean state transitions (WAITING, PLAYING, PAUSE, DYING, etc.)
- **Tick-based System**: Consistent timing with game tick counter
- **Event-driven Architecture**: Decoupled game systems communication

#### Advanced AI System
- **Ghost Pathfinding**: Individual AI behaviors for each ghost type
- **Collision Detection**: Precise hitbox calculations for gameplay
- **State Synchronization**: Coordinated ghost and player interactions

### Performance Features

#### Optimized Rendering
- **Selective Redrawing**: Only update changed screen regions
- **Efficient Canvas Operations**: Optimized drawing calls
- **Smooth Animations**: Hardware-accelerated transformations
- **Memory Management**: Proper cleanup of game objects

#### Audio Management
- **Format Detection**: Automatic OGG/MP3 format selection
- **Preloading**: Sound effects loaded before gameplay
- **Event-based Playback**: Synchronized audio with game events
- **Performance Optimization**: Minimal audio processing overhead

## 🎨 Game Design

### Maze Layout
The game features an authentic recreation of the classic Pacman maze:
- **19x22 Grid**: Standard arcade maze dimensions
- **Symmetric Design**: Mirror layout for balanced gameplay
- **Strategic Elements**: Power pellet placement and tunnel positioning
- **Visual Design**: Blue maze walls with black corridors

### Character Design
All characters maintain authentic arcade appearance:
- **Pacman**: Yellow circle with directional mouth animation
- **Ghosts**: Classic ghost shape with unique colors and eye movements
- **Animations**: Smooth movement with authentic timing
- **Visual States**: Vulnerable ghost appearance and death animations

### Color Scheme
- **Pacman**: Classic bright yellow (#FFFF00)
- **Blinky**: Traditional red ghost (#FF0000)
- **Pinky**: Classic pink ghost (#FFB8DE)
- **Inky**: Cyan blue ghost (#00FFDE)
- **Clyde**: Orange ghost (#FFB847)
- **Maze**: Blue walls (#0000FF) on black background (#000000)

## 🎵 Audio System

### Sound Effects Library
- **Opening Theme**: Classic Pacman startup music
- **Movement Sounds**: Continuous eating sound during dot collection
- **Power Pellet**: Special sound for power pellet consumption
- **Ghost Eating**: Distinct sound for capturing vulnerable ghosts
- **Death Sound**: Characteristic death melody
- **Level Complete**: Victory sound for level progression

### Audio Features
- **Cross-browser Compatibility**: OGG and MP3 format support
- **Dynamic Loading**: Automatic format detection and loading
- **Sound Toggle**: Persistent on/off setting with visual indicator
- **Event Synchronization**: Precise timing with game events

## 🔍 Game Mechanics Deep Dive

### Movement System
```javascript
// Precise movement with collision detection
function move(ctx) {
    var npos = getNewCoord(direction, position);
    
    // Check for wall collisions
    if (onGridSquare(position) && 
        map.isWallSpace(next(npos, direction))) {
        direction = NONE;
    }
    
    // Handle tunnel wrapping
    if (npos.y === 100 && npos.x >= 190 && direction === RIGHT) {
        npos = {"y": 100, "x": -10};
    }
    
    position = npos;
}
```

### Ghost AI Logic
```javascript
// Intelligent pathfinding for ghost movement
function move(ctx) {
    // Try to change direction if needed
    if (due !== direction) {
        npos = getNewCoord(due, position);
        if (onGrid && map.isFloorSpace(nextSquare(npos))) {
            direction = due;
        }
    }
    
    // Handle wall collisions with random direction
    if (map.isWallSpace(nextSquare(npos, direction))) {
        due = getRandomDirection();
        return move(ctx);
    }
}
```

### Collision Detection
```javascript
// Precise collision between Pacman and ghosts
function collided(user, ghost) {
    return (Math.sqrt(Math.pow(ghost.x - user.x, 2) + 
                      Math.pow(ghost.y - user.y, 2))) < 10;
}
```

## 🌐 Browser Compatibility

### Feature Detection
The game uses Modernizr for capability detection:
```javascript
if (Modernizr.canvas && Modernizr.localstorage && 
    Modernizr.audio && (Modernizr.audio.ogg || Modernizr.audio.mp3)) {
    PACMAN.init(el, "./");
} else {
    // Display compatibility warning
}
```

### Progressive Enhancement
- **Graceful Degradation**: Fallback messages for unsupported browsers
- **Format Selection**: Automatic audio format detection (OGG/MP3)
- **Performance Scaling**: Adjusts to browser capabilities

## 🚀 Customization Guide

### Modifying Game Speed
```javascript
// Adjust game speed (default: 30 FPS)
Pacman.FPS = 60; // Faster gameplay

// Modify ghost speeds
function getNewCoord(dir, current) { 
    var speed = isVunerable() ? 1 : isHidden() ? 4 : 2; // Adjust these values
    // ... rest of function
}
```

### Adding New Sound Effects
```javascript
// Add to audio files array
var audio_files = [
    ["start", root + "audio/opening_song." + extension],
    ["newSound", root + "audio/new_sound." + extension] // Add new sound
];

// Play new sound in game logic
audio.play("newSound");
```

### Customizing Maze Layout
```javascript
// Modify the Pacman.MAP array to create new maze layouts
Pacman.MAP = [
    [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
    // ... customize maze pattern using:
    // 0 = Wall, 1 = Dot, 2 = Empty Space, 3 = Block, 4 = Power Pellet
];
```

### Adjusting Difficulty
```javascript
// Modify ghost behavior parameters
function reset() {
    position = {"x": 90, "y": 80};
    direction = getRandomDirection();
    // Adjust starting positions and behaviors
}
```

## 🏆 Achievements & High Scores

### Scoring Milestones
- **1,000 points**: Novice Player
- **5,000 points**: Skilled Player  
- **10,000 points**: Expert Player (Extra Life)
- **20,000 points**: Master Player
- **50,000 points**: Arcade Legend

### Strategic Tips
- **Corner Trapping**: Use maze corners to avoid multiple ghosts
- **Timing Power Pellets**: Save power pellets for maximum ghost captures
- **Pattern Recognition**: Learn ghost movement patterns for prediction
- **Tunnel Usage**: Master tunnel timing for escapes and pursuits
- **Score Optimization**: Plan ghost eating sequences for maximum points

## 🎪 Advanced Features

### Debug Mode
Access browser console for development features:
```javascript
// Manual game control
PACMAN.setState(PLAYING);
PACMAN.setState(WAITING);

// Direct score manipulation
user.addScore(1000);

// Ghost state control
ghosts[0].makeEatable();
```

### Performance Monitoring
```javascript
// Monitor game performance
console.log("Current FPS:", 1000 / (Date.now() - lastFrameTime));
console.log("Game State:", state);
console.log("Active Ghosts:", ghosts.length);
```

## 🔧 Troubleshooting

### Common Issues

#### Game Won't Start
- Check browser compatibility (use Firefox 3.6+ or Chrome 4+)
- Verify all files are in correct directory structure
- Ensure audio files are present in both OGG and MP3 formats

#### No Sound
- Check browser audio permissions
- Verify audio files exist in the `audio/` directory
- Try toggling sound with 'S' key
- Check browser developer console for audio errors

#### Performance Issues
- Close other browser tabs to free memory
- Use hardware acceleration in browser settings
- Consider using Chrome or Firefox for best performance

#### Controls Not Responding
- Ensure page has focus (click on game area)
- Check for JavaScript errors in browser console
- Verify keyboard is functioning properly

### Browser-Specific Notes
- **Firefox**: Best performance and compatibility
- **Chrome**: Excellent performance with good audio support  
- **Safari**: May require user gesture for audio playback
- **Mobile**: Touch controls not implemented

## 🚀 Future Enhancements

### Planned Features
- [ ] **Mobile Support**: Touch controls for mobile devices
- [ ] **High Score System**: Persistent leaderboard with local storage
- [ ] **Multiple Levels**: Additional maze designs and layouts
- [ ] **Fruit Bonuses**: Cherry, strawberry, and other bonus items
- [ ] **Enhanced AI**: More sophisticated ghost behavior patterns
- [ ] **Visual Effects**: Particle systems and enhanced animations
- [ ] **Sound Improvements**: Additional audio effects and music tracks
- [ ] **Accessibility**: Screen reader support and keyboard alternatives

### Advanced Features
- [ ] **Multiplayer Mode**: Two-player competitive or cooperative gameplay
- [ ] **Level Editor**: Custom maze creation tools
- [ ] **Achievement System**: Unlock rewards for gameplay milestones
- [ ] **Statistics**: Detailed gameplay analytics and progress tracking
- [ ] **Themes**: Alternative visual styles and color schemes
- [ ] **Speed Runs**: Time-based challenge modes

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

### Development Guidelines
- Maintain **60fps performance** for smooth gameplay
- Follow **arcade game authenticity** for visual and audio elements
- Use **vanilla JavaScript** without external dependencies
- Test on **multiple browsers** for compatibility
- Document **complex game logic** with clear comments
- Preserve **retro gaming aesthetic** in all enhancements

### Code Style
- Use **consistent indentation** (4 spaces)
- Follow **JavaScript naming conventions**
- Include **meaningful comments** for game mechanics
- Keep **functions focused** and **single-purpose**
- Maintain **separation of concerns** between game systems

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👤 Author

**Ngô Hữu Lộc**

## 🙏 Acknowledgments

- Original Pac-Man arcade game by Namco (1980)
- Classic arcade game design principles
- HTML5 Canvas game development techniques
- Retro gaming community and preservation efforts
- Web audio API implementation best practices

---

*Relive the golden age of arcade gaming with this authentic Pacman experience! 🟡👻*
