# 🎮 Tic Tac Toe Web Application

A modern, interactive tic-tac-toe game built with HTML, CSS, and JavaScript. Features a beautiful UI with smooth animations, score tracking, and responsive design.

## ✨ Features

### 🎯 Core Gameplay
- **Interactive 3x3 Game Board**: Click any cell to place your marker
- **Turn-based Gameplay**: Players alternate between X and O
- **Win Detection**: Automatically detects winning combinations in rows, columns, and diagonals
- **Draw Detection**: Identifies when the game ends in a tie
- **Visual Feedback**: Winning cells are highlighted with animations

### 🎨 User Interface
- **Modern Design**: Clean, gradient-based design with glassmorphism effects
- **Responsive Layout**: Works perfectly on desktop, tablet, and mobile devices
- **Smooth Animations**: Hover effects, winning animations, and status transitions
- **Color-coded Markers**: X markers in red, O markers in blue
- **Real-time Status Updates**: Current player display and game status messages

### 📊 Game Management
- **Score Tracking**: Keeps track of wins for both players across multiple games
- **Game Controls**: 
  - Restart Game: Start a new round while keeping scores
  - Reset Scores: Clear all scores and start fresh
- **Game State Management**: Prevents invalid moves and handles game end states

## 🚀 How to Play

1. **Start the Game**: Open `index.html` in your web browser
2. **Take Turns**: Click on any empty cell to place your marker (X or O)
3. **Win Condition**: Get three of your markers in a row (horizontally, vertically, or diagonally)
4. **Game Controls**:
   - Use "Restart Game" to start a new round
   - Use "Reset Scores" to clear the scoreboard

## 🛠️ Technical Implementation

### File Structure
```
PRODIGY_WD_03/
├── index.html      # Main HTML structure
├── styles.css      # CSS styling and animations
├── script.js       # JavaScript game logic
└── README.md       # This file
```

### Technologies Used
- **HTML5**: Semantic markup and structure
- **CSS3**: Modern styling with Flexbox, Grid, and animations
- **JavaScript (ES6+)**: Object-oriented programming with classes
- **Responsive Design**: Mobile-first approach with media queries

### Key Features Implementation

#### Game Logic (`script.js`)
- **TicTacToe Class**: Main game controller with all functionality
- **Board Management**: 9-element array representing the game board
- **Win Detection**: Checks 8 possible winning combinations
- **Event Handling**: Click listeners for cells and control buttons
- **State Management**: Tracks current player, game status, and scores

#### Styling (`styles.css`)
- **CSS Grid**: 3x3 grid layout for the game board
- **Flexbox**: Responsive layout for header and controls
- **Animations**: Keyframe animations for winning states and hover effects
- **Gradients**: Beautiful background and button gradients
- **Glassmorphism**: Semi-transparent container with backdrop blur

#### Structure (`index.html`)
- **Semantic HTML**: Proper use of header, main, and section elements
- **Accessibility**: ARIA labels and semantic structure
- **Responsive Meta**: Viewport meta tag for mobile optimization

## 🎨 Design Features

### Visual Elements
- **Gradient Background**: Purple-blue gradient background
- **Glassmorphism Container**: Semi-transparent white container with blur effect
- **Shadow Effects**: Multiple layers of shadows for depth
- **Rounded Corners**: Modern border-radius throughout the design

### Animations
- **Hover Effects**: Cells lift up on hover with enhanced shadows
- **Winning Animation**: Winning cells pulse with green background
- **Status Transitions**: Smooth slide-in animations for game status
- **Button Interactions**: Transform effects on button hover

### Color Scheme
- **Primary Colors**: Blue gradients for buttons and scores
- **Player Colors**: Red for X, Blue for O
- **Status Colors**: Green for wins, Orange for draws
- **Background**: Purple-blue gradient

## 📱 Responsive Design

The application is fully responsive and works on all device sizes:

- **Desktop**: Full layout with side-by-side elements
- **Tablet**: Adjusted spacing and font sizes
- **Mobile**: Stacked layout with optimized touch targets

### Mobile Optimizations
- Larger touch targets for better usability
- Stacked layout for game info and controls
- Adjusted font sizes for readability
- Full-width buttons on small screens

## 🔧 Browser Compatibility

- ✅ Chrome (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Edge (latest)
- ✅ Mobile browsers (iOS Safari, Chrome Mobile)

## 🚀 Getting Started

### Prerequisites
- A modern web browser
- No additional software or dependencies required

### Installation
1. Download or clone the project files
2. Open `index.html` in your web browser
3. Start playing immediately!

### Development
To modify or extend the game:

1. **Add New Features**: Edit `script.js` to add new game logic
2. **Customize Styling**: Modify `styles.css` for visual changes
3. **Update Structure**: Edit `index.html` for layout changes

## 🎯 Game Rules

1. **Objective**: Get three of your markers in a row
2. **Turns**: Players alternate placing X and O markers
3. **Winning**: Three markers in a row (horizontal, vertical, or diagonal)
4. **Draw**: All cells filled without a winner
5. **Scoring**: Wins are tracked separately for each player

## 🔮 Future Enhancements

Potential features for future versions:
- **AI Opponent**: Computer player with different difficulty levels
- **Sound Effects**: Audio feedback for moves and wins
- **Game History**: Track and display previous games
- **Custom Themes**: Multiple color schemes and themes
- **Multiplayer**: Online multiplayer functionality
- **Tournament Mode**: Best-of-N series with automatic progression

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📞 Support

If you have any questions or issues, please open an issue in the project repository.

---

**Enjoy playing Tic Tac Toe! 🎮**
